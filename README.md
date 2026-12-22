# brand-home — (주)플로우 공식 홈페이지

(주)플로우의 브랜드 홈페이지. Hugo 기반 정적 사이트로, 회사 소개·서비스 현황·시스템 구조·Android 앱 다운로드를 제공한다.

- **라이브**: https://flow-brand.tcgc.uk (Cloudflare Pages 프로젝트 `flow`)
- **GitHub**: https://github.com/flow-tcg/brand-home
- **디자인**: jydh(facwa 스타일) 벤치마크 — 모노크롬(#111) + 헤어라인(rgba(0,0,0,.12)) + 화이트 서피스 + 다크 푸터, Noto Sans KR

## 페이지 구성

| 경로 | 내용 |
|---|---|
| `/` | 홈 — 히어로, 서비스 카드, Machine(운영 지도), 데이터 흐름, 컨택트 |
| `/about/` | 회사 소개 |
| `/services-dashboard/` | 서비스 현황 대시보드 (위계 구조·상태 표) |
| `/system-structure/` | 시스템 구성 안내 |
| `/android/` | Android 앱 다운로드 (APK: `static/download/flow-android.apk`) |
| `/ios/` | iOS 앱 다운로드 (`static/download/flow-ios.ipa`) |

메인 메뉴: 홈 · 소개 · 어플리케이션 (Android) + CTA `플로우 알아보기`

## 기술 스택

- **Hugo** v0.172.x (로컬) / Pages 환경 `HUGO_VERSION=0.172.2`
- 순수 HTML/CSS 레이아웃 (`layouts/_default/baseof.html`에 디자인 토큰·전역 스타일)
- 폰트: Google Fonts Noto Sans KR

## 로컬 개발

```bash
# 개발 서버 (http://localhost:1313)
hugo server

# 클린 빌드 (public/ 생성) — 커밋 전 EXIT 0 확인
rm -rf public && hugo --cleanDestinationDir --minify
```

`public/`은 빌드 산출물이므로 직접 수정하지 않는다 — 수정은 항상 `layouts/`·`content/`·`config/` 원본에서 한다.

## 배포

Cloudflare Pages 프로젝트 `flow`는 **direct upload 방식**(git 미연동)이라 push만으로는 배포되지 않는다.

1. 클린 빌드: `rm -rf public && hugo --cleanDestinationDir --minify`
2. Direct Upload: Pages 애셋 업로드 API로 `public/` 파일을 올린 뒤 `cf pages deployments create flow --manifest <JSON>`으로 production 배포 (`cf pages deploy`는 legacy 미지원 — wrangler 또는 REST API 사용)
3. 라이브 검증: 상태코드 + **제목·본문 내용**으로 판정 (미존재 경로는 404가 정상)

빌드 환경 주의: Hugo 0.128+에서 `paginate` 설정 키가 제거됐다 — `config/_default/config.yml`은 `pagination.pagerSize`를 사용한다.

## 저장소 구조

```
config/_default/config.yml   # 사이트 설정(baseURL, 메뉴, pagination)
content/                     # 페이지 마크다운(about, android, services-dashboard, system-structure)
layouts/_default/baseof.html # 디자인 토큰·헤더·푸터·전역 스타일
layouts/_default/index.html  # 홈 섹션
layouts/page/                # 페이지별 레이아웃
static/download/             # APK·IPA 배포 파일
AGENTS.md                    # 작업 규칙(최신 commit 동기화, open 이슈 확인)
work-log.md                  # 작업 기록(최신이 상단)
summary.md                   # 진행 요약
```

## 운영 규칙

- 작업 시작 전: `git pull` + open 이슈 확인 (`gh issue list -R flow-tcg/brand-home --state open`)
- 모든 작업은 `work-log.md` 상단에 기록
- 완료 조건 검증 후 GitHub 이슈에 결과 코멘트 (미해결이 있으면 close하지 않음)
- 라이브 검증은 상태코드만으로 판정하지 않고 페이지 제목·본문으로 확인
