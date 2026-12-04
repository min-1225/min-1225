# 이상민 | 문제를 작동하는 서비스로 만드는 개발자

현장에서 발견한 문제를 사용자 흐름으로 정리하고, 팀의 아이디어를 실제로 써 볼 수 있는 웹·AI 서비스로 구현합니다. 최근에는 서비스 통합과 배포, 시연까지 연결하는 작업에 집중하고 있습니다.

[블로그](https://min-1225.github.io) · [알고리즘 학습 기록](https://github.com/min-1225/algorithm-study) · 📮 zujumk@gmail.com

## 🏆 수상

**INNOHACK 2026 · 코리아스타트업포럼 우수상** — 팀 **marinEar-LQQ** · 선박 무전 교신 보조 PWA **marinEar**

[서비스](https://marinear.vercel.app) · [팀 저장소](https://github.com/marinEar-LQQ/marinear) · [제작 회고](https://min-1225.github.io/hackathon/innohack-2026-marinear/)

## 주요 프로젝트

### [marinEar](https://github.com/marinEar-LQQ/marinear) | 선박 무전 교신 보조 PWA

무전을 문자로 바꾸고 선박명·선석 등 핵심 정보를 작업 기록과 대조합니다. 외국인 선원을 위한 번역과 원음·잡음 완화음 교차 확인을 제공하며, 온라인 분석은 Gemini·NVIDIA API를 중계 서버로 연결했습니다. **담당:** 전체 처리 파이프라인 설계, 배포 구조 통합·Vercel·Render 배포, 시연 영상·발표

### 모바일 선주문 플랫폼 | 고객 앱과 매장 주문 보드

Expo·React Native 고객 앱과 Next.js 매장 주문 보드를 연결한 MVP입니다. 주문 접수·제조·픽업 상태를 Supabase Realtime으로 동기화합니다. 브랜드별 데이터 접근 제어와 서버의 주문 금액 계산을 DB 테스트로 검증했습니다.

### [VeilNote](https://github.com/min-1225/Hackathon-CodeGate-2026) | 개인정보 비식별화 회의록 에이전트

민감정보를 브라우저에서 비식별화한 뒤 AI로 회의록과 실행 항목을 생성하는 CodeGate 2026 해커톤 프로젝트입니다. [팀 원본 저장소](https://github.com/TRACEGATE/hackathon_2026) **담당:** 백엔드 API, Claude 연동, 서버 측 개인정보 유출 게이트, 프런트엔드 연동, 발표

### [Veil](https://github.com/min-1225/veil-skill) | 개인정보 마스킹 Claude Code 스킬

문서 속 이름·연락처·주민번호·API 키 등을 토큰으로 가리고, Claude가 작업을 마치면 내 컴퓨터에서 원래 값으로 되돌리는 스킬·CLI입니다. VeilNote의 비식별화 엔진을 확장해 CSV·JSON과 한·영·일·중을 지원하고, 독립 평가셋으로 성능을 측정했습니다. [제작기](https://min-1225.github.io/project/veil-skill/) **담당:** 1인 개발 — 기획·구현·평가·배포 (Claude Code 활용)

### [KioBridge Assist](https://github.com/min-1225/BlayBus-hackathon) | 배리어프리 버스 발권 MVP

키오스크에서 중단된 발권 과정을 6자리 코드로 직원 화면에 이어 주고, 완료 상태를 WebSocket으로 실시간 동기화합니다. React와 Spring Boot로 구현했습니다. **담당:** 저장소·협업 규칙 세팅, 세션 API·WebSocket, PR 통합, 배포

### [SecondSign](https://github.com/min-1225/financial-hackathon) | 금융상품 가입 전 조건 검증 MVP

사용자가 정한 금융 원칙과 상품설명서의 조건을 대조합니다. AI가 찾은 조건은 원문 근거를 확인한 뒤 규칙 엔진으로 판정하도록 구성했습니다. **담당:** MVP 구현·통합

## 기술

| 구분 | 기술 |
| --- | --- |
| 언어 | ![Java](https://img.shields.io/badge/Java-B4352D?style=flat-square&logo=openjdk&logoColor=white) ![Python](https://img.shields.io/badge/Python-2E5F87?style=flat-square&logo=python&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-245C99?style=flat-square&logo=typescript&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-765F00?style=flat-square&logo=javascript&logoColor=white) |
| 프런트엔드 | ![React](https://img.shields.io/badge/React-176D80?style=flat-square&logo=react&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-151515?style=flat-square&logo=nextdotjs&logoColor=white) ![React Native](https://img.shields.io/badge/React%20Native-155B6E?style=flat-square&logo=react&logoColor=white) ![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-09627C?style=flat-square&logo=tailwindcss&logoColor=white) |
| 백엔드·데이터 | ![Spring Boot](https://img.shields.io/badge/Spring%20Boot-42752A?style=flat-square&logo=springboot&logoColor=white) ![Express](https://img.shields.io/badge/Express-353535?style=flat-square&logo=express&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-006C63?style=flat-square&logo=fastapi&logoColor=white) ![Supabase](https://img.shields.io/badge/Supabase-17654D?style=flat-square&logo=supabase&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-315B7E?style=flat-square&logo=postgresql&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket-515C70?style=flat-square) |
| AI 연동 | ![Gemini API](https://img.shields.io/badge/Gemini%20API-3A51A8?style=flat-square&logo=googlegemini&logoColor=white) ![Claude API](https://img.shields.io/badge/Claude%20API-9A482C?style=flat-square&logo=claude&logoColor=white) |
| 개발·배포 도구 | ![Docker](https://img.shields.io/badge/Docker-1467A8?style=flat-square&logo=docker&logoColor=white) ![Postman](https://img.shields.io/badge/Postman-B74519?style=flat-square&logo=postman&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-215AA2?style=flat-square&logo=githubactions&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-151515?style=flat-square&logo=vercel&logoColor=white) ![Render](https://img.shields.io/badge/Render-6844AA?style=flat-square&logo=render&logoColor=white) |

## 다른 작업

- **빙글** · Capacitor 기반 Android·iOS 모바일 게임. 오프라인 실행, 네이티브 햅틱, 앱이 백그라운드로 전환될 때 자동 일시정지를 구현했습니다.
- **[Pipe Guardian](https://github.com/min-1225/playGround/tree/main/projects/pipe-guardian)** · 배관 점검 이미지에서 결함의 변화량과 위험도를 산정해 점검 우선순위를 보여주는 산업 안전 MVP. Spring Boot와 FastAPI를 연동했습니다.
