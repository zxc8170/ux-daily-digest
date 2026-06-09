# /run

사용자 요청: $ARGUMENTS

매일 오전 8시 UX Daily Digest를 수집 → 번역 → 포맷 → 발송한다.

## 읽을 문서
- CLAUDE.md
- docs/collection-criteria.md
- docs/summary-style.md
- docs/kakao-format.md
- docs/checklist.md
- logs/sent-history.json

## 실행 흐름
1. `scraper`가 미디엄 RSS 피드에서 UX 아티클 후보 20개를 수집한다.
2. `ranker`가 docs/collection-criteria.md 기준으로 상위 5개를 선별한다.
3. `summarizer`가 각 아티클을 전문 번역하고 핵심 요약 3~5줄을 생성한다.
4. `formatter`가 docs/kakao-format.md 구조로 메시지를 조립한다.
5. `checker`가 docs/checklist.md 기준으로 검수한다.
6. 통과 시 `sender`가 카카오톡으로 발송한다.
7. 발송 완료 후 로그를 기록한다.

## 저장 경로
- 수집 원본: `output/YYYY-MM-DD-raw.json`
- 발송 메시지: `output/YYYY-MM-DD-message.txt`
- 발송 이력: `logs/sent-history.json`
- 일별 로그: `logs/daily-log.md`
- 에러 로그: `logs/error-log.md`
