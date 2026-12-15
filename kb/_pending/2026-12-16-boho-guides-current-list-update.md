---
title: KISA 보호나라 보고서/가이드 게시판 현행 목록
category: guides
doc_type: 가이드라인
issuer: 한국인터넷진흥원
promulgation_no: 해당없음
effective_date: 해당없음
published_date: 2026-12-11   # 게시판 최신 게시일 (수집 2026-12-16)
edition: 해당없음
topics: [S08]
source_url: https://www.boho.or.kr/kr/bbs/list.do?menuNo=205021&bbsId=B0000127
status: 현행
verified:
  date: 2026-12-16
  by: kb-fact-checker
  sources:
    - https://www.boho.or.kr/kr/bbs/list.do?menuNo=205021&bbsId=B0000127
    - https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000127&menuNo=205021&nttId=72323
candidate:
  kind: revision
  replaces: kb/guides/boho-guides-current-list.md
  target_path: kb/guides/boho-guides-current-list.md
  found_at:
    - https://www.boho.or.kr/kr/bbs/list.do?menuNo=205021&bbsId=B0000127
    - https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000127&menuNo=205021&nttId=72323
  attempts: 0
---

# KISA 보호나라 보고서/가이드 게시판 현행 목록 — 변경분만 (전체 재작성은 kb-fact-checker 가 기존 파일에 병합)

이 초안은 전체 1,625줄짜리 기존 목록 문서를 다시 쓰지 않고 **차이만** 적는다. 기존 `kb/guides/boho-guides-current-list.md` 의 구조(게시 정보 / 가이드·안내서·수칙 표 / 그 밖의 게시물 표 / 이전 판 제외 / 검증 기록)는 그대로 두고, 아래 변경만 반영해 달라.

## 게시 정보 갱신

- 2026-11-15 검증 당시 "총 게시물 1,562 건"(기존 published_date 2026-10-28) → 2026-12-16 확인 "총 게시물 1,565 건"(번호 1563~1565 신규).
- 신규 3건 중 아래 1건만 가이드·안내서·수칙 범위, 나머지 2건은 랜섬웨어 분석 보고서로 위협·동향(이 저장소에서는 `kb/threats`·kb-collector 영역)이라 이 수집(가이드·안내서 취합)에서는 목록에 넣지 않는다 — 참고용으로만 적는다:
  - 1563번 「Akira 랜섬웨어 분석 보고서」(2026-11-20) — 범위 밖.
  - 1565번 「Goddamn 랜섬웨어 분석 보고서」(2026-12-11) — 범위 밖, 게시판 최신 게시일.

## 가이드·안내서·수칙 표에 추가할 행 (맨 위, 1556번 행보다 앞)

| 분류 | 자료명 (게시판 제목 그대로) | 번호 | 게시일 | 유형 | 비고 |
|---|---|---|---|---|---|
| S08 | [AI 에이전트·업무 자동화 도구 보안수칙](https://www.boho.or.kr/kr/bbs/view.do?bbsId=B0000127&menuNo=205021&nttId=72323) | 1564 | 2026-11-23 | 가이드·안내서 | 신규. 게시물 본문에 전문 게재(첨부 PDF는 이번에 내려받지 않음). 요약 kb/_pending/2026-12-16-boho-ai-agent-security-rules.md |

(표의 다른 93행은 기존과 동일, 수정 없음)

## 검증 기록에 추가할 내용 (제안)

- 2026-12-16: 게시판 목록 1쪽만 재확인(총 1,562→1,565건, 번호 1563~1565 신규 3건 중 1564번만 가이드·안내서·수칙 범위). 2쪽 이후(기존 1~1562번)는 이번에 다시 열지 않음 — 전수 재검증이 필요하면 다음 실행에서 한다.

## 연관

- kb/_pending/2026-12-16-boho-ai-agent-security-rules.md (1564번 게시물, 요약 초안)

## 검증 기록

- 2026-12-16 | kb-fact-checker | 판정: 통과 (변경분만 검증)
  - 게시판 목록 1쪽 재확인: "총 게시물 1,565 건", 1565 Goddamn 랜섬웨어 분석 보고서(2026-12-11), 1564 AI 에이전트·업무 자동화 도구 보안수칙(2026-11-23), 1563 Akira 랜섬웨어 분석 보고서(2026-11-20), 1562 Gunra 랜섬웨어 분석 보고서(2026-10-28) — 초안 값과 일치.
  - 1564번 게시물 본문·첨부 PDF 대조(요약 초안 2026-12-16-boho-ai-agent-security-rules.md 검증 기록 참고). 분류 S08 적정.
  - 본 범위: 목록 1쪽만. 기존 93행(1~1562번)은 이번에 다시 대조하지 않음 — 기존 2026-11-15 검증 유지.
