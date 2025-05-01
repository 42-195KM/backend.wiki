# 42-195km 프로젝트 사용하기

## 설치 요구사항

- OS: Microsoft Windows 10/11 (64bit)
- RAM: 권장 16GB 이상
- 저장 공간: 약 2GB 이상의 여유 공간
- 필요 프로그램: Java, Docker, git
- IDE: IntelliJ IDEA Ultimate(권장) / Communitiy Edition

## Clone 받아서 프로젝트 실행하기

1. https://github.com/42-195KM/backend에서 '<> Code' 버튼을 누른 뒤, http 또는 ssh를 누르고 나온 링크를 복사합니다.  
![image](https://github.com/user-attachments/assets/2f4a05cf-d615-4e69-8fc7-f182f575deb1)

2. 설치된 git bash를 clone할 폴더에서 연 다음, ```git clone <복사한 링크>``` 명령어를 입력합니다.

3. 준비된 IDE로 clone된 폴더를 열어서 프로젝트를 초기화합니다.

4. clone할 폴더에서 터미널을 열어 ```docker-compose up -d``` 명령어를 입력하여 docker 컨테이너를 생성합니다.

### 서비스 포트

각각의 서비스 포트는 다음과 같습니다. 서비스마다 고유 포트를 가지고 있지만, 게이트웨이 포트로 각 서비스의 API에 접근할 수 있습니다.

- Eureka 서버: 19090  
- **게이트웨이: 19091**
- 랭킹 서비스: 19000
- 사용자 서비스: 19003
- 대회 서비스: 19006
- 크루 서비스: 19009
- AI 서비스: 19012
- 알림 서비스: 19015
- 업적 서비스: 19018
- 러닝기록 서비스: 19021
- 이용자 보고서 서비스: 19024
- 인증 서비스: 19027
