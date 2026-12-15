---
title: Citrix 제품 보안 업데이트 권고 (2026-12-11)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: "2026-12-11"
source_url: https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73323&menuNo=205020
status: 현행
verified:
  date: 2026-12-16
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73323&menuNo=205020
---

# Citrix 제품 보안 업데이트 권고 (2026-12-11)

- 게시: KISA 보호나라 보안공지, 2026-12-11 (nttId=73323)
- Citrix NetScaler ADC/Gateway/SVM/Console 대상 CVE 14건 발표. VPN·ADC 제품으로 국내 사용 비중이 크고 과거에도 재택근무·VPN 게이트웨이 대상 실공격 사례가 많은 제품군.

## 취약점 목록

| CVE | 영향받는 제품 | 취약점 유형 |
|---|---|---|
| CVE-2026-141110 | NetScaler SVM | Improper Authentication |
| CVE-2026-141111 | NetScaler ADC, NetScaler Gateway | Improper Restriction of Operations within the Bounds of a Memory Buffer |
| CVE-2026-141112 | NetScaler ADC, NetScaler Gateway | Improper Restriction of Operations within the Bounds of a Memory Buffer |
| CVE-2026-141113 | NetScaler ADC, NetScaler Gateway | Out-of-bounds Write |
| CVE-2026-141114 | NetScaler ADC, NetScaler Gateway | Out-of-bounds Write |
| CVE-2026-141115 | NetScaler ADC, NetScaler Gateway | Buffer Copy without Checking Size of Input (Classic Buffer Overflow) |
| CVE-2026-141116 | NetScaler ADC, NetScaler Gateway | Improper Restriction of Operations within the Bounds of a Memory Buffer |
| CVE-2026-141117 | NetScaler ADC, NetScaler Gateway | Out-of-bounds Write |
| CVE-2026-141118 | NetScaler ADC, NetScaler Gateway | Out-of-bounds Write |
| CVE-2026-141119 | NetScaler ADC, NetScaler Gateway | Out-of-bounds Write |
| CVE-2026-141120 | NetScaler ADC, NetScaler Gateway | Out-of-bounds Read |
| CVE-2026-141121 | NetScaler ADC, NetScaler Gateway | Improper Neutralization of Special Elements (Injection) |
| CVE-2026-141122 | NetScaler Console | Improper Restriction of Operations within the Bounds of a Memory Buffer |
| CVE-2026-141123 | NetScaler Console | Injection |

## 해결 버전 (요지, 전체 상세표는 원문 참조)

- NetScaler SVM: 13.1-64.43 이상, 14.1-73.64 이상
- NetScaler ADC / Gateway: 13.1-64.43 이상, 14.1-73.64 이상 (ADC FIPS/NDcPP는 13.1-37.296 이상, ADC FIPS는 14.1-73.64 FIPS 이상)
- NetScaler Console: 14.1-74.36 이상

- 참고: https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697390 , https://support.citrix.com/support-home/kbsearch/article?articleNumber=CTX697402
