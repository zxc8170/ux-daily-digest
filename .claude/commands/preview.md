# /preview

사용자 요청: $ARGUMENTS

발송 없이 오늘 메시지를 터미널에서 미리 확인한다.

## 실행 흐름
1. scraper → ranker → summarizer → formatter 까지만 실행
2. sender는 호출하지 않음
3. output/YYYY-MM-DD-message.txt 내용을 출력
4. "발송하려면 /send 를 입력하세요." 안내 출력

## 용도
- 크론잡 등록 전 테스트
- 번역 품질 확인
- 포맷 점검
