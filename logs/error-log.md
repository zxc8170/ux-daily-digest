# 발송 오류 로그

## 2026-06-08 재발송 시도 실패

### 토큰 갱신 실패 (Step 1)
- 시간: 2026-06-08
- API: POST https://kauth.kakao.com/oauth/token
- 오류: `{"error":"invalid_client","error_description":"Bad client credentials","error_code":"KOE010"}`
- 원인: 제공된 KAKAO_REFRESH_TOKEN 또는 KAKAO_REST_API_KEY가 유효하지 않음

### 메시지 발송 실패 (Step 2)
- 시간: 2026-06-08
- API: POST https://kapi.kakao.com/v2/api/talk/memo/default/send
- 오류: `{"msg":"this access token does not exist","code":-401}`
- 원인: 현재 저장된 KAKAO_ACCESS_TOKEN이 유효하지 않음

### 조치 필요
1. KAKAO_REFRESH_TOKEN 및 KAKAO_REST_API_KEY 유효성 확인 필요
2. Kakao Developers에서 새 토큰 발급 필요
3. 토큰 갱신 후 .env 파일 업데이트 필수

---

## 2026-06-08 재발송 두 번째 시도

### 토큰 갱신 재시도 (Step 1)
- 시간: 2026-06-08 20:20 (UTC+9)
- API: POST https://kauth.kakao.com/oauth/token
- 오류: `{"error":"invalid_client","error_description":"Bad client credentials","error_code":"KOE010"}`
- 원인: KAKAO_REFRESH_TOKEN(8TCPyzVP-AWtwHtWCs_3L9pZ5UQFVNYSAAAAAgoNIpkAAAGepvWwTs2yTeNnt1bO)이 만료되었거나 삭제됨

### 결론
발송 중단. 유효한 카카오 토큰이 필요함. 사용자에게 새 토큰 발급 요청 필요.
