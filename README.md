# GPX 러닝 리플레이

GPX 러닝 기록을 Esri World Imagery 위성지도 위에서 생생하게 다시 달려 보는 정적 웹앱(PWA)입니다.

- 배포 주소: https://yongseung716.github.io/gpx-run-replay/
- 안드로이드 크롬에서 주소를 연 뒤 메뉴의 **홈 화면에 추가**로 설치하면 앱처럼 전체 화면으로 실행됩니다.
- 주소만 있으면 누구나 같은 링크로 열 수 있습니다.

## 기능

- 예시 코스 바로 재생
- GPX 파일 열기 / 드래그앤드롭
- 심박 · 케이던스 · 고도 · 페이스 HUD
- S/km / F 마커
- 완주 요약 카드
- 고도 · 페이스 차트 스크러버
- 배속 조절, 추적 / 전체 전환
- 촬영 사진 카메라 핀 · Relive 스타일 자동 팝업 (EXIF GPS · 촬영 시각으로 경로 자동 매칭, 안 맞으면 슬라이더로 수동 위치 지정, 사진 목록 관리·삭제)

## 개인정보

이 앱은 서버 백엔드가 없는 정적 페이지입니다. **선택한 GPX 파일과 사진 파일은 전부 브라우저 안에서만 읽고 처리되며(사진 EXIF 분석 포함), 어디에도 업로드되거나 저장되지 않습니다.** 새로고침하면 기록과 사진은 사라지고, 예시 코스만 남습니다. (배속 설정만 브라우저 `localStorage`에 남습니다.)

지도 타일은 Esri의 공개 위성영상 타일(`server.arcgisonline.com`)을 브라우저가 직접 불러옵니다. 즉 요청에는 지도 타일 좌표만 가고 GPX 내용은 전달되지 않습니다. 지도 데이터 출처: Esri, Maxar, Earthstar Geographics, and the GIS User Community.

## 파일 구성

- `index.html` — 앱 본체 (단일 HTML)
- `manifest.json` — PWA 매니페스트
- `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`, `icon.svg`, `apple-touch-icon.png` — 앱 아이콘
