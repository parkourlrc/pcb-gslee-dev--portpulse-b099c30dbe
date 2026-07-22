# Offline verification

검증일: 2026-07-22

## Hardware

KiCad 9.0.6에서 실행했습니다.

```text
cd hardware/RevC1/kicad
kicad-cli sch erc --severity-error --severity-warning \
  --exit-code-violations USB_Replug_Dongle_RevC1.kicad_sch

kicad-cli pcb drc --schematic-parity --severity-error --severity-warning \
  --exit-code-violations USB_Replug_Dongle_RevC1.kicad_pcb
```

결과:

```text
ERC: 0 errors, 0 warnings
DRC: 0 violations
Unconnected pads: 0
Schematic parity issues: 0
```

## Firmware

```text
cd firmware/ch552
python build.py all
```

결과:

```text
test_replug_core: PASS
test_descriptors: PASS
test_usb_cdc: PASS
GPIO initialization-order source checks: 2 PASS
Code: 5,897 / 14,336 bytes
Application XRAM: 79 / 768 bytes
USB DMA: EP0 0x0000, EP1 0x0040, EP2 0x0080
Highest image address: 0x1708 < bootloader boundary 0x3800
BIN/Intel HEX consistency: PASS
```

이 tests는 portable host build, firmware artifact와 GPIO safe-state 초기화 순서의 source regression을 검증합니다. 실제 CH552에서의 USB enumeration과 GPIO voltage는 검증하지 않습니다.

## Native host

Windows target을 다음 경고 정책으로 compile했습니다.

```text
cd host/portpulse
gcc -std=c11 -Wall -Wextra -Werror -pedantic portpulse.c -lsetupapi
```

Compile은 성공했습니다. serial device가 없으므로 command exchange는 실행하지 않았습니다. Linux용 code path는 구현돼 있지만 이번 검증에서는 compile하지 않았습니다.

## 결론

현재 증거가 지지하는 표현은 `offline-verified design`입니다. 다음 표현은 아직 지지하지 않습니다.

- tested hardware
- production-ready
- USB compliance verified
- over-current protection validated
- repeated replug reliability verified
