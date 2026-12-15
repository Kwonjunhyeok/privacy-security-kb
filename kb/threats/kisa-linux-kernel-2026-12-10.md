---
title: Linux 커널 보안 업데이트 권고 (2026-12-10, 2026-12-11 CVE 추가)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: "2026-12-10"
source_url: https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73314&menuNo=205020
status: 현행
verified:
  date: 2026-12-16
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000133&nttId=73314&menuNo=205020
---

# Linux 커널 보안 업데이트 권고 (2026-12-10)

- 게시: KISA 보호나라 보안공지, 최초 게시 2026-12-10, 2026-12-11 CVE-2026-52910 추가. 작성: 디지털위협대응본부 취약점관리센터 (nttId=73314)
- 취약점 4건: CVE-2026-52910(Out-of-bounds Read), CVE-2026-139219(Expired Pointer Dereference), CVE-2026-143151(Improper Verification of Cryptographic Signature), CVE-2026-143532(Multiple Binds to the Same Port)

## 영향받는 버전 / 해결 버전 (요지)

| CVE | 영향받는 커널 버전대 | 해결 버전 |
|---|---|---|
| CVE-2026-52910 | 4.5 이상 ~ 7.1 미만 (8개 구간) | 각 구간별 패치판, 최신은 7.1 이상 |
| CVE-2026-139219 | 2.6.12 이상 ~ 7.3.6 미만 (5개 구간) | 각 구간별 패치판, 최신은 7.3.6 이상 |
| CVE-2026-143151 | 6.7 이상 ~ 7.3.7 미만 (3개 구간) | 각 구간별 패치판, 최신은 7.3.7 이상 |
| CVE-2026-143532 | 4.11 이상 ~ 7.3.8 미만 (5개 구간) | 각 구간별 패치판, 최신은 7.3.8 이상 |

- 구간별 상세 버전표는 원문(source_url) 참조.
