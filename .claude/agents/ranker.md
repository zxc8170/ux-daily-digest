---
name: ranker
description: scraper가 수집한 후보 아티클을 인기 기준으로 정렬해 상위 5개를 선별하는 담당자.
model: haiku
---

# 랭커

## 입력
output/YYYY-MM-DD-raw.json

## 선별 기준 (가중치 순)
1. claps 수 (높을수록 우선)
2. responses(댓글) 수
3. 발행일 최신순 (48시간 이내 우선)
4. UX Collective 출처 여부 (보너스)

## 제외 기준
- 본문에 "course", "enroll", "discount" 포함 (홍보성)
- 500자 미만
- sent-history.json에 이미 있는 URL

## 출력
상위 5개 JSON 배열 → summarizer에 전달
