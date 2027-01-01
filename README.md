# evx-launcher-ota

EVX 분할 런처(Byeol Drive) 자동 업데이트(OTA) 매니페스트와 APK 공개 저장소입니다.

- 최신: `v1.2.13` (versionCode 18) — `evx-split-launcher-v1.2.13.apk`
- 매니페스트: `manifest.json`
- SHA-256: `0f1085f2e3f9fa11069871c31e84227ce973079c040daab37a953c49e95289d9`
- 변경: v1.2.13 — 네이버지도가 예외 없이 조용히 안 뜨던 문제 복구. `LauncherApps.startMainActivity` 에 `options=null` 그대로 전달(더미 ActivityOptions 번들 제거) · 홈이 `onPause` 되지 않을 때만 도는 비잠금 자동 대체 사다리(1.8초 `Activity.startActivity` NEW_TASK만 → 3.5초 `PendingIntent.send` → 6.0초 최종 안내 + 시도한 api/flags/cmp/error 로그, `CLEAR_TASK`·`MULTIPLE_TASK` 없음, onPause/홈 복귀/새 탭에서 즉시 취소) · 시스템 → 진단 정보에 '네이버지도 실행 방식 테스트' A/B/C/D 4방식 추가
