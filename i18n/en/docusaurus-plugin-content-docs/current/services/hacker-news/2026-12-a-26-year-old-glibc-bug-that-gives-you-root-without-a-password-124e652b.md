---
title: "A 26-year-old glibc bug that gives you root without a password"
sidebar_label: "A 26-year-old glibc bug that gives you root without a password"
description: "glibc의 문자 인코딩 처리 결함으로 로컬 사용자가 일부 setuid 프로그램에서 비밀번호 입력 전에 root 권한을 얻을 수 있다는 연구 결과가 나왔습니다. 수정 패치는 2026년 12월 8일 배포됐습니다."
---

# A 26-year-old glibc bug that gives you root without a password

> Hacker News · 2026-12-29 · 보안

---

glibc의 번역 메시지 처리 과정에서 발생한 결함을 이용해 로컬 사용자가 비밀번호 입력 전에 root 권한을 얻을 수 있다고 Wakefield 연구진이 밝혔습니다. 연구진은 Debian, Ubuntu, RHEL, Fedora, Amazon Linux, Arch와 openSUSE 환경에서 권한 상승을 재현했으며, **수정 패치는 2026년 12월 8일 배포**됐다고 설명했습니다.

취약점의 출발점은 프로그램 출력의 문자 인코딩을 지정하는 `OUTPUT_CHARSET` 환경 변수입니다. glibc는 1999년 이 변수를 도입했지만, 이후 setuid 프로그램을 시작할 때 제거하는 환경 변수 목록에 추가하지 않았습니다. 그 결과 사용자 입력이 권한 있는 프로세스의 오류 메시지 인코딩에 영향을 줄 수 있었습니다.

## 번역 문자열의 끝을 넘는 읽기

연구진에 따르면 glibc가 번역 메시지를 UTF-7로 변환할 때 문자열 끝의 널 문자가 그대로 전달되지 않아, 출력 함수가 메시지 뒤의 메모리까지 읽을 수 있었습니다. 여기에 2020년 도입된 문자셋 이름 파서 변경과 gettext 연동이 겹치면서, 일부 상황에서는 사용자가 제어한 데이터가 메시지 바로 뒤에 놓였습니다.

문제는 범위 밖 읽기에 그치지 않았습니다. 일부 오류 처리 경로에서는 번역 문자열이 `fprintf`의 형식 문자열로 전달됐습니다. 연구진은 이 경로를 이용해 Debian 12의 `su`에서 비밀번호를 묻기 전에 root 셸을 얻었다고 밝혔습니다. 오래된 환경 변수 처리 누락과 후속 코드 변경이 결합해 권한 상승으로 이어진 사례입니다.

## 영향 조건과 배포판 업데이트

연구진이 재현한 공격에는 glibc 2.32와 2.33에서 도입된 두 변경 사항과 하나 이상의 언어 번역이 필요합니다. Debian 11과 RHEL 8은 해당 변경 사항이 백포트된 사례로 지목됐습니다. 테스트 환경에서는 `su` 외에도 `chfn`, `sudo`, `umount`, `passwd` 등을 통한 권한 상승이 확인됐습니다.

반면 연구진은 musl 기반 Alpine, 언어 팩을 설치하지 않은 Ubuntu 서버·클라우드 이미지, 번역을 제거한 대부분의 컨테이너 이미지는 영향 대상이 아니라고 설명했습니다. 다만 공식 PostgreSQL 및 PostGIS 컨테이너 이미지처럼 번역이 설치된 예외도 확인했습니다. Amazon Linux 2와 CentOS 7은 연구진이 사용한 기법에 필요한 glibc 변경 사항이 없었지만, Amazon Linux 2에도 수정 패치가 제공됩니다.

수정은 두 지점에서 이뤄집니다. 로더가 setuid 프로그램 시작 전에 `OUTPUT_CHARSET`을 제거하고, gettext도 보안 실행 모드에서는 실행 중 다시 설정된 해당 변수를 무시합니다. 연구진은 **배포판의 패키지 관리자로 glibc를 업데이트**할 것을 권고했습니다.

[Hacker News에서 원문 읽기 →](https://wakefield.co/research/glibc-local-privilege-escalation)

