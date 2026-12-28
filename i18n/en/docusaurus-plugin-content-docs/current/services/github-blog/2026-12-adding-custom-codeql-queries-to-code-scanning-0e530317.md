---
title: "Adding custom CodeQL queries to Code Scanning"
sidebar_label: "Adding custom CodeQL queries to Code Scanning"
description: "GitHub가 Code Scanning의 CodeQL 고급 설정에 사용자 정의 쿼리를 추가하는 방법을 소개했습니다. 쿼리 스위트 선택부터 수동 빌드의 결과 필터링, 쿼리 팩 공유까지 다룹니다."
---

# Adding custom CodeQL queries to Code Scanning

> GitHub Blog · 2026-12-18 · 보안

---

GitHub가 Code Scanning에서 **사용자 정의 CodeQL 쿼리**를 실행하는 고급 설정 방법을 소개했습니다. 기본 분석으로 충분하지 않을 때 코드베이스에 특화된 버그 유형을 찾아내거나, 라이브러리를 안전하지 않게 사용하는 패턴을 탐지하는 데 활용할 수 있습니다. 새로운 기능 발표보다는 기존 설정을 활용하는 안내입니다.

CodeQL은 소스코드를 분석 가능한 사실들의 데이터베이스로 만든 뒤 쿼리를 실행해 취약한 패턴을 찾습니다. 기본 설정은 분석 언어와 쿼리 스위트, 실행 이벤트를 자동으로 선택합니다. 반면 고급 설정은 저장소에 GitHub Actions 워크플로를 추가하므로 실행 시점과 빌드 방식, 쿼리를 조정할 수 있습니다. 외부 CI에서 CodeQL CLI를 직접 실행하고 결과를 GitHub에 올리는 방식도 있습니다.

## 쿼리 스위트와 저장소별 규칙

고급 워크플로는 코드를 체크아웃하고 `github/codeql-action/init`으로 분석을 초기화한 다음, 필요하면 빌드하고 `github/codeql-action/analyze`로 분석합니다. 초기화 단계에서 추가 쿼리 스위트나 쿼리 팩을 지정할 수 있습니다.

GitHub가 제공하는 기본 스위트는 오탐률이 낮은 쿼리를 선별합니다. `security-extended`는 보안 쿼리를 더 포함하지만 오탐이 늘 수 있고, `security-and-quality`는 여기에 코드 품질 관련 쿼리를 추가합니다. 따라서 탐지 범위를 넓히는 선택에는 알림의 정확도도 함께 고려해야 합니다.

쿼리 설정은 워크플로에 직접 넣거나 별도 YAML 파일로 분리할 수 있습니다. GitHub가 소개한 예시는 `security-extended`와 저장소 내 C++ 쿼리 폴더를 함께 사용하면서, 관련 없는 쿼리는 ID로 제외합니다. 별도 설정 파일은 여러 저장소에서 공유하기도 쉽습니다. 워크플로의 액션은 예시의 `v4` 태그만 쓰는 대신 워크플로 잠금 파일이나 커밋 SHA로 고정하도록 권장했습니다.

## 빌드 방식에 따른 결과 필터링

고급 설정에서 다수의 코드는 `build-mode: none`으로 분석할 수 있지만, 빌드 중 생성되는 파일을 포함해야 하거나 빌드 오류가 발생하는 프로젝트라면 빌드 단계를 지정해야 할 수 있습니다. 컴파일 언어에는 빌드 단계를 추론하는 `autobuild`와 직접 지정하는 `manual` 모드가 있습니다.

제외할 폴더를 다루는 방식도 빌드 모드에 따라 달라집니다. 인터프리터 언어와 사용자 정의 빌드 단계가 없는 컴파일 언어는 설정 파일의 `paths-ignore`를 사용할 수 있습니다. **수동 빌드에서는** 분석이 끝난 뒤 `filter-sarif` 액션으로 SARIF 결과에서 불필요한 폴더의 알림을 제거하는 방식을 안내합니다.

## 쿼리 팩으로 작성하고 공유하기

CodeQL 팩은 쿼리 실행에 필요한 의존성을 담은 `qlpack.yml`을 포함하며, 쿼리를 패키징하고 버전 관리하는 데 쓰입니다. 작성한 쿼리를 한 저장소에서만 사용할 때는 팩을 게시하지 않고 저장소에 두어 워크플로에서 직접 참조할 수 있습니다. 다른 프로젝트와 공유하려면 팩을 게시해 설정에서 참조하는 방법이 있습니다.

라이브러리 유지관리자는 이용자가 안전하지 않은 설정을 사용하는 경우를 탐지하도록 쿼리나 모델을 배포할 수도 있습니다. GitHub는 `openapi-backend` 유지관리자가 코드베이스의 위협 모델을 바탕으로 Copilot에 쿼리와 모델을 제안받아 팩을 만든 사례를 소개했습니다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/security/adding-custom-codeql-queries-to-code-scanning/)

