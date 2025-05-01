# 42-195km 프로젝트 사용하기

## 설치 요구사항

- OS: Microsoft Windows 10/11 (64bit)
- RAM: 권장 16GB 이상
- 저장 공간: 약 2GB 이상의 여유 공간
- 필요 프로그램: Java, Docker, git
- IDE: IntelliJ IDEA Ultimate(권장) / Communitiy Edition

## 설치

1. https://github.com/42-195KM/backend에서 '<> Code' 버튼을 누른 뒤, http 또는 ssh를 누르고 나온 링크를 복사합니다.  
![image](https://github.com/user-attachments/assets/2f4a05cf-d615-4e69-8fc7-f182f575deb1)

2. 설치된 git bash를 clone할 폴더에서 연 다음, ```git clone <복사한 링크>``` 명령어를 입력합니다.

3. 준비된 IDE로 clone된 폴더를 열어서 프로젝트를 초기화합니다.

## 환경 설정

1. clone된 폴더에 ```.env``` 파일을 생성하고 다음 값을 채웁니다:  
```bash
EUREKA_SERVER=http://localhost:19090/eureka/

GATEWAY_SERVER=19091

DB_USER_URL=jdbc:postgresql://localhost:5432/users
DB_USER_USERNAME=[개인 문의]
DB_USER_PASSWORD=[개인 문의]
USER_SERVER=19003

DB_COMPETITION_URL=jdbc:postgresql://localhost:5432/competition
DB_COMPETITION_USERNAME=[개인 문의]
DB_COMPETITION_PASSWORD=[개인 문의]
COMPETITION_SERVER=19006

DB_CREW_URL=jdbc:postgresql://localhost:5432/crew
DB_CREW_USERNAME=[개인 문의]
DB_CREW_PASSWORD=[개인 문의]
CREW_SERVER=19009

DB_CHATBOT_URL=jdbc:postgresql://localhost:5432/chatbot
DB_CHATBOT_USERNAME=[개인 문의]
DB_CHATBOT_PASSWORD=[개인 문의]
CHATBOT_SERVER=19012

DB_ALERT_URL=jdbc:postgresql://localhost:5432/alert
DB_ALERT_USERNAME=[개인 문의]
DB_ALERT_PASSWORD=[개인 문의]
ALERT_SERVER=19015

DB_ACHIEVEMENT_URL=jdbc:postgresql://localhost:5432/achievement
DB_ACHIEVEMENT_USERNAME=[개인 문의]
DB_ACHIEVEMENT_PASSWORD=[개인 문의]
ACHIEVEMENT_SERVER=19018

DB_RUNNING_RECORD_URL=jdbc:postgresql://localhost:5432/runningrecord
DB_RUNNING_RECORD_USERNAME=[개인 문의]
DB_RUNNING_RECORD_PASSWORD=[개인 문의]
RUNNING_RECORD_SERVER=19021

DB_USER_RECAP_URL=jdbc:postgresql://localhost:5432/userrecap
DB_USER_RECAP_USERNAME=[개인 문의]
DB_USER_RECAP_PASSWORD=[개인 문의]
USER_RECAP_SERVER=19024

DB_AUTH_URL=jdbc:postgresql://localhost:5432/auth
DB_AUTH_USERNAME=[개인 문의]
DB_AUTH_PASSWORD=[개인 문의]
AUTH_SERVER=19027

DB_REDIS_HOST=localhost
DB_REDIS_PORT=6379
DB_REDIS_USERNAME=[개인 문의]
DB_REDIS_PASSWORD=[개인 문의]

KAFKA_BOOTSTRAP_SERVERS=localhost:9092

ACTIVE_VAL=local

JWT_ACCESS_EXPIRATION=600000
JWT_REFRESH_EXPIRATION=604800000
JWT_SECRET_KEY=[개인 문의]

ZIPKIN_ENDPOINT=http://localhost:9411/api/v2/spans
```

2. ```.env```에 적인 [개인 문의] 부분은 직접 프로젝트 관계자에게 연락하여 설정해주십시오.

3. clone할 폴더에서 터미널이나 cmd창을 열어 ```docker-compose up -d``` 명령어를 입력하여 docker 컨테이너를 생성합니다.

## 서비스 포트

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
