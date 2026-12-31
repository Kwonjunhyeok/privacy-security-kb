---
title: 개인정보위 처분 — 델인터내셔널㈜ 안전조치 의무 위반 (과징금 6억 3,400만 원)
category: pipc
doc_type: 처분
issuer: 개인정보보호위원회
promulgation_no: 해당없음
effective_date: 확인필요
published_date: 2026-12-24
source_url: https://www.pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12759
status: 현행
verified:
  date:
  by:
  sources:
    - https://www.pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12759
candidate:
  kind: new
  target_path: kb/pipc/pipc-disposition-2026-12-23-dell-international.md
  found_at:
    - https://www.pipc.go.kr/np/cop/bbs/selectBoardArticle.do?bbsId=BS074&mCode=C020010000&nttId=12759
  attempts: 0
---

# 개인정보위 처분 — 델인터내셔널㈜ 안전조치 의무 위반

## 처분 개요

- 의결: 2026-12-23 (제25회 전체회의), 보도자료 게시 2026-12-24
- 대상 기관 유형: 컴퓨터 및 관련 장비 판매·유통·보증·기술지원 서비스 제공 사업자(민간기업), 델인터내셔널 주식회사
- 처분 내용: 과징금 6억 3,400만 원 + 공표명령(사업자 홈페이지에 처분 사실 공표)
- 위반 조항: 「개인정보 보호법」상 안전조치 의무(구체적 조항 번호는 본문에 명시 안 됨 — `확인필요`, 제29조로 추정되나 원문 조문 번호 대조 필요)

## 사건 경위 (보도자료 요지)

- 2024년 2월경 신원 미상의 해커가 델인터내셔널이 운영하는 제품 보증·고객지원 포털에 접속(사전에 탈취한 기존 포털 계정 및 그 계정으로 신규 생성한 계정 이용)
- 2024년 4~5월까지 제품 정보 조회 API를 호출해 기업 고객 소속 직원 및 개인 고객 16,420명의 보증 관련 개인정보(성명, 주소, 주문정보(기기 고유번호·제품설명·주문일자), 보증정보) 조회·다운로드
- 사고 기간 중 평상시 대비 최대 10만 배 많은 API 호출 트래픽이 발생했는데도 한 달 넘게 미탐지·미대응
- API에 권한 인증 절차를 마련하지 않아 정당한 권한 없는 자가 개인정보처리시스템에 접근해 조회·다운로드 가능했던 사실 확인

## 처분 의의 (보도자료)

- API 활용 확대에 따른 개인정보 유출 사고 증가 경향을 지적, 모든 기업·기관에 접근통제 체계 재점검 당부
- 참고: 개인정보위 「API 활용 확대에 따른 개인정보 유출 예방 당부」(2026-07-07) 보도자료 언급
- 설계·운영 단계의 접근 권한 설정 적정성 점검, 비정상 대량 조회 등 이상행위 탐지·차단 등 안전조치 강화 당부

## 연관 후보

- kb/laws/safety-measures-standard.md (개인정보의 안전성 확보조치 기준) — 접근통제·인증 관련 조항
- ISMS-P 인증기준 2. 보호대책 요구사항 중 접근통제·인증 관련 항목(2.5.x, 2.6.x 등 확인필요)
- kb/pipc/ 기존 API 관련 보도자료(2026-07-07, kb 미등재 — 별도 확인 필요)
