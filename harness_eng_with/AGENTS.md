# AGENTS.md

## Project
대한민국의 AI 관련 정부 지원 사업, 공모전, 해커톤, 연구과제 공고를 한눈에 보여주는 웹서비스를 개발한다.

## Product goal
사용자가 여러 기관 사이트를 따로 뒤지지 않아도
- 현재 진행 중인 공고를 모아보고
- 대상(학생/스타트업/기업/연구자)별로 필터링하고
- 마감 임박 공고를 빠르게 확인할 수 있어야 한다.

## Primary user scenarios
1. 사용자가 "학생 대상" 공고만 보고 싶다.
2. 사용자가 "이번 주 마감" 공고를 보고 싶다.
3. 사용자가 기관명 또는 공고명으로 검색하고 싶다.
4. 사용자가 카드에서 원문 링크로 바로 이동하고 싶다.

## Non-negotiable product rules
- 각 공고 카드에는 title, provider, target, end_date, url 을 표시한다.
- 마감된 공고는 기본 목록에서 숨긴다.
- 중복 공고는 제거한다.
- 오늘 마감 / 이번 주 마감 뱃지를 제공한다.
- 빈 상태(empty state), 로딩 상태, 에러 상태를 구현한다.

## Tech rules
- 작은 단위로 나누어 구현한다.
- 각 단계 후 실행 가능한 상태를 유지한다.
- 변경 후 lint, test, build를 우선 실행한다.
- 스크립트로 검증 가능한 항목은 반드시 스크립트로 검증한다.
- 파싱 규칙은 src/parsers 아래에 둔다.
- UI 공용 컴포넌트는 src/components 아래에 둔다.

## Commands
- install: npm install
- dev: npm run dev
- lint: npm run lint
- test: npm run test
- build: npm run build

## Data quality rules
- 날짜는 YYYY-MM-DD 형식으로 정규화한다.
- provider + title + end_date 조합이 같으면 중복 후보로 본다.
- url, provider, title, end_date 중 하나라도 비면 invalid 로 처리한다.
- end_date가 오늘보다 이전이면 expired=true로 표시한다.

## Review expectations
- 새 소스를 추가했으면 샘플 5건을 출력해 사람이 검토할 수 있게 한다.
- UI 변경 시 모바일 폭에서도 점검한다.
- README에 실행법과 데이터 갱신법을 반영한다.

## Done when
- 최소 3개 데이터 소스가 연결되어 있다.
- 검색, 필터, 정렬이 동작한다.
- 마감 숨김이 동작한다.
- 중복 제거가 동작한다.
- 링크 유효성 검사가 통과한다.
- README에 로컬 실행법이 있다.