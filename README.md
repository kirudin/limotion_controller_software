# Delay Stage Control

Delay stage controller용 웹 UI와 Python RS232 API를 묶은 통합 프로젝트입니다.

## 구성

- `delay-stage-webui`: 브라우저 UI
- `delay-stage-python`: Limotion RS232 API 서버
- `run_delaylim.bat`: 원클릭 실행 스크립트
- `docs/USER_MANUAL.md`: 사용 매뉴얼

매뉴얼은 [docs/USER_MANUAL.md](docs/USER_MANUAL.md)를 보시면 됩니다.

## 실행

1. `run_delaylim.bat`를 실행합니다.
2. Python API 서버가 먼저 켜집니다.
3. 브라우저가 자동으로 열리면 `Connect`를 누릅니다.

## 현재 버전

- App version: `v1.2 delaylim`
- Latest update: `2026.04.16`

## 주요 기능

- Connection / Disconnect
- Homing
- Motion control: A target, B target, Velocity, Accel/Decel time
- Step move
- Go to T0
- Parameter Monitor
- Time zero / Units
- Stage Schematic
- Time-speed graph
- Messages / Alarm / Limit LED
- Bright / Dark theme toggle

## 개발 메모

- 장비값은 Python API가 담당합니다.
- 화면 표시값은 Web UI가 담당합니다.
- `apply`는 모션 파라미터를 실제 장비에 반영합니다.
- `Go to A/B`, `Step`, `Go to T0`, `Homing`은 이동 중 상태를 기준으로 잠금됩니다.
