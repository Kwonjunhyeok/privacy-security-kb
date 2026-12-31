---
title: Oracle 제품 보안 업데이트 권고 (2026-12-16)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: 2026-12-16
source_url: https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73329
status: 현행
verified:
  date: 2026-12-31
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73329
---

# Oracle 제품 보안 업데이트 권고 (2026-12-16)

## 개요

Oracle社가 Oracle Database Server에서 발생하는 Improper Access Control 취약점(CVE-2026-127507)을 해결한 보안 업데이트 발표.

## 영향받는 제품 및 해결 방안

| 취약점 | 제품명 | 영향받는 버전 | 해결 버전 |
|---|---|---|---|
| CVE-2026-127507 | Database Server | 19.3 이상 19.32 이하 | Oracle 보안 패치 적용 |
| CVE-2026-127507 | Database Server | 21.3 이상 21.24 이하 | Oracle 보안 패치 적용 |
| CVE-2026-127507 | Database Server | 23.4.0 이상 23.26.3 이하 | Oracle 보안 패치 적용 |

영향받는 버전의 이전 버전도 영향 있을 수 있어 해결 버전으로 업데이트 권고.
참고: [1] https://www.oracle.com/security-alerts/cspudec2026.html [2] https://nvd.nist.gov/vuln/detail/CVE-2026-127507

## 연관

- kb/threats/kisa-oracle-2026-11.md (동일 제조사 이전 공지)

