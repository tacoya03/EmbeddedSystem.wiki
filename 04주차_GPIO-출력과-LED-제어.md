# 전자회로 지식
## 1. KCL(키르히호프 전류법칙)
- ΣI(in) = ΣI(out)
- 부호를 정해서 쓰면 ΣI = 0 (들어오는 전류는 +, 나가는 전류는 −)
- 교차점에 들어온 전류는 나가는 전류의 합과 같

## 2. 옴의 법칙
- 전압, 전류, 저항 사이의 관계를 나타내는 가장 기본적인 법칙

### 2-1. 공식
- V = I × R
- I = V / R
- R = V / I

## 3. 저항(Resistance)
- 물체에 전압을 걸었을 때, 전류가 얼마나 흐르기 어려운지를 나타내는 값

### 3-1. 저항을 달아도 타는 이
저항이 감당할 수 있는 정격전력(W)보다 더 많은 전력이 걸렸기 때문

## 4. KVL(키르히호프 전압법칙)
- 닫힌 회로(루프)를 한 바퀴 돌았을 때 전압의 합이 0이라는 법칙

### 4-1. 공식
- ΣV = 0 (루프 한 바퀴의 전압 상승과 강하를 부호를 붙여 더하면 0)
- 같은 말로, 전원이 올려 준 전압의 합 = 부품들에서 떨어진 전압의 합

---
# LED 실습

## 1. 회로

### 1-1. 40핀 헤더
<img width="1200" alt="스크린샷 2026-10-04 005022" src="https://github.com/user-attachments/assets/b510f1e7-9ddc-403f-aba9-cdc51a030edb" />

### 1-2. 순서
- 안전한 전류 경로는 GPIO17 → 저항 → LED → GND이다.
```
 ①                    ③           ④          ⑤               ②
GPIO17 ────────────[ 330Ω ]──────▶|──────────────────── GND
(물리 핀 11)                    애노드      캐소드          (물리 핀 6)
                               (긴 다리)  (짧은 다리)
```

### 1-3. 연결
<img width="1200" alt="스크린샷 2026-10-04 004616" src="https://github.com/user-attachments/assets/905fee7a-69d5-4458-9001-d8972e98c155" />

<img width="1200" alt="회로 연결" src="https://github.com/user-attachments/assets/0a943f81-1506-4d01-a31d-1ea84473c1e5" />


## 2. 실습 폴더와 환경 확인

### 2-1. 실습 폴더 생성
```
mkdir -p ~/embedded/week03
cd ~/embedded/week03
```

### 2-2. Python 버전 확인
```
python3 --version
```

### 2-3. gpiozero 라이브러리
```
python3 -c "import gpiozero; print(gpiozero.__version__)"
```

---
## 3. 단일점등

### 3-1. LED 2초 켜기
```
from gpiozero import LED
from time import sleep

led = LED(17)        # BCM GPIO17
led.on()
sleep(2)
led.off()
led.close()
```

### 3-2. 실습 영상
- 2초간 불 켜짐

https://github.com/user-attachments/assets/559200cc-a384-4928-9ca4-0f4dc777280f


## 4. 안전 종료

### 4-1. 예외가 발생해도 LED가 꺼지도록 finally 사용
```
from gpiozero import LED
from time import sleep

led = LED(17)
try:
    led.on()
    sleep(2)
finally:
    led.off()
    led.close()
```


## 5. 반복 점멸

### 5-1. for 반복문으로 점멸 횟수와 주기 제어
```
from gpiozero import LED
from time import sleep

led = LED(17)
try:
    for count in range(5):
        led.on()
        sleep(1.0)
        led.off()
        sleep(1.0)
        print(count + 1)
finally:
    led.close()
```

### 5-2. 실습 영상
- 1.0초 ON + 1.0초 OFF<br>
-> 동일한 점멸을 5회 반복

https://github.com/user-attachments/assets/dcad4d0c-9336-4433-b78b-bf35c1a88f34


## 6. gpiozero

### 6-1. gpiozero의 blank()는 비동기 점멸을 간결하게 표현
```
from gpiozero import LED
from signal import pause

led = LED(17)
led.blink(
    on_time=0.2,
    off_time=0.8
)

try:
    pause()
finally:
    led.close()
```

### 6-2. 실습 영상
- 프로그램을 종료하지 않고 이벤트를 기다린다

https://github.com/user-attachments/assets/993632e3-7c01-4c66-ab1e-924b55860d67


## 7. PWM

### 7-1. PWMLED의 value는 0.0 ~ 1.0 사이의 듀티비
```
from gpiozero import PWMLED
from time import sleep

led = PWMLED(17)
try:
    for value in [0.0, 0.25, 0.5, 0.75, 1.0]:
        led.value = value
        print(f"duty={value:.2f}")
        sleep(2)

    led.pulse(fade_in_time=1, fade_out_time=1)
    sleep(6)
finally:
    led.close()
```

### 7-2. 실습 영상
- 단계적으로 밝아짐
   - 0.0 = 항상 LOW
   - 0.5 = 50% 듀티비
   - 1.0 = 항상 HIGH
- 밝아짐과 어두워짐을 반복

https://github.com/user-attachments/assets/2b4f7c35-5110-489e-aea9-eebb8bb8411d


## 8. 상태 패턴

### 8-1. 상태 이름과 점멸 패턴을 함수로 분리하면 재사용 쉬움
```
from gpiozero import LED
from time import sleep

led = LED(17)

def show_ok():                 # 정상: 느린 점멸, 장시간 확인하기 편한 패턴
    led.blink(1.0, 1.0)

def show_warning():            # 경고: 빠른 점멸, 주의가 필요한 상태
    led.blink(0.2, 0.2)

def show_error():              # 오류: 세 번 점멸 후 긴 휴지
    led.off()
    for _ in range(3):
        led.on();  sleep(0.1)
        led.off(); sleep(0.1)
    sleep(1.5)
```

### 8-2. 실습 영상
- OK
   - 느린 점멸
- warning
   - 빠른 점멸
- error
   - 3번 빠르게 점멸

https://github.com/user-attachments/assets/470c173d-69e3-4f14-aaab-bf64f3c9e0da
