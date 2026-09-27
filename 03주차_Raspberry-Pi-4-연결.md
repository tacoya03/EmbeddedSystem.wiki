# Raspberry Pi 4 OS 설치와 원격개발 환경

# 0. 실습 목표
1. **설치 준비** : microSD 용량과 지워질 대상 확인<br>
2. **OS 기록** : 장치, OS, 계정, 네트워크, SSH 설정 적용<br>
3. **첫 로그인** : IP를 찾고 **실제 사용자 이름**으로 SSH 접속<br>
4. **주소 고정** : 유선 IP 설정 후 새 주소로 재접속<br>
5. **핫스팟 전환 + 원격개발** : 노트북 핫스팟 연결, VS Code Remote-SSH, GitHub 업로드<br>

---
# 1. Raspberry Pi 4 OS 설치

## 1-1. 아래 사이트에서 라즈베리 파이 이미저 설치
```
https://www.raspberrypi.com/software/
```

## 1-2. 요약 정리
항목 | 설정 내용
-- | --
장치 | Raspberry Pi 4
운영체제 | Raspberry Pi OS 64-bit
저장소 | microSD 카드
호스트 이름 | Ta-RasberryPi-4
지역화 | Seoul (South Korea)
시간대 | Asia/Seoul
키보드/언어 코드 | kr
사용자 이름 | sungmin
Wi-Fi 정보 | 입력하지 않음
SSH | 활성화
SSH 인증 방식 | 비밀번호 인증
Raspberry Pi Connect | 활성화

## 1-3. 진행사진

<img width="1500" height="700" alt="스크린샷 2026-09-26 144925" src="https://github.com/user-attachments/assets/a7c4b105-475d-459d-a6fd-95038414905a" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 193843" src="https://github.com/user-attachments/assets/a39d9aef-605d-4374-af28-3014b4cf99cf" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 193851" src="https://github.com/user-attachments/assets/e23f75b4-8ad4-4fc0-a3bd-5621ee05bbc0" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 193856" src="https://github.com/user-attachments/assets/35018a5b-609f-4237-9259-704e1d9829a6" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 193902" src="https://github.com/user-attachments/assets/ee4b405d-9d3a-4f45-a282-d1b164af7ced" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 193911" src="https://github.com/user-attachments/assets/785f3cd4-d413-4c7b-9700-529d2429e151" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 193916" src="https://github.com/user-attachments/assets/7eb5426a-59d5-4c13-8802-ba196aebcde0" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 193944" src="https://github.com/user-attachments/assets/1b33bbae-7d96-4555-8066-5026435f8aec" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 194440" src="https://github.com/user-attachments/assets/e53ddffc-31e0-45d2-beab-144a32eb174c" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 194558" src="https://github.com/user-attachments/assets/45dd05de-e2fd-4f77-8763-72d131d4656c" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 195301" src="https://github.com/user-attachments/assets/0a474019-9c8d-4e63-b3e7-c5f36dc9d3bb" />

<br><br>
<img width="1500" height="700" alt="스크린샷 2026-09-26 200144" src="https://github.com/user-attachments/assets/3c8e4c31-3651-4c12-be53-bdd7e39af74f" />

---

# 2. SSH로 Raspberry Pi 4 접속
## 2-1. 노트북에서 IP 주소찾기
### ipconfig
<img width="1500" alt="스크린샷 2026-09-26 200533" src="https://github.com/user-attachments/assets/3d8d9a1f-95c7-4413-b211-b94bc9827085" />

### ping -4 Ta-RaspberryPi-4
<img width="1500" alt="스크린샷 2026-09-26 200847" src="https://github.com/user-attachments/assets/dca99c2f-ce9c-42dd-8065-e2f66469600f" />

### arp -a
<img width="1500" alt="스크린샷 2026-09-26 201016" src="https://github.com/user-attachments/assets/b7ca6170-7654-4dda-9b63-482fe9b50a44" />

## 2-2. SSh 접속 및 로그인 화면
```
ssh sungmin@172.20.10.11
```
```
whoami
```
<img width="1200" alt="스크린샷 2026-09-26 203111" src="https://github.com/user-attachments/assets/75907b4a-9538-4a15-8753-d036b13abe94" />

### 하단에 "sungmin" 사용자명 뜨는 것 확인

## 2-3. IP고정
```
ip -br -4 address
```
<img width="1200" alt="스크린샷 2026-09-26 220011" src="https://github.com/user-attachments/assets/3ee73e6a-b033-467e-ab5a-74ce1db20f59" />

### wlan0에 뜨는 것 확인

---
# 3. 핫스팟 전환
## 3-1. 네트워크 설정
### 네트워크 대역 "2.4GHz" 설정"
<img width="1200" alt="스크린샷 2026-09-27 100751" src="https://github.com/user-attachments/assets/6830c269-4763-4b55-8096-886a9a97286f" />

## 3-2. 휴대폰 핫스팟 -> 노트북 핫스팟 변경
### 인터페이스 상태 확인
```
nmcli device status
```

### 노트북 핫스팟 보이는지 확인
```
sudo nmcli device wifi list ifname wlan0
```

### 목록에 내 노트북 SSID가 있으면 연결
```
sudo nmcli --ask device wifi connect "LAPTOP0341" ifname wlan0
```

### 번외1) 본인은 위 방식대로 되지 않아 암호를 미리 저장하고 시작
```
sudo nmcli connection modify "LAPTOP0341" wifi-sec.key-mgmt wpa-psk wifi-sec.psk "암호"
```

### 번외2) 자동 연결 우선순위 부여
```
sudo nmcli connection modify "LAPTOP0341" connection.autoconnect yes connection.autoconnect-priority 10
```

### 번외3) 재부팅 후 연결된 것 확인
```
sudo reboot
```
<img width="1200" alt="스크린샷 2026-09-26 230336" src="https://github.com/user-attachments/assets/d5b6166c-4cc9-48a0-9f42-fe4a5df7e916" />

## 3-3. 변경완료
```
ip -4 address show wlan0
```

<img width="1200" alt="스크린샷 2026-09-26 225843" src="https://github.com/user-attachments/assets/3312b7f5-1126-46d5-b00b-c2984ac2be07" />

### 172.20.10.11/28 -> 192.168.137.73/24 

---
# 4. VS Code Remote-SSH 연결
## 4-1. Remote-SSH 설치
<img width="1200" alt="스크린샷 2026-09-26 230457" src="https://github.com/user-attachments/assets/033bb73a-9091-4161-9e92-d0b1d384b3d4" />

## 4-2. Ctrl+Shift+P에서 Remote-SSH: Connect to Host... 선택
<img width="1200" alt="스크린샷 2026-09-26 230733" src="https://github.com/user-attachments/assets/5382aab9-bb8e-41ba-b14b-2a50d11f938d" />

## 4-3. sungmin@<확인한 wlan0 IP> 입력, 운영체제를 물으면 Linux 선택

## 4-4. 연결 상태를 확인하고 /home/sungmin 폴더를 연다.
<img width="1200" alt="스크린샷 2026-09-26 232917" src="https://github.com/user-attachments/assets/2acb87d3-4655-433e-9524-c18bc7112303" />

## 4-5. 폴더 생성
```
mkdir -p ~/projects/week02
```

## 4-6. 원격 파일 저장과 Python 실행 확인
### remote_check.py 만들기
```
import platform
import socket
from pathlib import Path

print("host:", socket.gethostname())
print("os:", platform.system())
print("cpu:", platform.machine())
print("file:", Path(__file__).resolve())
```
<img width="1200" alt="스크린샷 2026-09-26 233227" src="https://github.com/user-attachments/assets/b24756c6-27e9-4450-9270-89d1045d85b8" />

### 실행
```
python3 remote_check.py
```

## 4-7. 폴더에 파일 생성
### capture_demo/remote_check.py
```
import platform
import socket
from pathlib import Path

print("host:", socket.gethostname())
print("os:", platform.system())
print("cpu:", platform.machine())
print("file:", Path(__file__).resolve())
```

<img width="1200" alt="스크린샷 2026-09-26 233545" src="https://github.com/user-attachments/assets/8f8ecb59-cf6e-4252-9b8d-487d924fabe0" />

### 실행
```
cd ~/projects/week02/capture_demo
python3 remote_check.py
```

## 4-8. system_info.py 실행
```
import platform
import socket
from datetime import datetime

print("호스트:", socket.gethostname())
print("운영체제:", platform.system())
print("CPU:", platform.machine())
print("시간:", datetime.now().isoformat(timespec="seconds"))
```

<img width="1200" alt="스크린샷 2026-09-26 235305" src="https://github.com/user-attachments/assets/4ca3eaa2-1f12-44b1-bfdd-e1c25f2ab2f6" />

### 실행
```
python3 system_info.py
```

## 4-9. 가상환경에서 원격 실행 확인
```
cd ~/projects/week02
python3 -m venv .venv
source .venv/bin/activate
python remote_check.py
```
<img width="1200" alt="스크린샷 2026-09-26 235939" src="https://github.com/user-attachments/assets/46f2aa9c-ada7-47f8-addc-c6a5d8ae3519" />

---
# 5. Git 커밋
## 5-1. 저장소 초기화
```
git init
```
```
git branch -M main
```

## 5-2. 작성자 설정: 커밋에 남길 이름표
```
git config user.name "본인 이름"
```
```
git config user.email "본인 이메일"
```
<img width="1200" alt="스크린샷 2026-09-27 001233" src="https://github.com/user-attachments/assets/ccc2babb-5e78-4b58-aebc-a966ae0b6004" />


## 5-3. 원격 저장소 origin 연결
```
cd ~/projects/week02
```
```
git remote add origin https://github.com/본인계정/week02.git
```
```
git remote -v
```
<img width="1200" alt="스크린샷 2026-09-27 001723" src="https://github.com/user-attachments/assets/64f38129-d32a-4988-bdf5-743bb1ebb338" />

## 5-4. 브라우저를 이용한 GitHub 인증
```
sudo apt install gh
```
```
gh auth login
```
```
gh auth status
```
<img width="1200" alt="스크린샷 2026-09-27 002219" src="https://github.com/user-attachments/assets/891becaf-27d6-492e-a9b8-a23c0c0e7653" />

### 문항
단계 | 내용
-- | --
1 | Pi에서 로그인 절차 시작
2 | GitHub.com → HTTPS 선택 → Git 인증 연동 Yes → 웹 브라우저 로그인 선택
3 | 터미널에 표시된 **코드(Code)**를 노트북 브라우저에 입력
4 | 권한 확인 후 승인

<img width="1200" alt="스크린샷 2026-09-27 002650" src="https://github.com/user-attachments/assets/a9b175ef-ef00-4378-84fe-e58b9b0336c2" />

## 5-5. Commit
```
git status
```
```
git commit -m "Add week 2 remote check"
```
```
git log -1 --oneline
```

## 5-6. 업로드와 결과 확인
```
git push -u origin main
```
```
git rev-parse HEAD
```
```
git ls-remote origin refs/heads/main
```

## 5-7. 결과

<img width="1200" alt="스크린샷 2026-09-27 005100" src="https://github.com/user-attachments/assets/b2b9c0cc-2085-4ac5-a74e-05e6b3849240" />
