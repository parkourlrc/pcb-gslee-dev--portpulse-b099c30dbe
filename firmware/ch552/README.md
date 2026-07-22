# PortPulse Rev.C.1 — CH552 firmware

CH552 USB Full-Speed CDC interface와 DUT power/data switching state machine을 구현합니다.

## 구현 범위

- Windows inbox `usbser.sys`와 호환되는 CDC ACM descriptors
- chip ID 기반 serial number
- reset-safe DUT off state
- active-low GPIO mapping과 fault interlock
- `on`, `off`, `cycle`, `status`, `fault`, `version`, `help` commands
- host-side C tests와 GPIO initialization-order source checks

`on`은 D+/D−를 먼저 연결하고 DUT VBUS를 켠 뒤 fault를 다시 확인합니다. `off`는 D+/D−를 먼저 끊고 VBUS를 제거합니다.

## Build and tests

필요 도구:

- SDCC 4.6 계열 with MCS-51 support
- Python 3
- GCC for portable host-side tests

```text
cd firmware/ch552
python build.py all
```

생성물은 `firmware/ch552/build` 아래에 만들어지며 Git에는 포함하지 않습니다.

## Memory contract

- application code: `0x0000..0x37ff`
- factory bootloader: `0x3800..0x3fff`, overwrite 금지
- application XRAM: `0x0100..0x03ff`
- USB DMA fixed regions: EP0 `0x0000`, EP1 `0x0040`, EP2 `0x0080`

`build.py`는 memory report, DMA symbol address와 BIN/Intel HEX 일치를 검사합니다.

## USB identifiers

기본 `1A86:5722`는 engineering test용 값이며 소유권을 의미하지 않습니다. 제품 배포 전에는 제조사가 소유하거나 사용 허가를 받은 VID/PID로 교체해야 합니다.

## 남은 physical validation

Offline tests로 실제 USB enumeration, voltage level, fault injection, repeated replug를 대신할 수 없습니다. 조립 후 검증 순서는 [bring-up plan](../../docs/bringup-plan.md)을 따릅니다.
