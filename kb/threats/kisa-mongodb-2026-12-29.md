---
title: MongoDB 제품 보안 업데이트 권고 (2026-12-29)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: 2026-12-29
source_url: https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73346
status: 현행
verified:
  date: 2026-12-31
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73346
---

# MongoDB 제품 보안 업데이트 권고 (2026-12-29)

## 개요

MongoDB社가 Ops Manager에서 발생하는 Improper Handling of Case Sensitivity 취약점(CVE-2026-155101)을 해결한 보안 업데이트 발표.

## 영향받는 제품 및 해결 방안

| 취약점 | 제품명 | 영향받는 버전 | 해결 버전 |
|---|---|---|---|
| CVE-2026-155101 | Ops Manager | 9.0.0 이상 9.0.3 미만 | 9.0.3 이상 |
| CVE-2026-155101 | Ops Manager | 8.0.0 이상 8.0.29 미만 | 8.0.29 이상 |

참고: [1] https://www.mongodb.com/ko-kr/docs/ops-manager/current/release-notes/application/#ops-manager-server-903 [2] (동 8029) [3] https://nvd.nist.gov/vuln/detail/CVE-2026-155101

## 연관

- kb/threats/kisa-mongodb-2026-11-17.md, kisa-mongodb-server-2026-11.md (동일 제조사 이전 공지)

