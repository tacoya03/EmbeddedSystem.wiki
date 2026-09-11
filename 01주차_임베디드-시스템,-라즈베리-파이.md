# 1. 임베디드 시스템
### Embedded System = Embedded(내장된) + System(시스템)
> "더 큰 기기 안에 박혀서, 여러 부품이 함께 하나의 기능을 수행하는 컴퓨터 체계"

- 핵심: 컴퓨터가 주인공이 아니라 **기기의 일부로 숨어 있다**
- 예시: 세탁기 제어 보드, 자동차 ECU, 스마트워치, 공유기, 산업장비 컨트롤러

<br>

# 2. 임베디드 컴퓨터
<img width="1500" height="550" alt="image" src="https://github.com/user-attachments/assets/4bda045d-d300-49cd-b793-9b607f838ac0" />


<br>

# 3. 소프트웨어
- **Raspberry Pi OS**: 데비안 기반의 공식 리눅스 배포판
- Ubuntu 등 다른 리눅스도 설치할 수 있어요.
- 주로 쓰는 언어: **Python**(가장 많이 씀), C/C++
- 대표 라이브러리: GPIO 제어(gpiozero), 카메라(picamera2), 영상처리(**OpenCV**)

<br>

# 4. 범용 컴퓨터 전용 컴퓨터
<img width="1500" height="550" alt="image" src="https://github.com/user-attachments/assets/ff6193dd-df22-45c3-be54-4f4d51138648" />

<br>

# 5. Arduino(MCU) vs Raspberry Pi(SBC)
<img width="1500" height="550" alt="image" src="https://github.com/user-attachments/assets/763f71ac-0bb0-4259-aa89-074a24801c86" />

<br>

# 6. Raspberry Pi
## 6-1. 라즈베리 파이란?
**신용카드만 한 크기의 저렴한 단일 보드 컴퓨터(SBC, Single Board Computer)**
- 기판 하나에 CPU, 메모리, 그래픽, USB, 네트워크가 모두 들어 있다.
- 모니터, 키보드, 마우스를 연결하면 **리눅스가 도는 작은 PC**로 쓸 수 있다.
- **GPIO 핀**이 있어서 센서, LED, 모터 같은 전자부품을 직접 제어할 수 있다.

<img width="1500" height="700" alt="image" src="https://github.com/user-attachments/assets/359289c2-bdfe-4def-b04d-93b813c9e702" />

<br>

## 6-2. Raspberry Pi가 특별한 이유
Raspberry Pi는 **범용성과 전용성을 연결**합니다.

- Linux · Python · 파일 · 네트워크를 갖춘 **작은 범용 컴퓨터**
- GPIO · I2C · SPI · UART로 **센서와 액추에이터를 직접 연결**
- 개발 중에는 PC처럼 쓰고, **완성 후 특정 기능에 전용**할 수 있음

<br>

## 6-3. SoC와 microSD가 중심입니다

- **SoC**는 CPU · GPU · 메모리 제어기 등 주요 기능을 **한 칩에 통합**합니다.
- **RAM**은 실행 중인 프로그램과 데이터를 보관합니다. (전원이 꺼지면 사라짐)
- **microSD**에는 **운영체제 · 프로그램 · 로그 · 측정 데이터**가 저장됩니다.
- ⚠️ **기록 중 전원을 끄면 파일 시스템과 데이터가 손상**될 수 있습니다.

<br>

# 7. OS 비교
<img width="1500" height="300" alt="image" src="https://github.com/user-attachments/assets/ea83e598-23c0-467c-b47f-9b083019455d" />

<br>

# 8. Raspberry Pi 설치
<img width="1500" height="200" alt="image" src="https://github.com/user-attachments/assets/1ad78393-a1f6-43f2-bd6e-ae555f5be552" />

<br>

# 9. Raspberry Pi 부팅 과정
<img width="1500" height="400" alt="image" src="https://github.com/user-attachments/assets/d22db22d-7e97-49e4-93f3-edcf63183d9b" />

<br>

# 10. GPIO 
### GPIO는 General Purpose Input/Output의 약자
> MCU(마이크로컨트롤러)가 외부 장치와 신호를 주고받는 핀

## 10-1. 규칙 안전 절차
<img width="1500" height="600" alt="image" src="https://github.com/user-attachments/assets/721be998-9b23-4486-9199-61eecdf4c7a6" />

<br>

## 10-2. 회로 연결 전 여섯 가지 안전 원칙

| # | 원칙 |
|---|------|
| 1 | GPIO 신호 전압은 **3.3V**이며 5V를 직접 입력하지 않습니다 |
| 2 | LED에는 **220~330Ω** 정도의 전류 제한 저항을 사용합니다 |
| 3 | 모터·릴레이처럼 **큰 전류가 필요한 장치는 드라이버**를 사용합니다 |
| 4 | 배선을 바꾸기 전 **전원을 끄고** 핀 번호와 **공유 GND**를 확인합니다 |
| 5 | 보드는 **가장자리를 잡고** GPIO 핀과 커넥터에 힘을 가하지 않습니다 |
| 6 | microSD **기록 중 전원을 제거하지 않고** 종료 후 전원을 분리합니다 |

---

# 실습

# 1. 기본 시스템 정보를 터미널에서 확인
```
# 장치 이름과 IP 주소
hostname
hostname -I

# 운영체제와 커널
cat /etc/os-release
uname -a

# CPU, 메모리, 저장공간
lscpu
free -h
df -h

# 날짜와 시간
timedatectl status

# Python
python3 --version
```

## 실습 결과
Raspberry Pi 미보유로 인한 실습 불가

<br>

# 2. 첫 Python 프로그램으로 실행환경 확인
```
# hello.py
from datetime import datetime
import platform
import socket

print("Hello, Raspberry Pi!")
print("Host:", socket.gethostname())
print("Python:", platform.python_version())
print("Time:", datetime.now())
```

<br>

```
# 실행
python3 hello.py

# 예상 결과
Hello, Raspberry Pi!
Host: raspberrypi
Python: 3.x.x
Time: 2026-...
```

## 실습 결과
<img width="792" height="326" alt="image" src="https://github.com/user-attachments/assets/1d763e08-0c4f-4313-8ee5-3e2e478beee0" />


<br>

# 3. 업데이트 및 안전한 종료
```bash
# 패키지 목록 갱신과 업그레이드
sudo apt update
sudo apt upgrade

# Raspberry Pi 설정
sudo raspi-config

# 재부팅
sudo reboot

# 안전한 종료
sudo shutdown -h now
# 또는
sudo poweroff

# 활동 LED가 멈춘 뒤 전원 분리
```

## 실습 결과
Raspberry Pi 미보유로 인한 실습 불가
