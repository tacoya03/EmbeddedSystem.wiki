# Raspberry Pi 4 OS 설치와 원격개발 환경

## 0. 실습 목표
1. **설치 준비** : microSD 용량과 지워질 대상 확인<br>
2. **OS 기록** : 장치, OS, 계정, 네트워크, SSH 설정 적용<br>
3. **첫 로그인** : IP를 찾고 **실제 사용자 이름**으로 SSH 접속<br>
4. **주소 고정** : 유선 IP 설정 후 새 주소로 재접속<br>
5. **핫스팟 전환 + 원격개발** : 노트북 핫스팟 연결, VS Code Remote-SSH, GitHub 업로드<br>

---
## 1. Raspberry Pi 4 OS 설치

### 1-1. 아래 사이트에서 라즈베리 파이 이미저 설치
```
https://www.raspberrypi.com/software/
```

### 1-2. 요약 정리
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

### 1-3. 진행사진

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

## 2. SSH로 Raspberry Pi 4 접속
ㅇ

