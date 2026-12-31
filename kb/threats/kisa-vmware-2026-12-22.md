---
title: VMware 제품 보안 업데이트 권고 (2026-12-22)
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: 2026-12-22
source_url: https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73343
status: 현행
verified:
  date: 2026-12-31
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73343
---

# VMware 제품 보안 업데이트 권고 (2026-12-22)

## 개요

Broadcom社가 VMware ESX, Workstation, Fusion, Cloud Foundation, Telco Cloud Platform/Infrastructure, vCenter, Remote Console 등에서 발생한 다수 취약점(CVE-2026-149556~149568 중 11건: 149556~149562, 149565~149568)을 해결한 보안 업데이트 발표.

## 주요 취약점 (요지, 전체 CVE는 원문 참고)

- CVE-2026-149556: Improper Restriction of Operations within the Bounds of a Memory Buffer — VMware ESX, Workstation, Fusion, Cloud Foundation, Telco Cloud Platform
- CVE-2026-149557, 149558: Workstation/Fusion 대상 Heap-based Buffer Overflow, Out-of-bounds Write
- CVE-2026-149559~149561: VMware Workstation(Windows) 대상 Link Following, Improper Privilege Management, Untrusted Search Path
- CVE-2026-149562: VMware Workstation 대상 Path Traversal
- CVE-2026-149565, 149566: OS Command Injection — vCenter, Cloud Foundation, Telco Cloud Platform/Infrastructure
- CVE-2026-149567: SSRF — vCenter 등
- CVE-2026-149568: Out-of-bounds Write — Workstation, Fusion, Remote Console

## 영향받는 제품 및 해결 방안 (대표)

| 취약점 | 제품명 | 영향받는 버전 | 해결 버전 |
|---|---|---|---|
| CVE-2026-149556 | VMware ESX | 9.1.x.x 이상 ESXi-9.1.2.0-25946735 미만 | ESXi-9.1.2.0-25946735 이상 |
| CVE-2026-149556 | VMware ESX | 9.0.x.x 이상 ESXi-9.0.2.0200-25953133 미만 | ESXi-9.0.2.0200-25953133 이상 |
| CVE-2026-149556 | VMware ESX | 8.0 이상 ESXi80U3m-25926933 미만 | ESXi80U3m-25926933 이상 |
| CVE-2026-149556 | VMware Workstation/Fusion | 26H1 이상 26H2 미만 | 26H2 이상 |
| CVE-2026-149556 | VMware Cloud Foundation (ESX) | 5.x 이상 5.2.5 미만 | 5.2.5 이상 |

전체 CVE별 영향받는 버전·해결 버전은 원문 표(총 11개 CVE: 149556~149562, 149565~149568, 다수 행) 참고 — 본 초안에는 분량상 요약만 수록.

참고: https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73343 (KB467817 등 Broadcom KB 링크 다수 포함)

## 연관

- kb/threats/kisa-vmware-2026-11-20.md (동일 제조사 이전 공지)

