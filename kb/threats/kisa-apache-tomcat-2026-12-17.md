---
title: Apache 제품 보안 업데이트 권고 (Tomcat, 2026-12-17)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: 2026-12-17
source_url: https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73330
status: 현행
verified:
  date: 2026-12-31
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73330
---

# Apache 제품 보안 업데이트 권고 (Tomcat, 2026-12-17)

## 개요

Apache 재단이 Apache Tomcat에서 발생하는 17건의 취약점(CVE-2026-133325, 136989, 135329, 137115, 140028, 135281, 135103, 137918, 133868, 132614, 94232, 138046, 136767, 135902, 118580, 136450, 137599)을 해결한 보안 업데이트 발표. 취약점 유형: HTTP Request/Response Smuggling, Authentication Bypass, Buffer Under-read, Uncontrolled Resource Consumption, Improper Synchronization 등 다양.

## 영향받는 제품 및 해결 방안 (대표, CVE-2026-133325/136989/135329 기준)

| 취약점 | 제품명 | 영향받는 버전 | 해결 버전 |
|---|---|---|---|
| CVE-2026-133325 | Apache Tomcat | 11.0.28 이상 11.0.30 미만 | 11.0.30 이상 |
| CVE-2026-133325 | Apache Tomcat | 10.1.62 | 10.1.63 이상 |
| CVE-2026-133325 | Apache Tomcat | 9.0.124 | 9.0.125 이상 |
| CVE-2026-136989 | Apache Tomcat | 11.0.0-M23 이상 11.0.30 미만 | 11.0.30 이상 |
| CVE-2026-136989 | Apache Tomcat | 10.1.27 이상 10.1.63 미만 | 10.1.63 이상 |
| CVE-2026-136989 | Apache Tomcat | 9.0.92 이상 9.0.125 미만 | 9.0.125 이상 |

나머지 CVE별 세부 영향 버전은 원문(총 17개 CVE, 참고사이트 [1]~[17]) 대조 필요 — `확인필요`.

## 연관

- kb/threats/kisa-apache-httpd-2026-11-12.md, kisa-apache-tomcat-fineract-2026-11-03.md (동일 제조사 이전 공지)

