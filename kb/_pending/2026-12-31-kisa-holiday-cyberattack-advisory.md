---
title: 연말연시·설 연휴 기간 사이버공격 대비 주의사항
category: threats
doc_type: 보안공지
issuer: 한국인터넷진흥원(KISA)
promulgation_no: 해당없음
effective_date: 해당없음
published_date: 2026-12-24
source_url: https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73345
status: 현행
verified:
  date: 2026-12-31
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73345
candidate:
  kind: new
  target_path: kb/threats/kisa-holiday-cyberattack-advisory-2026-12-24.md
  found_at:
    - https://www.boho.or.kr/kr/bbs/view.do?menuNo=205020&bbsId=B0000133&nttId=73345
  attempts: 0
---

# 연말연시·설 연휴 기간 사이버공격 대비 주의사항

## 개요

- KISA 보호나라 공지(공지 고정, 게시 2026-12-24)
- 연말연시·설 연휴 기간 보안 관리가 소홀해지기 쉬운 틈을 노린 계정·인증키 탈취, 랜섬웨어 등 침해사고 증가 우려에 대비해 기업 보안 강화 및 대국민 보안수칙 안내
- (국민) 이커머스 사칭, 택배 배송, 연말정산 등을 사칭한 스미싱 주의 당부

## 기업 대상 주요 보안강화 방안 (요지)

1. 평소 보안 관리 수칙 준수 — 인증키 안전 보관·주기적 교체, API 배포 전 인증·권한 검증, 협력업체 접속 권한 최소화, 백업 운영망 분리. (금지: 소스코드 인증키 하드코딩, 미검증 API 배포, 협력업체 VPN 상시 개방, 운영계정으로 백업시스템 접근)
2. 계정·인증키 및 API 보안 강화 — 관리자·원격접속 계정 MFA 적용·로그인 실패 제한, 기본 비밀번호 변경·퇴직자 계정 회수, 소스코드·설정파일 내 인증키 노출 점검 및 즉시 폐기·교체, API 요청별 인증·권한 검증, actuator·swagger 등 진단/개발용 경로 외부 접근 차단
3. 랜섬웨어 감염 예방 — 외부 노출 시스템 현황 파악·불필요 연결 차단, 가상화·백업 관리 콘솔 외부 노출 차단(관리계정 분리), 불가피한 외부 접속은 IP·단말 제한+MFA, 네트워크 분리 저장소 백업 및 복구 가능 여부 점검
4. 공급망(협력사) 해킹 및 해킹메일 주의 — 협력사 계정·권한 최소화 및 계약종료 시 즉시 회수, 유지보수 원격접속 필요시만 허용, 발신자 확인 및 미상 첨부파일 열람 금지, 의심 URL 클릭 자제, 문서 아이콘 위장 실행파일(.exe) 주의

## 연관

- kb/threats/threat-cyber-alert-level-2026-10-22.md (사이버위기 경보단계 '주의')
- kb/threats/threat-kisa-enterprise-hardening-2026-09-10.md (추석 연휴 대비 기업 보안강화 권고 — 같은 유형의 명절 대비 공지)

## 검증 기록

- KISA 보호나라 공지(nttId=73345)를 브라우저로 직접 열어 대조. 제목 "연말연시·설 연휴 기간 사이버공격 대비 주의사항", 게시일 2026-12-24 일치. 본문(기업편 ①~⑥, 개인편 ①~③)의 요지가 초안과 모두 일치. threats 는 A 출처 1곳 허용 규정에 따라 보호나라 원문 1곳으로 검증 충족.
