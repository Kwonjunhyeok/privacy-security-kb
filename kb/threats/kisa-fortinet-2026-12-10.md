---
title: Fortinet 제품 보안 업데이트 권고 (2026-12-10)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: "2026-12-10"
source_url: https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73310&menuNo=205020
status: 현행
verified:
  date: 2026-12-16
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73310&menuNo=205020
---

# Fortinet 제품 보안 업데이트 권고 (2026-12-10)

- 게시: KISA 보호나라 보안공지, 2026-12-10 (nttId=73310)
- 취약점: FortiAnalyzer, FortiManager의 SSRF 취약점(CVE-2026-126260) / FortiAnalyzer, FortiAnalyzer Cloud, FortiManager, FortiManager Cloud의 Improper Authentication 취약점(CVE-2026-147577)

## 영향받는 버전 / 해결 버전

| CVE | 제품 | 영향받는 버전 | 해결 버전 |
|---|---|---|---|
| CVE-2026-126260 | FortiAnalyzer, FortiManager | 7.4.0 이상 7.4.12 미만 | 7.4.12 이상 |
| CVE-2026-126260 | FortiAnalyzer, FortiManager | 7.6.0 이상 7.6.8 미만 | 7.6.8 이상 |
| CVE-2026-126260 | FortiAnalyzer, FortiManager | 8.0.0 | 8.0.1 이상 |
| CVE-2026-147577 | FortiAnalyzer, FortiAnalyzer Cloud, FortiManager, FortiManager Cloud | 7.6.8 | 7.6.9 이상 |
| CVE-2026-147577 | FortiAnalyzer, FortiAnalyzer Cloud, FortiManager, FortiManager Cloud | 8.0.1 이상 8.0.3 미만 | 8.0.3 이상 |

## 검증 기록

- 2026-12-16 kb-fact-checker: KISA 원문(nttId=73310) 재대조 결과 CVE-2026-147577 영향 제품이 FortiAnalyzer, FortiAnalyzer Cloud, FortiManager, FortiManager Cloud 4종 모두이고(초안은 FortiManager/FortiManager Cloud 누락), 영향 버전도 7.6.8과 8.0.1 이상 8.0.3 미만 두 구간이 있음(초안은 8.0.1~8.0.3 구간 누락). 위 표를 원문대로 수정함.
