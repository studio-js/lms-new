---
name: lms-new
description: 요청 한 줄로 LMS 프로토타입을 실제로 만든다. 명세 · 수용 테스트 · 구현 루프 · QA · GitHub · Supabase · Netlify 배포 · 설정 안내서 · 시연 영상까지 한 번에 돈다. 「LMS 만들어 줘」, 「○○ 과정용 LMS 프로토타입」 같은 요청에 쓴다.
argument-hint: "[만들 LMS 요청, 예: 데이터 분석 부트캠프용 LMS. 레슨 · 퀴즈 · 진도 · 운영진 현황]"
allowed-tools: Bash, Read
---

# LMS 프로토타입 만들기

이 키트 폴더에서 하네스(`./lms`)를 백그라운드로 돌리고 상황을 전한다. 실제 작업은 하네스와 에이전트가 한다.

1. 사전 점검: `./lms doctor`. 빨간 항목이 있으면 안내대로 처리하고 사용자에게 알린다. Netlify 승인이 필요하면 브라우저 창이 열리니 「Authorize」를 한 번 눌러 달라고 전한다.
2. 실행: `./lms new "$ARGUMENTS"` 를 Bash 의 run_in_background 로 띄운다. 출력의 실행 ID 와 대시보드 주소를 사용자에게 알린다.
3. 기다리는 동안 자주 묻지 않는다. 끝나면 알림이 온다. 사용자가 물으면 `./lms status <실행 ID>` 로 단계 · 반복 · 통과 기능 수 · 비용을 짧게 전한다.
4. 끝나면 `runs/<실행 ID>/REPORT.md` 를 읽고 배포 주소, GitHub 저장소, Supabase 프로젝트, 통과 · 막힌 기능, 영상 경로, 설정 안내서 경로를 전한다.
5. 막힌 기능이나 사람이 할 일(`escalations`)이 있으면 그대로 전한다. 숨기지 않는다.

이어 하기는 `./lms resume <실행 ID>`, 만든 자원 지우기는 `./lms destroy <실행 ID>`(확인 입력 필요)다.
