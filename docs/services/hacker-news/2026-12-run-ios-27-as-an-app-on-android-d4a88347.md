---
title: "Run iOS 27 as an App on Android"
sidebar_label: "Run iOS 27 as an App on Android"
description: "iDroid는 **ikernel**을 사용해 iOS 27.2.1(24B156) 사용자 공간을 루트 없이 안드로이드 앱으로 실행한다. 별도 CPU 에뮬레이션 없이 펌웨어를 Apple CDN에서 내려받아 부트하며, **arm64·Linux 5.13+·8GB 메모리·50GB 여유** 등 구체적 요구사항을 명시합니다."
---

# Run iOS 27 as an App on Android

> Hacker News · 2026-12-10 · Mobile OS / Emulation

---

iDroid는 안드로이드 앱 안에서 수정하지 않은 iOS 사용자 공간(launchd, 약 200개 데몬, SpringBoard 등)을 직접 구동하는 프로젝트다. 핵심은 소형 네이티브 라이브러리 **ikernel**로, XNU 커널 역할을 흉내내면서 펌웨어의 dyld 공유 캐시·dyld·프로그램을 매핑해 진입하고, 게스트가 내리는 **svc #0x80** 트랩을 seccomp 필터로 가로채 BSD 시스템 호출·Mach 트랩·Mach IPC·kqueue/kevent·IOKit 등으로 응답한다(chunk-0001).

ikernel과 프로세스 모델

- 각 iOS 프로세스는 리눅스에서 fork로 생성된 자식 프로세스이며, 포트·메시지·프로세스 테이블 같은 커널 상태는 하나의 공유 메모리 영역에 둔다. ikernel은 하드웨어를 에뮬레이트하지 않고 필요한 커널 인터페이스만 흉내내는 방식이다(chunk-0001, chunk-0003).

펌웨어 취급과 부트

- 앱은 Apple CDN에서 **iOS 27.2.1(24B156)**용 IPSW의 일부(기기 트리, System 볼륨, OS cryptex, 약 **11 GB**)를 내려받아 앱 데이터에 저장하고, tools/fwprep로 APFS 이미지를 읽어 공유 캐시를 준비(fwprep cache)하고 IOKit 레지스트리를 작성해 루트를 만든다. 최초 복원 부팅은 Apple 로고와 진행바로 몇 분 걸리며, 이후 재부팅은 1분 미만으로 홈 화면에 도달한다고 보고한다(chunk-0001, chunk-0002).

필요한 하드웨어·소프트웨어

- 명시된 요구사항은 **arm64 Android, LSE atomics, Linux 5.13 이상(또는 PA가 없는 경우 5.10 조건)**, **8 GB 메모리**, **50 GB 여유 저장공간**. 포인터 인증(Armv8.3) 등은 공유 캐시 준비 시 비활성화하거나 코드 경로를 패치해 처리한다(chunk-0001).

그래픽·오디오·네트워크 제약

- GPU가 있으면 Metal → reims-vgpu → Vulkan 경로로 하드웨어 렌더링을 통과시키며, 이를 위해 프로젝트는 reims-vgpu와 metal2vulkan의 소스를 패치해 번들로 제공한다(라이선스: GPL-2.0-or-later OR LGPL-3.0-or-later)(chunk-0002, chunk-0006).
- 오디오는 게스트 오디오 드라이버(guest/audio)가 혼합 소리를 ikernel로 전달하고, 앱은 AudioTrack으로 재생한다. 네트워크는 안드로이드 소켓을 사용해 기본적으로 아웃바운드가 허용되며, 선택적으로 idroid-dns(IPv4 전용)를 둔다. 일부 기능(QUIC 경로 마이그레이션 등)은 NECP 흐름 등록 부재로 제한되어 UDP 443 시도는 ENETUNREACH를 반환할 수 있다(chunk-0003).

설치·개발 흐름

- 배포된 iDroid-*.apk를 설치해 실행하거나 소스 빌드 가능. 빌드에는 Mac/Xcode(일부 iOS SDK 부분), Android SDK(Platform 36), NDK 29, Go, Python 3, CMake, Ninja, JDK가 필요하며 adb로 장치와 통신한다. 스크립트들(scripts/*.sh)은 fwprep, GPU 소스 패칭, 데모/부트/테스트 자동화를 제공한다(chunk-0001, chunk-0002).
- .ipa 설치는 앱 내부의 인스톨러(guest/installer)를 통해 이루어지며, **암호화된 App Store 다운로드 앱은 실행할 수 없고 암호화되지 않은 빌드만 실행된다**(chunk-0002).

보안·법적 유의점(원문 기준)

- 프로젝트 자체는 Apple 소프트웨어를 포함하지 않으며, 앱이 필요로 하는 펌웨어는 Apple 서버에서 가져온다고 명시한다. 해당 펌웨어는 Apple 라이선스 대상이며, 라이선스 준수 여부는 사용자 책임이다(chunk-0001).

해석(근거와 구분)

- 근거된 사실로는 iDroid가 루트 없이 안드로이드 앱으로 iOS 사용자 공간을 네이티브로 실행하도록 설계되었다는 점과, ikernel이 여러 커널 인터페이스를 트랩·응답하도록 구현됐다는 점이다. 이 방식은 전체 하드웨어 에뮬레이션 대신 핵심 커널 인터페이스를 재현해 성능·호환성의 다른 절충을 택한 것으로 보인다(분석).

선택적 읽을거리 및 개발자 포인트

- 개발자·연구자는 tools/fwprep 관련 스크립트와 gpu/README.md, scripts/demo.sh 등을 통해 빌드·테스트·하드웨어 렌더링 절차를 확인할 수 있다. 또한 패널 링크(127.0.0.1:27042)나 adb 기반 로그(adb shell run-as dev.idroid.panel cat files/ikernel.log) 등으로 런타임 상태를 들여다볼 수 있다(chunk-0003).

제공된 근거는 프로젝트의 기능·요구사항·제약을 상세히 담고 있으므로, 관심 있는 기술 독자는 해당 GitHub 리포지토리의 스크립트와 README를 직접 확인해 빌드·테스트 환경을 재현할 수 있다(근거: 선택된 chunk).

[Hacker News에서 원문 읽기 →](https://github.com/tiann/iDroid)

