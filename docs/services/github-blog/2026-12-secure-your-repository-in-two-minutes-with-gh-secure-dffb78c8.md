---
title: "Secure your repository in two minutes with gh secure"
sidebar_label: "Secure your repository in two minutes with gh secure"
description: "GitHub Security Lab이 공개 리포지토리의 핵심 보안 설정 다섯 가지를 한 번에 켜는 무료 CLI 확장 **gh secure**을 공개했다. 관리자 권한으로 설치 후 gh secure --yes 또는 --dry-run으로 변경을 미리 확인할 수 있다."
---

# Secure your repository in two minutes with gh secure

> GitHub Blog · 2026-12-08 · Security

---

**gh secure**: 공개 리포지토리의 핵심 보호 설정을 한 번에 켜는 GitHub CLI 확장

GitHub Security Lab이 발표한 gh secure는 공개 저장소에 대해 **브랜치 보호, Private Vulnerability Reporting(PVR), 푸시 차단을 포함한 시크릿 스캐닝, Dependabot 경고·보안 업데이트, CodeQL 코드 스캐닝** 등 다섯 가지 보안 설정을 확인하고 누락된 항목을 활성화하는 무료 명령줄 확장입니다. 사용하려면 리포지토리에 대한 관리자 권한이 필요합니다.

설치·실행 예시

gh extension install GitHubSecurityLab/gh-secure
gh secure --yes
gh secure --yes --dry-run

주요 동작과 실무적 의미

- 브랜치 보호: 기본 브랜치에 직접 푸시를 막고 검토가 필수인 규칙을 설정해 리뷰 전 병합을 막습니다. 이미 활성화된 ruleset이 있으면 legacy branch protection을 자동으로 덮지 않고 경고합니다.  
- Private Vulnerability Reporting(PVR): 공개 리포지토리에서 연구자가 공개 이슈를 만들지 않고도 기밀 보고서를 보낼 수 있는 채널을 제공합니다(구조화된 양식 포함).  
- 시크릿 스캐닝 + 푸시 차단: 지원되는 시크릿 타입이 포함된 푸시는 배포 전에 차단하고, 리포지토리 이력도 검사합니다. 노출된 자격증명은 회수/교체가 필요하다고 명시합니다.  
- Dependabot 경고·보안 업데이트: 알려진 취약점에 대해 경고를 생성하고 자동 업데이트 PR을 열지만, 유지보수자가 검토·테스트·병합·배포해야 실제 수정이 적용됩니다. 시크릿 스캐닝·코드 스캐닝·Dependabot은 공개 리포지토리에서 무료입니다.  
- CodeQL 코드 스캐닝: 쿼리로 인식 가능한 버그(예: SQL 인젝션)를 프로젝트와 PR에서 탐지합니다. 결과는 경고로 표시되며, 별도 설정 없이는 병합을 차단하지 않습니다.

맥락과 한계

게시물은 PHP 백도어(2021), Uber 키 유출(2014), Apache Struts/Equifax 사례 등을 언급해 각 설정이 왜 필요한지 설명합니다. gh secure는 '시작점'을 자동화해 클릭 작업을 줄여주지만 SECURITY.md 추가 등 GitHub가 권장한 모든 항목을 대체하지는 않습니다. 변경을 적용하기 전 변경 내역을 확인하려면 --dry-run 옵션을 사용하십시오.

실무 팁

자동화로 기본 보호를 빠르게 도입하고 싶은 유지보수자는 우선 gh secure --dry-run로 검사한 뒤 --yes로 적용하세요. 활성 규칙 충돌이나 조직별 정책은 사전 확인이 필요합니다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/security/secure-your-repository-in-two-minutes-gh-secure/)

