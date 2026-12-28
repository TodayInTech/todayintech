---
title: "These are the Copilot skills GitHub employees use every day"
sidebar_label: "These are the Copilot skills GitHub employees use every day"
description: "GitHub 직원들이 문서 검토, 법률 요약 대조, SLO 검토 등에 활용하는 Copilot 스킬을 소개했다. SKILL.md 작성과 공유 방법, 스킬 지침과 실제 도구 권한의 차이도 설명했다."
---

# These are the Copilot skills GitHub employees use every day

> GitHub Blog · 2026-12-21 · 개발 도구

---

GitHub 직원들이 반복 업무의 준비 과정을 Copilot에 맡기고 최종 판단은 사람이 하는 스킬 활용 사례를 공개했습니다. 문서 검토 대상 찾기부터 법률 요약 대조, 서비스 수준 목표 검토까지 용도는 다양하지만, 공통점은 작업 절차를 재사용 가능한 지침으로 저장한다는 것입니다.

에이전트 스킬은 Copilot이 **언제, 어떻게 작업할지 적은 `SKILL.md`를 포함하는 폴더**입니다. 저장소에 두면 풀 리퀘스트로 변경 사항을 검토하고 팀원과 지침을 개선할 수 있습니다.

## 공유 스니펫에서 검토할 페이지 찾기

GitHub 기술 문서 작성자 Laura Coursen은 공유 스니펫이 변경됐을 때 이를 사용하는 문서 페이지를 찾아 여는 스킬을 만들었습니다. 풀 리퀘스트에 스니펫 파일 하나만 나타나더라도 실제로는 여러 페이지에서 해당 문구가 쓰일 수 있기 때문입니다. 페이지의 문맥을 검토하는 일은 Coursen이 직접 합니다.

GitHub가 공개한 학습용 `sort-docs` 예제는 여기서 한 단계만 수행합니다. 입력받은 경로가 `content/` 아래의 문서인지, `data/reusables/` 아래의 공유 스니펫인지 분류하고 나머지는 수동 확인 대상으로 표시합니다. **이 예제 자체가 스니펫을 사용하는 페이지까지 찾아주지는 않습니다.** 파일명으로 스니펫을 포함하는 프로젝트라면 편집기에서 해당 파일명을 검색해 검토 대상을 찾아야 합니다. 분류 기준인 폴더 구조도 프로젝트에 맞게 바꿔야 합니다.

다른 사례에서는 법무팀의 Dan Velton이 AI 요약의 주장과 원문 조항을 비교할 수 있도록 관련 발췌문의 스크린샷을 Word 문서의 분석 내용 옆에 배치합니다. 엔지니어링 매니저 Mike Crittenden의 `slo-review`는 서비스의 SLO와 내부 지침의 차이를 나열해 팀이 목표를 바꾸거나 예외를 설명할지 검토하도록 돕습니다.

## 저장소 공유와 실제 권한은 별개

프로젝트용 스킬은 `.github/skills/` 아래 이름별 폴더에 `SKILL.md`를 두고 풀 리퀘스트로 공유할 수 있습니다. 개인용은 `~/.copilot/skills/`에 둘 수 있습니다. 팀 전용 저장소에 스킬을 모아두는 것도 가능하지만, 읽기 권한을 주는 것만으로 자동 로드되지는 않습니다. 팀원이 스킬을 검토한 뒤 폴더 전체를 개인 스킬 디렉터리에 복사하고 앱에서 새 로컬 세션을 시작해야 합니다.

스킬 지침은 도구나 데이터에 대한 접근 권한을 부여하거나 제한하지 않습니다. 각 사용자는 저장소와 Copilot, 작업에 필요한 도구·데이터에 별도로 접근할 수 있어야 하며, 수행 가능한 작업은 해당 도구의 권한 설정으로 제한해야 합니다.

공개 스킬의 지침은 GitHub CLI **2.90.0 이상**에서 `gh skill preview github/awesome-copilot documentation-writer`로 미리 볼 수 있습니다. 이 명령은 스킬을 설치하거나 문서를 작성하지 않습니다. GitHub는 설치 전 파일과 스크립트를 검토하고, 다른 사람의 작업을 수정해 쓸 때 라이선스와 필요한 출처 표시를 확인하도록 안내했습니다.

[GitHub Blog에서 원문 읽기 →](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/)

