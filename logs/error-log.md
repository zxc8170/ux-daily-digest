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

## 2026-12-14 발송 실패 (Step 1: 토큰 갱신)

### 토큰 갱신 실패
- 시간: 2026-12-14 23:16 UTC
- API: POST https://kauth.kakao.com/oauth/token
- 오류: 에이전트 프록시가 연결 거부 (connect_rejected, HTTP 403 — 이 세션의 네트워크 정책상 kauth.kakao.com 접근 불가)
- 원인: 샌드박스 egress 정책에서 호스트 차단. 재시도하지 않음 (정책 거부는 재시도 대상 아님)
- 조치: 메시지 발송 단계 미진행. output/2026-12-14-message.txt 는 그대로 보존. sent-history.json / daily-log.md 는 갱신하지 않음 (발송 미완료).
  1. kauth.kakao.com 을 세션 네트워크 허용 목록에 추가하거나, 허용된 환경에서 발송 재실행
  2. 재실행 시 토큰 갱신 → 발송 → 로그 순서로 진행

## 2026-12-15 11:10 UTC - 카카오 Access Token 갱신 실패 (발송 중단)

- 단계: 발송 전 Access Token 갱신 (POST https://kauth.kakao.com/oauth/token)
- 결과: 요청 실패. 에이전트 프록시가 kauth.kakao.com:443 연결을 HTTP 403(connect_rejected)으로 거부 ("this session's network settings don't allow this host")
- 조치: 정책에 의한 403이므로 재시도하지 않음. 메시지 발송(kapi.kakao.com) 시도하지 않음. 로그(sent-history.json, daily-log.md)도 갱신하지 않음 (발송 성공 기록이 없으므로 중복 발송 방지 목록에 추가하지 않음)
- 대상 메시지: output/2026-12-15-message.txt (메시지 1/2, 2/2 미발송)
- 필요 조치: 세션 네트워크 정책에서 kauth.kakao.com 허용 여부 확인 후 재실행 (/run 또는 /send)

## 2026-12-16 — 발송 실패 (Access Token 갱신 실패)
- 단계: 발송 전 Access Token 갱신 (POST https://kauth.kakao.com/oauth/token)
- 원인: 에이전트 프록시가 kauth.kakao.com:443 연결을 HTTP 403(정책 차단)으로 거부. 토큰 갱신 응답을 받지 못함.
- 조치: 정책 차단이므로 재시도하지 않음. 갱신 실패 기준에 따라 발송(kapi.kakao.com 호출)은 중단.
- 영향: 메시지 1(1/2), 2(2/2) 모두 미발송. sent-history.json에는 URL을 추가하지 않음 (발송 성공 아님).
- 필요 조치: 이 세션의 네트워크 정책에서 kauth.kakao.com 허용 여부 확인 후 재실행.

## 2026-12-17 — 발송 실패 (Access Token 갱신 실패)
- 단계: 발송 전 Access Token 갱신 (POST https://kauth.kakao.com/oauth/token)
- 원인: 에이전트 프록시가 kauth.kakao.com:443 연결을 HTTP 403(connect_rejected)으로 거부. "this session's network settings don't allow this host". 토큰 갱신 응답을 받지 못함.
- 조치: 정책 차단(403)이므로 재시도하지 않음. /root/.ccr/README.md 기준 우회 시도하지 않음. 갱신 실패 기준에 따라 발송(kapi.kakao.com 호출)은 중단.
- 영향: 메시지 1(1/2), 2(2/2) 모두 미발송. sent-history.json에는 URL을 추가하지 않음 (발송 성공 아님). output/2026-12-17-message.txt 는 그대로 보존.
- 필요 조치: 이 세션의 네트워크 정책에서 kauth.kakao.com 허용 후 재실행 (/send 또는 /run). 2026-12-15, 12-16에 이어 연속 3회째 같은 원인으로 미발송 상태이므로, 허용 여부를 먼저 확인할 것.

## 2026-12-24 — 수집 실패 (미디엄 RSS 접근 불가)
- 단계: scraper (uxdesign.cc/feed, medium.com/feed/tag/ux-design, ux, product-design)
- 원인: 에이전트 프록시가 uxdesign.cc:443, medium.com:443 연결을 HTTP 403(connect_rejected, 세션 네트워크 정책)으로 거부.
- 조치: 정책 차단이므로 재시도·우회하지 않음. raw.json 미생성, 이후 단계(ranker~sender) 실행 안 함. 발송 없음.
- 필요 조치: 세션 네트워크 정책에서 uxdesign.cc, medium.com, kauth.kakao.com, kapi.kakao.com 허용 후 재실행.

## 2026-12-25 — 수집 실패 (미디엄 RSS 접근 불가)
- 단계: scraper (uxdesign.cc/feed, medium.com/feed/tag/ux-design, ux, product-design)
- 원인: 에이전트 프록시가 uxdesign.cc:443, medium.com:443 연결을 HTTP 403(connect_rejected, 세션 네트워크 정책)으로 거부.
- 조치: 정책 차단이므로 재시도·우회하지 않음. raw.json 미생성, 이후 단계 실행 안 함. 발송 없음.
- 필요 조치: 세션 네트워크 정책에서 uxdesign.cc, medium.com, kauth.kakao.com, kapi.kakao.com 허용 후 재실행. (12-24에 이어 연속 실패)

## 2026-12-26 — 수집 실패 (미디엄 RSS 접근 불가)
- 단계: scraper (uxdesign.cc/feed, medium.com/feed/tag/ux-design, ux, product-design)
- 원인: 에이전트 프록시가 uxdesign.cc:443, medium.com:443 연결을 HTTP 403(connect_rejected, 세션 네트워크 정책)으로 거부.
- 조치: 정책 차단이므로 재시도·우회하지 않음. raw.json 미생성, 이후 단계 실행 안 함. 발송 없음.
- 필요 조치: 세션 네트워크 정책에서 uxdesign.cc, medium.com, kauth.kakao.com, kapi.kakao.com 허용 후 재실행. (12-24, 12-25에 이어 연속 실패)
