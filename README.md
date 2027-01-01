# evx-launcher-ota

EVX 분할 런처(Byeol Drive) 자동 업데이트(OTA) 매니페스트와 APK 공개 저장소입니다.

- 최신: `v1.2.16` (versionCode 21) — `evx-split-launcher-v1.2.16.apk`
- 매니페스트: `manifest.json`
- SHA-256: `ede1c0f6d8418c4deed826d1af71221f07ef2f7ba1f97542f2ba4380d4f1a743`
- 변경: v1.2.16 — 진짜 7:3 자유 창 분할: 화면 픽셀 기준 정확한 자유 창 영역(1792×720 · 7:3 → 왼쪽 `[0,0,1254,720]` · 오른쪽 `[1254,0,1792,720]`) · `ActivityOptions.setLaunchWindowingMode(5)` 안전 리플렉션 + `setLaunchBounds` 를 함께 실어 `LauncherApps.startMainActivity` 로 실행 · 리플렉션 실패도 실패 클래스/메시지를 기록하고 `launchBounds` 만으로 계속 · 셸 `am task resize` 미실행 · 비자유 창(시스템 5:5 · 단일 전체 화면)은 기존처럼 `options=null` 유지 · 분할 탭에 `자유 창 하단 여백 (px)` 추가(기본 0 · 빠른 값 64/80/97) · 시스템 → 진단 정보에 `자유 창 7:3 테스트 (네이버지도)` 1탭 버튼 + 상세 로그(화면 W×H · rect · windowingMode · launchBounds · api · 예외)
