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
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/9e77c5c7-1c87-484d-b425-50663f633b4b" />


## 0-3. 연결 사진
<img width="1200" alt="11" src="https://github.com/user-attachments/assets/ba134327-8d87-43a5-baa0-748a8ef1bd1b" />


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
<img width="1200" alt="스크린샷 2026-10-25 222326" src="https://github.com/user-attachments/assets/98eee559-0d68-4c07-8a70-1095bac3fd5e" />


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
<img width="1200" alt="스크린샷 2026-10-25 222855" src="https://github.com/user-attachments/assets/ecd91269-690d-4ff0-8aed-45529c2886f6" />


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
<img width="1200" alt="스크린샷 2026-10-25 223754" src="https://github.com/user-attachments/assets/08fc32b8-1586-4817-b109-2b6cb8137d42" />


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





