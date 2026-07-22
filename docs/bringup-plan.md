# Physical bring-up plan

PCB를 조립한 뒤 아래 순서로 통과해야 hardware revision을 검증 완료로 변경합니다.

## 0. 발주 전 확인

- 제조사에 4-layer stack-up을 확인하고 해당 조건으로 USB D+/D− 90 Ω differential geometry를 다시 계산
- 계산한 trace width/gap과 허용 오차를 PCB에 USB 전용 net class로 명시
- 제조사 preview에서 differential pair, connector land pattern, board edge와 solder-mask opening 확인
- [connector footprint sources](footprint-sources.md)의 부품 번호·도면 revision을 발주 품목과 다시 대조

## 1. 무전원 검사

- 조립 방향, solder bridge, connector shell과 board edge 확인
- VBUS-GND, 3V3-GND 저항 확인
- BOM/position과 실장품 대조

## 2. 제한 전원 인가

- current-limited supply로 upstream VBUS 인가
- VBUS_IN과 3V3 측정
- MCU reset/programming 중 DUT VBUS와 data path가 off인지 확인

## 3. Enumeration

- CH334U hub와 CH552 CDC가 Windows/Linux/macOS에서 나타나는지 확인
- control interface를 재연결해도 DUT path가 safe-off인지 확인
- serial number의 재부팅 간 안정성 확인

## 4. Command sequence

- `on`, `off`, `cycle`, `status`, `fault`, `version` 확인
- oscilloscope/logic analyzer로 data-switch와 VBUS 순서·delay 측정
- 잘못된 명령과 경계 delay 입력 확인

## 5. Fault and endurance

- controlled over-current를 주입해 즉시 safe-off되는지 확인
- representative DUT별 100회 replug cycle
- host/device state 누수와 thermal issue 기록

하나라도 실패하면 manufacturing archive를 다음 revision 입력으로 사용하고, 현재 Rev.C.1에 `verified` 표기를 추가하지 않습니다.
