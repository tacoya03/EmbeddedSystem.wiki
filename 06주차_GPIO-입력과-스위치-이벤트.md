# GPIO 입력과 스위치 이벤트

## 엑티브 로우를 쓰는 이유
입력 핀에는 기본 상태가 꼭 필요합니다.<br>
그 기본값을 HIGH로 두고(풀업) 버튼으로 GND에 연결해 LOW로 만드는 방식이 배선이 쉽고, 안전하고, 업계 표준이라서 씁니다.<br>
거꾸로 읽히는 불편은 gpiozero가 대신 처리해 줍니다.

## 버튼 입력의 흐름
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/2839a020-a6b1-4ea2-a835-f0ce33f3bcb4" />

## 4핀 푸시버튼 구조
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/c41b3e6a-1ba2-4072-b786-f0002f12d496" />

---
# 0. 준비
## 0-1. 준비물
- Raspberry Pi 4
- 브레드보드
- 푸시버튼 (4핀 택트 스위치)
- 330Ω 저항
- LED (5mm, 빨강 권장)
- 암-수(F-M) 점퍼선 (4개)

## 0-2. 회로 연결
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/c0ac3205-8057-4fd9-9440-df057725047f" />

## 0-3. 연결 사진
<img width="1200" alt="image" src="https://github.com/user-attachments/assets/de1ac4a7-3310-49f1-9def-768e49521460" />

## 0-4. 참고할 부분
- 버튼이 **중앙 홈(트렌치)을 가로질러** 배치
- LED 긴 다리(+)는 저항 쪽, 짧은 다리(−)는 GND 쪽

---
# 1. wait_press
> 버튼이 눌릴 때까지 기다린다

## 코드
```
from gpiozero import Button  # 버튼 입력 클래스

button = Button(17)          # BCM 17번, 내부 풀업 사용
print("버튼을 누르세요.")      # 사용자 안내
button.wait_for_press()      # 눌림 상태가 될 때까지 대기
print("버튼이 눌렸습니다.")    # 대기 종료 후 실행
button.close()               # 사용한 GPIO 자원 반환
```

## 실습
https://github.com/user-attachments/assets/bb684fe3-519e-4d8a-8554-199d5e7fa898

---
# 2. poll_button
> 폴링은 현재 버튼 상태를 일정한 간격으로 반복 확인한다.

## 코드
```
from gpiozero import Button  # 버튼 입력 클래스
from time import sleep       # 반복 사이의 대기 함수

button = Button(17)          # BCM 17번, 내부 풀업 사용
try:                         # 실행 후에는 finally에서 자원 정리
    while True:              # 버튼 상태를 계속 확인
        if button.is_pressed:    # 누르면 True(전압은 LOW)
            print("PRESSED")     # 누르는 동안 반복 출력
        else:                    # 버튼을 떼고 있는 상태
            print("RELEASED")
        sleep(0.1)           # 0.1초 대기 후 다시 확인
finally:                     # Ctrl+C 등으로 벗어나도 정리
    button.close()           # GPIO 자원 반환
```

## 실습
https://github.com/user-attachments/assets/b021b2e1-fef1-4694-98a9-d06284ccf31b

---
# 3. event_button

## 3-1. 코드
> 이벤트 방식은 버튼을 누른 순간 등록된 함수를 실행한다.
```
from gpiozero import Button  # 버튼 입력 클래스
from signal import pause     # 메인 실행 흐름 대기

button = Button(17)          # BCM 17번, 내부 풀업 사용

def pressed():               # 눌림 이벤트에서 실행할 함수
    print("버튼을 눌렀습니다.")

# 함수 자체를 등록: pressed()처럼 호출하지 않음
button.when_pressed = pressed

try:
    pause()                  # 프로그램을 유지하며 이벤트 처리
finally:                     # Ctrl+C 등으로 종료할 때 정리
    button.close()           # GPIO 자원 반환
```

## 3-1. 실습
https://github.com/user-attachments/assets/76e2fe3e-1b4a-44ca-a343-3f6c4641ebfc

## 3-2. 코드
> 눌림과 해제 이벤트를 서로 다른 함수에 연결한다.
```
from gpiozero import Button  # 버튼 입력 클래스
from signal import pause     # 메인 실행 흐름 대기

button = Button(17)          # BCM 17번, 내부 풀업 사용

def pressed():               # 누름 시작: HIGH에서 LOW로 변화
    print("PRESSED")

def released():              # 해제: LOW에서 HIGH로 변화
    print("RELEASED")

button.when_pressed = pressed    # 눌림 콜백 등록
button.when_released = released  # 해제 콜백 등록

try:
    pause()                  # 프로그램을 유지하며 이벤트 처리
finally:                     # 종료 시 자원 정리
    button.close()           # GPIO 자원 반환
```

## 3-2. 실습
https://github.com/user-attachments/assets/3b671581-d898-4915-903e-bacb0410d297

---
# 4. button_led
> 버튼을 누르는 동안 LED가 켜지도록 메서드를 직접 연결한다.

## 코드
```
from gpiozero import Button, LED  # 입력·출력 클래스
from signal import pause          # 메인 실행 흐름 대기

button = Button(17)               # BCM 17번 버튼, 내부 풀업
led = LED(18)                     # BCM 18번 LED 출력(초기 OFF)

button.when_pressed = led.on      # 누르면 켜기
button.when_released = led.off    # 떼면 끄기
# led.on과 led.off는 괄호 없이 메서드 자체를 등록

try:
    pause()                       # 프로그램을 유지하며 이벤트 처리
finally:                          # 종료 시 LED를 끄고 자원 정리
    led.off()                     # LED 끄기
    button.close()                # 입력 GPIO 자원 반환
    led.close()                   # 출력 GPIO 자원 반환
```

## 실습
https://github.com/user-attachments/assets/3758e364-79cc-4ddd-ac6c-ee3492947a7f

---
# 5. toggle_led
> 버튼을 누를 때마다 LED 상태를 반대로 바꿀 수 있다.

## 코드
```
from gpiozero import Button, LED  # 입력·출력 클래스
from signal import pause          # 메인 실행 흐름 대기

# BCM 17번, 내부 풀업, 디바운스 시간 0.1초
button = Button(17, bounce_time=0.1)
led = LED(18)                     # BCM 18번 LED 출력(초기 OFF)

def toggle_led():                 # 눌릴 때마다 호출할 함수
    led.toggle()                  # 켜짐과 꺼짐을 서로 바꿈
    state = "ON" if led.is_lit else "OFF"  # 현재 상태
    print(f"LED={state}")         # 변경된 상태 출력

button.when_pressed = toggle_led  # 눌림 콜백 등록

try:
    pause()                       # 프로그램을 유지하며 이벤트 처리
finally:                          # 종료 시 자원 정리
    led.off()                     # LED 끄기
    button.close()                # 입력 GPIO 자원 반환
    led.close()                   # 출력 GPIO 자원 반환
```

## 실습
https://github.com/user-attachments/assets/db7ea626-0b52-416a-9d04-061afc14c9fc

---
# 6. count_press
> `bounce_time`은 짧은 접점 흔들림을 하나의 입력으로 정리한다.

## 코드
```
from gpiozero import Button  # 버튼 입력 클래스
from signal import pause     # 메인 실행 흐름 대기

button = Button(             # 입력 객체 생성
    17,                      # BCM GPIO17 사용
    pull_up=True,            # 내부 풀업: 누르면 LOW
    bounce_time=0.1          # 디바운스 시간 0.1초
)
count = 0                    # 눌림 횟수의 초기값

def count_press():           # 눌림 이벤트 처리
    global count             # 함수 밖의 count를 수정
    count += 1               # 콜백이 호출될 때 1 증가
    print(f"count={count}")  # 누적 횟수 출력

button.when_pressed = count_press  # 콜백 등록

try:
    pause()                  # 프로그램을 유지하며 이벤트 처리
finally:                     # 종료 시 자원 정리
    button.close()           # GPIO 자원 반환
```

## 실습

https://github.com/user-attachments/assets/a3769d31-626f-481b-b727-f6080320b2ab

---
# 7. hold_button
> 짧게 누르기와 길게 누르기를 서로 다른 명령으로 사용할 수 있다.

## 코드
```
from gpiozero import Button  # 버튼 입력 클래스
from signal import pause     # 메인 실행 흐름 대기

button = Button(             # 내부 풀업을 사용하는 입력
    17,                      # BCM GPIO17 사용
    bounce_time=0.1,         # 디바운스 시간 0.1초
    hold_time=2.0            # 2초 유지하면 held 이벤트
)

def pressed():               # 누름 시작에 호출(길게 눌러도 실행)
    print("짧게 누름")        # 이 문구는 짧은 누름 판정이 아님

def held():                  # 2초 유지 후 추가 호출(기본 1회)
    print("2초 이상 누름")

button.when_pressed = pressed  # 누름 시작 콜백
button.when_held = held        # 길게 유지 콜백

try:
    pause()                  # 프로그램을 유지하며 이벤트 처리
finally:                     # 종료 시 자원 정리
    button.close()           # GPIO 자원 반환
```

## 실습
https://github.com/user-attachments/assets/8e5c574d-5169-4448-9c70-0d09af5ccd4c















