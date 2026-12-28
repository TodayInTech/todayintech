---
title: "TypeScript's new Content Mapper API is a big deal"
sidebar_label: "TypeScript's new Content Mapper API is a big deal"
description: "TypeScript 7.1의 Content Mapper API는 SQL·CSS 등 외부 파일을 가상 TypeScript 모듈로 변환해 타입 검사와 편집기 기능에 연결합니다. 런타임 처리는 여전히 별도의 번들러 플러그인이나 로더가 필요합니다."
---

# TypeScript's new Content Mapper API is a big deal

> Hacker News · 2026-12-20 · 개발 도구

---

TypeScript 7.1에 외부 파일 형식을 컴파일러의 타입 검사에 연결하는 **Content Mapper API**가 추가됐습니다. 원문 작성자에 따르면 매퍼를 등록하면 `.sql`, `.graphql`, `.vue` 같은 파일을 가져오는 TypeScript 코드에 타입 정보를 제공할 수 있습니다. 파일을 수정한 뒤 디스크에 `.d.ts` 파일을 생성하거나 별도의 감시 프로세스를 실행하지 않아도 변경된 타입이 반영되는 방식입니다.

지금까지는 외부 형식의 타입을 얻기 위해 생성기를 상시 실행하거나, `vue-tsc` 같은 별도 검사 도구와 편집기 플러그인을 사용하는 방법이 쓰였습니다. 전자는 생성 결과가 오래되거나 충돌할 수 있고, 후자는 TypeScript 컴파일러에 별도 통합 계층을 유지해야 합니다. 원문은 TypeScript 7의 Go 기반 컴파일러로 전환하면서 기존 JavaScript 몽키 패치도 작동하지 않게 됐다고 설명합니다.

## 외부 매퍼가 가상 모듈과 위치 정보를 반환

Content Mapper는 `tsconfig.json`에 패키지로 등록합니다. 패키지는 `package.json`에 실행 명령과 처리할 확장자를 선언하며, 컴파일러와 편집기는 표준 입출력의 JSON-RPC로 매퍼 프로세스와 통신합니다. 등록된 확장자의 파일을 가져오면 TypeScript가 파일 내용을 매퍼에 보내고, 매퍼는 타입 검사에 사용할 가상 TypeScript 모듈을 돌려줍니다.

매퍼는 원본 파일의 오류 위치를 담은 진단 정보와 가상 코드의 범위를 원본 위치에 연결하는 정보도 반환할 수 있습니다. 이를 통해 비TypeScript 파일 안에서도 오류 표시, 타입 확인, 정의로 이동, 이름 변경 같은 편집기 기능을 연결합니다. 통신 방식이 특정 구현 언어에 묶여 있지 않아 JavaScript 외에 Rust나 Go로 작성한 매퍼도 사용할 수 있습니다.

다만 **매퍼는 타입 검사만 담당합니다.** TypeScript가 매핑된 파일의 실행용 JavaScript를 출력하는 것은 아니므로, 실제 실행에는 Vite·webpack 같은 번들러 플러그인이나 Node `--import` 로더를 별도로 연결해야 합니다. 또한 외부 코드가 실행되므로 명령줄 검사에는 `--runExternalCode`가 필요하고 VS Code에서는 작업 영역 신뢰 설정이 적용됩니다.

## SQL과 CSS에서 달라지는 작업 방식

원문 작성자가 만든 Reylo는 `.sql` 파일을 개발 데이터베이스와 대조해 매개변수와 결과 열의 타입, null 허용 여부 등을 추론하는 사례입니다. 작성자에 따르면 실행 시에는 번들러 플러그인이 SQL 파일을 JavaScript 모듈로 컴파일합니다.

CSS Modules용 매퍼는 클래스 이름을 모두 문자열로 취급하는 선언 대신 실제 클래스별 타입을 제공해 자동 완성과 오타 검사를 지원합니다. `@gql.tada/content-mapper`는 `.graphql`의 연산과 프래그먼트를 스키마에 맞춰 검사하고 오류를 원본 파일에 표시합니다. 이처럼 각 형식에 맞는 매퍼가 있다면 별도의 코드 생성 감시 작업 없이도 기존 파일 형식을 유지하면서 TypeScript의 검사와 편집 기능을 활용할 수 있습니다.

[Hacker News에서 원문 읽기 →](https://colinhacks.com/essays/typescript-content-mappers)

