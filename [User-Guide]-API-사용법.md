# API 사용법

(API 명세서)[https://www.notion.so/teamsparta/API-1cb2dc3ef5148100b76ef808e8e6e4e3?pvs=4]를 참고하여 API를 사용하면 되겠습니다.

기본적인 API 사용하기 위해선 Chrome, Microsoft Edge 등 기본 브라우저만 있어도 되지만, 인증 정보 및 요청 바디와 응답 바디를 추가하려면 PostMan 프로그램을 사용하는 것을 권장드립니다. PostMan을 설치하였다는 것을 가정하여 PostMan으로 API 사용하는 방법은 다음과 같습니다.

1. PostMan를 연 다음, 메서드 선택과 API를 입력합니다.
![image](https://github.com/user-attachments/assets/e61e194f-d3a8-45a9-8c95-a58a93198e6b)

2. 요청 Body가 필요한 경우 Body를 누르고 raw를 눌러 API 명세서에 나와있는 요청 Body 예시를 참고하여 JSON 형태로 입력합니다.
![image](https://github.com/user-attachments/assets/7739f3e1-c52f-4ad6-9ddd-8bd771374519)

3. 인증 정보가 필요한 API 경우 Authorization을 누른 다음 Bearer Token 형식에 Token 값을 입력합니다.
![image](https://github.com/user-attachments/assets/0403f738-5661-4eba-81bd-22c70e96dcf2)

4. Send버튼을 눌러 밑의 결과를 확인합니다. 200또는 201이 아닌 경우 호출이 실패된 경우입니다. 이는 아래 호출 실패 문서를 참고하시면 됩니다.
![image](https://github.com/user-attachments/assets/285dcedd-956d-4f95-a052-be28aab4247d)

# API 호출 실패 코드

- 401: API 호출시 사용자 인증이 안 되는 경우입니다. 로그인 이후 인증된 값을 Authorization에 반영하여 다시 시도해주십시오
- 404: 잘못된 API가 호출되는 경우입니다. 다시한번 API 입력을 확인하십시오.
- 500: 프로그램 내부 오류입니다. 이는 프로젝트 담당자에게 연락을 주십시오.
