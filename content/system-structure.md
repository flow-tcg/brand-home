---
title: "열수송관 누수감시시스템(EFLOW·SPM GIS·SLU) 구조"
description: "(주)플로우 EFLOW·SPM GIS·SLU·FBL BLE 열수송관 누수감시시스템 아키텍처 — 무선통신 열수송관 누수 감시장치(WLU 호환), 현장 측정 앱(flow-android·flow-ios), Cloudflare Workers·D1·Spring Boot 연동 구조입니다."
keywords: ["EFLOW", "열수송관 누수 감시장치", "열수송관 누수감시 시스템", "열배관 누수 감시장치", "무선통신 열수송관 누수 감시장치", "WLU", "Wireless Leak Detection Unit", "SPM GIS", "Smart Pipeline Monitoring GIS", "SLU", "Smart Leakdetect Unit", "지역난방", "District Heating", "FBL", "BLE", "Bluetooth Low Energy", "LTE", "KCMVP", "SmartTP", "flow-android", "flow-ios", "Cloudflare Workers", "D1"]
date: 2026-10-13
lastmod: 2026-12-24
layout: "page"
type: "page"
---

# 열수송관 누수감시시스템 (EFLOW) — 시스템 구조 문서

> **작성일**: 2026-10-13 · **갱신일**: 2026-12-24
> **작성 근거**: flow-tcg/flow-context `system-structure-1.1.9.md` · [회사 소개 및 제품 라인업](/about/) · [주요 고객사](/clients/)
> **대상 시스템**: (주)플로우 EFLOW — BLE 기반 TP(Temperature/Pressure) 측정 열수송관 누수감시시스템

---

## 1. 시스템 개요

EFLOW는 **열수송관(Hot Water Pipe)의 누수를 실시간 감시·측정하는 BLE 기반 IoT 시스템**이다. 현장에 설치된 FBL(TP 측정 장비)이 열수송관의 온도·압력·절연 상태·누수 위치를 측정하고, 모바일 앱(Android/iOS)이 BLE로 데이터를 수집한 뒤 서버로 전송하여 관리자 화면에서 모니터링한다.

### 1.1 핵심 측정 항목

| 코드 | 항목 | 설명 |
|------|------|------|
| **TE** | 온도 (Temperature) | 열수송관 온도 측정값 |
| **LO** | 감시 길이 (Length of Observation) | 모니터링 대상 구간 길이 |
| **LE** | 절연 상태 (Insulation) | 배관 절연층 상태 |
| **PO** | 누수 위치 (Position of Leak) | 누수 의심 구간 위치 |
| **BA** | 배터리 (Battery) | FBL 장비 배터리 잔량 |
| **DA** | 측정일시 (Date) | 데이터 취득 시각 |
| **SC** | 상태 코드 (Status Code) | 장비 동작 상태 |
| **RC** | 결과 코드 (Result Code) | 측정 결과 판정 |
| **PC** | 패킷 코드 (Packet Code) | 통신 패킷 상태 |
| **ER** | 오류 코드 (Error Code) | 장비·통신 오류 |

### 1.2 시스템 목적

1. 열수송관 구간별 **누수 의심 지점**을 조기에 감지
2. 현장 측정 데이터의 **서버 중앙 집중 관리**
3. 측정 이력 기반 **추이 분석** 및 유지보수 결정 지원
4. 모바일 기반 **현장 점검 업무 효율화**

---

## 2. 전체 시스템 아키텍처

```text
┌─────────────────────────────────────────────────────────────────┐
│                        현장 (Field)                              │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐          │
│  │ FBL TP #1   │    │ FBL TP #2   │    │ FBL TP #N   │  ← BLE   │
│  │ (열수송관    │    │ (열수송관    │    │ (열수송관    │    장비  │
│  │  측정 센서)  │    │  측정 센서)  │    │  측정 센서)  │          │
│  └──────┬──────┘    └──────┬──────┘    └──────┬──────┘          │
└─────────┼──────────────────┼──────────────────┼────────────────┘
          │ BLE (GATT)       │                  │
          │ FFF1/FFF2/FFE1   │                  │
          ▼                  ▼                  ▼
┌─────────────────────────────────────────────────────────────────┐
│                    모바일 앱 (Mobile)                             │
│  ┌──────────────────────┐      ┌──────────────────────┐         │
│  │   flow-android       │      │     flow-ios         │         │
│  │  SmartTP BLE 측정앱  │      │  SwiftUI BLE 측정앱  │         │
│  │  - 장비 검색/연결     │      │  - 장비 검색/연결     │         │
│  │  - TP 측정 수신       │      │  - TP 측정 수신       │         │
│  │  - QR 스캔 등록       │      │  - QR 스캔 (미구현)   │         │
│  │  - Room 로컬 DB       │      │  - UserDefaults      │         │
│  │  - MAC 주소 기반      │      │  - UUID 기반          │         │
│  └──────────┬───────────┘      └──────────┬───────────┘         │
└─────────────┼──────────────────────────────┼────────────────────┘
              │ HTTPS /api/...               │
              │ POST /app/api/unit/...       │
              ▼                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      서버 (Server)                               │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  flow-admin-front                         │   │
│  │              Vue 2 + Vuetify 관리자 SPA                    │   │
│  │              (Highcharts 차트·대시보드)                     │   │
│  └──────────────────────┬───────────────────────────────────┘   │
│                         │ /api/...                               │
│                         ▼                                        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  flow-admin                                │   │
│  │         Spring Boot 관리자 서버 + Cloudflare Worker         │   │
│  │         (cloudflare-api: TypeScript + D1)                  │   │
│  └──────────────────────┬───────────────────────────────────┘   │
│                         │ 일부 API 이관                           │
│                         ▼                                        │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  flow-api / SmartTpAdmin                   │   │
│  │              레거시 Spring Boot 2.0.3 + MySQL              │   │
│  │              (Java 8 + Maven)                              │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                  flow-brand                                │   │
│  │              Hugo 정적 사이트 (Cloudflare Pages)            │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## 3. 하위 시스템 상세 구성

### 3.1 FBL TP 측정 장비 (하드웨어)

| 항목 | 내용 |
|------|------|
| **역할** | 열수송관 구간별 온도·압력·절연·누수 상태 측정 |
| **통신** | BLE (Bluetooth Low Energy) GATT |
| **식별** | 장비명 `FBL` + Bluetooth MAC 주소 (Android) / peripheral UUID (iOS) |
| **설치** | 열수송관 감시 구간별 설치 |

#### BLE 통신 프로토콜

| 특성 (Characteristic) | 용도 | 방향 |
|----------------------|------|------|
| `FFE1` | LED 대기·깨우기 (`0xFF` / `0xFB`) | 앱 → 장비 |
| `FFF1` | TP 측정 전문 전송 | 앱 → 장비 |
| `FFF2` | TP 측정 결과 수신 (Notification) | 장비 → 앱 |

#### 측정 전문 (Command)

| 전문 | 의미 | 설명 |
|------|------|------|
| `OM` | 전체 측정 (Overall Measurement) | 전체 채널 측정 요청 |
| `NM` | 특정 채널 측정 (Named Measurement) | 지정 채널 측정 요청 |
| `AK` | 수신 확인 (Acknowledge) | 데이터 수신 완료 응답 |
| `TP` | 측정 결과 데이터 | 채널별 측정값 포함 |

#### 측정 흐름

```text
1. 앱이 FBL 장비를 BLE로 검색 (10초간)
2. GATT 연결 수립
3. FFE1에 0xFF 전송 → LED 대기 모드
4. FFE1에 0xFB 전송 → 장비 깨우기
5. FFF1에 OM 또는 NM 전송 → 측정 요청
6. FFF2 Notification으로 TP 결과 수신
7. AK 전송 → 수신 확인
8. 측정값을 로컬 저장 후 서버 전송
```

### 3.2 flow-android (Android 앱)

| 항목 | 내용 |
|------|------|
| **기술 스택** | Java, AndroidX, Retrofit, OkHttp, Gson, Room, Gradle |
| **UI** | Android View + Data Binding, Activity + ViewModel |
| **BLE** | Android `BluetoothLeService`, MAC 주소 사용 |
| **로컬 DB** | Room (TP 상태, 장비, Loop 매핑, 표시 기준, 전송 이력) |
| **빌드** | JDK 8 필수, Android SDK API 28 |
| **패키지** | `app/build/outputs/apk/debug/app-debug.apk` |

#### 주요 화면

| 화면 | 역할 |
|------|------|
| `LoginActivity` | 로그인 및 자동 로그인 |
| `SearchActivity` | BLE 장비 검색 및 목록 |
| `SearchDetailViewModel` | 측정 상세 표시 (LO, LE, PO, BA, TE 등) |
| `CommunicationActivity` | BLE 통신 및 실시간 측정 |
| `UnitListViewModel` | 등록 장비 목록 / 미등록 TP 조회 |
| `BleRegistActity` | TP 등록 (BLE 매칭) |
| `UnitRegistActivity` | 장비 등록 |
| `UnitEqpmRegistActivity` | 장비 QR 등록 |
| `SettingViewModel` | 앱 설정 (서버 주소, 지점 코드, 통신 주기) |

#### TP 등록 필터 로직

미등록 TP 필터는 서버가 아닌 **클라이언트**에서 처리:
- `bleSchGb = "false"` + `bleAddress`가 빈 unit만 미등록으로 표시
- `UnitListViewModel`에서 필터링

#### QR 코드 스캔 (2종)

| 유형 | 형식 | 처리 |
|------|------|------|
| **TP QR** | `/` 구분 9개 항목 | 파싱 후 TP 등록 |
| **장비 QR** | JSON `EqpmVO` | 루프 채널 1..n 순차 부여, 실패 시 "올바른 QR코드가 아닙니다." + 진동 |

### 3.3 flow-ios (iOS 앱)

| 항목 | 내용 |
|------|------|
| **기술 스택** | Swift, SwiftUI, CoreBluetooth, URLSession |
| **UI** | SwiftUI 상태 기반 화면 |
| **BLE** | CoreBluetooth, peripheral UUID 사용 (해당 iPhone 한정) |
| **로컬 저장** | UserDefaults (서버 주소, 지점 코드, 설정, BLE 매핑) |
| **최소 OS** | iOS 16 이상 |
| **빌드** | Xcode, `DEVELOPER_DIR` 지정 필요 |

#### Android와의 주요 차이

| 구분 | flow-android | flow-ios |
|------|-------------|----------|
| 장비 식별 | Bluetooth MAC 주소 | CoreBluetooth peripheral UUID |
| 로컬 DB | Room (5개 테이블) | UserDefaults (한정적) |
| QR 스캔 | TP QR + 장비 QR | 미구현 |
| 오프라인 재전송 | Room 기반 이력 저장 | 미구현 |
| 측정 상세 화면 | 별도 Activity | SwiftUI 대시보드 |

#### 호환 불가 영역

- **MAC ↔ UUID 변환 불가**: iOS의 peripheral UUID는 iPhone별 로컬 값이므로 Android MAC 주소와 자동 매칭 불가
- **공통 장비 ID 필요**: 펌웨어 공통 ID 또는 서버 측 매핑으로 해결 가능

### 3.4 flow-admin-front (관리자 SPA)

| 항목 | 내용 |
|------|------|
| **기술 스택** | Vue 2, Vuetify, Vuex, Axios, Highcharts |
| **역할** | 관리자 대시보드, 측정 데이터 시각화, 장비·사용자 관리 |
| **API** | `/api/...` 경로로 flow-admin 호출 |
| **배포** | Cloudflare Pages |
| **로컬 실행** | `npm run serve` (localhost:8080, `/api` → localhost:8180 프록시) |

### 3.5 flow-admin (관리자 서버)

| 항목 | 내용 |
|------|------|
| **기술 스택** | Spring Boot (Java 8, Maven) + Cloudflare Worker (TypeScript, D1) |
| **역할** | 관리자 API, 인증, 데이터 관리 |
| **Worker** | `cloudflare-api/` — 일부 API를 Cloudflare Workers로 이관 |
| **D1** | Cloudflare D1 데이터베이스 |

### 3.6 flow-api (레거시 API)

| 항목 | 내용 |
|------|------|
| **기술 스택** | Java 8, Spring Boot 2.0.3, Maven, MySQL |
| **패키지** | `SmartTpAdmin` |
| **DB** | MySQL (`movedb`) |
| **서버** | Ubuntu 16.04 + Tomcat 8.5.54 (Naver Cloud) |
| **역할** | TP 측정 데이터 저장·조회, 장비 관리, 회원 관리 |

### 3.7 flow-brand (공식 홈페이지)

| 항목 | 내용 |
|------|------|
| **기술 스택** | Hugo (정적 사이트) |
| **배포** | Cloudflare Pages |
| **역할** | (주)플로우 공식 홈페이지 |

---

## 4. API 계약

### 4.1 공통 응답 형식

```json
{
  "resultCode": "FLOW-00000",
  "resultMessage": "Success",
  "responseDate": "2026-01-01T00:00:00",
  "dataList": [],
  "totalCount": 0
}
```

- 성공 코드: `FLOW-00000`
- 미이관 기능: `409` + `"Endpoint migration is pending."`

### 4.2 주요 엔드포인트

| 기능 | HTTP 경로 | 호출자 | 비고 |
|------|-----------|--------|------|
| 로그인 | `POST /api/member/login` | Android, iOS, 관리자 | |
| 장비 목록 조회 | `POST /app/api/unit/getUnitList` | Android, iOS | |
| 측정 이력 저장 | `POST /app/api/unit/history/save` | Android, iOS | |
| 장비 저장 | `POST /app/api/unit/save` | Android, iOS | |
| 장비 삭제 | `POST /app/api/unit/delete` | Android, iOS | |
| 표시 규칙 조회 | `POST /app/api/display/getRuleList` | Android, iOS | |
| 관리자 기능 | `/api/...` | 관리자 프론트엔드 | |

### 4.3 API 주소

| 프로젝트 | 주소 | 비고 |
|----------|------|------|
| `flow-api`, `flow-ios` | `https://eflow.tcgc.uk/` | 기본 운영 |
| `flow-android` | `https://eflow-front.flow-425.workers.dev/` | Workers 프록시 |
| 관리자 프론트 | `wrangler.jsonc`의 `API_ORIGIN` | 배포 환경 |

### 4.4 서버 응답 모델 (`FlowService` / `TpChannalInfo`)

`flow-api`의 `FlowService`에서 정의한 6개 엔드포인트와 `TpChannalInfo` 필드명은 Android·iOS와 동일하게 사용한다.

---

## 5. 데이터 흐름

### 5.1 측정 데이터 수집 흐름

```text
1. 현장 기술자가 모바일 앱 실행
2. BLE로 FBL 장비 검색·연결
3. OM/NM 측정 요청
4. FFF2로 TP 결과 수신
5. AK로 수신 확인
6. 측정값을 로컬 DB에 저장 (Android: Room)
7. HTTPS로 서버에 전송 (POST /app/api/unit/history/save)
8. 서버가 MySQL/D1에 저장
9. 관리자 화면에서 조회·분석
```

### 5.2 장비 등록 흐름

```text
1. 앱에서 TP 등록 화면 접근
2. 미등록 TP 목록 조회 (클라이언트 필터: bleAddress 공란)
3. TP QR 스캔 또는 수동 입력
4. 장비 QR 스캔 (JSON EqpmVO 파싱)
5. POST /app/api/unit/save 로 서버 저장
6. 서버에서 장비 정보 갱신
```

### 5.3 데이터 모델 (핵심)

| 테이블 | 저장 위치 | 내용 |
|--------|-----------|------|
| TP 상태 | Android Room / 서버 | 측정값, 상태, 오류 |
| 장비 정보 | Android Room / 서버 | 장비 ID, MAC/UUID, 위치 |
| Loop 매핑 | Android Room | 채널-장비 매핑 |
| 표시 기준 | Android Room / 서버 | 측정값 표시 규칙 |
| 전송 이력 | Android Room | 서버 전송 로그 |

---

## 6. 인프라 및 배포

### 6.1 서버 인프라

| 구성 | 사양 |
|------|------|
| **OS** | Ubuntu 16.04.1 LTS (Naver Cloud) |
| **Java** | OpenJDK 1.8.0_292 |
| **WAS** | Apache Tomcat 8.5.54 (port 8080) |
| **DB** | MySQL (movedb) |
| **접속** | SSL VPN |

### 6.2 Cloudflare 구성

| 서비스 | 용도 |
|--------|------|
| **Workers** | `flow-admin` cloudflare-api, `flow-admin-front` API 프록시 |
| **D1** | Cloudflare 데이터베이스 (이관 분리 중) |
| **Pages** | `flow-brand`, `flow-admin-front` 정적 배포 |
| **Access** | `flow-office.tcgc.uk` 인증 (운영 관리) |

### 6.3 빌드 환경

| 프로젝트 | 요구 환경 |
|----------|----------|
| flow-android | JDK 8, Android SDK API 28, BLE 실기기 |
| flow-ios | Xcode, iOS 16+, BLE 실기기 |
| flow-admin-front | Node.js, npm |
| flow-admin (cloudflare-api) | Node.js, pnpm |
| flow-api | Java 8, Maven |
| flow-brand | Hugo |

---

## 7. 보안 및 운영

### 7.1 인증

- 모바일 앱: `POST /api/member/login` 기반 세션 인증
- 관리자: Cloudflare Access (flow-office.tcgc.uk)
- API 키·비밀번호: `.env` 또는 비밀 저장소 주입, Git 기록 금지

### 7.2 주의사항

1. **API 응답 모델 변경 시** Android `resultList` ↔ `dataList` 차이로 인한 크래시 주의
2. **DB 마이그레이션·배포**는 원격 상태 변경 → 실행 전 백업·대상 확인
3. **BLE 실기기** 필수 (시뮬레이터 불가)
4. **iOS UUID ↔ Android MAC** 변환 불가 → 공통 장비 ID 필요
5. **Cloudflare API 이관은 진행 중** — 레거시 기능 전체 대체 아님

---

## 8. 현재 개발 상태 및 로드맵

### 8.1 구현 완료

| 항목 | 상태 |
|------|------|
| Android BLE 측정·등록·QR | ✅ 완료 |
| iOS BLE 측정·등록 | ✅ 완료 (QR 미구현) |
| 서버 API (6개 엔드포인트) | ✅ 완료 |
| 관리자 SPA | ✅ 완료 |
| Cloudflare Workers 일부 이관 | 🔄 진행 중 |
| 브랜드 홈페이지 | ✅ 완료 |

### 8.2 미구현 / 보완 필요

| 항목 | 대상 | 비고 |
|------|------|------|
| iOS QR 스캔 | flow-ios | TP QR + 장비 QR |
| iOS Room DB | flow-ios | 오프라인 측정 이력·재전송 |
| iOS iPad UI | flow-ios | 이슈 #3 |
| 공통 장비 ID | 전체 | iOS↔Android 매핑 |
| Cloudflare API 전체 이관 | flow-admin | 레거시 대체 |
| 테스트 플라이트 | flow-ios | 이슈 #2 |

---

## 9. 관련 문서

| 문서 | 위치 |
|------|------|
| 프로젝트 README | `tcg-seoul/projects/flow/README.md` |
| 작업 로그 | `tcg-seoul/projects/flow/work-log.md` |
| Android README | `flow-android/README.md` |
| iOS README | `flow-ios/README.md` |
| 서버 운영 기록 | `docs/eflow-2023.md` |
| Android 테스트 시나리오 | `flow-android/test-scenario.md` |
| admin-front README | `flow-admin-front/README.md` |
| API README | `flow-api/README.md` |

---

*이 문서는 flow-tcg/flow 이슈 #1에 따라 작성되었습니다.*
