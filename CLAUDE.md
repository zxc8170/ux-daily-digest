# UX Daily Digest 프로젝트 규칙

## 이 프로젝트는 뭐냐
미디엄에서 UX 분야 인기 아티클을 매일 자동 수집하고,
전문 번역과 핵심 요약을 한국어로 만들어 오전 8시에 카카오톡으로 발송하는 자동화 파이프라인이다.

## 수집 기준
- 태그: UX, UX Design, User Experience, Product Design, UX Research
- 인기 기준: claps 500 이상 또는 최근 48시간 내 급상승
- 하루 5개 선별
- 중복 발송 방지: logs/sent-history.json으로 관리

## 결과물 기준
- 제목은 원문 영어 + 한국어 번역 병기
- 전문을 한국어로 번역한다
- 핵심 요약은 3~5줄, 한국어
- 독자는 시니어 디자이너/리더급 — 기초 설명 없이 인사이트 중심으로
- 번역투 금지 ("~되어집니다", "~인 것 같습니다" 없이 자연스러운 한국어로)
- 원문 링크 포함

## 참조 문서
- 수집 기준: `docs/collection-criteria.md`
- 번역·요약 스타일: `docs/summary-style.md`
- 카카오톡 포맷: `docs/kakao-format.md`
- 검수 기준: `docs/checklist.md`

## 실행 방법
```bash
# 테스트 (발송 없이 미리보기)
/preview

# 수동 실행
/run

# 크론잡 등록 (매일 오전 8시 자동 실행)
crontab -e
0 8 * * * cd /path/to/project && claude /run
```
