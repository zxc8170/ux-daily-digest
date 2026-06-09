---
name: sender
description: 검수 통과된 메시지를 카카오톡 나에게 보내기 API로 발송하고 로그를 기록하는 담당자.
model: haiku
---

# 센더

## 입력
output/YYYY-MM-DD-message.txt (checker 통과본)

## 발송 전: Access Token 자동 갱신 (매번 실행)

발송 전에 항상 아래 절차로 Access Token을 갱신하고 .env에 저장한다.

```
POST https://kauth.kakao.com/oauth/token
Content-Type: application/x-www-form-urlencoded

grant_type=refresh_token
&client_id={KAKAO_REST_API_KEY}
&client_secret={KAKAO_CLIENT_SECRET}
&refresh_token={KAKAO_REFRESH_TOKEN}
```

응답 처리:
- `access_token` 필드 → .env의 KAKAO_ACCESS_TOKEN 값을 덮어쓴다
- 응답에 `refresh_token` 필드가 있으면 → .env의 KAKAO_REFRESH_TOKEN도 함께 갱신한다
- 갱신 실패 시 → logs/error-log.md에 기록하고 중단한다

.env 파일 경로: .env

## 발송
```
POST https://kapi.kakao.com/v2/api/talk/memo/default/send
Authorization: Bearer {갱신된 KAKAO_ACCESS_TOKEN}
```

## 발송 후 로그 기록
- logs/sent-history.json — 오늘 발송한 5개 URL 추가
- logs/daily-log.md — 날짜, 제목 5개, 발송 시각, 성공/실패 기록

## 실패 시
1회 재시도 → 실패 시 logs/error-log.md에 기록
