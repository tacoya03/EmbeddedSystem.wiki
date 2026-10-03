# ㅊㅇ

---
# Python 실습

## 실습 폴더와 환경 확인

### 실습 폴더 생성

```
mkdir -p ~/embedded/week03
cd ~/embedded/week03
```

### Python 버전 확인
```
python3 --version
```

### gpiozero 라이브러리
```
python3 -c "import gpiozero; print(gpiozero.__version__)"
```

---
## LED 2초 켜기
```
from gpiozero import LED
from time import sleep

led = LED(17)        # BCM GPIO17
led.on()
sleep(2)
led.off()
led.close()
```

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






