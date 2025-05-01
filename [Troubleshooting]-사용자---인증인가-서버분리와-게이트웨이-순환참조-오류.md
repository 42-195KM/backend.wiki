
해당 오류는 Spring이 애플리케이션 컨텍스트를 초기화하는 과정에서 `FeignClient` 빈 생성 전에 `GatewayFilter`가 먼저 주입을 요구하면서 서로 참조하는 구조가 되어 발생했습니다.

---

### ⚠️ 문제 원인

- `FeignClient`는 내부적으로 `RestTemplate` 또는 `WebClient` 기반의 HTTP 통신을 사용합니다.
- 반면 **Spring Cloud Gateway**는 `WebFlux` 기반의 **Reactive Context**에서 작동합니다.
- 이에 따라 **Gateway → Filter → FeignClient → Gateway** 순으로 **빈 순환 참조(Circular Dependency)**가 발생했습니다.

---

### ✅ 해결 방법

#### 👉 `FeignClient` 대신 `WebClient` 사용

- `WebClient`는 **Reactive 환경에 적합**하며, 순환 참조 문제 없이 통신 가능
- 비동기 방식으로 Auth-Service에 토큰 검증 요청 수행
- `Mono` 기반으로 체이닝 가능

#### 💡 적용 코드

```java
if (isAllowedPath(path, method)) {
	return chain.filter(exchange);
}

String token = exchange.getRequest().getHeaders().getFirst("Authorization");

return webClientBuilder.build()
	.post()
	.uri("lb://auth-service/api/v1/auth/validate-token")
	.bodyValue(TokenRequestDto.builder()
		.token(token)
		.build()
	)
	.retrieve()
	.bodyToMono(ValidateTokenResponseDto.class)
	.flatMap(response -> {
		log.info("검증 성공 - userId: {}, userName: {}, role: {}",
			response.getData().getUserId(),
			response.getData().getUserName(),
			response.getData().getRole()
		);

		ServerWebExchange mutatedExchange = exchange.mutate()
			.request(exchange.getRequest().mutate()
				.header("X-User-Id", response.getData().getUserId())
				.header("X-User-Name", response.getData().getUserName())
				.header("X-User-Role", response.getData().getRole())
				.build())
			.build();

		log.info("Mutated Exchange Headers: {}", mutatedExchange.getRequest().getHeaders());

		return chain.filter(mutatedExchange);
	})
	.onErrorResume(e -> {
		log.warn("토큰 검증 실패: {}", e.getMessage());
		exchange.getResponse().setStatusCode(HttpStatus.UNAUTHORIZED);
		return exchange.getResponse().setComplete();
	});
