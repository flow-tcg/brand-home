---
title: "(주)플로우"
description: "열수송관 누수 감시장치·열배관 누수 감시장치·무선통신 열수송관 누수 감시장치(WLU 호환) 전문 기업 (주)플로우 — SPM GIS, SLU, SLU Panel, Pipe Guard, TP GUARD 및 EFLOW 시스템 소개."
keywords: ["(주)플로우", "㈜플로우", "열수송관", "열수송관 누수 감시장치", "열수송관 누수감시 시스템", "열배관 누수 감시장치", "열배관 누수감시", "무선통신 열수송관 누수 감시장치", "무선열배관감시장치", "WLU", "지역난방", "SPM GIS", "SLU", "SLU Panel", "Pipe Guard", "FT-500", "TP GUARD", "EFLOW", "KCMVP"]
---

# (주)플로우

열수송관 누수 감시장치와 열배관 누수 감시장치를 개발·생산·납품·설치·A/S 원스톱으로 제공하는 전문 기업 (주)플로우입니다. 무선통신 열수송관 누수 감시장치(SLU)는 기존 WLU 제품과 완벽하게 호환되며, 지리정보 기반 감시 서버(SPM GIS)와 현장 측정 IoT 시스템(EFLOW)을 함께 운영합니다.

## 주요 제품 및 기능

- **SPM GIS (Smart Pipeline Monitoring GIS)**: OpenGIS 기반 지리정보·컬러코드로 열수송관 상태(보온재/감지선/통신)를 시각화하는 열배관 누수 감시 서버. PC·태블릿·모바일 Anywhere/Anytime 접속, 시설물·점검/보수 이력 관리, 루프 추이 조회, 미전송·배터리 경보 제공.
- **SLU (Smart Leakdetect Unit — 무선통신 열수송관 누수 감시장치)**: LTE(SKT) 무선통신과 BLE 앱 제어를 지원하는 장수명 무선측정장치. 기존 **WLU** 제품 완벽 호환 및 기존 판넬 결선 재사용, SURGE Protector 내장, 750g 경량·MAGNETIC 탈부착, 채널당 12초 이내 측정, KCMVP·KC·SKT 모뎀 인증 획득.
- **SLU Panel (무선측정장치 판넬)**: SUS304 1종·IP55 지주형 침수방어·조립형 분리 보수 판넬. 단결정 태양전지(10~20W) 일체형, 발주사 CI 레이저 각인 지원.
- **Pipe Guard (FT-500 — 현장측정장치)**: 470g 초경량·대화면 TFT COLOR LCD·Type-C 충전·1회 충전 약 300회 측정 지원 휴대용 측정 장비.
- **TP GUARD (Test Point Panel Cover)**: 디자인특허(30-1277427) 및 한국지역난방공사 인증승인 기반 TP 시설물·보행자 보호 커버.
- **EFLOW (BLE 기반 TP 측정 시스템)**: 현장 FBL 측정 센서와 Android(SmartTP)·iOS 앱, 관리자 서버를 BLE·클라우드로 연결해 온도·절연·누수 위치를 실시간 관리.

## 서비스

- [소개](/about/) - 회사 연혁(2019–2025), 5대 제품 라인업 상세 사양, 기술 스택 및 보유 인증
- [서비스 대시보드](/services-dashboard/) - 전체 서비스 위계와 현재 상태
- [시스템 구조](/system-structure/) - BLE 기반 EFLOW 시스템 아키텍처와 데이터 흐름

## 기술

- Hugo - 정적 사이트 생성
- Cloudflare Workers / Pages / D1 - 서버리스 컴퓨팅 및 호스팅
- Android(SmartTP) · iOS - BLE 현장 측정 모바일 앱
- Spring Boot · MariaDB - SPM GIS 및 관리자 서버

## 구성

```
SLU / WLU 현장 감시장치 ⇄ (LTE/SKT 무선통신) ⇄ SPM GIS 서버 (Database · Web · SMS Agent)
FBL TP 측정 장비 ⇄ (BLE) ⇄ 모바일 앱(flow-android / flow-ios) ⇄ 관리자 SPA · Spring Boot / Cloudflare D1
```

## 팀 및 문의

- 한경수 - (주)플로우 대표이사
- 문의: flow001@e-flow.co.kr · 031-8068-5055 (경기도 안양시 만안구 시민대로 6 비02호)

## 문서

- [AGENTS.md](/AGENTS.md)
- [work-log.md](/work-log.md)
- [GitHub](https://github.com/flow-tcg/flow-brand)
