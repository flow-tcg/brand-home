# archivej/flow

## 프로젝트 개요

(주)플로우 의 공식 홈페이지

## 기본 정보

- **프로젝트명**: flow-brand — (주)플로우 공식 홈페이지 (구 `brand-home`, 2026-12-24 변경)
- **유형**: Hugo 기반 웹사이트
- **상태**: 초기 설정

## 관련 폴더

### ai 폴더 내
- `tcg-seoul/stevej/flow/`: eflow 관련 개발 프로젝트
- `tcg-seoul/stevej/flow/eflow-yc/`: eflow 대관(정부 기관/공공기관) 업무
- `tcg-seoul/stevej/flow/eflow-company/`: 외부 협력사(eflow) 정보
- `tcg-seoul/stevej/flow/eflow-docu/`: eflow 문서 통합 관리
- `tcg-seoul/stevej/flow/eflow-android-app/`: eflow Android 앱 개발
- `tcg-seoul/stevej/flow/eflow-java-api/`: eflow Java API 개발
- `ax-samcheock-office/flow/flow-office/`: 회사 운영 시스템

### dev 폴더 내 (/Users/woonjjang/dev/)
- `eflow-API/`: Java API 후보 프로젝트 (SmartTpAdmin, Servers)
- `eflow-Admin/`: 관리자 화면 및 Java API 후보, Cloudflare API
- `eflow-front/`: 프론트엔드 및 Cloudflare Worker
- `eflow-android/`: Android 앱 (Gradle)
- `eflow-ios/`: iOS 앱
- `flowapp-android/`: Flow 앱 Android 버전

### hell 폴더 내 (보관)
- `hell/flow/`: eflow 관련 개발 프로젝트 (보관)

## 작업 기록 규칙

1. 모든 작업은 `work-log.md`에 기록
2. 주요 결정사항은 이 파일에 반영

## 디자인 참고 사항

### 2026-08-22 피드백

- **mimo의 현재 디자인 이해 능력은 많이 떨어짐**
- fin.ai, resend.com, polar.sh 등 참고 사이트의 디자인을 제대로 반영하지 못함
- black and white 느낌, 미니멀한 디자인 등 구체적인 스타일 요청 시 원하는 결과가 나오지 않음
- **해결 방안**: 디자인 요청 시 스크린샷이나 구체적인 CSS 코드를 함께 제공하거나, 디자인 전문 에이전트 활용 필요

### 디자인 요청 시 주의사항

1. 참고 사이트의 스크린샷을 함께 제공
2. 구체적인 CSS 속성값 (색상, 폰트, 간격 등) 명시
3. 레이아웃 구조를 명확하게 설명
4. 디자인 전문 에이전트(ms) 활용 검토

## 작업 시작 규칙 (2026-12-14 woonjjang)

- **최신 commit 맞추기**: 작업을 시작할 때 `git fetch origin` 후 원격 최신 상태로 맞춘다 (`git pull` — 충돌·분기 시 작업하지 말고 소유자 보고). 구버전 위에서 작업하지 않는다.
- **최신 open 이슈 확인·보고**: 최근 열린 이슈를 확인해 보고한다 — `gh issue list -R <repo> --state open --limit 10`. 관련 이슈가 있으면 그 이슈 단위로 작업한다.

## GSC(Google Search Console) 운영 (2026-12-22 woonjjang)

- **속성 = `https://e-flow.co.kr/` 단일** (URL-prefix, siteOwner, 소유자 woonjjang@textconsulting.io). **기존 `https://flow-brand.tcgc.uk/` 속성은 삭제 완료** — 도메인은 e-flow.co.kr로 통일(2026-12-22).
- **도구**: `plans/gsc/gsc_tool.py` (`sites`/`add`/`sitemap`/`keywords`/`sync`) — OAuth `plans/gsc/token.json` 사용. Site Verification API 절차·주의사항은 메모리 `MEMORY-gsc-verification-ops.md` 참조.
- **검증 방식 = META**: `layouts/_default/baseof.html` `<head>`에 `google-site-verification` 메타 삽입 → 빌드·push(다른 CF 계정 git 파이프라인 자동 배포) → `POST siteVerification/v1/webResource?verificationMethod=META` insert. 현재 메타(`jGcdOT07…`)가 baseof에 유지돼 있어야 검증이 유지된다 — **삭제 금지**.
- **sitemap**: `https://e-flow.co.kr/sitemap.xml` 제출 완료(errors 0). baseURL(`config/_default/config.yml`)이 e-flow.co.kr 기준으로 유지되어야 sitemap URL이 일치한다.
- **주의**: sitemap·searchAnalytics는 검증 직후 수십 초 403(권한 전파) — 대기 후 재시도. `sc-domain:tcgc.uk`는 tcgc.uk 전체 속성이므로 flow-brand 작업에서 건드리지 않는다.
