---
title: MS 12월 보안 위협에 따른 정기 보안 업데이트 권고 (2026년 12월)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: "2026-12-09"
source_url: https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73308&menuNo=205020
status: 현행
verified:
  date: 2026-12-16
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73308&menuNo=205020
candidate:
  kind: new
  target_path: kb/threats/kisa-ms-december-2026-security-update.md
  found_at:
    - https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73308&menuNo=205020
  attempts: 0
---

# MS 12월 보안 위협에 따른 정기 보안 업데이트 권고 (2026년 12월)

- 게시: KISA 보호나라 보안공지, 2026-12-09 (nttId=73308)
- 2026년 12월 보안업데이트 총 14종. 등급: 긴급(Critical) 11종, 중요(Important) 3종. MS 발표일 2026-12-08(화). 취약점 요약 총 1,329개(CVE 다수 포함 집계로 보임, 확인필요)

## 제품군별 중요도·영향

| 제품군 | 중요도 | 영향 |
|---|---|---|
| Windows 11 | 긴급 | 권한 상승 |
| Windows Server 2025/2022/2019/2016 | 긴급 | 권한 상승 |
| Microsoft Office | 긴급 | 원격 코드 실행 |
| Microsoft SharePoint | 긴급 | 원격 코드 실행 |
| Microsoft Exchange Server | 긴급 | 원격 코드 실행 |
| Microsoft SQL Server | 중요 | 권한 상승 |
| Microsoft .NET | 긴급 | 서비스 거부 |
| Microsoft Visual Studio | 긴급 | 권한 상승 |
| Microsoft Dynamics 365 | 중요 | 원격 코드 실행 |
| Microsoft Azure | 중요 | 권한 상승 |
| Microsoft Defender | 긴급 | 원격 코드 실행 |

- 주요 CVE 예시(원문 표 일부): CVE-2026-20961(Microsoft Entra Connect Sync 권한 상승), CVE-2026-44816(Microsoft Identity Manager 권한 상승), CVE-2026-45477(Microsoft Identity Manager 원격 코드 실행). 전체 CVE 목록은 첨부·참고사이트 원문 확인 필요(확인필요).
- 참고: https://msrc.microsoft.com/update-guide/ko-kr/ , https://msrc.microsoft.com/update-guide/releaseNote/2026-Dec
