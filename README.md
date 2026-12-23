# 음식물쓰레기 관제 시스템

**쓰레기통 3개의 적재량을 원격으로 확인하고, 수거 요청을 현장에 전달하며, 모형 지도 위에 수거 경로를 표시하는 IoT 팀 프로젝트입니다.**

Arduino의 초음파 센서 데이터를 Wi-Fi/TCP로 Raspberry Pi에 전달합니다. 서버는 MariaDB에 데이터를 저장하고, 웹 대시보드와 STM32 관제 장치에 상태를 제공합니다. Python/OpenCV 프로그램은 수거 대상의 방문 순서를 계산하여 웹캠 영상에 경로를 표시합니다.

| 구분 | 구성 |
|---|---|
| 프로젝트 기간 | 2026년 10월 |
| 참여 인원 | 2명 — 남기범, 노현주 |
| 측정 노드 | Arduino UNO, HC-SR04 ×3, ESP-01, RGB LED |
| 중앙 서버 | Raspberry Pi 4, C 소켓 서버, MariaDB |
| 웹 | Apache, PHP, HTML/CSS |
| 현장 관제 | STM32 NUCLEO-F411RE, HC-06, LCD1602, 8×8 도트매트릭스, 부저 |
| 경로 시각화 | Python, OpenCV, NumPy, PyMySQL, 웹캠 |
| 주요 통신 | Wi-Fi/TCP, Bluetooth RFCOMM, UART, I2C |

[팀 원본 저장소](https://github.com/WhatTheHJ/waste-bin-monitor) · [상세 핀 연결](pinmap.md) · [경로 설정 예제](route_view/config.example.json)

## 1. 개발 배경과 목표

쓰레기통의 적재량을 현장에서만 확인하면 비어 있는 통에도 방문하거나, 가득 찬 통의 수거가 늦어질 수 있습니다. 이를 개선하기 위해 다음 기능을 연결했습니다.

- **원격 상태 확인:** A/B/C 쓰레기통의 적재량과 갱신 시각을 웹에서 확인
- **수거 요청 전달:** 사용자 웹 요청을 DB에 기록하고 STM32 관제 장치에 알림
- **수거 경로 제안:** 적재량이 기준을 넘은 통을 선택하고 모형 도로의 방문 순서를 비교
- **수거 이력 관리:** 적재량 감소를 기준으로 수거를 추정하여 이력 저장

## 2. 담당 역할

이 저장소는 공동 개발한 팀 프로젝트를 Fork하여 정리한 개인 포트폴리오입니다. 역할은 프로젝트 발표자료의 분담 내용을 기준으로 하며, 아래 시스템 설명은 팀 전체 결과물에 대한 설명입니다.

| 팀원 | 담당 역할 |
|---|---|
| **남기범** | **프로그래밍 총괄, 하드웨어 제작, 배선 일부 담당** |
| 노현주 | 하드웨어 제작 및 배선 담당, 프로그래밍 일부 |

### 본인 기여와 팀 시스템의 구분

| 본인 역할·경험 | 확인할 자료 |
|---|---|
| 프로그래밍 총괄 및 센서·서버·현장 장치 간 시스템 통합 | [C 소켓 서버](raspberry/food_server.c) · [STM32 관제](Core/Src/main.c) · [수거 경로 시각화](route_view/route_view.py) — 팀 시스템의 연동 지점 |
| LCD1602 I²C 초기화 및 문자 출력 구현 | [lcd1602.c](Core/Src/lcd1602.c) — 2026년 10월 작성한 원본 구현 |
| 하드웨어 제작 및 일부 배선 | [핀 연결표](pinmap.md) · 아래 도트매트릭스 배선 진단 경험 |

위 링크는 담당 경험을 이해하기 위한 근거입니다. 팀 시스템의 각 파일 전체를 개인 단독 구현으로 주장하지 않으며, 프로젝트 이후 복구·보완 작업은 9-6절과 구분하여 기록합니다.

## 3. 시스템 구성과 데이터 흐름

![음식물쓰레기 관제 시스템 구성도: 센서 노드, Raspberry Pi TCP 서버, STM32 현장 관제, MariaDB, OpenCV 및 PHP 웹 관제의 연결 관계](docs/images/system-architecture.png)

<details>
<summary>상세 데이터 흐름도 (통신·수거 요청 경로)</summary>

```mermaid
flowchart TD
    S["HC-SR04 ×3: 거리 측정"] --> A["Arduino UNO: 적재량 계산·LED 표시"]
    A -->|"ESP-01 / Wi-Fi TCP"| P["Raspberry Pi: C 서버"]
    P -->|"센서값·수거 추정 기록"| D[("MariaDB")]
    D --> W["관리자 웹: 상태·이력·경로"]
    U["사용자 웹: 수거 요청"] -->|"요청 이력 저장"| D
    U -->|"TCP REQUEST"| P
    P -->|"Bluetooth RFCOMM / HC-06"| M["STM32: LCD·Matrix·부저"]
    D --> R["Python: 수거 대상·경로 계산"]
    C["웹캠: 모형 지도 촬영"] --> R
    R -->|"route.jpg / status.json"| W
```

</details>

### 센서 데이터 전달

1. 초음파 센서로 쓰레기통 내부의 거리를 측정합니다.
2. Arduino에서 빈 통·가득 찬 통의 기준 거리를 이용해 적재량을 계산합니다.
3. ESP-01을 통해 A/B/C 값을 Raspberry Pi의 TCP 서버로 전송합니다.
4. 서버는 DB 저장에 성공하면 수거 여부를 검사하고 STM32에 상태를 전달합니다.
5. 관리자 웹과 경로 프로그램은 DB의 최신 값을 읽어 화면을 갱신합니다.

### 사용자 수거 요청

1. 사용자가 `request.php`에서 A/B/C 중 하나를 선택합니다.
2. PHP가 요청 이력을 저장하고 로컬 TCP 서버로 `REQUEST` 메시지를 보냅니다.
3. 서버가 HC-06을 통해 STM32에 요청을 전달합니다.
4. STM32가 LCD, 도트매트릭스, 부저로 해당 요청을 알립니다.

## 4. 주요 기능

### 적재량 측정과 상태 표시

Arduino는 빈 통 거리 `EMPTY_DISTANCE`와 만재 거리 `FULL_DISTANCE`를 기준으로 적재량을 계산하고 0~100%로 제한합니다. 현재 기준은 각각 18cm, 3cm이며 실제 모형의 크기에 맞춰 보정해야 합니다.

| 적재량 | Arduino LED | 관리자 웹 상태 |
|---|---|---|
| 0~40% | 초록 | 여유 |
| 41~75% | 노랑 | 주의 |
| 76~90% | 빨강 | 혼잡 |
| 91~100% | 빨강 깜빡임 | 수거 필요 |
| 음수 센서값 | 꺼짐 | 센서 오류 |

관련 코드: [Arduino 스케치](arduino/waste_bin/waste_bin.ino), [관리자 웹](web/index.php)

### STM32 현장 관제

| 출력 장치 | 동작 |
|---|---|
| LCD1602 | A/B/C 적재량 표시, 사용자 요청 시 해당 통을 약 5초간 안내 |
| 8×8 도트매트릭스 | 모형 지도 표시, 75% 초과 위치 깜빡임, 사용자 요청 위치 약 5초간 알림 |
| 부저 | 사용자 요청 시 약 2초 동안 0.5초 울림·0.5초 쉼 반복 |

현재 부저 코드는 **사용자 수거 요청에 반응**하며, 적재량 90% 이상만으로 자동 작동하지 않습니다. 요청 표시 시간이 끝나도 적재량이 75%를 초과하면 매트릭스의 적재량 알림은 계속 적용됩니다.

관련 코드: [main.c](Core/Src/main.c), [dot_map.c](Core/Src/dot_map.c), [buzzer.c](Core/Src/buzzer.c), [LCD 헤더](Core/Inc/lcd1602.h)

[LCD1602 소스](Core/Src/lcd1602.c)는 작성자 남기범이 공개에 동의한 10월 프로젝트 원본입니다. 헤더의 `kccistc`는 당시 개발 계정명입니다. 원본의 I²C 7비트 주소는 `0x27`, HAL 호출 주소는 `0x4E`입니다.

### 웹 관제와 수거 기록

- 관리자 화면에서 최신 A/B/C 적재량, 갱신 시각, 최근 수거 이력 10건과 오늘의 수거 건수를 표시합니다.
- 관리자 페이지는 3초 간격으로 새로고침합니다.
- 사용자 화면에서 통별 수거 요청을 등록합니다.
- 서버는 기준 적재량보다 **20%p 이상 낮은 값이 2회 연속 확인**되면 수거로 추정하여 기록합니다.

자동 수거 판정은 센서값 감소에 기반한 추정입니다. 실제 수거 완료를 별도 센서나 작업자 확인으로 검증하는 방식은 아닙니다.

## 5. 웹캠 기반 수거 경로 시각화

[route_view.py](route_view/route_view.py)는 DB의 적재량을 읽어 설정한 지도 좌표에 경로를 표시합니다. 웹캠 영상에서 쓰레기통이나 도로를 자동 인식하는 방식이 아니라, **설정된 8×8 격자·도로·쓰레기통 좌표를 영상에 투영하는 방식**입니다.

### 경로 계산

1. 기본 기준값인 **75%를 초과한 쓰레기통**을 수거 대상으로 선택합니다.
2. 설정의 도로 칸을 따라 BFS로 구간 경로를 찾습니다.
3. 대상 통의 모든 방문 순서에 대해 총 경로 길이를 비교합니다. 통 3개이면 최대 6개 순서를 비교합니다.
4. 계산한 순서와 경로를 웹캠 영상에 표시합니다.
5. `route.jpg`와 `status.json`을 저장하고 PHP 화면에서 읽습니다.

### 설정과 동작 범위

- `bins`: 통별 지도 좌표
- `road`: 이동 가능한 도로 칸(`#`)
- `corners`: 웹캠 영상에서 지정한 지도 네 모서리
- `threshold`: 수거 대상 기준값, 기본 75
- `depot`: 차고지 좌표. 기본값은 `null`이며 지정하면 출발·복귀 구간도 계산
- DB 조회·출력 저장 주기: 기본 각각 2초
- 도로가 없거나 연결 경로를 찾지 못한 구간은 직선으로 연결하는 대체 동작이 있음

경로는 설정된 모형 지도 기준입니다. 현재 수거 대상 선정에는 적재량을 사용하며, 웹의 사용자 요청 이력을 별도 우선순위로 반영하지 않습니다.

## 6. 통신 프로토콜

TCP 포트는 실행 예시에서 `5000`을 사용합니다. 메시지는 `@`로 필드를 구분하고 줄바꿈(`\n`)으로 끝납니다.

| 구간 | 메시지 예 | 의미 |
|---|---|---|
| Arduino → Pi | `SENSOR@78@20@55\n` | A/B/C 적재량 전송 |
| Pi → STM32 | `STATUS@78@20@55\n` | 관제 장치 상태 갱신 |
| 사용자 웹 → Pi → STM32 | `REQUEST@A\n` | A통 수거 요청 |

HC-06과 STM32 사이에는 USART1을 사용합니다. 서버는 `/dev/rfcomm0`으로 Bluetooth 메시지를 전송합니다. TCP는 연결마다 한 프레임을 처리합니다. 서버는 LF 또는 송신 측 쓰기 종료로 프레임을 구분하고, 수신이 2초 동안 멈추면 연결을 닫습니다. PHP에는 RFCOMM 쓰기를 마치면 `OK\n`, 쓰지 못하면 `ERR\n`을 반환합니다. 이 응답으로 STM32 수신이나 실제 LCD 표시 여부까지 확인할 수는 없습니다.

## 7. 데이터베이스

현재 C/PHP/Python 코드가 사용하는 DB는 `iotdb`입니다.

| 테이블 | 코드에서 사용하는 주요 컬럼 | 용도 |
|---|---|---|
| `food_bin` | `id`, `bin_a`, `bin_b`, `bin_c`, `created_at` | 센서값 저장 및 최신 상태 조회 |
| `collection_history` | `id`, `bin_name`, `collected_at` | 자동 수거 추정 기록 |
| `request_history` | `bin_name` | 사용자 요청 기록 |

[재현용 초기화 SQL](raspberry/sql/init.sql)은 현재 C·PHP·Python이 사용하는 세 테이블을 만듭니다. 기존 DB를 유지해야 하는 환경에서는 적용 전에 테이블 정의를 비교합니다. 이 SQL은 저장소의 쿼리를 근거로 새로 작성했습니다.

발표자료에는 `bins`, `data_quality_log`와 이상값 검사 트리거도 설명되어 있습니다. 해당 DB 정의와 트리거 배포 파일은 현재 저장소에서 확인되지 않으므로 별도 실습 자료가 필요합니다. 경로 프로그램의 통 좌표는 현재 JSON 설정에서 읽습니다.

## 8. 저장소 구조

| 경로 | 내용 |
|---|---|
| `Core/Inc/`, `Core/Src/` | STM32 초기화, UART 수신, LCD 호출, Matrix·부저 제어 |
| `Drivers/` | STM32 HAL 및 CMSIS |
| `arduino/waste_bin/waste_bin.ino` | 초음파 측정, LED 표시, Wi-Fi 전송 |
| `raspberry/food_server.c` | TCP 수신, DB 저장, 수거 판정, Bluetooth 전달 |
| `web/index.php` | 관리자 관제 화면 |
| `web/request.php` | 사용자 수거 요청 화면 |
| `route_view/route_view.py` | 웹캠·DB 연동 및 경로 계산·출력 |
| `route_view/config.example.json` | 지도·카메라·DB 설정 예제 |
| `waste-bin.ioc` | STM32CubeMX 설정 |
| `.project`, `.cproject` | STM32CubeIDE 프로젝트 설정 |
| `pinmap.md` | 상세 배선 및 핀 연결 |
| `docs/images/` | 실제 측정 노드와 수거 경로 시연 사진 |

## 9. 실행 준비와 방법

아래 명령은 Raspberry Pi에서 저장소 루트를 기준으로 실행하는 예시입니다. 실제 보드, 센서, DB와 네트워크 설정이 필요합니다.

### 9-1. Raspberry Pi 의존성

```bash
sudo apt update
sudo apt install build-essential mariadb-server libmariadb-dev apache2 php php-mysql bluez python3-opencv python3-numpy python3-pymysql
```

빈 DB에서는 `sudo mariadb < raspberry/sql/init.sql`로 테이블을 생성합니다. MariaDB에 앱용 계정을 따로 만들고 `iotdb.*`에 대한 SELECT·INSERT 권한을 부여합니다.

C 서버, PHP, Python에 같은 접속 정보를 전달합니다. 호스트·포트·계정·DB의 기본값은 각각 `127.0.0.1`, `3306`, `iot`, `iotdb`입니다. 값이 다른 환경에서는 `WASTE_DB_HOST`, `WASTE_DB_PORT`, `WASTE_DB_USER`, `WASTE_DB_NAME`을 설정합니다.

Bash에서는 비밀번호를 입력 이력에 남기지 않고 실행 환경에 전달할 수 있습니다.

```bash
read -r -s -p "MariaDB password: " WASTE_DB_PASSWORD
export WASTE_DB_PASSWORD
```

Apache/PHP 환경에도 동일한 변수를 서비스 설정으로 전달합니다. 서비스 설정과 비밀번호는 문서 루트 외부에서 관리합니다. C 서버 포트를 바꾸면 PHP의 `WASTE_TCP_PORT`와 Arduino 소스의 포트도 맞춥니다.

### 9-2. Bluetooth와 TCP 서버

HC-06의 페어링과 신뢰 설정을 마친 뒤, 실제 MAC 주소로 RFCOMM 장치를 연결합니다.

```bash
sudo rfcomm bind 0 <HC-06-MAC> 1
ls -l /dev/rfcomm0
```

서버 실행 계정이 `/dev/rfcomm0`에 쓸 수 있는지 확인합니다. 재부팅 후에는 바인딩을 다시 해야 할 수 있습니다.

```bash
gcc raspberry/food_server.c -o food_server $(mariadb_config --cflags --libs)
./food_server 5000
```

### 9-3. 웹 배포

```bash
sudo cp web/{index,request,db}.php /var/www/html/
```

- 관리자: `http://<PI_IP>/index.php`
- 사용자: `http://<PI_IP>/request.php`

같은 네트워크의 PC나 휴대폰에서 접속합니다. 이 프로젝트의 웹 화면은 실습용 구성입니다.

### 9-4. 경로 화면

```bash
cp route_view/config.example.json route_view/config.json
```

`config.json`에서 카메라 번호, 통 좌표, 도로를 맞춥니다. 관리 페이지가 읽는 위치에 맞춰 예제는 `/var/www/html/route`에 `route.jpg`와 `status.json`을 출력합니다. 다른 문서 루트를 사용하면 출력 디렉터리도 그 아래의 `route`로 설정합니다.

프로그램 실행 계정에는 경로 출력 디렉터리 쓰기 권한을, Apache에는 읽기 권한을 설정합니다. 예를 들어 현재 사용자가 프로그램을 실행하고 Apache 그룹이 `www-data`인 환경에서는 다음과 같이 준비할 수 있습니다.

```bash
sudo install -d -o "$(id -un)" -g www-data -m 2755 /var/www/html/route
```

모니터가 연결된 그래픽 환경에서 카메라 영상을 보며 지도 모서리를 보정합니다. 카메라나 지도를 옮기면 다시 보정합니다.

```bash
python3 route_view/route_view.py --calibrate
python3 route_view/route_view.py
```

보정 후 창 없이 출력 파일만 갱신하려면:

```bash
python3 route_view/route_view.py --no-window
```

DB와 카메라 없이 경로 UI를 확인하는 데모 모드도 있습니다. 그래픽 환경에서 실행하고 `1`, `2`, `3`으로 A/B/C 값을 변경합니다.

```bash
python3 route_view/route_view.py --demo --camera -1
```

### 9-5. Arduino

Arduino IDE에서 `arduino/waste_bin/waste_bin.ino`를 열고 UNO 보드를 선택합니다.

- 사용 라이브러리: `SoftwareSerial`, `WiFiEsp`, `MsTimer2`
- 스케치 폴더의 `network_config.example.h`를 같은 폴더에 `network_config.h`로 복사한 뒤 Wi-Fi SSID·비밀번호와 Raspberry Pi 주소를 입력합니다. 이 로컬 설정은 Git에서 제외됩니다. `port`는 서버에서 사용한 TCP 포트로 맞춥니다.
- ESP-01 AT 펌웨어와 통신 속도 `38400bps` 확인
- `EMPTY_DISTANCE`, `FULL_DISTANCE`를 통 크기에 맞게 보정
- 센서와 LED는 [pinmap.md](pinmap.md)에 따라 연결

### 9-6. STM32

STM32CubeIDE에서 저장소 루트의 기존 프로젝트를 가져옵니다. `.project`에 기록된 프로젝트 이름은 **`waste-bin`**입니다.

| 항목 | 설정·연결 |
|---|---|
| HC-06 UART | USART1, 9600bps, 8N1, 수신 인터럽트 |
| HC-06 TX → STM32 RX | PA10 / D2 |
| HC-06 RX ← STM32 TX | PA9 / D8 |
| 디버그 UART | USART2, 115200bps |
| LCD I2C | I2C1 100 kHz, SCL PB8 (D15) / SDA PB9 (D14), 7비트 0x27 (HAL 0x4E) |
| Matrix DATA / CLK / LATCH | PA7 / PA6 / PB6 |
| 부저 | PA0 / TIM2_CH1 |

ARM GCC와 Newlib가 설치되어 있으면 저장소 루트에서 빌드합니다.

```bash
make clean
make
tests/mock_console.sh
```

보드에 올릴 파일은 `build/waste-bin.elf`입니다. CubeIDE에서는 이 저장소의 프로젝트를 가져와 빌드합니다. `waste-bin.ioc`를 재생성한 경우 생성된 파일과 수동 보완 코드를 비교한 뒤 적용합니다. CubeMX 재생성은 별도로 확인해야 합니다.

LCD 초기화와 출력은 10월 원본을 복구한 부분입니다. I²C1 MSP, USART1 IRQ와 UART 수신 큐, 빌드 및 모의 테스트는 이번 복구에서 보완했습니다. HAL I²C 파일의 출처와 라이선스는 [ST STM32F4 HAL v1.8.5](https://github.com/STMicroelectronics/stm32f4xx-hal-driver/tree/v1.8.5)에서 확인할 수 있습니다.

## 10. 트러블슈팅 경험

### 도트매트릭스 미점등과 배선 진단

**증상:** 코드를 업로드했지만 도트매트릭스가 켜지지 않았습니다. 74HC595 두 개를 거치는 회로여서 문제 위치를 바로 찾기 어려웠습니다.

**진단:** 발표자료에서는 GPIO 내부 저항을 Pull-up·Pull-down으로 바꿔 두 번 읽는 진단을 사용했습니다. 두 값이 모두 HIGH 또는 모두 LOW이면 해당 상태로, 풀 저항에 따라 값이 달라지면 OPEN 후보로 판단했습니다. 현재 `dot_map.c`에도 `DM_ReadPinState()` 진단 코드가 포함되어 있습니다.

**원인과 조치:** 느슨하게 꽂힌 배선이 OPEN으로 판정되어, 해당 배선을 다시 꽂아 문제를 해결했습니다.

이 방법은 해당 실습 회로에서 부유 입력을 찾는 보조 진단입니다. 저항값이나 접촉 상태를 정밀 측정하거나 모든 단선을 확정하는 검사는 아닙니다.

| 현상 | 확인 방법 | 해결 |
|---|---|---|
| 배선 후 도트매트릭스가 꺼져 있었습니다. | `DM_ReadPinState()`에서 풀업·풀다운을 바꿔 읽어 OPEN 후보 핀을 찾았습니다. | 헐거운 배선을 다시 꽂은 뒤 점등을 확인했습니다. |

### 실행 환경 점검

| 증상 | 확인할 항목 |
|---|---|
| TCP 포트 사용 중 | `ss -ltnp`로 5000번 포트를 점유한 기존 서버 확인 |
| `/dev/rfcomm0` 없음 | Bluetooth 페어링·RFCOMM 바인딩 확인 |
| STM32에 요청이 전달되지 않음 | 서버 로그, HC-06 연결, USART1 9600bps 및 RX/TX 배선 확인 |
| 웹 경로 화면이 없음 | `route_view.py` 실행 여부, `output_dir`와 PHP의 `route/` 경로 일치 여부 확인 |
| 경로 파일 저장 실패 | 실행 계정의 출력 폴더 쓰기 권한 확인 |
| DB 접속·쿼리 오류 | DB 계정·비밀번호·권한, 필요한 테이블 및 컬럼 확인 |

## 11. 시연 확인 순서

### 실제 시연 사진

**적재량 측정과 현장 표시**  
같은 측정 노드에서 적재량 23%·50%·90%를 LCD에 표시하고, 상태에 따라 초록·노랑·빨강 LED를 켰습니다.

<img src="docs/images/fill-level-23.jpg" alt="적재량 23%가 표시된 LCD와 초록 LED가 켜진 쓰레기통 모형" width="215">
<img src="docs/images/fill-level-50.jpg" alt="적재량 50%가 표시된 LCD와 노랑 LED가 켜진 쓰레기통 모형" width="215">
<img src="docs/images/fill-level-90.jpg" alt="적재량 90%가 표시된 LCD와 빨강 LED가 켜진 쓰레기통 모형" width="215">

**OpenCV 수거 경로 표시**  
A 91%·B 0%·C 92%가 측정된 시연에서 수거 대상 A와 C를 골라 실제 모형의 웹캠 영상에 A → C 경로를 표시했습니다.

<img src="docs/images/route-demo.jpg" alt="실제 모형의 웹캠 영상 위에 OpenCV로 표시한 A → C 수거 경로" width="560">

**웹 관제와 모형 연동**  
대시보드에서 각 통의 적재량과 경로 화면을 함께 표시했습니다. 아래 장면에서는 A의 적재량이 89%로 표시됩니다.

<img src="docs/images/dashboard-demo.jpg" alt="A 89%가 표시된 웹 대시보드와 실제 모형의 웹캠 영상" width="560">

사진과 화면은 팀 발표자료 6·7·9페이지에서 발췌했습니다.

1. Raspberry Pi에서 DB, 웹, RFCOMM과 TCP 서버를 준비합니다.
2. Arduino와 STM32를 켜고 Wi-Fi 및 Bluetooth 통신을 확인합니다.
3. 센서와 물체 사이 거리를 바꾸어 LED·관리자 웹·LCD의 값 변화를 확인합니다.
4. 75%를 초과하는 통을 만들어 Matrix 알림과 경로 대상 선정을 확인합니다.
5. 사용자 웹에서 수거를 요청하고 LCD·Matrix·부저 알림을 확인합니다.
6. 기준 적재량보다 20%p 이상 낮은 상태가 두 번 들어오도록 하여 수거 이력을 확인합니다.
7. 카메라 영상의 경로와 관리자 웹의 방문 순서 표시를 확인합니다.

## 12. 고찰 및 향후 개선

- 통 3개와 설정된 모형 도로를 대상으로 경로를 비교합니다.
- 사용자 수거 요청은 현장 알림으로 전달하며, 경로 대상은 현재 적재량으로 선정합니다.
- 현재 C·PHP·Python에서 사용하는 세 테이블의 [재현용 초기화 SQL](raspberry/sql/init.sql)과 [LCD1602 원본 구현](Core/Src/lcd1602.c)을 포함했습니다. 발표자료에 기재된 추가 테이블(`bins`, `data_quality_log`)과 이상값 검사 트리거의 배포 파일은 별도 확인이 필요합니다. 전체 실물 재현에는 실제 보드·배선·DB·네트워크 환경이 필요합니다.
- 팀 발표자료 및 시연 영상 원본은 별도로 보관합니다.
- 센서 측정값부터 서버·DB·현장 출력까지 전체 데이터 흐름을 단계별로 확인하는 것이 중요했습니다. 도트매트릭스 미점등도 소프트웨어만 수정하기보다 GPIO 상태와 배선을 함께 확인해야 원인을 좁힐 수 있었습니다.
- 현재 시연은 적재량별 표시와 수거 경로 연동을 확인한 것이며, 반복 시험에 따른 오류율·전송 지연·복구 시간의 정량적 기록은 없습니다. 향후 같은 조건에서 통신 장애를 주입하고 로그로 복구 시간을 측정하겠습니다.
- 임베디드·산업 자동화 업무에서는 장치별 인터페이스와 장애 진단 절차를 먼저 정리하고, 센서·통신·관제 간 통합 시험에 활용하겠습니다.
- 향후 확장 대상으로 다중 차량 배차, 수거 기록 기반 만재 예측, 수거 요청 우선순위 반영을 고려할 수 있습니다.

이 문서는 저장소 코드와 팀 발표자료를 대조해 정리했습니다. 실행 절차는 해당 코드 구성을 기준으로 하며, 다른 환경에서 재현하려면 실제 배선·DB·네트워크 설정을 함께 준비해야 합니다.
