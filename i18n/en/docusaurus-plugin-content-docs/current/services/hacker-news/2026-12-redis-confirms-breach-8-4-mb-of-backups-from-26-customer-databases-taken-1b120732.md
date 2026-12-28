---
title: "Redis confirms breach: 8.4 MB of backups from 26 customer databases taken"
sidebar_label: "Redis confirms breach: 8.4 MB of backups from 26 customer databases taken"
description: "Redis가 개발 시스템 침해로 고객 데이터베이스 26개의 백업 8.4MB가 유출됐다고 밝혔습니다. packages.redis.io 사용자는 다음 설치나 업데이트 전에 교체된 서명 키를 설정해야 합니다."
---

# Redis confirms breach: 8.4 MB of backups from 26 customer databases taken

> Hacker News · 2026-12-16 · 보안

---

Redis가 개발 및 테스트 환경을 노린 침해 사고로 고객 데이터베이스 26개의 백업 데이터 8.4MB가 공격자에게 넘어갔다고 밝혔습니다. 영향 범위는 제3자 서비스를 통해 구매한 엔트리급 데이터베이스로, Redis는 영향을 받은 소유자 모두에게 직접 연락했다고 설명했습니다.

공격자는 12월 13일 Redis가 소프트웨어 테스트 결과 관리에 사용하는 서비스에 접근한 뒤 탈취한 액세스 키로 저장된 자격 증명을 읽었습니다. 이튿날에는 유출된 GitHub 토큰을 이용해 공개·내부 저장소에 악성 워크플로를 추가하고 빌드·테스트 시스템에서 무단 코드를 실행했습니다. 내부 저장소에서는 워크플로 실행 결과와 일부 파일을 통해 제한된 수의 자격 증명이 노출됐습니다.

## 배포 무결성은 계속 조사 중

Redis는 12월 14일 GitHub 토큰을 폐기하고 영향을 받은 개발·테스트 시스템을 격리했습니다. 또 자동 배포를 제한하고 백업 저장소 접근에 사용된 키를 비활성화했습니다. 12월 15일까지 사고 조사 대상인 저장소 208곳에서 GitHub Actions가 비활성화된 사실도 확인했습니다.

악성 워크플로 파일은 공개 저장소 9곳에서도 발견됐습니다. 여기에는 Redis 8과 Redis Stack의 Redis Search, RedisJSON, Redis Time Series 기능을 제공하는 프로젝트가 포함됩니다. 해당 워크플로는 작업 로그나 임시 브랜치에 커밋된 파일을 통해 자격 증명을 노출하도록 설계됐으며, Redis는 위험에 노출된 자격 증명을 교체했다고 밝혔습니다.

Redis가 검토한 배포 로그와 Docker Hub 활동에서는 **패키지나 컨테이너 이미지가 변조됐다는 확인된 증거가 발견되지 않았습니다.** 다만 릴리스 검토는 계속 진행 중입니다. Redis Software 배포용 저장소에서는 공격자의 파일 읽기가 확인됐지만, 검토한 12월 14일 감사 기록에서 공격자의 쓰기나 삭제는 발견되지 않았습니다. 공식 Redis 클라이언트 라이브러리는 영향을 받지 않았다고 Redis는 밝혔습니다.

12월 14일 공개된 Redis Cloud Terraform provider 2.21.0은 별도로 확인이 필요합니다. Redis는 악성 워크플로가 해당 저장소에 푸시되지는 않았다고 확인했지만, 임시 브랜치 활동을 조사 중이며 버전 2.21.0과 소스·빌드 기록의 대조 검증은 아직 완료하지 않았습니다.

## packages.redis.io 서명 키 교체

Redis는 기존 오픈소스 Redis 서명 키를 교체하고 APT와 RPM에 별도 키를 만들었습니다. 새 서명은 AWS Key Management Service(AWS KMS)에서 생성해 개인 서명 키를 GitHub Actions 밖에 보관합니다. packages.redis.io에 현재 제공되는 APT 저장소 메타데이터와 RPM 패키지도 다시 서명했습니다.

따라서 **packages.redis.io에서 Redis를 설치하거나 업데이트한다면 다음 작업 전에 기존 키를 제거하고 새 키를 설정해야 합니다.** Redis는 APT 서명 검증을 계속 활성화하도록 권고했습니다. 12월 14일 이후 Redis Software를 설치하거나 업데이트한 고객이 자동 업데이트, 버전 고정 또는 업그레이드에 관해 문의할 때는 사용 중인 패키지나 이미지 등의 종류와 현재·목표 버전을 지원팀에 전달하도록 안내했습니다.

[Hacker News에서 원문 읽기 →](https://redis.io/blog/security-incident-redis-development-systems-122026/)

