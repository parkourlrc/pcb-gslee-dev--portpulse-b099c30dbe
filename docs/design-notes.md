# Design notes

## 문제 정의

USB 장치 회귀시험에서 cable을 사람이 반복해서 뽑고 꽂으면 시간과 재현성이 떨어집니다. 단순히 DUT VBUS만 끄면 host가 data pull-up이나 hub 상태를 계속 볼 수 있어 실제 replug와 다르게 동작할 수 있습니다. PortPulse는 DUT의 전원과 data pair를 모두 제어하되 control channel은 유지하는 구조를 택했습니다.

## 주요 결정

| 결정 | 이유 | 남은 위험 |
| --- | --- | --- |
| hub 뒤에 control MCU와 DUT를 분리 | DUT를 끊어도 command channel 유지 | hub enumeration을 실물에서 확인해야 함 |
| data switch + VBUS switch | 논리 reset보다 물리 replug에 가까운 상태 재현 | switch leakage·signal integrity 미측정 |
| CDC ACM command interface | OS 기본 serial driver로 단순한 자동화 | production VID/PID 필요 |
| fault-active safe-off | 과전류 시 DUT를 강제로 분리 | 실제 fault threshold와 timing 미검증 |
| explicit COM/tty selection | 첫 버전 host를 작고 예측 가능하게 유지 | multi-device auto-discovery 미구현 |

## Firmware state contract

- startup: data disconnected, DUT VBUS off
- on: connect data → wait → enable VBUS → wait → check fault
- off: disconnect data → disable VBUS
- fault: force safe-off and report state
- cycle: off → bounded delay → on

Offline tests는 state transition을 실행하고, GPIO safe-state 초기화 순서는 source-level regression check로 고정합니다. 실제 GPIO mode·전압·timing·USB signal quality는 assembled board에서만 확인할 수 있습니다.
