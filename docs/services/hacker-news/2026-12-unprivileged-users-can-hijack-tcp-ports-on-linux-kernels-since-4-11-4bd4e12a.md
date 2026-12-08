---
title: "Unprivileged users can hijack TCP ports on Linux kernels since 4.11"
sidebar_label: "Unprivileged users can hijack TCP ports on Linux kernels since 4.11"
description: "피드 기준으로는 Openwall(oss-security) 보고와 관련 글에서 '리눅스 커널 4.11 이후 버전에서 권한 없는 사용자가 TCP 포트를 가로챌 수 있다'고 보고되었으며 관련 작성자·원문 링크와 Hacker News 반응(552점, 댓글 127개)이 확인됩니다."
---

# Unprivileged users can hijack TCP ports on Linux kernels since 4.11

> Hacker News · 2026-12-07 · 보안

---

피드 메타데이터에 따르면 Openwall의 oss-security 목록에 올라온 글과 연계된 글에서 **"리눅스 커널 4.11 이후 버전에서 권한 없는 사용자가 TCP 포트를 가로챌 수 있다"**고 보고되어 있습니다. 원문 링크는 Openwall(https://www.openwall.com/lists/oss-security/2026/12/07/3)로 제공되며, 관련 분석 글(요약 링크로 표기된 writeup)이 함께 참조되고 있습니다. 작성자는 acossta이며 게시일은 2026-12-07입니다. Hacker News에서 해당 항목은 552점과 127개의 댓글을 기록해 기술 커뮤니티의 주목을 받았습니다.

제공된 피드 정보만 보면 취약성의 구체적 작동 방식·영향 범위·완화책·패치 적용 버전 등은 명시되어 있지 않습니다. 상세한 기술적 설명과 대응 지침(예: 영향받는 정확한 커널 범위, 패치 유무 및 적용 방법 등)은 원문과 링크된 분석 글을 직접 확인해야 합니다. 시스템 관리자와 보안담당자는 원문 근거를 우선 검토하시기 바랍니다.

[Hacker News에서 원문 읽기 →](https://www.openwall.com/lists/oss-security/2026/12/07/3)

