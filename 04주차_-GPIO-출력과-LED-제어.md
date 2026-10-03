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

https://github.com/user-attachments/assets/dcad4d0c-9336-4433-b78b-bf35c1a88f34


## 5. g

### g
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





