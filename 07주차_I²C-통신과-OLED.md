# [2] I²C 통신과 OLED

# I²C 공유 버스
> I²C는 두 신호선을 여러 장치가 공유
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/de3249fa-dba4-41c3-8b59-2e6f0a10aa05" />

---
# UART · I2C · SPI 비교
> 장치 특성에 따라 통신 방식을 선택합니다.

| 방식 | 신호선 | 특징 | 대표 장치 |
|------|--------|------|-----------|
| **UART** | TX · RX | 두 장치 간 비동기 통신 | GPS · 시리얼 콘솔 |
| **I²C** | SDA · SCL | 주소로 여러 장치 구분 | 센서 · RTC · OLED |
| **SPI** | MOSI · MISO · SCLK · CS | 빠르지만 신호선이 많음 | 고속 ADC · LCD |

---
# 신호 타이밍
> SCL이 HIGH일 때 SDA 데이터는 안정되어야 합니다.
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/882a64d8-7749-4c3f-90b6-358c47ed9b47" />

---
# 풀업 저항과 Open-drain
> 풀업 저항이 SDA와 SCL의 기본 HIGH를 만듭니다.

| 항목 | 내용 |
|------|------|
| **Open-drain 동작** | 장치는 주로 선을 LOW로 당겨 통신합니다 |
| **기본 HIGH** | 아무 장치도 LOW로 당기지 않으면 풀업 저항이 HIGH를 만듭니다 |
| **모듈 확인** | OLED 모듈에 풀업 저항이 포함되었는지 회로와 데이터시트를 확인합니다 |

---
# 0. 준비
## 0-1. 준비
| 준비물 | 비고 |
|--------|------|
| Raspberry Pi | I²C 활성화 (`sudo raspi-config` → Interface Options → I2C → Enable) · `sudo apt install i2c-tools` (p.14) |
| SSD1306 I²C OLED | 0.96인치 128×64 (p.12 · p.19) — 핀 VCC · GND · SCL · SDA (p.12) |
| DHT22 | ① 실습의 온·습도 센서 — DATA는 GPIO17 (p.26) |
| 점퍼선 | 7개 (OLED 4 + DHT22 3) — 모듈 핀이 수(M) 핀이면 Pi 직접 연결은 암-암(F-F), 브레드보드 경유는 암-수(F-M) |
| OLED 라이브러리 | `adafruit-blinka` · `adafruit-circuitpython-ssd1306` · `pillow` (p.21) — ①(5주차) 가상환경을 이어서 사용 가능, 새 가상환경이면 DHT 라이브러리도 설치 (p.21 노트) |
| `font5x8.bin` | `text()`용 기본 글꼴 — 실행 폴더에 준비 (p.21) · https://github.com/adafruit/Adafruit_CircuitPython_framebuf/blob/main/examples/font5x8.bin |

## 0-2. 회로 연결
<img width="1200" alt="스크린샷 2026-10-26 003624" src="https://github.com/user-attachments/assets/7aa950c7-67e9-411d-a9b6-ee6b906bc8a5" />


## 0-3. 연결 사진
<img width="1200" alt="2" src="https://github.com/user-attachments/assets/4e282a53-87ba-4144-a433-5fe7d941e1f5" />

---
# 1. I²C활성화와 도구 설치
> 운영체제에서 I²C를 활성화하고 도구를 설치합니다.

## 1-1. Raspberry Pi 설정 도구 실행
```
sudo raspi-config
```
<img width="1200" alt="스크린샷 2026-10-25 234328" src="https://github.com/user-attachments/assets/87aeb1d8-7af0-44f5-b29c-45150420c170" />

## 1-2. Interface Options → I2C
<img width="1200" alt="스크린샷 2026-10-25 234346" src="https://github.com/user-attachments/assets/821c87ef-72df-4e54-ba1f-8f81629cdad6" />

## 1-3. Enable
<img width="1200" alt="스크린샷 2026-10-25 234354" src="https://github.com/user-attachments/assets/58659ae4-d839-4d5c-85dc-af0f46b2d964" />

## 1-4. 패키지 목록 갱신
```
sudo apt update 
```

## 1-5. I²C 탐색 도구 설치
```
sudo apt install i2c-tools
```

## 1-6. 운영체제가 제공하는 I²C 버스 확인
```
ls /dev/i2c-*
```

## 1-7. I²C 버스 1 탐색, -y는 확인 질문 생략. 표시된 주소를 OLED 초기화에 사용
```
i2cdetect -y 1
```
<img width="1200" alt="스크린샷 2026-10-25 235145" src="https://github.com/user-attachments/assets/dd5db043-2849-4aa9-ade0-00d1c796c7d3" />

# 2. OLED 라이브러리 설치
> 가상환경에 OLED 라이브러리를 설치합니다.

```
sudo apt install -y swig python3-dev liblgpio-dev
python3 -m venv .venv
source .venv/bin/activate
pip install adafruit-blinka
pip install adafruit-circuitpython-ssd1306
pip install pillow
```

---
# 3. I²C 버스와 OLED 초기화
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

## 실습
<img width="1200" alt="3" src="https://github.com/user-attachments/assets/9f8c18be-ee88-4e58-8b66-b0c422bb96c4" />


---
# 4. 문자 출력
> 문자를 그린 뒤 show()로 실제 화면에 반영합니다.

## 코드 - oled_text.py
```
# 먼저 I²C와 display를 초기화하고 글꼴 파일을 준비
import board                    # 보드의 SCL·SDA 핀 이름
import busio                    # I²C 버스 인터페이스
import adafruit_ssd1306         # OLED 드라이버
i2c = busio.I2C(board.SCL, board.SDA)        # 클록·데이터 핀 연결
display = adafruit_ssd1306.SSD1306_I2C(      # OLED 객체 생성
    128, 64, i2c, addr=0x3C                  # 가로·세로 픽셀 수, 버스, 주소
)
display.fill(0)                                 # 이전 화면의 픽셀을 버퍼에서 지움
display.text("Embedded System", 0, 0, 1)         # 첫 줄: 좌상단
display.text("I2C OLED",       0, 16, 1)         # 둘째 줄: y=16
display.text("Hello!",         0, 32, 1)         # 셋째 줄: y=32
display.show()                                   # 세 줄을 그린 버퍼를 한 번에 전송
```

## 실습
<img width="1200" alt="4" src="https://github.com/user-attachments/assets/71265d34-64a7-4906-b0a9-3ba620d3d602" />


---
# 5. 측정값 표시 — 항목명과 단위
> 측정값은 항목명과 단위를 함께 표시합니다.

## 코드 - oled_values.py
```
import board                    # 보드의 SCL·SDA 핀 이름
import busio                    # I²C 버스 인터페이스
import adafruit_ssd1306         # OLED 드라이버
i2c = busio.I2C(board.SCL, board.SDA)        # 클록·데이터 핀 연결
display = adafruit_ssd1306.SSD1306_I2C(      # OLED 객체 생성
    128, 64, i2c, addr=0x3C                  # 가로·세로 픽셀 수, 버스, 주소
)
temperature = 25.4    # 화면 배치를 시험할 가상 온도
humidity = 61.2       # 화면 배치를 시험할 가상 습도
display.fill(0)                                       # 이전 화면 지우기
display.text("Temperature", 0, 0, 1)                  # 온도 항목명
display.text(f"{temperature:.1f} C", 0, 16, 1)        # 온도와 단위
display.text("Humidity", 0, 34, 1)                    # 습도 항목명
display.text(f"{humidity:.1f} %RH", 0, 50, 1)         # 습도와 단위
display.show()                                        # 완성한 화면 전송
```

## 실습
<img width="1200" alt="5" src="https://github.com/user-attachments/assets/a157fe71-fccb-4652-b0d4-274b0a202442" />


---
# 6. 통합 코드 — 초기화 / 측정 · 검증 · 표시 반복
> 센서와 OLED를 각각 초기화합니다.
> 측정·검증·표시를 반복하고 오류도 화면에 남깁니다.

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

# 2번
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

## 실습
### ⚠️점퍼 케이블 수량 부족으로, DHT22 연결 못해 실습 보류⚠️
<img width="1200" alt="6" src="https://github.com/user-attachments/assets/0f92887e-1faa-41a0-9c2d-b1b0b15410e9" />
