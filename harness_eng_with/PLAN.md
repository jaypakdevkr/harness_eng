# PLANS.md

## Task
AI 지원사업/공모전 통합 보드 MVP 개발

## Milestones
1. 표준 데이터 스키마 정의
2. 3개 소스 parser 구현
3. 카드 목록 UI 구현
4. 검색/필터/정렬 구현
5. QA 스크립트 실행
6. README 정리

## Risks
- 날짜 형식이 사이트마다 다름
- 중복 판정이 단순 문자열 비교로는 부족할 수 있음
- 링크가 상대경로일 가능성

## Verification
- validate_dates.py
- validate_links.py
- dedupe_check.py
- npm run build