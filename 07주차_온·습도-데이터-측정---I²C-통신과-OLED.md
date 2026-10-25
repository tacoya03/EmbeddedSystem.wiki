# [1] 온·습도 데이터 측정

## 센서 데이터의 흐름
<img width="1200" alt="스크린샷 2026-10-23 220153" src="https://github.com/user-attachments/assets/bc9b1556-c065-4ac6-9c88-ddc8107f38ec" />

## 아날로그 센서와 디지털 센서
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/e18000ee-95e2-4d56-9163-272803e30250" />

---
# 실습

# 0. 준비
## 0-1. 준비
| 준비물 | 비고 |
|--------|------|
| Raspberry Pi 4 | 실습 코드는 Raspberry Pi에서 실행 |
| 온·습도 센서 | DHT22 (p.17 `adafruit_dht.DHT22`) — 모듈 핀 VCC · DATA · GND |
| 브레드보드 · 점퍼선 | 점퍼선 3개 (VCC · DATA · GND) — 센서 핀이 수(M) 핀이면 Pi 직접 연결은 암-암(F-F), 브레드보드 경유는 암-수(F-M) |
| 가상환경 · DHT 라이브러리 | `python3 -m venv .venv` → `pip install adafruit-circuitpython-dht` — GPIO 의존성 오류 시 `sudo apt install libgpiod2` |

## 0-2. 회로 연결


## 0-3. 연결 사진


---
# 1. 가상환경과 DHT 라이브러리
> 가상환경에 DHT 라이브러리를 설치합니다.

## 코드
```
$ sudo apt install -y swig python3-dev liblgpio-dev   # lgpio 빌드에 필요한 시스템 패키지 설치

$ cd ~/embedded/week07                      # 실습 폴더로 이동
$ python3 -m venv .venv                     # 실습용 가상환경 생성
$ source .venv/bin/activate                 # 현재 터미널에서 활성화
$ pip install adafruit-circuitpython-dht    # DHT 드라이버 설치 (의존성 자동 설치)

# 설치 확인: "import OK"가 출력되면 성공
$ python -c "import board, adafruit_dht; print('import OK')"
```

## 실습
사진

---
# 2. DHT22 단일 측정 코드
> DHT22에서 온도와 습도를 한 번 읽습니다.

## 코드 - dht_once.py 
```
import board            # Raspberry Pi의 핀 이름 제공
import adafruit_dht     # DHT 센서 드라이버
sensor = adafruit_dht.DHT22(        # 사용할 센서 모델 지정
    board.D17, use_pulseio=False    # BCM 17번, 비트뱅 방식
)
temperature = sensor.temperature    # 온도(섭씨) 읽기
humidity = sensor.humidity          # 상대습도(%RH) 읽기
print(f"온도: {temperature:.1f} ℃")  # 소수 첫째 자리로 표시
print(f"습도: {humidity:.1f} %RH")   # 값과 단위를 함께 출력
sensor.exit()                       # 정상 실행 경로의 센서 자원 정리
```

## 실습
사진


---
# 3. 2초 간격 10회 측정 코드
> 2초 간격으로 열 번 측정해 변화를 관찰합니다.

## 코드 - dht_repeat.py
```
import time                         # 측정 사이 대기
from datetime import datetime       # 측정 시각 기록
import board                        # 보드 핀 이름
import adafruit_dht                 # DHT 센서 드라이버
sensor = adafruit_dht.DHT22(        # 사용할 센서 모델 지정
    board.D17, use_pulseio=False    # BCM 17번, 비트뱅 방식
)
for count in range(1, 11):                        # 1부터 10까지 총 10회
    temperature = sensor.temperature              # 온도 읽기
    humidity = sensor.humidity                    # 습도 읽기
    now = datetime.now().strftime("%H:%M:%S")     # 시:분:초
    print(f"{count:02d} {now} | "                 # 순번을 01~10으로 표시
          f"{temperature:.1f} ℃ | "               # 소수 첫째 자리 온도
          f"{humidity:.1f} %RH")                  # 습도와 단위
    time.sleep(2.0)                               # 처리 후 2초 기다리고 다음 측정
```

## 실습
사진


---
# 4. 검증 코드 — 실패는 재시도, 비정상 값은 제외
> 실패는 재시도하고 비정상 값은 저장하지 않습니다.

## 코드 - dht_check.py
```
import board
import adafruit_dht

sensor = adafruit_dht.DHT22(board.D17)    # 센서 종류(DHT11/DHT22)와 핀은 실제 배선에 맞게 수정

success = failure = 0                    # 누적 집계 시 반복문 밖에서 초기화
try:                                    # 한 번 측정하고 유효성 검사
    t = sensor.temperature               # 온도(℃)
    h = sensor.humidity                  # 상대습도(%RH)
    if t is None or h is None:           # 값이 없는지 먼저 검사
        raise ValueError("값 없음")       # 검증 실패로 분류
    if not (-40 <= t <= 80 and 0 <= h <= 100):   # 범위 검사
        raise ValueError("범위 초과")
    success += 1                         # 모든 검사를 통과한 경우만 성공 집계
    print(f"정상 | {t:.1f} ℃ | {h:.1f} %RH")      # 정상 값 출력
except RuntimeError as error:            # 센서 읽기 오류 처리
    failure += 1                         # 실패 횟수 증가
    print(f"재시도 | {error}")            # 메시지 출력만 수행
except ValueError as error:              # None 또는 범위 검사 실패
    failure += 1
    print(f"제외 | {error}")              # 정상 값으로 사용하지 않음

sensor.exit()                            # 센서 백그라운드 프로세스 정리
```

## 실습
사진


---
# [2] I²C 통신과 OLED


---
# 실습

## I²C활성화와 도구 설치
> 운영체제에서 I²C를 활성화하고 도구를 설치합니다.

## 코드
```
$ sudo raspi-config          # Raspberry Pi 설정 도구 실행

# 아래 세 줄은 터미널 명령이 아니라 메뉴 선택 순서
Interface Options
  → I2C
  → Enable

$ sudo apt update            # 패키지 목록 갱신
$ sudo apt install i2c-tools # I²C 탐색 도구 설치
$ ls /dev/i2c-*              # 운영체제가 제공하는 I²C 버스 확인
```

## OLED 라이브러리 설치
> 가상환경에 OLED 라이브러리를 설치합니다.

```
# $는 프롬프트 표시이며 명령에 포함하지 않음
$ python3 -m venv .venv                          # 실습용 가상환경 생성
$ source .venv/bin/activate                      # 현재 터미널에서 활성화
$ pip install adafruit-blinka                    # Raspberry Pi용 API 계층
$ pip install adafruit-circuitpython-ssd1306     # OLED 드라이버
$ pip install pillow                             # 이미지·글꼴 처리를 위한 확장 도구
```

# 0. 준비
## 0-1. 준비
| 준비물 | 비고 |
|--------|------|
| Raspberry Pi | I²C 활성화 (`sudo raspi-config` → Interface Options → I2C → Enable) · `sudo apt install i2c-tools` |
| SSD1306 I²C OLED | 0.96인치 128×64 — 핀 VCC · GND · SCL · SDA |
| DHT22 | ① 실습의 온·습도 센서 — DATA는 GPIO17 |
| 점퍼선 | 7개 (OLED 4 + DHT22 3) — 모듈 핀이 수(M) 핀이면 Pi 직접 연결은 암-암(F-F), 브레드보드 경유는 암-수(F-M) |
| OLED 라이브러리 | `adafruit-blinka` · `adafruit-circuitpython-ssd1306` · `pillow` — ①(5주차) 가상환경을 이어서 사용 가능, 새 가상환경이면 DHT 라이브러리도 설치 |
| `font5x8.bin` | `text()`용 기본 글꼴 — 실행 폴더에 준비 · https://github.com/adafruit/Adafruit_CircuitPython_framebuf/blob/main/examples/font5x8.bin |

## 0-2. 회로 연결


## 0-3. 연결 사진


---
# 1. I²C 버스와 OLED 초기화
> I²C 버스와 OLED 객체를 초기화합니다

## 코드 - oled_init.py
```
import board                    # 보드의 SCL·SDA 핀 이름
import busio                    # I²C 버스 인터페이스
import adafruit_ssd1306         # OLED 드라이버
i2c = busio.I2C(board.SCL, board.SDA)        # 클록·데이터 핀 연결
display = adafruit_ssd1306.SSD1306_I2C(      # OLED 객체 생성
    128, 64, i2c, addr=0x3C                  # 가로·세로 픽셀 수, 버스, 주소
)
display.fill(0)                 # 메모리의 모든 픽셀을 0으로 지움
display.show()                  # 버퍼 내용을 실제 OLED로 전송
```

---
# 2. 문자 출력
> 문자를 그린 뒤 show()로 실제 화면에 반영합니다.

## 코드 - oled_text.py
```
# 먼저 I²C와 display를 초기화하고 글꼴 파일을 준비
display.fill(0)                                  # 이전 화면의 픽셀을 버퍼에서 지움
display.text("Embedded System", 0, 0, 1)         # 첫 줄: 좌상단
display.text("I2C OLED",       0, 16, 1)         # 둘째 줄: y=16
display.text("Hello!",         0, 32, 1)         # 셋째 줄: y=32
display.show()                                   # 세 줄을 그린 버퍼를 한 번에 전송
```

---
# 3. 측정값 표시 — 항목명과 단위
> 측정값은 항목명과 단위를 함께 표시합니다.

## 코드 - oled_values.py
```
temperature = 25.4    # 화면 배치를 시험할 가상 온도
humidity = 61.2       # 화면 배치를 시험할 가상 습도
display.fill(0)                                       # 이전 화면 지우기
display.text("Temperature", 0, 0, 1)                  # 온도 항목명
display.text(f"{temperature:.1f} C", 0, 16, 1)        # 온도와 단위
display.text("Humidity", 0, 34, 1)                    # 습도 항목명
display.text(f"{humidity:.1f} %RH", 0, 50, 1)         # 습도와 단위
display.show()                                        # 완성한 화면 전송
```

---
# 4. 통합 코드 1 — 초기화
> 센서와 OLED를 각각 초기화합니다.

## 코드 - oled_dht.py
```
import time                     # 반복 측정 사이 대기
import board                    # GPIO·I²C 핀 이름
import busio                    # I²C 버스 객체
import adafruit_dht             # 5주차 DHT 드라이버 필요
import adafruit_ssd1306         # OLED 드라이버
sensor = adafruit_dht.DHT22(            # DHT22 입력 객체
    board.D17, use_pulseio=False        # DATA는 BCM GPIO17
)
i2c = busio.I2C(board.SCL, board.SDA)   # OLED용 I²C 버스
display = adafruit_ssd1306.SSD1306_I2C( # OLED 출력 객체
    128, 64, i2c, addr=0x3C             # 실제 해상도·주소와 일치
)
# 다음 장의 반복 코드를 같은 파일에서 이 아래에 연결
```

---
# 5. 통합 코드 2 — 측정 · 검증 · 표시 반복
> 측정·검증·표시를 반복하고 오류도 화면에 남깁니다.

## 코드 - oled_dht.py
```
try:                                            # 바깥 try: 반복 종료 시 finally로 이동
    while True:                                 # 측정·검증·표시 반복
        try:                                    # 안쪽 try: 한 회차의 오류 처리
            t = sensor.temperature              # 온도 읽기
            h = sensor.humidity                 # 습도 읽기
            if t is None or h is None:          # 값 없음 검사
                raise ValueError("No value")
            if not (-40 <= t <= 80 and 0 <= h <= 100):   # 범위 검사
                raise ValueError("Out of range")
            display.fill(0)                              # 정상 화면 준비
            display.text(f"T: {t:.1f} C", 0, 8, 1)       # 온도 표시
            display.text(f"H: {h:.1f} %RH", 0, 32, 1)    # 습도 표시
        except (RuntimeError, ValueError) as error:      # 두 예외 처리
            display.fill(0)                              # 이전 정상 값을 지움
            display.text("Sensor Error", 0, 8, 1)        # 오류 안내
            display.text(str(error)[:20], 0, 32, 1)      # 앞 20자
        display.show()                          # 정상·오류 중 준비한 화면 전송
        time.sleep(2.0)                         # 2초 대기 뒤 다음 회차
finally:                                        # Ctrl+C 등으로 반복 종료 시 실행
    display.fill(0); display.show(); sensor.exit()   # 화면 지우기·센서 정리
```




