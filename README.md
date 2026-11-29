# 이상민 | 문제를 작동하는 서비스로 만드는 개발자

현장에서 발견한 문제를 사용자 흐름으로 정리하고, 팀의 아이디어를 실제로 써 볼 수 있는 웹·AI 서비스로 구현합니다. 최근에는 서비스 통합과 배포, 시연까지 연결하는 작업에 집중하고 있습니다.

[블로그](https://min-1225.github.io) · [알고리즘 학습 기록](https://github.com/min-1225/algorithm-study)

## 🏆 수상

**INNOHACK 2026 · 코리아스타트업포럼 우수상** — 팀 **marinEar-LQQ**

선박 VHF 무전과 작업 기록을 비교해, 지시 내용이 다르면 재확인을 안내하는 **marinEar**를 만들었습니다. 저는 무전 녹음부터 판정까지 이어지는 **전체 처리 파이프라인을 설계**했고, 프론트엔드와 분석 엔진이 실제 주소에서 함께 동작하도록 Vercel·Render 배포를 맡았으며, 시연 영상과 발표를 준비했습니다.

[서비스](https://marinear.vercel.app) · [팀 저장소](https://github.com/marinEar-LQQ/marinear) · [제작 회고](https://min-1225.github.io/hackathon/innohack-2026-marinear/)

## 주요 프로젝트

### [marinEar](https://github.com/marinEar-LQQ/marinear) | 선박 무전 교신 보조 PWA

무전을 문자로 바꾸고 선박명·선석 등 핵심 정보를 작업 기록과 대조합니다. 외국인 선원을 위한 번역과 원음·잡음 완화음 교차 확인을 제공하며, 온라인 분석은 Gemini·NVIDIA API를 중계 서버로 연결했습니다. **담당: 전체 처리 파이프라인 설계(말 구간 자르기 → 원음·완화음 이중 인식 → 교차 검사 → 값 추출 → 기록 비교 → 번역, "불확실하면 확정하지 않는다" 원칙, 인식·번역 엔진을 갈아 끼울 수 있는 구조), 배포 구조 변경 및 통합, Vercel·Render 배포, 시연 준비.**

### [VeilNote](https://github.com/min-1225/Hackathon-CodeGate-2026) | 개인정보 비식별화 회의록 에이전트

민감정보를 브라우저에서 비식별화한 뒤 AI로 회의록과 실행 항목을 생성하는 CodeGate 2026 해커톤 프로젝트입니다. [팀 원본 저장소](https://github.com/TRACEGATE/hackathon_2026)

### [KioBridge Assist](https://github.com/min-1225/BlayBus-hackathon) | 배리어프리 버스 발권 MVP

키오스크에서 중단된 발권 과정을 6자리 코드로 직원 화면에 이어 주고, 완료 상태를 WebSocket으로 실시간 동기화합니다. React와 Spring Boot로 구현했습니다.

### [SecondSign](https://github.com/min-1225/finanacial-hackathon) | 금융상품 가입 전 조건 검증 MVP

사용자가 정한 금융 원칙과 상품설명서의 조건을 대조합니다. AI가 찾은 조건은 원문 근거를 확인한 뒤 규칙 엔진으로 판정하도록 구성했습니다. **담당: MVP 구현·통합.**

## 기술

- **서비스 구현:** React, Next.js, TypeScript, JavaScript, Tailwind CSS
- **서버·데이터:** Spring Boot, Express, Supabase (PostgreSQL), WebSocket
- **AI 연동·배포:** Gemini API, Claude API, Vercel, Render, GitHub Actions
- **학습·문제 해결:** Java, 알고리즘, 데이터 처리

## 다른 작업

[커플 가계부](https://github.com/min-1225/budget-web) · [카페 키오스크](https://github.com/min-1225/min-1225/tree/main/shot-up-kiosk) · [블로그](https://min-1225.github.io)
