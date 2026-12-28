---
title: "Firecracker vs. GVisor for AI Agent Sandboxes"
sidebar_label: "Firecracker vs. GVisor for AI Agent Sandboxes"
description: "AI 에이전트 샌드박스에서 Firecracker는 게스트별 Linux 커널을, gVisor는 사용자 공간 커널을 제공한다. Docker 호환성뿐 아니라 KVM, GPU와 스냅샷 제약이 선택을 가른다."
---

# Firecracker vs. GVisor for AI Agent Sandboxes

> Hacker News · 2026-12-23 · AI 인프라

---

AI 에이전트가 작업마다 패키지를 설치하고 데이터베이스나 Docker Compose를 실행한다면, 샌드박스의 격리 수준뿐 아니라 Linux 기능을 얼마나 사용할 수 있는지도 중요합니다. Firecracker 기반 샌드박스를 운영하는 E2B는 두 오픈소스 런타임을 비교하며, **Firecracker는 게스트마다 별도 Linux 커널을 제공하고 gVisor는 사용자 공간에서 시스템 호출을 처리한다**고 설명했습니다. 비교 기준은 2026년 12월 16일의 각 프로젝트 문서입니다.

## 별도 커널과 사용자 공간 시스템 호출

Firecracker는 Linux KVM을 이용하는 마이크로VM 모니터입니다. 에이전트의 시스템 호출은 호스트가 아니라 게스트 커널로 전달됩니다. Firecracker 프로세스 자체에도 seccomp, cgroup, 네임스페이스 등을 적용하며, 운영 환경 가이드는 권한을 낮춰 실행하는 jailer 또는 그에 준하는 프로세스 제한을 요구합니다. 네트워크 필터링은 Firecracker가 직접 수행하지 않으므로 이그레스 규칙은 호스트에서 적용해야 합니다.

gVisor에서는 Go로 작성된 사용자 공간 커널 Sentry가 Linux 시스템 호출을 구현합니다. 파일 접근은 별도 Gofer 프로세스가 관리하고, Sentry는 자체 네트워크 스택을 사용합니다. 기본 플랫폼인 systrap은 가상화 지원이 없는 클라우드 VM 안에서도 동작합니다. gVisor는 OCI 런타임인 `runsc`로 제공되므로 Docker, containerd, Kubernetes와 함께 사용할 수 있습니다.

두 방식은 노출하는 공격 표면이 다릅니다. Firecracker는 KVM과 제한된 가상 장치를, gVisor는 Sentry와 제한된 호스트 시스템 호출 등을 경계로 삼습니다. E2B는 두 런타임 모두 일반 컨테이너보다 강하게 격리한다고 설명하지만, 어느 쪽이 모든 환경에서 더 안전하다고 단정할 수는 없습니다.

## Docker 호환성과 GPU·스냅샷의 절충

Firecracker 게스트에서는 필요한 기능을 포함하도록 커널을 구성했다면 Docker를 별도 수정 없이 실행할 수 있습니다. 반면 gVisor는 amd64 시스템 호출 385개 중 295개를 전부 또는 일부 구현하며, 샌드박스 내부에서 ext4 같은 블록 파일시스템을 마운트할 수 없습니다. gVisor 측은 애플리케이션을 직접 테스트해야 지원 여부를 확실히 알 수 있다고 안내합니다.

gVisor에서 Docker를 실행하려면 추가 설정이 필요합니다. Docker 28 이상에는 `--allow-packet-socket-write`가 필요하고, Docker 29에서는 `/var/lib/docker`에 tmpfs를 사용하거나 containerd 이미지 저장소를 꺼야 합니다. gVisor는 해당 패킷 소켓 옵션이 샌드박스 코드의 임의 네트워크 패킷 생성을 허용한다고 경고합니다. 따라서 도구 구성이 고정돼 검증 가능한 작업과, 작업마다 필요한 커널 기능이 달라지는 에이전트는 호환성 판단이 다를 수 있습니다.

GPU와 실행 상태 보존에도 차이가 있습니다. gVisor는 nvproxy를 통해 NVIDIA T4, A100, A10G, L4, H100을 지원합니다. Firecracker 1.19.0의 VFIO GPU 패스스루는 **개발자 프리뷰**로, KVM 호스트와 `--enable-pci`가 필요하며 장치가 연결된 VM은 스냅샷을 만들 수 없습니다.

메모리를 포함한 상태 저장은 양쪽 모두 가능합니다. Firecracker의 전체 스냅샷은 v1.13.0부터 일반 제공되지만 디스크 이미지는 별도 관리해야 하며, 증분 스냅샷은 여전히 개발자 프리뷰입니다. gVisor의 `runsc checkpoint`는 프로세스와 메모리, 열린 파일과 소켓을 저장하고 `cuda-checkpoint`를 통해 GPU 메모리도 저장합니다.

## 시작 시간 수치가 뜻하는 범위

Firecracker가 제시한 최대 125ms는 특정 베어메탈 호스트에서 1 vCPU, 128 MiB와 최소 구성의 커널·루트 파일시스템을 사용해 `InstanceStart` 호출부터 게스트 `/sbin/init`까지 측정한 값입니다. 같은 구성의 VMM 스레드 오버헤드 최대 5 MiB에는 게스트 메모리가 포함되지 않습니다. 이 수치만으로 실제 서비스의 API 호출부터 첫 명령 출력까지 걸리는 시간이나 스냅샷 복원 속도를 비교할 수는 없습니다.

gVisor는 프로젝트 차원의 시작 시간 수치를 제시하지 않습니다. 별도로 공개된 한 복원 실험에서는 2 GiB 메모리를 가진 Python 프로세스의 첫 출력까지 32회 측정한 중앙값이 콜드 디스크에서 939ms, 이미지가 페이지 캐시에 있을 때 71ms였습니다. 조건과 측정 구간이 다른 만큼 Firecracker의 부팅 수치와 직접 비교해서는 안 됩니다.

[Hacker News에서 원문 읽기 →](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes)

