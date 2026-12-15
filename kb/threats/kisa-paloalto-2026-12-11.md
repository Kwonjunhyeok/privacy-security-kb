---
title: Palo Alto Networks 제품 보안 업데이트 권고 (2026-12-11)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: "2026-12-11"
source_url: https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73319&menuNo=205020
status: 현행
verified:
  date: 2026-12-16
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73319&menuNo=205020
---

# Palo Alto Networks 제품 보안 업데이트 권고 (2026-12-11)

- 게시: KISA 보호나라 보안공지, 2026-12-11 (nttId=73319)
- 취약점: PAN-OS, Prisma Access의 Improper Verification of Cryptographic Signature 취약점(CVE-2026-0342). 방화벽/SASE 제품으로 국내 사용 비중이 큼.

## 영향받는 버전 (요지, 분기별 다수 — 전체는 원문 표 참조)

- PAN-OS 10.2 / 11.1 / 11.2 / 12.1 / 12.2 각 버전대에서 특정 핫픽스(h) 미만 버전이 영향받음. 예: PAN-OS 10.2.18-h16 미만, PAN-OS 11.1.16-h8 미만, PAN-OS 11.2.16-h4 미만, PAN-OS 12.1.11-h1 미만, PAN-OS 12.2.4-h5 미만.
- Prisma Access 10.2(10.2.10-h46 미만), 11.2(11.2.7-h26 미만), 12.1(12.1.10-h7 미만)도 영향받음.
- 해결: 각 영향받는 버전대의 명시된 핫픽스 버전 이상으로 업데이트.
- 제조사 공식 공지 기준 일부 해결 버전은 2026-12-16 배포 예정(원문 표기 그대로).
- 참고: https://security.paloaltonetworks.com/CVE-2026-0342
