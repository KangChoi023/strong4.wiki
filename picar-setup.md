# 파이카 (Freenove 4WD Smart Car Kit) 정보 및 설정

## 0. 제품 정보
| 항목 | 내용 |
|---|---|
| 모델 | Freenove 4WD Smart Car Kit for Raspberry Pi (FNK0043) |
| 구매처 | [원메이커](https://wonmaker.cafe24.com/product/%EB%9D%BC%EC%A6%88%EB%B2%A0%EB%A6%AC%ED%8C%8C%EC%9D%B4-4wd-%EC%8A%A4%EB%A7%88%ED%8A%B8%EC%B9%B4-%ED%82%A4%ED%8A%B8-%EC%B9%B4%EB%A9%94%EB%9D%BC-fpv-%EC%9E%A5%EC%95%A0%EB%AC%BC-%ED%9A%8C%ED%94%BC-%EB%9D%BC%EC%9D%B8%ED%8A%B8%EB%A0%88%EC%9D%B4%EC%84%9C/342/category/92/display/1/) |
| 호환 메인보드 | 라즈베리파이 5 / 4B / 3B+ / 3B / 3A+ / Zero 2 W 등 (메인보드 미포함) |
| 프로그래밍 언어 | Python |
| 구동 방식 | 4WD (모터 4개) |
| 주요 센서·모듈 | 2축 팬/틸트 카메라, 초음파 거리 센서, 적외선 라인트레이싱 모듈, 모터 드라이버(판매처 표기: L298N), 전용 확장 보드 |
| 통신·제어 | Wi-Fi (스마트폰 앱, PC 클라이언트 지원) |
| 공식 자료 | [온라인 튜토리얼](https://docs.freenove.com/projects/fnk0043/en/latest/) · [소스 코드](https://github.com/Freenove/Freenove_4WD_Smart_Car_Kit_for_Raspberry_Pi) |

### 우리 파이카 실물 기준
- 확장 보드: V3 (보드 인쇄 기준)
- 메인보드: Raspberry Pi 4
- 배터리: 18650 × 2 (보드 입력 7.0~8.4V)
- 코드 위치: `~/Freenove_4WD_Smart_Car_Kit_for_Raspberry_Pi/Code/Server`
- I2C: 0x40 모터 PWM 칩(PCA9685), 0x48 전압 측정 ADC (0x70은 0x40의 공용 주소)
- GPIO (Freenove 코드 기준): 적외선 14·15·23 / 초음파 27(trig)·22(echo) / 부저 17

## 1. 계속 울리던 경고음 해결
- 원인: 보드나 배터리 문제가 아니라 **라즈베리 파이의 dtoverlay 설정** 문제
  - `/boot/firmware/config.txt`의 `dtoverlay=eio`(이전 수업용 확장 보드 설정으로 추정)가 GPIO17(부저 핀)을 LED `eio:green`으로 등록하고 `heartbeat`로 깜빡이게 함 → 부저가 주기적으로 울림
- 확인 방법
  - `gpioinfo | grep -i gpio17` → `consumer="eio:green"` 표시
  - `cat /sys/class/leds/eio:green/trigger` → `[heartbeat]`
- 해결: 해당 줄 주석 처리 후 재부팅
  ```bash
  sudo sed -i 's/^dtoverlay=eio$/#dtoverlay=eio/' /boot/firmware/config.txt
  sudo reboot
  ```
- 결과: GPIO17 `input`(점유 없음), `python3 buzzer.py` 정상 동작
- 관제 파이도 같은 이미지라면 `grep -n eio /boot/firmware/config.txt`로 확인 필요

## 2. 보드 버전 설정 (`Server/params.json`)
- Connect Version: 2 (LED 방식만 결정, 주행과 무관)
- PCB Version: 2 (V3 보드는 공식 선택지 1/2에 없어서 2 선택. 배터리 전압 환산에만 영향)
- 다시 설정하려면: `rm params.json` 후 Freenove 코드 재실행

## 3. 배터리 확인
- 7V 아래로 내려가면 보드가 경고음을 냄 (Freenove 문서 기준)
- 확인 명령 (`Server` 폴더에서): `python3 test.py ADC`
- 회전이 시간 기반이라 전압에 따라 회전 각도가 달라짐 → 8V 이상에서 테스트·튜닝 권장