# ㅊㅇ


---
# Python 실습

## 1. 실습 폴더와 환경 확인

### 1-1. 실습 폴더 생성
```
mkdir -p ~/embedded/week03
cd ~/embedded/week03
```

### 1-2. Python 버전 확인
```
python3 --version
```

### 1-3. gpiozero 라이브러리
```
python3 -c "import gpiozero; print(gpiozero.__version__)"
```

---
## 2. 단일점등

### 2-1. LED 2초 켜기
```
from gpiozero import LED
from time import sleep

led = LED(17)        # BCM GPIO17
led.on()
sleep(2)
led.off()
led.close()
```

### 2-2. 실습 영상
- 2초간 불 켜짐

https://github.com/user-attachments/assets/559200cc-a384-4928-9ca4-0f4dc777280f


## 3. 안전 종료

### 예외가 발생해도 LED가 꺼지도록 finally 사용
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


## 4. 반복 점멸

### 4-1. for 반복문으로 점멸 횟수와 주기 제어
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

### 4-2. 실습 영상
- 1.0초 ON + 1.0초 OFF<br>
-> 동일한 점멸을 5회 반복

https://github.com/user-attachments/assets/dcad4d0c-9336-4433-b78b-bf35c1a88f34


## 5. gpiozero

### 5-1. gpiozero의 blank()는 비동기 점멸을 간결하게 표현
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

### 5-2. 실습 영상
- 프로그램을 종료하지 않고 이벤트를 기다린다

https://github.com/user-attachments/assets/993632e3-7c01-4c66-ab1e-924b55860d67


## 6. PWM

### 6-1. PWMLED의 value는 0.0 ~ 1.0 사이의 듀티비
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

### 6-2. 실습 영상
- 단계적으로 밝아짐
   - 0.0 = 항상 LOW
   - 0.5 = 50% 듀티비
   - 1.0 = 항상 HIGH
- 밝아짐과 어두워짐을 반복

https://github.com/user-attachments/assets/2b4f7c35-5110-489e-aea9-eebb8bb8411d


## 7. 상태 패턴

### 7-1. 상태 이름과 점멸 패턴을 함수로 분리하면 재사용 쉬움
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

### 7-2. 실습 영상
- OK
   - 느린 점멸
- warning
   - 빠른 점멸
- error
   - 3번 빠르게 점멸

https://github.com/user-attachments/assets/470c173d-69e3-4f14-aaab-bf64f3c9e0da
