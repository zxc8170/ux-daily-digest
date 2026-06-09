# /send

사용자 요청: $ARGUMENTS

output/YYYY-MM-DD-message.txt가 이미 존재하면 발송만 실행한다.
없으면 /run 전체 흐름을 실행한다.

## 실행 흐름
1. output/YYYY-MM-DD-message.txt 존재 여부 확인
2. 존재하면 → sender만 호출
3. 없으면 → /run 전체 흐름 실행 후 발송

## 용도
- /preview 확인 후 수동 발송
- 크론잡 실패 시 수동 재발송
