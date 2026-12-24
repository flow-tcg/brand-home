# (주)플로우 — 진행 요약

> 기준일: 2026-12-24 KST · 발송대상: woonjjang@ictact.kr  
> 출처: `archivej/flow-brand/work-log.md`  
> GitHub: `https://github.com/flow-tcg/flow-brand` (구 `flow-tcg/brand-home`, 2026-12-24 프로젝트명 교체)  
> 사이트: **https://e-flow.co.kr** (도메인 통일 — 기존 `flow-brand.tcgc.uk`는 GSC 속성 삭제·참조 제거 완료)  
> 발송: **수동** (agent 자동 발송 없음)

## 한눈에 보기

완료 16 · 미해결 0

## (주)플로우 브랜드 사이트 (e-flow.co.kr)

- **완료**: 디자인 전면 개편 — jydh(아카이브) 스타일 벤치마킹: 모노크롬·헤어라인·8px 라운드·중앙 정렬 섹션 헤딩·다크 푸터, 헤더·푸터·본문 반응형 보강 (12-22)
- **완료**: 디자인 QA — 컨테이너 정렬 통일(헤더·본문·푸터 1170px 그리드 일치), 머신 리스트 그리드·마커 수정 (12-22)
- **완료**: 메인 메뉴를 **홈 / 소개 / 어플리케이션**으로 조정, 헤더 상단 선 좌우 100% 적용 (12-22)
- **완료**: Flow 로고(header/footer) + SEO/AEO 구조화 메타데이터·OG 이미지 적용 (12-22)
- **완료**: **소개 페이지 전면 개편** — 회사소개서(V2.0) 기반: 회사 정체성 · FLOW History(2019–2025) · 제품 라인업(SPM GIS·SLU·SLU Panel·FT-500·TP GUARD) · 기술 키워드 (12-22) — [#4 closed](https://github.com/flow-tcg/brand-home/issues/4)
- **완료**: 사이트 주소를 **e-flow.co.kr로 통일** — baseURL·canonical·sitemap·참조 링크 전환, flow-brand.tcgc.uk 참조 제거, 서비스 대시보드의 flow/eflow.tcgc.uk 항목 정리 (12-22)
- **완료**: **GSC(Google Search Console) 등록 완료** — 기존 계정에 `https://e-flow.co.kr/` 속성 추가, META 소유확인(siteOwner), sitemap.xml 제출(errors 0). 기존 flow-brand.tcgc.uk 속성 삭제 (12-22)
- **완료**: **GSC 지정 키워드 등록** — `누수감지 플로우` · `플로우` · `지역난방 플로우` 3건 (`plans/gsc/sites.json`, 정기 sync 보고서 자동 포함) (12-22)
- **완료**: **404 가드** — `layouts/404.html` 추가, 라이브 미존재 경로 **404 확인** (12-22)
- **완료**: **DNS 이전·HTTP/HTTPS 정상화** — 네임서버 dax/dora로 위임 완료, http→https 301 리다이렉트, HTTPS 200으로 사이트 서빙 (혼선 해소) (12-22)
- **완료**: Android APK v1.1.9 (debug 서명) 다운로드 반영 (12-22)
- **완료**: 공식 사이트 배포 — git push 시 자동 빌드·배포(별도 CF 계정 파이프라인)로 e-flow.co.kr 서빙 중
- **완료**: 메인 화면을 **서비스 현황**으로 개편 — 회사 서비스의 현재 상태를 한눈에 볼 수 있게 정리
- **완료**: 외부 링크 안전 설정 — 운영 링크는 새 창에서 열리도록 보안 설정 적용
- **완료**: 구글 검색엔진(Google Search Console)에 사이트 등록·검증 — 최초 flow-brand.tcgc.uk 등록(11-27)에 이어 e-flow.co.kr로 이관 완료

- **완료**: **경쟁사 대비 기술 장점·21개 타깃 키워드·고객사 15개 공식 홈페이지 연결 SEO 전면 최적화** — 빈 taxonomy 색인 제거, 전 페이지 메타·JSON-LD(`FAQPage`·`ItemList` 15개사)·`llms.txt` 정비, `/clients/` 고객사 전용 페이지 신설 및 15개 고객사 공식 홈페이지 연결 반영 (12-24) — [#12](https://github.com/flow-tcg/flow-brand/issues/12)

## 미해결

- 없음 — [#3](https://github.com/flow-tcg/brand-home/issues/3)(404 가드)은 구현·라이브 검증 완료로 close 대상

---

## 참고

- 사이트 구성: 홈(서비스·기술 장점·주요 고객사·FAQ·Machine 지도) · 소개(정체성·기술 장점·연혁·제품·기술) · 주요 고객사(`/clients/`, 15개 고객사 공식 홈페이지 연결) · 서비스 현황 대시보드 · 시스템 구조 · Android 다운로드
- 운영 연계: 관리 화면(`eflow.tcgc.uk`)·관리 DB 현황을 서비스 대시보드에서 안내
- GSC 운영 절차: `AGENTS.md` "GSC 운영" 절 · 도구 `plans/gsc/`
