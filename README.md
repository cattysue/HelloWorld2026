# 🌟 HELLO WORLD • 인터랙티브 단일 파일 웹 앱

> 최신 프론트엔드 기술(HTML5 Canvas, CSS Glassmorphism, Web Audio API, Geolocation)을 활용하여 제작된 프리미엄 인터랙티브 단일 파일 웹 애플리케이션입니다.

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Tech Stack](https://img.shields.io/badge/Tech-HTML5%20%7C%20CSS3%20%7C%20JavaScript-brightgreen.svg)
![Design](https://img.shields.io/badge/Design-Glassmorphism%20%7C%203D%20Tilt-ff69b4.svg)

---

## ✨ 주요 기능 (Key Features)

### 1. 🔤 100% 선명한 네온 타이포그래피 & 사이버 디코딩
- **네온 레터링**: Google Fonts 'Outfit' 기반 100% 고해상도 가독성을 제공하는 단일 행 `HELLO WORLD` 타이포그래피.
- **사이버 디코딩 효과**: 마무리가 살아 움직이는 무작위 기호 텍스트 스크램블(Cyber Decipher) 디코딩 애니메이션.
- **글자 호버 반응**: 각 알파벳 글자에 마우스를 올리면 3D 떠오름 연출과 사운드 피드백 제공.

### 2. 💥 3D 캔버스 인터랙티브 파티클 폭발 물리 엔진
- **인터랙티브 파티클 캔버스**: 화면 전체에 100개 이상의 파티클 노드가 네트워크망 형태로 유기적 연결.
- **마우스 커서 반발력**: 마우스 커서 접근 시 물리 반발력으로 파티클이 밀려나는 앰비언트 연출.
- **클릭 파티클 대폭발**: 화면 또는 글자를 마우스로 클릭하면 파티클 충격파(Shockwave Burst) 및 스파크가 사방으로 뿜어져 나오는 폭발 연출.

### 3. 📅 실시간 라이브 대시보드 위젯
- **오늘 날짜 (Date)**: 한국어 요일 및 년/월/일 자동 업데이트 (`예: 2026. 08. 01 (토)`).
- **실시간 시계 (Time)**: 1초 단위로 실시간 카운팅되는 글로우 디지털 시계 (`HH:mm:ss`).
- **위치 자동 추적 (Location)**: Geolocation API 및 역지오코딩 기반으로 현재 도시 및 국가 자동 표시 (`예: 대한민국 서울`).

### 4. 🎨 실시간 4가지 네온 테마 스위처
- 🔷 **Cyber Neon** (기본)
- 🟢 **Emerald Aurora**
- 🔴 **Sunset Gold**
- 🟣 **Vaporwave Synth**

### 5. 🎵 웹 오디오 API 합성음 (Web Audio Synth)
- 별도 음원 파일(MP3/WAV) 없이 Pure JS `AudioContext`로 주파수 음계를 즉석 합성.
- 오디오 온/오프 토글 스위치 및 버튼/알파벳 반응음 지원.

### 6. 🧊 3D 글래스모피즘 인터페이스 (Glassmorphism & 3D Tilt)
- `backdrop-filter: blur(30px)`와 반투명 유리 텍스처 디자인.
- 마우스 커서 위치에 반응하여 유기적으로 기울어지는 3D 카드 카드 틸트 애니메이션.

---

## 📁 프로젝트 구조 (Project Structure)

```text
Hello/
├── hello.html         # 메인 단일 파일 웹 앱 (HTML + CSS + JS)
├── README.md          # 프로젝트 설명 문서
└── .agents/
    └── AGENTS.md      # 작업 영역 규칙 문서
```

---

## 🚀 실행 방법 (Getting Started)

단일 파일로 제작되어 별도의 의존성 설치(`npm install` 등)가 필요 없습니다.

1. **파일 직접 실행**:
   `hello.html` 파일을 더블 클릭하여 웹 브라우저(Chrome, Edge, Safari 등)에서 즉시 실행합니다.

2. **로컬 웹 서버로 실행 (선택사항)**:
   ```bash
   npx serve .
   # 또는
   python -m http.server 8000
   ```

---

## 🛠️ 기술 스택 (Technologies Used)

- **Language & Core**: HTML5, Vanilla JavaScript (ES6+)
- **Styling**: Pure CSS3 (Flexbox, CSS Variables, Animations, Glassmorphism, 3D Transforms)
- **Graphics & Physics**: HTML5 Canvas 2D Context, Particle Physics System
- **Audio**: Web Audio API (`AudioContext`, `OscillatorNode`, `GainNode`)
- **API**: Geolocation API, BigDataCloud Reverse Geocoding API
- **Fonts**: Google Fonts ('Outfit', 'Space Grotesk')
- **Version Control**: Git

---

## 📜 커밋 규칙 (Commit Convention)

본 프로젝트의 커밋 메시지는 작업 영역 규칙에 따라 **모두 한글로 작성**됩니다.

- `기능`: 새로운 기능 추가
- `수정`: 버그 수정 및 기존 기능 개선
- `문서`: 문서 생성 및 규칙 수정
