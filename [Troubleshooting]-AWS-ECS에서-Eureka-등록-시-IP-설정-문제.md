
### 🧩 문제 상황

- **현상**: API Gateway가 Eureka Registry에 등록된 서비스를 찾지 못함.
- **에러 로그**: Eureka가 등록한 서비스의 IP가 `169.254.x.x`로 나타남.
  - 해당 IP는 **ECS 컨테이너가 등록한 주소**로, Gateway가 이를 통해 호출 시 실패.

### 🧪 원인 분석

- `169.254.x.x`는 **링크 로컬 IP 주소** 범위 (IPv4에서 `169.254.0.0/16`)에 해당.
- ECS의 네트워크 모드가 기본값인 `awsvpc`일 경우, AWS가 관리하는 ENI(Elastic Network Interface)를 통해 IP를 자동 할당.
- 컨테이너는 이 ENI에 의해 **링크 로컬 주소를 인식하고 Eureka에 등록**함.
- 하지만 Gateway 등 외부 서비스는 해당 링크 로컬 주소에 접근할 수 없기 때문에 서비스 검색 실패.

### 🔧 해결 방법

1. **Eureka 인스턴스 등록 시 사용할 IP를 명시적으로 설정**
2. **AWS ECS 환경에서는 `InetAddress.getLocalHost()`로 private IP 획득 가능**
3. **`EurekaInstanceConfigBean` 커스터마이징하여 IP 수동 주입**

```java
@Configuration
@Profile("aws")
@Slf4j
public class AwsEcsConfig {

    @Bean
    public EurekaInstanceConfigBean eurekaInstanceConfigBean(InetUtils inetUtils) {
        EurekaInstanceConfigBean config = new EurekaInstanceConfigBean(inetUtils);
        try {
            String ip = InetAddress.getLocalHost().getHostAddress();
            log.info("ECS Task Container Private IP Address = {}", ip);
            config.setIpAddress(ip);
            config.setPreferIpAddress(true);
        } catch (UnknownHostException e) {
            log.error("Failed to resolve host IP", e);
        }
        return config;
    }
}
```

### ✅ 결과

- `application-aws.yml`에서 해당 프로파일 활성화 시, 컨테이너의 Private IP가 Eureka에 정상적으로 등록됨.
- Gateway가 Eureka로부터 올바른 IP를 수신하여 정상적으로 마이크로서비스 호출 가능.
