# Spring Boot Interview Questions & Answers

> A curated list of Spring Boot interview questions covering Fundamentals, Architecture & Lifecycle, Dependency Injection & IoC, Annotations, Configuration & Properties, REST API Development, Exception Handling, Validation, Spring Data JPA & Hibernate, Spring Security, Testing, Microservices & Cloud, Actuator & Monitoring, and Advanced & Scenario-Based Questions — each with a clear explanation and Java code example where applicable.

---

### Table of Contents

<details open>
<summary>
Hide/Show table of contents
</summary>

| No. | Questions |
| --- | --------- |
|     | **Spring Boot Fundamentals** |
| 1 | [What is Spring Boot?](#what-is-spring-boot) |
| 2 | [How is Spring Boot different from the Spring Framework?](#how-is-spring-boot-different-from-the-spring-framework) |
| 3 | [What problems does Spring Boot solve?](#what-problems-does-spring-boot-solve) |
| 4 | [What are the advantages of using Spring Boot?](#what-are-the-advantages-of-using-spring-boot) |
| 5 | [What is the purpose of Spring Boot starters?](#what-is-the-purpose-of-spring-boot-starters) |
| 6 | [What is auto-configuration in Spring Boot?](#what-is-auto-configuration-in-spring-boot) |
| 7 | [How does Spring Boot reduce boilerplate code?](#how-does-spring-boot-reduce-boilerplate-code) |
| 8 | [What is the significance of @SpringBootApplication?](#what-is-the-significance-of-springbootapplication) |
| 9 | [What are the components of @SpringBootApplication?](#what-are-the-components-of-springbootapplication) |
| 10 | [How does Spring Boot handle dependency management?](#how-does-spring-boot-handle-dependency-management) |
| 11 | [What is Spring Initializr?](#what-is-spring-initializr) |
| 12 | [How do you create a Spring Boot project?](#how-do-you-create-a-spring-boot-project) |
| 13 | [What are embedded servers in Spring Boot?](#what-are-embedded-servers-in-spring-boot) |
| 14 | [Which embedded servers are supported by Spring Boot?](#which-embedded-servers-are-supported-by-spring-boot) |
| 15 | [How does Spring Boot application startup work internally?](#how-does-spring-boot-application-startup-work-internally) |
|     | **Spring Boot Architecture & Lifecycle** |
| 16 | [Explain the startup lifecycle of a Spring Boot application](#explain-the-startup-lifecycle-of-a-spring-boot-application) |
| 17 | [What happens when the main() method is executed?](#what-happens-when-the-main-method-is-executed) |
| 18 | [What is SpringApplication.run()?](#what-is-springapplicationrun) |
| 19 | [What is the role of ApplicationContext?](#what-is-the-role-of-applicationcontext) |
| 20 | [What are Spring beans?](#what-are-spring-beans) |
| 21 | [How are beans created in Spring Boot?](#how-are-beans-created-in-spring-boot) |
| 22 | [What is the bean life cycle?](#what-is-the-bean-life-cycle) |
| 23 | [What is the difference between BeanFactory and ApplicationContext?](#what-is-the-difference-between-beanfactory-and-applicationcontext) |
| 24 | [What is component scanning?](#what-is-component-scanning) |
| 25 | [How does Spring Boot discover components?](#how-does-spring-boot-discover-components) |
| 26 | [What are bean scopes in Spring?](#what-are-bean-scopes-in-spring) |
| 27 | [What is singleton scope?](#what-is-singleton-scope) |
| 28 | [What is prototype scope?](#what-is-prototype-scope) |
| 29 | [What is lazy initialization?](#what-is-lazy-initialization) |
| 30 | [How do you customize application startup behavior?](#how-do-you-customize-application-startup-behavior) |
|     | **Dependency Injection & IoC** |
| 31 | [What is Dependency Injection?](#what-is-dependency-injection) |
| 32 | [What is Inversion of Control (IoC)?](#what-is-inversion-of-control-ioc) |
| 33 | [What are the types of Dependency Injection?](#what-are-the-types-of-dependency-injection) |
| 34 | [Constructor Injection vs Setter Injection?](#constructor-injection-vs-setter-injection) |
| 35 | [Why is Constructor Injection preferred?](#why-is-constructor-injection-preferred) |
| 36 | [What is @Autowired?](#what-is-autowired) |
| 37 | [How does @Autowired work internally?](#how-does-autowired-work-internally) |
| 38 | [What happens when multiple beans of the same type exist?](#what-happens-when-multiple-beans-of-the-same-type-exist) |
| 39 | [What is @Qualifier?](#what-is-qualifier) |
| 40 | [What is @Primary?](#what-is-primary) |
| 41 | [What is bean ambiguity and how do you resolve it?](#what-is-bean-ambiguity-and-how-do-you-resolve-it) |
| 42 | [What is field injection?](#what-is-field-injection) |
| 43 | [What are the drawbacks of field injection?](#what-are-the-drawbacks-of-field-injection) |
| 44 | [What is dependency resolution in Spring?](#what-is-dependency-resolution-in-spring) |
| 45 | [How does circular dependency occur?](#how-does-circular-dependency-occur) |
|     | **Spring Boot Annotations** |
| 46 | [What is @SpringBootApplication?](#what-is-springbootapplication-1) |
| 47 | [What is @Configuration?](#what-is-configuration) |
| 48 | [What is @Bean?](#what-is-bean) |
| 49 | [What is @Component?](#what-is-component) |
| 50 | [What is @Service?](#what-is-service) |
| 51 | [What is @Repository?](#what-is-repository) |
| 52 | [What is @Controller?](#what-is-controller) |
| 53 | [What is @RestController?](#what-is-restcontroller) |
| 54 | [What is @Value?](#what-is-value) |
| 55 | [What is @PropertySource?](#what-is-propertysource) |
| 56 | [What is @ConfigurationProperties?](#what-is-configurationproperties) |
| 57 | [What is @Profile?](#what-is-profile) |
| 58 | [What is @Lazy?](#what-is-lazy) |
| 59 | [What is @DependsOn?](#what-is-dependson) |
| 60 | [What is @Order?](#what-is-order) |
| 61 | [What is @PostConstruct?](#what-is-postconstruct) |
| 62 | [What is @PreDestroy?](#what-is-predestroy) |
| 63 | [What is @Conditional?](#what-is-conditional) |
| 64 | [What is @ConditionalOnProperty?](#what-is-conditionalonproperty) |
| 65 | [What is @ConditionalOnMissingBean?](#what-is-conditionalonmissingbean) |
| 66 | [What is @ConditionalOnClass?](#what-is-conditionalonclass) |
| 67 | [What is @Import?](#what-is-import) |
| 68 | [What is @Scope?](#what-is-scope) |
| 69 | [What is @RequestScope / @SessionScope?](#what-is-requestscope--sessionscope) |
| 70 | [What is @EventListener?](#what-is-eventlistener) |
|     | **Configuration & Properties** |
| 71 | [What is application.properties?](#what-is-applicationproperties) |
| 72 | [What is application.yml?](#what-is-applicationyml) |
| 73 | [Properties vs YAML?](#properties-vs-yaml) |
| 74 | [How do you externalize configuration?](#how-do-you-externalize-configuration) |
| 75 | [What is configuration hierarchy in Spring Boot?](#what-is-configuration-hierarchy-in-spring-boot) |
| 76 | [What is @ConfigurationProperties (binding)?](#what-is-configurationproperties-binding) |
| 77 | [How do you validate configuration properties?](#how-do-you-validate-configuration-properties) |
| 78 | [What is relaxed binding?](#what-is-relaxed-binding) |
| 79 | [How do you inject property values?](#how-do-you-inject-property-values) |
| 80 | [What are Spring profiles?](#what-are-spring-profiles) |
| 81 | [How do you create environment-specific configurations?](#how-do-you-create-environment-specific-configurations) |
| 82 | [What is the default profile?](#what-is-the-default-profile) |
| 83 | [How do you activate a profile?](#how-do-you-activate-a-profile) |
| 84 | [What are profile groups?](#what-are-profile-groups) |
| 85 | [What is bootstrap configuration?](#what-is-bootstrap-configuration) |
| 86 | [How do you override properties?](#how-do-you-override-properties) |
| 87 | [What is command-line property override?](#what-is-command-line-property-override) |
| 88 | [How does Spring Boot load configuration files?](#how-does-spring-boot-load-configuration-files) |
| 89 | [What is property source precedence?](#what-is-property-source-precedence) |
| 90 | [How do you encrypt sensitive properties?](#how-do-you-encrypt-sensitive-properties) |
|     | **REST API Development** |
| 91 | [How do you create a REST API in Spring Boot?](#how-do-you-create-a-rest-api-in-spring-boot) |
| 92 | [What is @RestController (REST)?](#what-is-restcontroller-rest) |
| 93 | [What is @RequestMapping?](#what-is-requestmapping) |
| 94 | [What is @GetMapping?](#what-is-getmapping) |
| 95 | [What is @PostMapping?](#what-is-postmapping) |
| 96 | [What is @PutMapping?](#what-is-putmapping) |
| 97 | [What is @DeleteMapping?](#what-is-deletemapping) |
| 98 | [What is @PatchMapping?](#what-is-patchmapping) |
| 99 | [What is @RequestParam?](#what-is-requestparam) |
| 100 | [What is @PathVariable?](#what-is-pathvariable) |
| 101 | [What is @RequestBody?](#what-is-requestbody) |
| 102 | [What is @ResponseBody?](#what-is-responsebody) |
| 103 | [What is content negotiation?](#what-is-content-negotiation) |
| 104 | [What are HTTP status codes?](#what-are-http-status-codes) |
| 105 | [How do you return custom HTTP responses?](#how-do-you-return-custom-http-responses) |
| 106 | [What is ResponseEntity?](#what-is-responseentity) |
| 107 | [How do you handle file uploads?](#how-do-you-handle-file-uploads) |
| 108 | [How do you download files?](#how-do-you-download-files) |
| 109 | [How do you implement pagination?](#how-do-you-implement-pagination) |
| 110 | [How do you implement sorting?](#how-do-you-implement-sorting) |
| 111 | [How do you version REST APIs?](#how-do-you-version-rest-apis) |
| 112 | [What are HATEOAS APIs?](#what-are-hateoas-apis) |
| 113 | [What is idempotency?](#what-is-idempotency) |
| 114 | [How do you design RESTful APIs?](#how-do-you-design-restful-apis) |
| 115 | [What is a DTO?](#what-is-a-dto) |
| 116 | [Why should entities not be exposed directly?](#why-should-entities-not-be-exposed-directly) |
| 117 | [How do you map DTOs?](#how-do-you-map-dtos) |
| 118 | [What is Jackson?](#what-is-jackson) |
| 119 | [How does JSON serialization work?](#how-does-json-serialization-work) |
| 120 | [How do you customize JSON responses?](#how-do-you-customize-json-responses) |
|     | **Exception Handling** |
| 121 | [How do you handle exceptions globally?](#how-do-you-handle-exceptions-globally) |
| 122 | [What is @ControllerAdvice?](#what-is-controlleradvice) |
| 123 | [What is @RestControllerAdvice?](#what-is-restcontrolleradvice) |
| 124 | [What is @ExceptionHandler?](#what-is-exceptionhandler) |
| 125 | [How do you return custom error responses?](#how-do-you-return-custom-error-responses) |
| 126 | [What is the Problem Details API in Spring Boot 3?](#what-is-the-problem-details-api-in-spring-boot-3) |
| 127 | [How do you handle validation exceptions?](#how-do-you-handle-validation-exceptions) |
| 128 | [How do you create custom exceptions?](#how-do-you-create-custom-exceptions) |
| 129 | [Checked vs Unchecked exceptions?](#checked-vs-unchecked-exceptions) |
| 130 | [What is exception translation?](#what-is-exception-translation) |
| 131 | [How do repositories translate SQL exceptions?](#how-do-repositories-translate-sql-exceptions) |
| 132 | [What is ResponseStatusException?](#what-is-responsestatusexception) |
| 133 | [How do you log exceptions?](#how-do-you-log-exceptions) |
| 134 | [How do you avoid exception swallowing?](#how-do-you-avoid-exception-swallowing) |
| 135 | [What are best practices for exception handling?](#what-are-best-practices-for-exception-handling) |
|     | **Validation** |
| 136 | [What is Bean Validation?](#what-is-bean-validation) |
| 137 | [What is Jakarta Validation?](#what-is-jakarta-validation) |
| 138 | [What is @Valid?](#what-is-valid) |
| 139 | [What is @Validated?](#what-is-validated) |
| 140 | [What is @NotNull?](#what-is-notnull) |
| 141 | [What is @NotBlank?](#what-is-notblank) |
| 142 | [What is @NotEmpty?](#what-is-notempty) |
| 143 | [What is @Size?](#what-is-size) |
| 144 | [What is @Pattern?](#what-is-pattern) |
| 145 | [What is @Email?](#what-is-email) |
| 146 | [How do you create custom validators?](#how-do-you-create-custom-validators) |
| 147 | [What are validation groups?](#what-are-validation-groups) |
| 148 | [How do you validate request parameters?](#how-do-you-validate-request-parameters) |
| 149 | [How do you validate path variables?](#how-do-you-validate-path-variables) |
| 150 | [How do you validate nested objects?](#how-do-you-validate-nested-objects) |
|     | **Spring Data JPA & Hibernate** |
| 151 | [What is Spring Data JPA?](#what-is-spring-data-jpa) |
| 152 | [What is Hibernate?](#what-is-hibernate) |
| 153 | [What is ORM?](#what-is-orm) |
| 154 | [What is JpaRepository?](#what-is-jparepository) |
| 155 | [What is CrudRepository?](#what-is-crudrepository) |
| 156 | [What is PagingAndSortingRepository?](#what-is-pagingandsortingrepository) |
| 157 | [What is EntityManager?](#what-is-entitymanager) |
| 158 | [What is Persistence Context?](#what-is-persistence-context) |
| 159 | [What are JPA entity states?](#what-are-jpa-entity-states) |
| 160 | [What is the first-level cache?](#what-is-the-first-level-cache) |
| 161 | [What is the second-level cache?](#what-is-the-second-level-cache) |
| 162 | [What is dirty checking?](#what-is-dirty-checking) |
| 163 | [What is lazy loading?](#what-is-lazy-loading) |
| 164 | [What is eager loading?](#what-is-eager-loading) |
| 165 | [What are N+1 query problems?](#what-are-n1-query-problems) |
| 166 | [How do you solve N+1 issues?](#how-do-you-solve-n1-issues) |
| 167 | [What is @Entity?](#what-is-entity) |
| 168 | [What is @Table?](#what-is-table) |
| 169 | [What is @Id?](#what-is-id) |
| 170 | [What is @GeneratedValue?](#what-is-generatedvalue) |
| 171 | [What are JPA relationships?](#what-are-jpa-relationships) |
| 172 | [Explain One-to-One mapping](#explain-one-to-one-mapping) |
| 173 | [Explain One-to-Many mapping](#explain-one-to-many-mapping) |
| 174 | [Explain Many-to-One mapping](#explain-many-to-one-mapping) |
| 175 | [Explain Many-to-Many mapping](#explain-many-to-many-mapping) |
| 176 | [What is cascade type?](#what-is-cascade-type) |
| 177 | [What is orphan removal?](#what-is-orphan-removal) |
| 178 | [What is JPQL?](#what-is-jpql) |
| 179 | [What is Criteria API?](#what-is-criteria-api) |
| 180 | [What are Specifications?](#what-are-specifications) |
| 181 | [What is QueryDSL?](#what-is-querydsl) |
| 182 | [What is a native query?](#what-is-a-native-query) |
| 183 | [What is optimistic locking?](#what-is-optimistic-locking) |
| 184 | [What is pessimistic locking?](#what-is-pessimistic-locking) |
| 185 | [What is @Version?](#what-is-version) |
| 186 | [What are transactions?](#what-are-transactions) |
| 187 | [What is transaction propagation?](#what-is-transaction-propagation) |
| 188 | [What is transaction isolation?](#what-is-transaction-isolation) |
| 189 | [What is @Transactional?](#what-is-transactional) |
| 190 | [How does transaction management work internally?](#how-does-transaction-management-work-internally) |
|     | **Spring Security** |
| 191 | [What is Spring Security?](#what-is-spring-security) |
| 192 | [How does Spring Security work internally?](#how-does-spring-security-work-internally) |
| 193 | [What is SecurityFilterChain?](#what-is-securityfilterchain) |
| 194 | [What is authentication?](#what-is-authentication) |
| 195 | [What is authorization?](#what-is-authorization) |
| 196 | [What is AuthenticationManager?](#what-is-authenticationmanager) |
| 197 | [What is UserDetailsService?](#what-is-userdetailsservice) |
| 198 | [What is PasswordEncoder?](#what-is-passwordencoder) |
| 199 | [BCrypt vs PBKDF2?](#bcrypt-vs-pbkdf2) |
| 200 | [What is JWT?](#what-is-jwt) |
| 201 | [How do JWT-based authentication systems work?](#how-do-jwt-based-authentication-systems-work) |
| 202 | [What are JWT claims?](#what-are-jwt-claims) |
| 203 | [How do you validate JWT tokens?](#how-do-you-validate-jwt-tokens) |
| 204 | [What is OAuth2?](#what-is-oauth2) |
| 205 | [What is OpenID Connect?](#what-is-openid-connect) |
| 206 | [What is SSO?](#what-is-sso) |
| 207 | [What is Keycloak?](#what-is-keycloak) |
| 208 | [How do you integrate Keycloak with Spring Boot?](#how-do-you-integrate-keycloak-with-spring-boot) |
| 209 | [What is CSRF?](#what-is-csrf) |
| 210 | [What is CORS?](#what-is-cors) |
| 211 | [How do you configure CORS?](#how-do-you-configure-cors) |
| 212 | [What is session management?](#what-is-session-management) |
| 213 | [Stateless vs Stateful authentication?](#stateless-vs-stateful-authentication) |
| 214 | [What are security filters?](#what-are-security-filters) |
| 215 | [What is filter ordering?](#what-is-filter-ordering) |
| 216 | [What is method-level security?](#what-is-method-level-security) |
| 217 | [What is @PreAuthorize?](#what-is-preauthorize) |
| 218 | [What is @PostAuthorize?](#what-is-postauthorize) |
| 219 | [What is RBAC?](#what-is-rbac) |
| 220 | [What is ABAC?](#what-is-abac) |
| 221 | [How do you secure REST APIs?](#how-do-you-secure-rest-apis) |
| 222 | [How do you secure microservices?](#how-do-you-secure-microservices) |
| 223 | [What is token refresh?](#what-is-token-refresh) |
| 224 | [What are security best practices?](#what-are-security-best-practices) |
| 225 | [How do you troubleshoot authentication issues?](#how-do-you-troubleshoot-authentication-issues) |
|     | **Spring Boot Testing** |
| 226 | [What are the different testing types in Spring Boot?](#what-are-the-different-testing-types-in-spring-boot) |
| 227 | [What is unit testing?](#what-is-unit-testing) |
| 228 | [What is integration testing?](#what-is-integration-testing) |
| 229 | [What is end-to-end testing?](#what-is-end-to-end-testing) |
| 230 | [What is @SpringBootTest?](#what-is-springboottest) |
| 231 | [What is @WebMvcTest?](#what-is-webmvctest) |
| 232 | [What is @DataJpaTest?](#what-is-datajpatest) |
| 233 | [What is @MockBean?](#what-is-mockbean) |
| 234 | [What is Mockito?](#what-is-mockito) |
| 235 | [What is @Mock?](#what-is-mock) |
| 236 | [What is @InjectMocks?](#what-is-injectmocks) |
| 237 | [What are Testcontainers?](#what-are-testcontainers) |
| 238 | [Why use Testcontainers?](#why-use-testcontainers) |
| 239 | [How do you test REST APIs?](#how-do-you-test-rest-apis) |
| 240 | [How do you test repositories?](#how-do-you-test-repositories) |
| 241 | [How do you test service layers?](#how-do-you-test-service-layers) |
| 242 | [What is MockMvc?](#what-is-mockmvc) |
| 243 | [What is WebTestClient?](#what-is-webtestclient) |
| 244 | [What is AssertJ?](#what-is-assertj) |
| 245 | [What is JUnit 5?](#what-is-junit-5) |
| 246 | [What are parameterized tests?](#what-are-parameterized-tests) |
| 247 | [What are dynamic tests?](#what-are-dynamic-tests) |
| 248 | [How do you test transactions?](#how-do-you-test-transactions) |
| 249 | [How do you test asynchronous methods?](#how-do-you-test-asynchronous-methods) |
| 250 | [How do you test Kafka consumers?](#how-do-you-test-kafka-consumers) |
| 251 | [How do you test security configurations?](#how-do-you-test-security-configurations) |
| 252 | [What is code coverage?](#what-is-code-coverage) |
| 253 | [What is mutation testing?](#what-is-mutation-testing) |
| 254 | [What are test slices?](#what-are-test-slices) |
| 255 | [What are Spring Boot testing best practices?](#what-are-spring-boot-testing-best-practices) |
|     | **Microservices & Cloud** |
| 256 | [What is a microservice architecture?](#what-is-a-microservice-architecture) |
| 257 | [Spring Boot vs Monolith?](#spring-boot-vs-monolith) |
| 258 | [What is Spring Cloud?](#what-is-spring-cloud) |
| 259 | [What is Service Discovery?](#what-is-service-discovery) |
| 260 | [What is Eureka?](#what-is-eureka) |
| 261 | [What is Consul?](#what-is-consul) |
| 262 | [What is an API Gateway?](#what-is-an-api-gateway) |
| 263 | [What is Spring Cloud Gateway?](#what-is-spring-cloud-gateway) |
| 264 | [What is a circuit breaker?](#what-is-a-circuit-breaker) |
| 265 | [What is Resilience4j?](#what-is-resilience4j) |
| 266 | [What is the retry pattern?](#what-is-the-retry-pattern) |
| 267 | [What is the bulkhead pattern?](#what-is-the-bulkhead-pattern) |
| 268 | [What is rate limiting?](#what-is-rate-limiting) |
| 269 | [What is distributed tracing?](#what-is-distributed-tracing) |
| 270 | [What is centralized logging?](#what-is-centralized-logging) |
| 271 | [What is a configuration server?](#what-is-a-configuration-server) |
| 272 | [What is Config Server?](#what-is-config-server) |
| 273 | [What is OpenFeign?](#what-is-openfeign) |
| 274 | [What is service-to-service communication?](#what-is-service-to-service-communication) |
| 275 | [REST vs gRPC?](#rest-vs-grpc) |
| 276 | [Synchronous vs asynchronous communication?](#synchronous-vs-asynchronous-communication) |
| 277 | [What is the Saga Pattern?](#what-is-the-saga-pattern) |
| 278 | [What is Event-Driven Architecture?](#what-is-event-driven-architecture) |
| 279 | [What is CQRS?](#what-is-cqrs) |
| 280 | [What is Event Sourcing?](#what-is-event-sourcing) |
| 281 | [How do you handle distributed transactions?](#how-do-you-handle-distributed-transactions) |
| 282 | [What is idempotency in microservices?](#what-is-idempotency-in-microservices) |
| 283 | [What is a service mesh?](#what-is-a-service-mesh) |
| 284 | [What is a Kubernetes readiness probe?](#what-is-a-kubernetes-readiness-probe) |
| 285 | [What is a liveness probe?](#what-is-a-liveness-probe) |
| 286 | [What is horizontal scaling?](#what-is-horizontal-scaling) |
| 287 | [What is blue-green deployment?](#what-is-blue-green-deployment) |
| 288 | [What is canary deployment?](#what-is-canary-deployment) |
| 289 | [What are cloud-native applications?](#what-are-cloud-native-applications) |
| 290 | [What are microservice design best practices?](#what-are-microservice-design-best-practices) |
|     | **Spring Boot Actuator & Monitoring** |
| 291 | [What is Spring Boot Actuator?](#what-is-spring-boot-actuator) |
| 292 | [What endpoints are provided by Actuator?](#what-endpoints-are-provided-by-actuator) |
| 293 | [What is the /health endpoint?](#what-is-the-health-endpoint) |
| 294 | [What is the /metrics endpoint?](#what-is-the-metrics-endpoint) |
| 295 | [What is the /info endpoint?](#what-is-the-info-endpoint) |
| 296 | [How do you customize health checks?](#how-do-you-customize-health-checks) |
| 297 | [What is Micrometer?](#what-is-micrometer) |
| 298 | [How does Micrometer work?](#how-does-micrometer-work) |
| 299 | [What is Prometheus integration?](#what-is-prometheus-integration) |
| 300 | [What is Grafana integration?](#what-is-grafana-integration) |
| 301 | [What is distributed tracing (Actuator)?](#what-is-distributed-tracing-actuator) |
| 302 | [What is OpenTelemetry?](#what-is-opentelemetry) |
| 303 | [What is Sleuth?](#what-is-sleuth) |
| 304 | [What is Zipkin?](#what-is-zipkin) |
| 305 | [What is a correlation ID?](#what-is-a-correlation-id) |
| 306 | [How do you implement request tracing?](#how-do-you-implement-request-tracing) |
| 307 | [What is structured logging?](#what-is-structured-logging) |
| 308 | [How do you monitor JVM metrics?](#how-do-you-monitor-jvm-metrics) |
| 309 | [How do you monitor database metrics?](#how-do-you-monitor-database-metrics) |
| 310 | [What are production monitoring best practices?](#what-are-production-monitoring-best-practices) |
|     | **Advanced & Scenario-Based Questions** |
| 311 | [How does Spring Boot auto-configuration work internally?](#how-does-spring-boot-auto-configuration-work-internally) |
| 312 | [What is spring.factories?](#what-is-springfactories) |
| 313 | [What is AutoConfiguration.imports in Spring Boot 3?](#what-is-autoconfigurationimports-in-spring-boot-3) |
| 314 | [How do custom starters work?](#how-do-custom-starters-work) |
| 315 | [How do you create a custom starter?](#how-do-you-create-a-custom-starter) |
| 316 | [What is AOP?](#what-is-aop) |
| 317 | [How does Spring AOP work?](#how-does-spring-aop-work) |
| 318 | [What are proxies in Spring?](#what-are-proxies-in-spring) |
| 319 | [JDK Dynamic Proxy vs CGLIB?](#jdk-dynamic-proxy-vs-cglib) |
| 320 | [What is the self-invocation problem in Spring?](#what-is-the-self-invocation-problem-in-spring) |
| 321 | [Why does @Transactional fail sometimes?](#why-does-transactional-fail-sometimes) |
| 322 | [Why does @Async fail sometimes?](#why-does-async-fail-sometimes) |
| 323 | [How do you implement caching?](#how-do-you-implement-caching) |
| 324 | [What is @Cacheable?](#what-is-cacheable) |
| 325 | [What is @CacheEvict?](#what-is-cacheevict) |
| 326 | [What is Redis caching integration?](#what-is-redis-caching-integration) |
| 327 | [How would you optimize a slow Spring Boot application?](#how-would-you-optimize-a-slow-spring-boot-application) |
| 328 | [How would you troubleshoot high memory usage?](#how-would-you-troubleshoot-high-memory-usage) |
| 329 | [How would you debug bean creation failures?](#how-would-you-debug-bean-creation-failures) |
| 330 | [How would you diagnose startup delays?](#how-would-you-diagnose-startup-delays) |
| 331 | [How would you handle database connection leaks?](#how-would-you-handle-database-connection-leaks) |
| 332 | [How would you troubleshoot deadlocks?](#how-would-you-troubleshoot-deadlocks) |
| 333 | [How would you handle high API latency?](#how-would-you-handle-high-api-latency) |
| 334 | [How would you implement rate limiting?](#how-would-you-implement-rate-limiting) |
| 335 | [How would you secure secrets in production?](#how-would-you-secure-secrets-in-production) |
| 336 | [How would you design a highly available Spring Boot application?](#how-would-you-design-a-highly-available-spring-boot-application) |
| 337 | [How would you implement multi-tenancy?](#how-would-you-implement-multi-tenancy) |
| 338 | [How would you implement audit logging?](#how-would-you-implement-audit-logging) |
| 339 | [How would you migrate from Spring Boot 2.x to 3.x?](#how-would-you-migrate-from-spring-boot-2x-to-3x) |
| 340 | [What Jakarta namespace changes were introduced in Spring Boot 3?](#what-jakarta-namespace-changes-were-introduced-in-spring-boot-3) |
| 341 | [How would you migrate Java 8 applications to Java 17?](#how-would-you-migrate-java-8-applications-to-java-17) |
| 342 | [How would you implement event-driven communication using Kafka?](#how-would-you-implement-event-driven-communication-using-kafka) |
| 343 | [How would you implement distributed caching?](#how-would-you-implement-distributed-caching) |
| 344 | [How would you scale a Spring Boot application to millions of requests?](#how-would-you-scale-a-spring-boot-application-to-millions-of-requests) |
| 345 | [How would you implement zero-downtime deployment?](#how-would-you-implement-zero-downtime-deployment) |
| 346 | [How would you troubleshoot production incidents?](#how-would-you-troubleshoot-production-incidents) |
| 347 | [How would you design a payment processing system?](#how-would-you-design-a-payment-processing-system) |
| 348 | [How would you design an e-commerce backend?](#how-would-you-design-an-e-commerce-backend) |
| 349 | [How would you design an authentication platform?](#how-would-you-design-an-authentication-platform) |
| 350 | [What are the most common FAANG-level Spring Boot interview questions?](#what-are-the-most-common-faang-level-spring-boot-interview-questions) |

</details>

---

## Spring Boot Fundamentals

1. ### What is Spring Boot?

   **Spring Boot** is an opinionated framework built on top of the Spring ecosystem that simplifies application development through **convention-over-configuration** defaults, **auto-configuration**, **embedded servers**, and **production-ready features**. It lets you create stand-alone, production-grade Spring applications that you can "just run" with minimal setup, drastically reducing the boilerplate XML/Java configuration required by traditional Spring projects.

   ```java
   @SpringBootApplication
   public class OrderServiceApplication {
       public static void main(String[] args) {
           SpringApplication.run(OrderServiceApplication.class, args);
       }
   }
   // That's it — embedded Tomcat starts, beans are auto-configured, app is ready.
   ```

   **[⬆ Back to Top](#table-of-contents)**

2. ### How is Spring Boot different from the Spring Framework?

   The core **Spring Framework** provides Dependency Injection, AOP, and flexible configuration, but you must assemble and wire the pieces yourself. **Spring Boot** sits on top and adds:

   | Aspect | Spring Framework | Spring Boot |
   | --- | --- | --- |
   | Configuration | Manual XML/Java config | Auto-configuration based on classpath |
   | Dependencies | Declare each one + version | Starters bundle them, BOM manages versions |
   | Server | Deploy WAR to external Tomcat | Embedded server; run `java -jar` |
   | Setup time | Significant | Minimal — run in minutes |
   | Production features | Add manually | Actuator, health, metrics built-in |

   Spring Boot does not replace Spring — it configures Spring for you.

   **[⬆ Back to Top](#table-of-contents)**

3. ### What problems does Spring Boot solve?

   - **Configuration overload** — eliminates manual XML/Java config via auto-configuration.
   - **Dependency hell** — starters and the BOM manage compatible transitive dependency versions.
   - **Deployment friction** — embedded servers let each service ship as a self-contained JAR.
   - **Slow project bootstrapping** — Spring Initializr generates a ready-to-run skeleton.
   - **Microservice complexity** — production-ready Actuator endpoints, externalized config, and small footprint make it ideal for microservices.

   **[⬆ Back to Top](#table-of-contents)**

4. ### What are the advantages of using Spring Boot?

   - **Rapid development** — auto-configuration and starters remove boilerplate.
   - **Embedded servers** — no external Tomcat/Jetty needed; great for microservices.
   - **Production-ready** — Actuator endpoints, health checks, and metrics out of the box.
   - **Extensive ecosystem** — integrates seamlessly with Spring Cloud, Spring Data, Spring Security.
   - **Convention over configuration** — sensible defaults you can override when needed.
   - **No code generation, no XML** — everything is annotation- and property-driven.

   **[⬆ Back to Top](#table-of-contents)**

5. ### What is the purpose of Spring Boot starters?

   **Starters** are curated dependency descriptors that bundle commonly used libraries for a feature, so you add one dependency instead of listing many. For example, `spring-boot-starter-web` pulls in Spring MVC, an embedded Tomcat, and Jackson; `spring-boot-starter-data-jpa` pulls in Spring Data JPA and Hibernate.

   ```xml
   <!-- Maven: one starter brings in MVC + Tomcat + Jackson, all version-aligned -->
   <dependency>
       <groupId>org.springframework.boot</groupId>
       <artifactId>spring-boot-starter-web</artifactId>
   </dependency>
   ```

   Common starters: `starter-web`, `starter-data-jpa`, `starter-security`, `starter-test`, `starter-actuator`, `starter-validation`, `starter-webflux`.

   **[⬆ Back to Top](#table-of-contents)**

6. ### What is auto-configuration in Spring Boot?

   **Auto-configuration** automatically configures Spring beans based on what is on the classpath and the properties defined in `application.properties`/`application.yml`. For example, if `spring-boot-starter-web` is present, Spring Boot configures a `DispatcherServlet`, a `Jackson` converter, and an embedded Tomcat. Auto-configuration classes are annotated with `@AutoConfiguration` and apply conditionally (only when relevant classes are present and no user-defined bean already exists).

   ```java
   // Disable a specific auto-configuration when you want full control
   @SpringBootApplication(exclude = { DataSourceAutoConfiguration.class })
   public class MyApp { }

   // Or via properties:
   // spring.autoconfigure.exclude=org.springframework.boot.autoconfigure.jdbc.DataSourceAutoConfiguration
   ```

   **[⬆ Back to Top](#table-of-contents)**

7. ### How does Spring Boot reduce boilerplate code?

   - **Auto-configuration** — no explicit bean definitions for standard components.
   - **Starter dependencies** — no need to list every transitive dependency or its version.
   - **Embedded servers** — no `web.xml`, no external server deployment.
   - **Sensible defaults** — logging, error pages, Actuator, JSON support work out of the box.
   - **Single annotation entry point** — `@SpringBootApplication` replaces three annotations.

   You can still override any of these defaults when necessary.

   **[⬆ Back to Top](#table-of-contents)**

8. ### What is the significance of @SpringBootApplication?

   `@SpringBootApplication` is a **meta-annotation** that marks the main class which bootstraps the application. It combines `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`, enabling component scanning of the current package (and sub-packages) and triggering auto-configuration.

   ```java
   @SpringBootApplication(scanBasePackages = "com.example.services")
   public class Application {
       public static void main(String[] args) {
           SpringApplication.run(Application.class, args);
       }
   }
   ```

   **[⬆ Back to Top](#table-of-contents)**

9. ### What are the components of @SpringBootApplication?

   | Annotation | Purpose |
   | --- | --- |
   | `@SpringBootConfiguration` | A specialization of `@Configuration`; marks the class as a source of bean definitions |
   | `@EnableAutoConfiguration` | Triggers Spring Boot's auto-configuration mechanism |
   | `@ComponentScan` | Scans the package and sub-packages for `@Component`, `@Service`, `@Repository`, `@Controller`, etc. |

   These three are bundled so a single annotation does the work of all three.

   **[⬆ Back to Top](#table-of-contents)**

10. ### How does Spring Boot handle dependency management?

    Spring Boot defines a **Bill of Materials (BOM)** for each Spring Boot release. When you import a starter or dependency without specifying a version, the BOM supplies a version that is tested to be compatible with that Spring Boot release. This prevents version conflicts among Spring modules and third-party libraries.

    ```xml
    <!-- Inherit the BOM via the parent -->
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.3.0</version>
    </parent>
    <!-- Now dependencies need no <version> tag -->
    ```

    **[⬆ Back to Top](#table-of-contents)**

11. ### What is Spring Initializr?

    **Spring Initializr** (start.spring.io) is a web service that generates a ready-to-use Spring Boot project. You choose metadata (group, artifact), language, build tool, Spring Boot version, and dependencies, and it produces a ZIP containing the build file, the main application class, and the directory structure. It is also integrated into IntelliJ IDEA, Eclipse (STS), and VS Code.

    **[⬆ Back to Top](#table-of-contents)**

12. ### How do you create a Spring Boot project?

    Three common approaches:

    1. **Spring Initializr** (website or IDE) — select dependencies and generate the project.
    2. **Manually** — create a Maven/Gradle project, inherit `spring-boot-starter-parent`, and add starters.
    3. **CLI** — `spring init --dependencies=web,data-jpa myapp`.

    Running the generated main class starts the embedded server.

    **[⬆ Back to Top](#table-of-contents)**

13. ### What are embedded servers in Spring Boot?

    Spring Boot bundles an **embedded servlet container** (Tomcat by default) as a dependency. When you run `mvn spring-boot:run` or `java -jar app.jar`, the server starts automatically inside the JVM. This means each microservice is a self-contained, runnable JAR — no external application server to install or manage.

    **[⬆ Back to Top](#table-of-contents)**

14. ### Which embedded servers are supported by Spring Boot?

    | Server | How to use |
    | --- | --- |
    | **Tomcat** | Default in `spring-boot-starter-web` |
    | **Jetty** | Exclude Tomcat, add `spring-boot-starter-jetty` |
    | **Undertow** | Exclude Tomcat, add `spring-boot-starter-undertow` |
    | **Netty** | Default for reactive apps (`spring-boot-starter-webflux`) |

    ```xml
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
        <exclusions>
            <exclusion>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-starter-tomcat</artifactId>
            </exclusion>
        </exclusions>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-undertow</artifactId>
    </dependency>
    ```

    **[⬆ Back to Top](#table-of-contents)**

15. ### How does Spring Boot application startup work internally?

    The `main()` method calls `SpringApplication.run()`, which:

    1. Creates a `SpringApplication` instance and determines the application type (servlet, reactive, or none).
    2. Sets up the classpath, `Environment`, and configures the `ApplicationContext`.
    3. Loads and runs all `ApplicationContextInitializer`s and `ApplicationListener`s.
    4. Calls `refresh()` on the context — instantiates beans, applies auto-configuration, and starts the embedded server.
    5. Invokes all `CommandLineRunner` and `ApplicationRunner` beans.

    ```java
    @Component
    public class StartupRunner implements CommandLineRunner {
        @Override
        public void run(String... args) {
            System.out.println("Application started with args: " + Arrays.toString(args));
        }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Spring Boot Architecture & Lifecycle

16. ### Explain the startup lifecycle of a Spring Boot application

    At a high level:

    1. **Bootstrap** — `main()` calls `SpringApplication.run()`.
    2. **Environment preparation** — creates/obtains an `ApplicationContext`, reads environment properties and command-line arguments.
    3. **Context creation** — loads the appropriate context (`AnnotationConfigApplicationContext` for non-web, a `WebApplicationContext` variant for web).
    4. **Bean creation** — scans components and `@Configuration` classes, applies auto-configuration, registers beans.
    5. **Context refresh** — bean post-processors run and the embedded server starts.
    6. **Runner invocation** — `CommandLineRunner`/`ApplicationRunner` beans execute.
    7. **Ready state** — the application listens for requests or tasks.

    **[⬆ Back to Top](#table-of-contents)**

17. ### What happens when the main() method is executed?

    The `main()` method typically just calls `SpringApplication.run(YourApplication.class, args)`. That triggers the full startup sequence: environment preparation, context initialization, auto-configuration, and bean instantiation. The application then starts the embedded server and waits for requests.

    ```java
    public static void main(String[] args) {
        SpringApplication.run(Application.class, args);
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

18. ### What is SpringApplication.run()?

    It is a static method that bootstraps a Spring application. It instantiates a `SpringApplication`, configures it with the source class, reads properties and arguments, then calls the instance `run()` and returns an `ApplicationContext`. You can customize it programmatically.

    ```java
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(Application.class);
        app.setBannerMode(Banner.Mode.OFF);
        app.setWebApplicationType(WebApplicationType.SERVLET);
        app.setDefaultProperties(Collections.singletonMap("server.port", "9000"));
        ApplicationContext ctx = app.run(args);
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

19. ### What is the role of ApplicationContext?

    `ApplicationContext` is the central interface of the Spring IoC container. It holds bean definitions, manages bean life cycles, resolves and injects dependencies, and publishes events. In web applications, an implementation such as `AnnotationConfigServletWebServerApplicationContext` also starts the embedded server.

    **[⬆ Back to Top](#table-of-contents)**

20. ### What are Spring beans?

    A **Spring bean** is an object instantiated, assembled, and managed by the Spring IoC container. You declare beans by annotating classes with stereotypes (`@Component`, `@Service`, `@Repository`, `@Controller`) or by declaring `@Bean` methods inside `@Configuration` classes.

    ```java
    @Configuration
    public class AppConfig {
        @Bean
        public RestTemplate restTemplate() {
            return new RestTemplate();
        }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

21. ### How are beans created in Spring Boot?

    Beans are created during `ApplicationContext` initialization. Component scanning discovers stereotype-annotated classes and registers them; `@Bean` methods in configuration classes are invoked; and auto-configuration classes contribute additional conditional beans. Singleton beans are created eagerly at startup by default.

    **[⬆ Back to Top](#table-of-contents)**

22. ### What is the bean life cycle?

    1. **Instantiation** — container creates the instance.
    2. **Property population** — dependencies injected (constructor/setter/field).
    3. **Aware callbacks** — `BeanNameAware`, `BeanFactoryAware`, etc.
    4. **BeanPostProcessor** — `postProcessBeforeInitialization` runs.
    5. **Initialization** — `@PostConstruct` / `afterPropertiesSet` / custom `initMethod`.
    6. **BeanPostProcessor** — `postProcessAfterInitialization` runs.
    7. **Usage** — bean is ready.
    8. **Destruction** — `@PreDestroy` / `destroyMethod` at context shutdown.

    ```java
    @Component
    public class CacheManagerBean {
        @PostConstruct
        public void init() { System.out.println("Warming cache..."); }

        @PreDestroy
        public void cleanup() { System.out.println("Flushing cache..."); }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

23. ### What is the difference between BeanFactory and ApplicationContext?

    | Feature | `BeanFactory` | `ApplicationContext` |
    | --- | --- | --- |
    | Bean instantiation | Lazy (on demand) | Eager for singletons |
    | Internationalization (i18n) | ❌ | ✅ |
    | Event publishing | ❌ | ✅ |
    | AOP integration | Limited | ✅ |
    | Annotation/web support | Basic | Full |

    `ApplicationContext` is a superset of `BeanFactory` and is what you use in practice.

    **[⬆ Back to Top](#table-of-contents)**

24. ### What is component scanning?

    **Component scanning** automatically discovers stereotype-annotated classes within specified packages and registers them as beans. The default base package is the package of the `@SpringBootApplication` class; you can customize it.

    ```java
    @Configuration
    @ComponentScan(basePackages = {"com.example.web", "com.example.service"})
    public class ScanConfig { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

25. ### How does Spring Boot discover components?

    When `@SpringBootApplication` enables `@ComponentScan`, the scanner locates classes in the root package and sub-packages annotated with `@Component`, `@Controller`, `@Service`, `@Repository`, or `@Configuration`. Beans defined via `@Bean` methods or contributed by auto-configuration are also registered. This is why placing your main class in a top-level package matters — it determines the scanning root.

    **[⬆ Back to Top](#table-of-contents)**

26. ### What are bean scopes in Spring?

    | Scope | Description |
    | --- | --- |
    | **singleton** (default) | One shared instance per container |
    | **prototype** | New instance per request for the bean |
    | **request** (web) | One instance per HTTP request |
    | **session** (web) | One instance per HTTP session |
    | **application** (web) | One instance per `ServletContext` |
    | **websocket** | One instance per WebSocket session |

    ```java
    @Service
    @Scope("prototype")
    public class ReportBuilder { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

27. ### What is singleton scope?

    The **default** scope. The container creates one shared instance and caches it; every injection point receives the same object. Singleton beans should be **stateless or thread-safe**, because they are shared across all threads and requests.

    **[⬆ Back to Top](#table-of-contents)**

28. ### What is prototype scope?

    With **prototype** scope, the container creates a new instance for every request for that bean. The container does not manage the full life cycle — initialization callbacks run, but destruction callbacks do **not**. Use it for stateful or short-lived objects.

    ```java
    @Configuration
    public class Config {
        @Bean
        @Scope(value = "prototype")
        public ShoppingCart cart() { return new ShoppingCart(); }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

29. ### What is lazy initialization?

    By default, singleton beans are created eagerly at startup. **Lazy initialization** defers a bean's creation until it is first requested. Enable it globally with `spring.main.lazy-initialization=true` or per-bean with `@Lazy`. It can reduce startup time but delays the discovery of misconfigurations.

    ```java
    @Service
    @Lazy
    public class ExpensiveService { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

30. ### How do you customize application startup behavior?

    - Implement `CommandLineRunner` or `ApplicationRunner` to run code after the context loads.
    - Provide custom `ApplicationContextInitializer` or `ApplicationListener` classes for early hooks.
    - Use the `SpringApplicationBuilder` for fluent configuration.

    ```java
    public static void main(String[] args) {
        new SpringApplicationBuilder(Application.class)
            .bannerMode(Banner.Mode.OFF)
            .web(WebApplicationType.SERVLET)
            .listeners(event -> System.out.println("Event: " + event.getClass().getSimpleName()))
            .run(args);
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Dependency Injection & IoC

31. ### What is Dependency Injection?

    **Dependency Injection (DI)** is a design pattern in which an object declares its dependencies (via constructor or setter) and an external component — the IoC container — supplies them. The object no longer creates or looks up its collaborators, which decouples components and makes them easier to test and replace.

    ```java
    @Service
    public class OrderService {
        private final PaymentGateway gateway;
        // The container injects PaymentGateway — OrderService never news it up
        public OrderService(PaymentGateway gateway) {
            this.gateway = gateway;
        }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

32. ### What is Inversion of Control (IoC)?

    **IoC** is the broader principle where control of object creation and dependency wiring is inverted from your application code to a container. Instead of your code calling `new` and managing lifecycles, the Spring IoC container instantiates beans and injects their dependencies. DI is the most common implementation of IoC.

    **[⬆ Back to Top](#table-of-contents)**

33. ### What are the types of Dependency Injection?

    - **Constructor injection** — dependencies passed through the constructor; enables `final` fields and immutability; preferred.
    - **Setter injection** — dependencies set via setters; suited to optional dependencies.
    - **Field injection** — dependencies injected directly into fields; concise but hard to test and discouraged.

    ```java
    @Service
    public class NotificationService {
        private final EmailClient email;        // constructor injection (preferred)
        private SmsClient sms;                   // setter injection (optional)

        public NotificationService(EmailClient email) { this.email = email; }

        @Autowired(required = false)
        public void setSms(SmsClient sms) { this.sms = sms; }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

34. ### Constructor Injection vs Setter Injection?

    | | Constructor | Setter |
    | --- | --- | --- |
    | Mandatory dependencies | ✅ Enforced at creation | ❌ Object can exist half-built |
    | Immutability | ✅ Allows `final` fields | ❌ Fields mutable |
    | Optional dependencies | Awkward | ✅ Natural |
    | Circular dependency detection | At startup | Hidden until runtime |

    Use **constructor injection for mandatory** dependencies and **setter injection for optional** ones.

    **[⬆ Back to Top](#table-of-contents)**

35. ### Why is Constructor Injection preferred?

    - Makes dependencies **explicit and mandatory** — you cannot construct the object without them.
    - Allows **`final` fields**, guaranteeing immutability and thread safety.
    - **Simplifies testing** — pass mocks directly through the constructor, no reflection needed.
    - **Detects circular dependencies early** — the container fails fast at startup.
    - Since Spring 4.3, a single-constructor class needs no `@Autowired`.

    ```java
    @Service
    public class InvoiceService {
        private final InvoiceRepository repo;
        public InvoiceService(InvoiceRepository repo) { this.repo = repo; } // no @Autowired needed
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

36. ### What is @Autowired?

    `@Autowired` instructs Spring to inject a dependency automatically. It can be placed on constructors, methods, fields, or parameters. By default Spring resolves by **type**, then disambiguates by `@Qualifier`/`@Primary` if multiple candidates exist. On a single-constructor class it is optional.

    ```java
    @RestController
    public class ProductController {
        private final ProductService service;
        @Autowired // optional on a single constructor
        public ProductController(ProductService service) { this.service = service; }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

37. ### How does @Autowired work internally?

    When the container encounters `@Autowired`, the `AutowiredAnnotationBeanPostProcessor` uses reflection to resolve the required type by consulting the `BeanFactory`. If exactly one matching bean exists, it is injected. If multiple exist, Spring applies `@Primary` or `@Qualifier`. If none match and the dependency is required, it throws `NoSuchBeanDefinitionException`; if `required = false`, it injects `null` (or an empty `Optional`).

    **[⬆ Back to Top](#table-of-contents)**

38. ### What happens when multiple beans of the same type exist?

    Spring cannot decide which to inject and throws `NoUniqueBeanDefinitionException`. Resolve it by:

    1. Marking one bean `@Primary`.
    2. Using `@Qualifier("beanName")` at the injection point.
    3. Injecting a `List<T>` or `Map<String, T>` of all candidates if you actually want all of them.

    ```java
    @Service
    public class PaymentRouter {
        private final Map<String, PaymentProcessor> processors; // bean name -> bean
        public PaymentRouter(Map<String, PaymentProcessor> processors) {
            this.processors = processors;
        }
        public void pay(String type) { processors.get(type).process(); }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

39. ### What is @Qualifier?

    `@Qualifier` specifies **which** bean to inject when multiple candidates of the same type exist. Apply it on the injection point and (optionally) name the bean definition.

    ```java
    @Service("smsService")
    public class SmsService implements MessageService { }

    @Service("emailService")
    public class EmailService implements MessageService { }

    @Component
    public class Notifier {
        private final MessageService service;
        public Notifier(@Qualifier("smsService") MessageService service) {
            this.service = service;
        }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

40. ### What is @Primary?

    When multiple beans of one type exist, `@Primary` marks one as the **default** candidate to inject when no `@Qualifier` is given. It works across the whole application context.

    ```java
    @Service
    @Primary
    public class DefaultPaymentProcessor implements PaymentProcessor { }

    @Service
    public class LegacyPaymentProcessor implements PaymentProcessor { }
    // An unqualified injection of PaymentProcessor gets DefaultPaymentProcessor
    ```

    **[⬆ Back to Top](#table-of-contents)**

41. ### What is bean ambiguity and how do you resolve it?

    **Bean ambiguity** arises when the container finds more than one candidate bean for an injection point. Resolve it by:

    - Annotating one bean `@Primary`.
    - Using `@Qualifier` at the injection site.
    - Refactoring so there is only one bean of that type, or injecting a collection of all of them.

    **[⬆ Back to Top](#table-of-contents)**

42. ### What is field injection?

    **Field injection** places `@Autowired` directly on a field, with no constructor or setter. It is concise but violates encapsulation, prevents `final` fields, and makes unit testing harder (you must use reflection to set mocks).

    ```java
    @Service
    public class ReportService {
        @Autowired private ReportRepository repo; // concise but discouraged
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

43. ### What are the drawbacks of field injection?

    - Hidden dependencies — not obvious from the constructor what the class needs.
    - Fields cannot be `final` (no immutability guarantee).
    - Harder to unit test — requires reflection (e.g., `ReflectionTestUtils`) to inject mocks.
    - Tight coupling to the Spring container.

    Constructor injection avoids all of these.

    **[⬆ Back to Top](#table-of-contents)**

44. ### What is dependency resolution in Spring?

    Dependency resolution is how the container matches a required injection point to a bean. It matches by type, then narrows by qualifiers and `@Primary`. For required dependencies with no match, it throws an exception; for `required = false` or `Optional<T>`, it injects `null`/`Optional.empty()`. It also supports collection injection (`List`, `Set`, `Map`) of all matching beans.

    **[⬆ Back to Top](#table-of-contents)**

45. ### How does circular dependency occur?

    A **circular dependency** happens when bean A depends on B and B depends on A. With **constructor injection**, neither can be created first, so Spring throws `BeanCurrentlyInCreationException` at startup. Fixes:

    - **Redesign** to remove the cycle (best — it usually signals a design smell).
    - Use **setter/field injection** on one side to break the cycle.
    - Use `@Lazy` on one dependency so a proxy is injected and the real bean is resolved on first use.

    ```java
    @Service
    public class AService {
        private final BService b;
        public AService(@Lazy BService b) { this.b = b; } // @Lazy breaks the cycle
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Spring Boot Annotations

46. ### What is @SpringBootApplication?

    A convenience meta-annotation combining `@SpringBootConfiguration`, `@EnableAutoConfiguration`, and `@ComponentScan`. It designates the entry-point class, enabling component scanning and auto-configuration. (See Q8–9 for details.)

    **[⬆ Back to Top](#table-of-contents)**

47. ### What is @Configuration?

    `@Configuration` marks a class that declares one or more `@Bean` methods. Spring instantiates the class and registers the returned objects as beans. It is the Java-config equivalent of XML `<beans>`. By default it uses CGLIB proxying so inter-bean method calls return the same singleton.

    ```java
    @Configuration
    public class DataConfig {
        @Bean
        public DataSource dataSource() { return new HikariDataSource(); }

        @Bean
        public JdbcTemplate jdbcTemplate() {
            return new JdbcTemplate(dataSource()); // returns the same singleton dataSource
        }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

48. ### What is @Bean?

    `@Bean` on a method inside a `@Configuration` class registers the returned object as a bean. The method name becomes the bean name by default. Use it for third-party classes you cannot annotate with stereotypes.

    ```java
    @Bean(initMethod = "start", destroyMethod = "stop")
    public Scheduler scheduler() {
        return new QuartzScheduler();
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

49. ### What is @Component?

    `@Component` marks a class as a generic Spring-managed bean discovered during component scanning. `@Service`, `@Repository`, and `@Controller` are specialized stereotypes built on `@Component` that add semantic meaning.

    ```java
    @Component
    public class AuditLogger { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

50. ### What is @Service?

    A specialization of `@Component` for the **service (business logic) layer**. Functionally identical to `@Component`, but it documents intent and is a common target for AOP concerns like transactions.

    ```java
    @Service
    public class PricingService {
        public BigDecimal calculate(Order order) { /* business logic */ return BigDecimal.ZERO; }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

51. ### What is @Repository?

    A specialization of `@Component` for the **persistence layer**. Besides marking the class as a bean, it enables **exception translation** — Spring converts vendor-specific `SQLException`s into its unified, unchecked `DataAccessException` hierarchy.

    ```java
    @Repository
    public class JdbcUserRepository {
        // thrown SQLExceptions are translated to DataAccessException subtypes
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

52. ### What is @Controller?

    `@Controller` marks a class as a Spring MVC web controller. Its `@RequestMapping` methods handle HTTP requests and, by default, return **view names** resolved by a `ViewResolver` (Thymeleaf, JSP). Use it for server-rendered pages.

    ```java
    @Controller
    public class HomeController {
        @GetMapping("/home")
        public String home(Model model) {
            model.addAttribute("user", "Alice");
            return "home"; // resolves to home.html / home.jsp
        }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

53. ### What is @RestController?

    `@RestController` = `@Controller` + `@ResponseBody`. Every handler method serializes its return value directly into the HTTP response body (JSON by default) instead of resolving a view. Ideal for REST APIs.

    ```java
    @RestController
    @RequestMapping("/api/users")
    public class UserController {
        @GetMapping("/{id}")
        public UserDTO get(@PathVariable Long id) { return new UserDTO(id, "Alice"); }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

54. ### What is @Value?

    `@Value` injects values from property files, system properties, or SpEL expressions into fields or parameters.

    ```java
    @Component
    public class MailConfig {
        @Value("${mail.host:localhost}")     // default after the colon
        private String host;

        @Value("#{systemProperties['user.timezone']}") // SpEL
        private String timezone;
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

55. ### What is @PropertySource?

    `@PropertySource` loads an additional properties file into the Spring `Environment` from a `@Configuration` class.

    ```java
    @Configuration
    @PropertySource("classpath:integration.properties")
    public class IntegrationConfig {
        @Value("${integration.endpoint}") private String endpoint;
    }
    ```

    Note: `@PropertySource` does not support YAML files by default.

    **[⬆ Back to Top](#table-of-contents)**

56. ### What is @ConfigurationProperties?

    `@ConfigurationProperties` binds a group of external properties (by prefix) to a strongly typed POJO. It supports relaxed binding, nested objects, lists, and validation. Preferred over scattering many `@Value` annotations.

    ```java
    @Component
    @ConfigurationProperties(prefix = "app.mail")
    public class MailProperties {
        private String host;
        private int port;
        private List<String> recipients;
        // getters and setters bind app.mail.host, app.mail.port, app.mail.recipients[0]...
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

57. ### What is @Profile?

    `@Profile` registers a bean only when a specific profile is active, letting you swap implementations per environment.

    ```java
    @Configuration
    public class DataSourceConfig {
        @Bean @Profile("dev")
        public DataSource h2() { return new EmbeddedDatabaseBuilder().build(); }

        @Bean @Profile("prod")
        public DataSource postgres() { return new HikariDataSource(); }
    }
    // Activate: spring.profiles.active=prod
    ```

    **[⬆ Back to Top](#table-of-contents)**

58. ### What is @Lazy?

    `@Lazy` defers a bean's instantiation until it is first needed, applied at the class, `@Bean`, or injection-point level. Useful for expensive beans or to break circular dependencies.

    ```java
    @Service @Lazy
    public class HeavyService { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

59. ### What is @DependsOn?

    `@DependsOn` forces another bean to be initialized **before** the annotated bean, useful when there's an implicit ordering not expressed by injection.

    ```java
    @Bean
    @DependsOn("dataSource")  // ensure DB is up before migrations run
    public FlywayMigrator flywayMigrator() { return new FlywayMigrator(); }
    ```

    **[⬆ Back to Top](#table-of-contents)**

60. ### What is @Order?

    `@Order` defines the priority/order of components in an ordered collection — for example, servlet filters, AOP aspects, or a `List<T>` of beans injected together. **Lower values have higher precedence.**

    ```java
    @Component
    @Order(1)
    public class LoggingFilter implements Filter { }

    @Component
    @Order(2)
    public class AuthFilter implements Filter { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

61. ### What is @PostConstruct?

    `@PostConstruct` marks a method to run **after** dependency injection completes, for initialization logic. It comes from `jakarta.annotation` (formerly `javax.annotation`).

    ```java
    @Component
    public class ConnectionPoolBean {
        @PostConstruct
        public void init() { /* open connections */ }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

62. ### What is @PreDestroy?

    `@PreDestroy` marks a method to run **before** the bean is destroyed at context shutdown, for cleanup like closing resources.

    ```java
    @Component
    public class ConnectionPoolBean {
        @PreDestroy
        public void shutdown() { /* close connections */ }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

63. ### What is @Conditional?

    `@Conditional` registers a bean only when a custom `Condition` returns `true`. Spring Boot's auto-configuration is built on many `@Conditional` variants.

    ```java
    public class OnLinuxCondition implements Condition {
        @Override
        public boolean matches(ConditionContext ctx, AnnotatedTypeMetadata md) {
            return System.getProperty("os.name").toLowerCase().contains("linux");
        }
    }

    @Bean
    @Conditional(OnLinuxCondition.class)
    public PathResolver linuxPathResolver() { return new UnixPathResolver(); }
    ```

    **[⬆ Back to Top](#table-of-contents)**

64. ### What is @ConditionalOnProperty?

    Registers a bean only if a property has a specific value. Common for feature flags.

    ```java
    @Bean
    @ConditionalOnProperty(name = "feature.cache.enabled", havingValue = "true")
    public CacheManager cacheManager() { return new CaffeineCacheManager(); }
    ```

    **[⬆ Back to Top](#table-of-contents)**

65. ### What is @ConditionalOnMissingBean?

    Registers a bean only if no bean of the same type already exists. Auto-configuration uses it heavily so user-defined beans always win over defaults.

    ```java
    @Bean
    @ConditionalOnMissingBean
    public ObjectMapper objectMapper() { return new ObjectMapper(); } // only if user didn't define one
    ```

    **[⬆ Back to Top](#table-of-contents)**

66. ### What is @ConditionalOnClass?

    Registers a bean only if a given class is on the classpath — the foundation of "configure X only when X's library is present."

    ```java
    @Configuration
    @ConditionalOnClass(name = "com.fasterxml.jackson.databind.ObjectMapper")
    public class JacksonConfig { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

67. ### What is @Import?

    `@Import` brings additional `@Configuration` classes, `ImportSelector`s, or `ImportBeanDefinitionRegistrar`s into the context — useful for modular configuration and custom starters.

    ```java
    @Configuration
    @Import({ SecurityConfig.class, CacheConfig.class })
    public class AppConfig { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

68. ### What is @Scope?

    `@Scope` sets a bean's scope (singleton, prototype, request, session, etc.). For injecting a shorter-lived bean into a singleton, use a scoped proxy.

    ```java
    @Component
    @Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
    public class RequestContext { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

69. ### What is @RequestScope / @SessionScope?

    Convenience composed annotations for web-scoped beans. `@RequestScope` creates one instance per HTTP request; `@SessionScope` one per HTTP session. Both default to a target-class scoped proxy so they can be injected into singletons.

    ```java
    @Component
    @RequestScope
    public class CurrentUserHolder {
        private String username;
        // a fresh instance per HTTP request
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

70. ### What is @EventListener?

    `@EventListener` lets a method handle application events published via `ApplicationEventPublisher`, enabling loose coupling between components. Combine with `@Async` for asynchronous handling.

    ```java
    public record OrderPlacedEvent(Long orderId) { }

    @Component
    public class InventoryListener {
        @EventListener
        public void onOrderPlaced(OrderPlacedEvent event) {
            // reserve stock for event.orderId()
        }
    }

    // Publisher
    @Service
    public class OrderService {
        private final ApplicationEventPublisher publisher;
        public OrderService(ApplicationEventPublisher publisher) { this.publisher = publisher; }
        public void place(Long id) { publisher.publishEvent(new OrderPlacedEvent(id)); }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**


## Configuration & Properties

71. ### What is application.properties?

    A flat key-value file in `src/main/resources` that externalizes configuration. Spring Boot loads it from the classpath and binds the keys to the `Environment`.

    ```properties
    server.port=8080
    spring.datasource.url=jdbc:postgresql://localhost:5432/mydb
    spring.datasource.username=admin
    logging.level.org.springframework=INFO
    ```

    **[⬆ Back to Top](#table-of-contents)**

72. ### What is application.yml?

    A YAML alternative to `application.properties` that expresses configuration hierarchically with indentation and supports lists and nested maps.

    ```yaml
    server:
      port: 8080
    spring:
      datasource:
        url: jdbc:postgresql://localhost:5432/mydb
        username: admin
    logging:
      level:
        org.springframework: INFO
    ```

    **[⬆ Back to Top](#table-of-contents)**

73. ### Properties vs YAML?

    | | Properties | YAML |
    | --- | --- | --- |
    | Format | Flat key=value | Hierarchical, indented |
    | Nested config | Repetitive prefixes | Clean nesting |
    | Lists | Indexed keys `x[0]` | Native `- item` syntax |
    | Multi-document | ❌ | ✅ (`---` separators per profile) |
    | `@PropertySource` support | ✅ | ❌ (not by default) |

    Choose YAML for complex, nested configs and properties for simple key-value settings.

    **[⬆ Back to Top](#table-of-contents)**

74. ### How do you externalize configuration?

    Spring Boot reads configuration from many ordered sources: command-line args, environment variables, system properties, profile-specific files, and packaged defaults. You can place an external file in a `config/` subdirectory or point to it explicitly.

    ```bash
    # Supply an external config file at runtime
    java -jar app.jar --spring.config.location=file:/etc/myapp/application.yml
    # Or via environment variable
    export SPRING_DATASOURCE_PASSWORD=secret
    ```

    **[⬆ Back to Top](#table-of-contents)**

75. ### What is configuration hierarchy in Spring Boot?

    Properties resolve in a defined precedence (highest wins):

    1. Command-line arguments
    2. Environment variables / system properties
    3. `application-{profile}.properties` / `.yml`
    4. `application.properties` / `.yml`
    5. Auto-configuration defaults

    Later (higher) sources override earlier ones, letting you override defaults at runtime without rebuilding.

    **[⬆ Back to Top](#table-of-contents)**

76. ### What is @ConfigurationProperties (binding)?

    Beyond the basics (Q56), bind it by annotating with `@ConfigurationProperties` and registering via `@EnableConfigurationProperties` or `@ConfigurationPropertiesScan`. It supports constructor binding for immutable POJOs.

    ```java
    @ConfigurationProperties(prefix = "app.security")
    public record SecurityProperties(String jwtSecret, Duration tokenTtl) { } // immutable, constructor-bound

    @Configuration
    @EnableConfigurationProperties(SecurityProperties.class)
    public class SecurityConfig { }
    ```

    **[⬆ Back to Top](#table-of-contents)**

77. ### How do you validate configuration properties?

    Add Bean Validation annotations to the fields and annotate the class with `@Validated`. Spring validates at startup and fails fast on violations.

    ```java
    @Component
    @ConfigurationProperties(prefix = "app.pool")
    @Validated
    public class PoolProperties {
        @Min(1) @Max(100)
        private int maxConnections;
        @NotBlank
        private String name;
        // getters/setters
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

78. ### What is relaxed binding?

    **Relaxed binding** lets the same property be written in multiple formats — kebab-case, snake_case, camelCase, or uppercase — and still map to one Java field. So `max-connections`, `max_connections`, `MAX_CONNECTIONS`, and `maxConnections` all bind to `maxConnections`. This is why environment variables (uppercase + underscores) map cleanly to properties.

    **[⬆ Back to Top](#table-of-contents)**

79. ### How do you inject property values?

    - **`@Value("${prop}")`** — inject a single value into a field/parameter.
    - **`@ConfigurationProperties`** — bind a group of related properties to a typed bean (preferred for more than a few values).

    ```java
    @Value("${server.port}")
    private int port;
    ```

    **[⬆ Back to Top](#table-of-contents)**

80. ### What are Spring profiles?

    **Profiles** group beans and configuration for different environments (dev, test, prod). Mark beans with `@Profile("dev")` and activate with `spring.profiles.active=dev`. Profile-specific files like `application-prod.yml` are loaded on top of the base file when that profile is active.

    **[⬆ Back to Top](#table-of-contents)**

81. ### How do you create environment-specific configurations?

    Create files named `application-{profile}.properties`/`.yml`, annotate beans with `@Profile`, and activate the desired profile at runtime.

    ```yaml
    # application-prod.yml
    spring:
      datasource:
        url: jdbc:postgresql://prod-db:5432/app
    logging:
      level:
        root: WARN
    ```
    ```bash
    java -jar app.jar --spring.profiles.active=prod
    # or: export SPRING_PROFILES_ACTIVE=prod
    ```

    **[⬆ Back to Top](#table-of-contents)**

82. ### What is the default profile?

    If no profile is explicitly activated, Spring Boot uses the **default** profile. Beans not annotated with `@Profile`, or annotated with `@Profile("default")`, are loaded. You can rename it via `spring.profiles.default`.

    **[⬆ Back to Top](#table-of-contents)**

83. ### How do you activate a profile?

    - Property: `spring.profiles.active=dev` in `application.properties`.
    - Environment variable: `SPRING_PROFILES_ACTIVE=dev`.
    - Command line: `--spring.profiles.active=dev`.
    - Programmatically: `app.setAdditionalProfiles("dev")`.

    **[⬆ Back to Top](#table-of-contents)**

84. ### What are profile groups?

    Introduced in Spring Boot 2.4, **profile groups** let one logical profile activate several others at once.

    ```yaml
    spring:
      profiles:
        group:
          local: [dev, common]
          production: [prod-db, prod-security, common]
    # Activating "production" also activates prod-db, prod-security, and common
    ```

    **[⬆ Back to Top](#table-of-contents)**

85. ### What is bootstrap configuration?

    In Spring Cloud (pre-2020), `bootstrap.yml` configured early settings — like a Config Server URL — **before** `application.yml` loaded. In newer versions you enable it with `spring.cloud.bootstrap.enabled=true` (or the `spring-cloud-starter-bootstrap` dependency). It is used when the app must fetch configuration from an external source before constructing the main context.

    **[⬆ Back to Top](#table-of-contents)**

86. ### How do you override properties?

    Provide the property from a higher-precedence source: command-line args, system properties, or environment variables.

    ```bash
    java -jar app.jar --server.port=9000           # command-line arg
    java -Dserver.port=9000 -jar app.jar            # system property
    SERVER_PORT=9000 java -jar app.jar              # environment variable
    ```

    **[⬆ Back to Top](#table-of-contents)**

87. ### What is command-line property override?

    Passing `--key=value` arguments at launch overrides values from property files, since command-line arguments sit near the top of the precedence hierarchy.

    ```bash
    java -jar app.jar --spring.profiles.active=prod --server.port=8081
    ```

    **[⬆ Back to Top](#table-of-contents)**

88. ### How does Spring Boot load configuration files?

    Spring Boot searches for `application.properties`/`.yml` in these locations (later overrides earlier):

    1. Classpath root
    2. Classpath `/config` package
    3. Current directory
    4. Current directory `/config` subdirectory (and its immediate subdirectories)

    Profile-specific files are loaded after the base file.

    **[⬆ Back to Top](#table-of-contents)**

89. ### What is property source precedence?

    From highest to lowest (abbreviated):

    1. Devtools settings (dev only)
    2. `@TestPropertySource` / test properties
    3. Command-line arguments
    4. `SPRING_APPLICATION_JSON`
    5. Servlet/JNDI attributes
    6. Java System properties
    7. OS environment variables
    8. Profile-specific application properties
    9. Application properties (jar)
    10. `@PropertySource`
    11. Default properties

    Higher sources override lower ones.

    **[⬆ Back to Top](#table-of-contents)**

90. ### How do you encrypt sensitive properties?

    - Use **Jasypt** (`jasypt-spring-boot-starter`) to store encrypted values like `ENC(...)`, decrypted at startup with a master key supplied via environment variable.
    - Store secrets in a **vault** (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault) and fetch them via Spring Cloud Vault / Spring Cloud Config.
    - Never commit secrets to source control; inject them as environment variables or mounted files in containers.

    ```properties
    # application.properties with Jasypt
    spring.datasource.password=ENC(7Gx...encrypted...==)
    ```
    ```bash
    java -Djasypt.encryptor.password=$MASTER_KEY -jar app.jar
    ```

    **[⬆ Back to Top](#table-of-contents)**


## REST API Development

91. ### How do you create a REST API in Spring Boot?

    Annotate a class with `@RestController`, map endpoints with `@GetMapping`/`@PostMapping`, and return DTOs that Spring serializes to JSON via Jackson.

    ```java
    @RestController
    @RequestMapping("/api/products")
    public class ProductController {
        private final ProductService service;
        public ProductController(ProductService service) { this.service = service; }

        @GetMapping
        public List<ProductDTO> list() { return service.findAll(); }

        @GetMapping("/{id}")
        public ProductDTO get(@PathVariable Long id) { return service.findById(id); }

        @PostMapping
        public ResponseEntity<ProductDTO> create(@RequestBody @Valid ProductDTO dto) {
            ProductDTO saved = service.save(dto);
            return ResponseEntity.status(HttpStatus.CREATED).body(saved);
        }
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

92. ### What is @RestController (REST)?

    `@RestController` combines `@Controller` and `@ResponseBody`, so every handler method's return value is serialized directly into the response body. It removes the need to add `@ResponseBody` on each method. (See Q53.)

    **[⬆ Back to Top](#table-of-contents)**

93. ### What is @RequestMapping?

    The general-purpose mapping annotation, usable at class and method level. It supports `value` (path), `method`, `consumes`, `produces`, `params`, and `headers`. The composed shortcuts (`@GetMapping`, etc.) are preferred for clarity.

    ```java
    @RequestMapping(value = "/api/orders", method = RequestMethod.POST,
                    consumes = MediaType.APPLICATION_JSON_VALUE,
                    produces = MediaType.APPLICATION_JSON_VALUE)
    public OrderDTO create(@RequestBody OrderDTO dto) { return dto; }
    ```

    **[⬆ Back to Top](#table-of-contents)**

94. ### What is @GetMapping?

    A composed shortcut for `@RequestMapping(method = RequestMethod.GET)`. Maps HTTP GET requests, used for reads.

    ```java
    @GetMapping("/users/{id}")
    public UserDTO getUser(@PathVariable Long id) { return service.find(id); }
    ```

    **[⬆ Back to Top](#table-of-contents)**

95. ### What is @PostMapping?

    Shortcut for `@RequestMapping(method = RequestMethod.POST)`. Used to create resources.

    ```java
    @PostMapping("/users")
    public ResponseEntity<UserDTO> create(@RequestBody @Valid UserDTO dto) {
        return ResponseEntity.status(HttpStatus.CREATED).body(service.save(dto));
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

96. ### What is @PutMapping?

    Maps HTTP PUT, typically used for full replacement/update of a resource (idempotent).

    ```java
    @PutMapping("/users/{id}")
    public UserDTO update(@PathVariable Long id, @RequestBody @Valid UserDTO dto) {
        return service.update(id, dto);
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

97. ### What is @DeleteMapping?

    Maps HTTP DELETE to remove a resource.

    ```java
    @DeleteMapping("/users/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        service.delete(id);
        return ResponseEntity.noContent().build(); // 204
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

98. ### What is @PatchMapping?

    Maps HTTP PATCH for **partial** updates of a resource.

    ```java
    @PatchMapping("/users/{id}")
    public UserDTO patch(@PathVariable Long id, @RequestBody Map<String, Object> updates) {
        return service.applyPartial(id, updates);
    }
    ```

    **[⬆ Back to Top](#table-of-contents)**

99. ### What is @RequestParam?

    Binds a query-string (or form) parameter to a method argument. Supports `required`, `defaultValue`.

    ```java
    @GetMapping("/search")
    public List<ProductDTO> search(
            @RequestParam String q,
            @RequestParam(defaultValue = "0") int page) {
        return service.search(q, page);
    }
    // GET /search?q=phone&page=2
    ```

    **[⬆ Back to Top](#table-of-contents)**

100. ### What is @PathVariable?

     Binds a URI template placeholder to a method argument.

     ```java
     @GetMapping("/orders/{orderId}/items/{itemId}")
     public ItemDTO getItem(@PathVariable Long orderId, @PathVariable Long itemId) {
         return service.findItem(orderId, itemId);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

101. ### What is @RequestBody?

     Binds and deserializes the HTTP request body into a method parameter using an `HttpMessageConverter` (Jackson for JSON).

     ```java
     @PostMapping("/orders")
     public OrderDTO create(@RequestBody @Valid OrderDTO order) { return service.save(order); }
     ```

     **[⬆ Back to Top](#table-of-contents)**

102. ### What is @ResponseBody?

     Indicates a method's return value should be written directly to the response body (serialized) rather than resolved as a view. It is implied by `@RestController`.

     ```java
     @Controller
     public class MixedController {
         @GetMapping("/data")
         @ResponseBody
         public DataDTO data() { return new DataDTO(); } // serialized to JSON
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

103. ### What is content negotiation?

     Spring MVC's `ContentNegotiationManager` decides the response media type from the `Accept` header, a request parameter, or path extension. Spring Boot auto-configures JSON; add Jackson XML for XML support, then constrain with `produces`.

     ```java
     @GetMapping(value = "/users/{id}",
                 produces = { MediaType.APPLICATION_JSON_VALUE, MediaType.APPLICATION_XML_VALUE })
     public UserDTO get(@PathVariable Long id) { return service.find(id); }
     // Accept: application/xml -> XML, Accept: application/json -> JSON
     ```

     **[⬆ Back to Top](#table-of-contents)**

104. ### What are HTTP status codes?

     Standard codes signaling request outcomes:

     | Code | Meaning | Typical use |
     | --- | --- | --- |
     | 200 OK | Success | GET/PUT success |
     | 201 Created | Resource created | POST success |
     | 204 No Content | Success, no body | DELETE success |
     | 400 Bad Request | Client error | Validation failure |
     | 401 Unauthorized | Not authenticated | Missing/invalid token |
     | 403 Forbidden | Not authorized | Insufficient role |
     | 404 Not Found | Missing resource | Unknown ID |
     | 409 Conflict | State conflict | Duplicate/version clash |
     | 500 Internal Server Error | Server fault | Unhandled exception |

     **[⬆ Back to Top](#table-of-contents)**

105. ### How do you return custom HTTP responses?

     Use `ResponseEntity<T>` to control status code, headers, and body.

     ```java
     @PostMapping("/users")
     public ResponseEntity<UserDTO> createUser(@RequestBody @Valid UserDTO dto) {
         UserDTO saved = service.save(dto);
         return ResponseEntity
             .status(HttpStatus.CREATED)
             .header(HttpHeaders.LOCATION, "/users/" + saved.id())
             .body(saved);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

106. ### What is ResponseEntity?

     `ResponseEntity<T>` is a wrapper representing the full HTTP response — status, headers, and body. It extends `HttpEntity` and provides a fluent builder, useful when you need non-200 statuses or custom headers.

     ```java
     return ResponseEntity.ok()
         .header("X-Total-Count", String.valueOf(total))
         .body(results);
     ```

     **[⬆ Back to Top](#table-of-contents)**

107. ### How do you handle file uploads?

     Accept a `MultipartFile` parameter (multipart support is auto-configured with `starter-web`).

     ```java
     @PostMapping("/upload")
     public ResponseEntity<String> upload(@RequestParam("file") MultipartFile file) throws IOException {
         String name = file.getOriginalFilename();
         Path target = Paths.get("uploads").resolve(name);
         Files.copy(file.getInputStream(), target, StandardCopyOption.REPLACE_EXISTING);
         return ResponseEntity.ok("Uploaded " + name + " (" + file.getSize() + " bytes)");
     }
     ```
     ```properties
     spring.servlet.multipart.max-file-size=10MB
     spring.servlet.multipart.max-request-size=10MB
     ```

     **[⬆ Back to Top](#table-of-contents)**

108. ### How do you download files?

     Return a `ResponseEntity<Resource>` with a `Content-Disposition` header.

     ```java
     @GetMapping("/download/{filename}")
     public ResponseEntity<Resource> download(@PathVariable String filename) throws IOException {
         Path path = Paths.get("uploads").resolve(filename);
         Resource resource = new UrlResource(path.toUri());
         return ResponseEntity.ok()
             .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=\"" + filename + "\"")
             .contentType(MediaType.APPLICATION_OCTET_STREAM)
             .body(resource);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

109. ### How do you implement pagination?

     Use Spring Data's `Pageable` and `Page<T>`. The controller accepts a `Pageable`; the repository returns a `Page`.

     ```java
     @GetMapping("/products")
     public Page<ProductDTO> list(@PageableDefault(size = 20, sort = "name") Pageable pageable) {
         return repository.findAll(pageable).map(mapper::toDto);
     }
     // GET /products?page=0&size=20&sort=name,asc
     ```

     **[⬆ Back to Top](#table-of-contents)**

110. ### How do you implement sorting?

     Use `Sort` or a `Pageable` that carries sort info; clients can pass `sort=field,direction`.

     ```java
     Pageable pageable = PageRequest.of(0, 20, Sort.by("price").descending().and(Sort.by("name")));
     Page<Product> page = repository.findAll(pageable);
     // Or via request: GET /products?sort=price,desc&sort=name,asc
     ```

     **[⬆ Back to Top](#table-of-contents)**

111. ### How do you version REST APIs?

     | Strategy | Example |
     | --- | --- |
     | **URI versioning** | `/api/v1/users`, `/api/v2/users` |
     | **Header versioning** | `X-API-Version: 2` |
     | **Parameter versioning** | `/users?version=2` |
     | **Media-type versioning** | `Accept: application/vnd.company.v2+json` |

     ```java
     @GetMapping("/v1/users/{id}")
     public UserV1 v1(@PathVariable Long id) { return service.findV1(id); }

     @GetMapping("/v2/users/{id}")
     public UserV2 v2(@PathVariable Long id) { return service.findV2(id); }
     ```

     URI versioning is the most explicit and widely used.

     **[⬆ Back to Top](#table-of-contents)**

112. ### What are HATEOAS APIs?

     **HATEOAS** (Hypermedia as the Engine of Application State) embeds links to related actions/resources in responses, letting clients navigate the API dynamically. Use `spring-boot-starter-hateoas`.

     ```java
     @GetMapping("/users/{id}")
     public EntityModel<UserDTO> get(@PathVariable Long id) {
         UserDTO user = service.find(id);
         return EntityModel.of(user,
             linkTo(methodOn(UserController.class).get(id)).withSelfRel(),
             linkTo(methodOn(UserController.class).list()).withRel("users"));
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

113. ### What is idempotency?

     An operation is **idempotent** if making it multiple times has the same effect as making it once. In HTTP, GET, PUT, and DELETE should be idempotent; POST typically is not. Design endpoints so repeated calls do not cause unintended side effects — e.g., use an idempotency key for payment creation.

     ```java
     @PostMapping("/payments")
     public PaymentDTO create(@RequestHeader("Idempotency-Key") String key,
                              @RequestBody PaymentRequest req) {
         return service.createIfAbsent(key, req); // same key -> same result, no double charge
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

114. ### How do you design RESTful APIs?

     - Use **nouns** for resources (`/orders`), not verbs.
     - Use **HTTP methods** to express operations (GET/POST/PUT/PATCH/DELETE).
     - Keep services **stateless**.
     - Return **standard status codes** and meaningful error bodies.
     - Support **filtering, sorting, pagination** via query params.
     - Use **DTOs**, proper `Content-Type`/`Accept` headers, and version your API.

     **[⬆ Back to Top](#table-of-contents)**

115. ### What is a DTO?

     A **Data Transfer Object** is a simple POJO used to move data between layers or across the API boundary. DTOs decouple your API contract from internal entities, letting you control exposed fields and evolve the persistence model independently.

     ```java
     public record UserDTO(Long id, String name, String email) { }
     ```

     **[⬆ Back to Top](#table-of-contents)**

116. ### Why should entities not be exposed directly?

     - Entities may contain **sensitive fields** (password hashes, internal flags).
     - They are **coupled to the schema** — changes break API clients.
     - **Lazy-loaded associations** can trigger `LazyInitializationException` or accidental N+1 queries during serialization.

     DTOs give you control over the exposed shape and support safe API evolution.

     **[⬆ Back to Top](#table-of-contents)**

117. ### How do you map DTOs?

     Map manually, or use **MapStruct** (compile-time, fast) or ModelMapper (runtime, reflection-based).

     ```java
     @Mapper(componentModel = "spring")
     public interface UserMapper {
         UserDTO toDto(User entity);
         User toEntity(UserDTO dto);
     }
     // Inject the generated UserMapper bean and call mapper.toDto(user)
     ```

     **[⬆ Back to Top](#table-of-contents)**

118. ### What is Jackson?

     **Jackson** is the JSON library Spring Boot auto-configures as the default `HttpMessageConverter`. It serializes Java objects to JSON and back, configurable with annotations and modules (e.g., `JavaTimeModule` for `java.time`).

     ```java
     public record Order(
         @JsonProperty("order_id") Long id,
         @JsonIgnore String internalToken,
         @JsonFormat(pattern = "yyyy-MM-dd") LocalDate date) { }
     ```

     **[⬆ Back to Top](#table-of-contents)**

119. ### How does JSON serialization work?

     When a controller returns an object, `MappingJackson2HttpMessageConverter` checks the `Accept` header, then uses Jackson's `ObjectMapper` to serialize the object — via its getters and annotations — into JSON written to the response stream. On input, it deserializes the request body into the parameter type.

     **[⬆ Back to Top](#table-of-contents)**

120. ### How do you customize JSON responses?

     - Field-level: `@JsonProperty`, `@JsonIgnore`, `@JsonInclude`, `@JsonFormat`, `@JsonView`.
     - Custom `JsonSerializer<T>`/`JsonDeserializer<T>` registered via a module.
     - Configure the global `ObjectMapper` bean or use properties.

     ```java
     @Bean
     public Jackson2ObjectMapperBuilderCustomizer jsonCustomizer() {
         return builder -> {
             builder.serializationInclusion(JsonInclude.Include.NON_NULL);
             builder.featuresToDisable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
         };
     }
     ```
     ```properties
     spring.jackson.default-property-inclusion=non_null
     spring.jackson.serialization.write-dates-as-timestamps=false
     ```

     **[⬆ Back to Top](#table-of-contents)**


## Exception Handling

121. ### How do you handle exceptions globally?

     Use `@RestControllerAdvice` with `@ExceptionHandler` methods to centralize exception handling across all controllers, returning consistent error responses.

     ```java
     @RestControllerAdvice
     public class GlobalExceptionHandler {

         @ExceptionHandler(ResourceNotFoundException.class)
         public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex) {
             ErrorResponse error = new ErrorResponse(LocalDateTime.now(),
                 HttpStatus.NOT_FOUND.value(), "Not Found", ex.getMessage());
             return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
         }

         @ExceptionHandler(Exception.class)
         public ResponseEntity<ErrorResponse> handleGeneric(Exception ex) {
             ErrorResponse error = new ErrorResponse(LocalDateTime.now(),
                 HttpStatus.INTERNAL_SERVER_ERROR.value(), "Internal Error", "Unexpected error");
             return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(error);
         }
     }

     public record ErrorResponse(LocalDateTime timestamp, int status, String error, String message) { }
     ```

     **[⬆ Back to Top](#table-of-contents)**

122. ### What is @ControllerAdvice?

     `@ControllerAdvice` is a specialized `@Component` that applies cross-cutting concerns — `@ExceptionHandler`, `@ModelAttribute`, `@InitBinder` — across multiple controllers. It centralizes exception handling and shared model setup. You can scope it to specific packages or annotations.

     ```java
     @ControllerAdvice(basePackages = "com.example.api")
     public class ApiAdvice { }
     ```

     **[⬆ Back to Top](#table-of-contents)**

123. ### What is @RestControllerAdvice?

     `@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`. Its handler methods return objects serialized directly to JSON, making it the natural choice for REST error handling.

     **[⬆ Back to Top](#table-of-contents)**

124. ### What is @ExceptionHandler?

     `@ExceptionHandler` marks a method that handles specific exception types thrown by controllers. Placed in a controller or `@(Rest)ControllerAdvice`, it intercepts the exception and returns a custom response, preventing it from reaching the client unhandled.

     ```java
     @ExceptionHandler({IllegalArgumentException.class, IllegalStateException.class})
     public ResponseEntity<ErrorResponse> handleBadInput(RuntimeException ex) {
         return ResponseEntity.badRequest()
             .body(new ErrorResponse(LocalDateTime.now(), 400, "Bad Request", ex.getMessage()));
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

125. ### How do you return custom error responses?

     Define an error DTO (timestamp, status, message, optional field errors) and return it from an `@ExceptionHandler` with the right status.

     ```java
     @ExceptionHandler(ResourceNotFoundException.class)
     public ResponseEntity<ErrorResponse> handleNotFound(ResourceNotFoundException ex,
                                                         HttpServletRequest req) {
         ErrorResponse error = new ErrorResponse(
             LocalDateTime.now(), HttpStatus.NOT_FOUND.value(),
             "Not Found", ex.getMessage() + " [path=" + req.getRequestURI() + "]");
         return ResponseEntity.status(HttpStatus.NOT_FOUND).body(error);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

126. ### What is the Problem Details API in Spring Boot 3?

     Spring Boot 3 supports **RFC 7807 Problem Details**, a standardized error format with fields `type`, `title`, `status`, `detail`, and `instance`. Enable it and optionally return `ProblemDetail` directly.

     ```properties
     spring.mvc.problemdetails.enabled=true
     ```
     ```java
     @ExceptionHandler(ResourceNotFoundException.class)
     public ProblemDetail handleNotFound(ResourceNotFoundException ex) {
         ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
         pd.setTitle("Resource Not Found");
         pd.setType(URI.create("https://api.example.com/errors/not-found"));
         pd.setProperty("timestamp", Instant.now());
         return pd;
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

127. ### How do you handle validation exceptions?

     `@Valid` on a request body throws `MethodArgumentNotValidException`; constraints on params throw `ConstraintViolationException`. Handle them in advice and return field-level messages.

     ```java
     @ExceptionHandler(MethodArgumentNotValidException.class)
     public ResponseEntity<Map<String, String>> handleValidation(MethodArgumentNotValidException ex) {
         Map<String, String> errors = new HashMap<>();
         ex.getBindingResult().getFieldErrors()
           .forEach(fe -> errors.put(fe.getField(), fe.getDefaultMessage()));
         return ResponseEntity.badRequest().body(errors);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

128. ### How do you create custom exceptions?

     Extend `RuntimeException` (unchecked) and add any fields you need. Optionally annotate with `@ResponseStatus` for a default status.

     ```java
     @ResponseStatus(HttpStatus.NOT_FOUND)
     public class ResourceNotFoundException extends RuntimeException {
         public ResourceNotFoundException(String resource, Object id) {
             super(resource + " not found with id " + id);
         }
     }
     // Usage: throw new ResourceNotFoundException("User", 42);
     ```

     **[⬆ Back to Top](#table-of-contents)**

129. ### Checked vs Unchecked exceptions?

     | | Checked | Unchecked (Runtime) |
     | --- | --- | --- |
     | Base class | `Exception` | `RuntimeException` |
     | Compile-time check | Must be declared/caught | Not required |
     | Spring usage | Rare | Preferred |
     | Transaction rollback | Not rolled back by default | Rolled back by default |

     In Spring, unchecked exceptions are preferred — they propagate cleanly through proxies and trigger automatic rollback. Note: `@Transactional` rolls back on `RuntimeException`/`Error` but **not** checked exceptions unless you set `rollbackFor`.

     **[⬆ Back to Top](#table-of-contents)**

130. ### What is exception translation?

     Spring's **data access exception translation** converts vendor-specific checked exceptions (e.g., `SQLException`) into its unified, unchecked `DataAccessException` hierarchy. This decouples your code from a specific database's error types. It is triggered on `@Repository`-annotated beans.

     **[⬆ Back to Top](#table-of-contents)**

131. ### How do repositories translate SQL exceptions?

     A `PersistenceExceptionTranslationPostProcessor` wraps `@Repository` beans in a proxy that catches persistence/SQL exceptions and rethrows the matching `DataAccessException` subtype (e.g., `DataIntegrityViolationException`, `DuplicateKeyException`). Spring Data repositories get this automatically.

     **[⬆ Back to Top](#table-of-contents)**

132. ### What is ResponseStatusException?

     A built-in runtime exception carrying an HTTP status and optional reason, throwable directly from controllers without writing an `@ExceptionHandler`.

     ```java
     @GetMapping("/users/{id}")
     public UserDTO get(@PathVariable Long id) {
         return service.findOptional(id)
             .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND, "User not found"));
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

133. ### How do you log exceptions?

     Use SLF4J with Logback/Log4j2. Log at the appropriate layer with context (correlation IDs), and log in `@ExceptionHandler` before returning. Avoid logging the same exception repeatedly at multiple layers.

     ```java
     private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

     @ExceptionHandler(Exception.class)
     public ResponseEntity<ErrorResponse> handle(Exception ex) {
         log.error("Unhandled exception processing request", ex); // include stack trace
         return ResponseEntity.status(500)
             .body(new ErrorResponse(LocalDateTime.now(), 500, "Internal Error", "Unexpected error"));
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

134. ### How do you avoid exception swallowing?

     Never catch an exception and silently ignore it. Always **log or rethrow**. When catching in lower layers, wrap in a domain-specific exception (preserving the cause) and propagate.

     ```java
     try {
         externalClient.call();
     } catch (IOException e) {
         throw new IntegrationException("Failed to call external service", e); // preserve cause
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

135. ### What are best practices for exception handling?

     - Use **custom domain exceptions** for business errors.
     - **Centralize** handling with `@RestControllerAdvice`.
     - Return **meaningful, consistent** error responses (status, message, code).
     - Do **not leak internal details** (stack traces, SQL) to clients.
     - **Log** with contextual info (correlation IDs).
     - **Separate** validation (400) from server errors (500).
     - Adopt **Problem Details (RFC 7807)** in Spring Boot 3.

     **[⬆ Back to Top](#table-of-contents)**


## Validation

136. ### What is Bean Validation?

     **Bean Validation** (JSR 380 / Jakarta Validation) is a standard for declaring constraints on object fields with annotations. **Hibernate Validator** is the reference implementation. You annotate fields and trigger validation with `@Valid`/`@Validated` or programmatically via a `Validator`.

     ```java
     public record UserDTO(
         @NotBlank String name,
         @Email String email,
         @Min(18) int age) { }
     ```

     **[⬆ Back to Top](#table-of-contents)**

137. ### What is Jakarta Validation?

     **Jakarta Validation** is the renamed Bean Validation spec under Jakarta EE. In Spring Boot 3 the package moved from `javax.validation` to `jakarta.validation`; the annotations and usage are otherwise the same. Add `spring-boot-starter-validation` to get Hibernate Validator.

     **[⬆ Back to Top](#table-of-contents)**

138. ### What is @Valid?

     `@Valid` (from Jakarta) triggers validation of a method parameter — typically a request body or nested object. On failure, Spring throws `MethodArgumentNotValidException`.

     ```java
     @PostMapping("/users")
     public ResponseEntity<UserDTO> create(@Valid @RequestBody UserDTO dto) {
         return ResponseEntity.status(201).body(service.save(dto));
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

139. ### What is @Validated?

     `@Validated` (from Spring) works like `@Valid` but adds support for **validation groups** and can be placed at class level (e.g., on a controller or `@ConfigurationProperties` class) to validate method parameters.

     ```java
     @RestController
     @Validated // enables param-level constraint validation
     public class SearchController {
         @GetMapping("/search")
         public List<?> search(@RequestParam @NotBlank @Size(min = 3) String q) {
             return service.search(q);
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

140. ### What is @NotNull?

     Ensures a field is not `null` (but allows empty strings/collections). Validation fails with a configurable message if the value is `null`.

     ```java
     @NotNull(message = "Customer ID is required")
     private Long customerId;
     ```

     **[⬆ Back to Top](#table-of-contents)**

141. ### What is @NotBlank?

     Ensures a `String` is not null **and** contains at least one non-whitespace character. Best for required text fields.

     ```java
     @NotBlank(message = "Name must not be blank")
     private String name;
     ```

     **[⬆ Back to Top](#table-of-contents)**

142. ### What is @NotEmpty?

     Ensures a collection, map, array, or string is not null and has size/length > 0. Unlike `@NotBlank`, a string of spaces passes `@NotEmpty`.

     ```java
     @NotEmpty(message = "At least one item is required")
     private List<OrderItem> items;
     ```

     **[⬆ Back to Top](#table-of-contents)**

143. ### What is @Size?

     Constrains the size/length of a string, collection, map, or array between `min` and `max`.

     ```java
     @Size(min = 8, max = 64, message = "Password must be 8-64 characters")
     private String password;
     ```

     **[⬆ Back to Top](#table-of-contents)**

144. ### What is @Pattern?

     Validates that a `String` matches a regular expression.

     ```java
     @Pattern(regexp = "^[A-Z]{3}\\d{3}$", message = "Code must be 3 letters + 3 digits")
     private String code; // e.g., ABC123
     ```

     **[⬆ Back to Top](#table-of-contents)**

145. ### What is @Email?

     Validates that a `String` is a well-formed email address.

     ```java
     @Email(message = "Must be a valid email")
     @NotBlank
     private String email;
     ```

     **[⬆ Back to Top](#table-of-contents)**

146. ### How do you create custom validators?

     Define an annotation and a `ConstraintValidator` implementation.

     ```java
     @Target({ ElementType.FIELD, ElementType.PARAMETER })
     @Retention(RetentionPolicy.RUNTIME)
     @Constraint(validatedBy = AdultValidator.class)
     public @interface Adult {
         String message() default "Must be 18 or older";
         Class<?>[] groups() default {};
         Class<? extends Payload>[] payload() default {};
     }

     public class AdultValidator implements ConstraintValidator<Adult, LocalDate> {
         @Override
         public boolean isValid(LocalDate dob, ConstraintValidatorContext ctx) {
             return dob != null && Period.between(dob, LocalDate.now()).getYears() >= 18;
         }
     }
     // Usage: @Adult private LocalDate dateOfBirth;
     ```

     **[⬆ Back to Top](#table-of-contents)**

147. ### What are validation groups?

     **Validation groups** let you apply different constraints in different contexts (e.g., create vs. update) by tagging constraints with marker interfaces and validating against a group.

     ```java
     public interface OnCreate { }
     public interface OnUpdate { }

     public class UserDTO {
         @Null(groups = OnCreate.class)      // must be null when creating
         @NotNull(groups = OnUpdate.class)   // must be present when updating
         private Long id;
         @NotBlank(groups = { OnCreate.class, OnUpdate.class })
         private String name;
     }

     @PostMapping("/users")
     public UserDTO create(@Validated(OnCreate.class) @RequestBody UserDTO dto) { return dto; }
     ```

     **[⬆ Back to Top](#table-of-contents)**

148. ### How do you validate request parameters?

     Add `@Validated` at the controller class level and constraint annotations on the parameters. Violations throw `ConstraintViolationException`.

     ```java
     @RestController
     @Validated
     public class ProductController {
         @GetMapping("/products")
         public List<?> list(@RequestParam @Min(1) @Max(100) int size) {
             return service.list(size);
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

149. ### How do you validate path variables?

     Same as request params — `@Validated` on the class, constraints on the `@PathVariable`. Spring converts the path string to the target type before validating.

     ```java
     @GetMapping("/users/{id}")
     public UserDTO get(@PathVariable @Min(1) Long id) { return service.find(id); }
     ```

     **[⬆ Back to Top](#table-of-contents)**

150. ### How do you validate nested objects?

     Place `@Valid` on the nested field so its constraints are also validated (cascade).

     ```java
     public class OrderDTO {
         @NotNull private Long customerId;
         @Valid                       // cascade validation into AddressDTO
         @NotNull private AddressDTO shippingAddress;
     }

     public class AddressDTO {
         @NotBlank private String street;
         @Pattern(regexp = "\\d{5}") private String zip;
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**


## Spring Data JPA & Hibernate

151. ### What is Spring Data JPA?

     **Spring Data JPA** is part of the Spring Data family that simplifies JPA-based data access. It provides repository interfaces that eliminate boilerplate DAO code, derives queries from method names, and supports pagination, sorting, and custom queries.

     ```java
     public interface UserRepository extends JpaRepository<User, Long> {
         Optional<User> findByEmail(String email);          // derived query
         List<User> findByStatusAndAgeGreaterThan(String status, int age);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

152. ### What is Hibernate?

     **Hibernate** is the most widely used ORM framework and the default JPA provider in Spring Boot. It maps Java classes to database tables and handles SQL generation, caching, lazy loading, dirty checking, and transaction integration.

     **[⬆ Back to Top](#table-of-contents)**

153. ### What is ORM?

     **Object-Relational Mapping** bridges the object world and relational tables, letting you work with objects instead of raw SQL. It maps classes to tables, fields to columns, and relationships to foreign keys, while managing identity, state, and transactions.

     **[⬆ Back to Top](#table-of-contents)**

154. ### What is JpaRepository?

     `JpaRepository<T, ID>` is the richest standard repository interface. It extends `PagingAndSortingRepository` and `ListCrudRepository`, adding JPA-specific operations like `flush()`, `saveAndFlush()`, `getReferenceById()`, and batch deletes.

     ```java
     public interface ProductRepository extends JpaRepository<Product, Long> { }
     // Inherits findAll(Pageable), saveAll, flush, deleteAllInBatch, etc.
     ```

     **[⬆ Back to Top](#table-of-contents)**

155. ### What is CrudRepository?

     `CrudRepository<T, ID>` provides the basic CRUD operations: `save`, `findById`, `findAll`, `count`, `delete`, `existsById`. It is the most generic repository, suitable when you don't need paging or JPA-specifics.

     **[⬆ Back to Top](#table-of-contents)**

156. ### What is PagingAndSortingRepository?

     Extends `CrudRepository` and adds `findAll(Pageable)` and `findAll(Sort)` for pagination and sorting. In practice you usually extend `JpaRepository`, which already includes these.

     **[⬆ Back to Top](#table-of-contents)**

157. ### What is EntityManager?

     The JPA `EntityManager` manages the **persistence context**. It provides `persist`, `merge`, `remove`, `find`, query creation, and transaction interaction. Spring wraps it via repositories, but you can inject it for custom operations.

     ```java
     @Repository
     public class CustomOrderRepository {
         @PersistenceContext
         private EntityManager em;

         public List<Order> findRecent(int days) {
             return em.createQuery(
                 "SELECT o FROM Order o WHERE o.createdAt > :since", Order.class)
                 .setParameter("since", LocalDateTime.now().minusDays(days))
                 .getResultList();
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

158. ### What is Persistence Context?

     The **persistence context** is the set of managed entity instances bound to an `EntityManager`/transaction. It tracks entity state, ensures a single identity per row (first-level cache), and synchronizes changes to the database via dirty checking at flush/commit.

     **[⬆ Back to Top](#table-of-contents)**

159. ### What are JPA entity states?

     | State | Description |
     | --- | --- |
     | **Transient (New)** | Not associated with a context, not in the DB |
     | **Managed (Persistent)** | In the context, changes tracked and synced |
     | **Detached** | Was managed, now outside an active context |
     | **Removed** | Marked for deletion, removed at flush/commit |

     ```java
     User u = new User("a@x.com");   // transient
     em.persist(u);                  // managed
     em.detach(u);                   // detached
     em.remove(em.merge(u));         // removed
     ```

     **[⬆ Back to Top](#table-of-contents)**

160. ### What is the first-level cache?

     The **first-level cache** is the persistence context itself, scoped to a single `EntityManager`/transaction. Repeated `find()` calls for the same ID within one context return the same instance without re-querying the database, guaranteeing identity and reducing queries.

     **[⬆ Back to Top](#table-of-contents)**

161. ### What is the second-level cache?

     An optional cache shared **across** persistence contexts/sessions, backed by providers like EHCache, Caffeine, or Hazelcast. It caches entity data between transactions to avoid repeated DB hits. Enable via Hibernate config and annotate cacheable entities.

     ```java
     @Entity
     @Cacheable
     @org.hibernate.annotations.Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
     public class Country { }
     ```

     **[⬆ Back to Top](#table-of-contents)**

162. ### What is dirty checking?

     **Dirty checking** is Hibernate's mechanism for detecting changes to managed entities. At flush time it compares each entity's current state against a snapshot taken when it was loaded, and issues `UPDATE` statements only for changed entities/fields — no explicit `save()` call is required.

     ```java
     @Transactional
     public void rename(Long id, String name) {
         User u = repo.findById(id).orElseThrow();
         u.setName(name); // dirty checking issues the UPDATE automatically at commit
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

163. ### What is lazy loading?

     Associations marked `FetchType.LAZY` are not loaded until first accessed. Hibernate returns a proxy and runs the query on access, improving performance by avoiding unnecessary joins. Accessing a lazy association outside an active session causes `LazyInitializationException`.

     ```java
     @OneToMany(mappedBy = "customer", fetch = FetchType.LAZY)
     private List<Order> orders; // loaded only when getOrders() is touched
     ```

     **[⬆ Back to Top](#table-of-contents)**

164. ### What is eager loading?

     `FetchType.EAGER` loads the association immediately with its owner. Use it only when the related data is always needed; overusing eager fetching creates large joins and degrades performance. `@ManyToOne`/`@OneToOne` default to EAGER; `@OneToMany`/`@ManyToMany` default to LAZY.

     **[⬆ Back to Top](#table-of-contents)**

165. ### What are N+1 query problems?

     The **N+1 problem** occurs when loading N parent rows triggers one query for the parents plus one additional query per parent to load a lazy association — N+1 total queries. It's a common performance killer when iterating over a collection that lazily loads children.

     ```java
     // 1 query for orders + N queries (one per order) for items -> N+1
     for (Order o : orderRepo.findAll()) {
         o.getItems().size();
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

166. ### How do you solve N+1 issues?

     - **JPQL fetch join:** load parent + children in one query.
     - **`@EntityGraph`:** declaratively fetch associations for a query.
     - **Batch fetching:** `hibernate.default_batch_fetch_size` to load children in batches.

     ```java
     public interface OrderRepository extends JpaRepository<Order, Long> {
         @Query("SELECT o FROM Order o JOIN FETCH o.items WHERE o.status = :status")
         List<Order> findWithItems(@Param("status") String status);

         @EntityGraph(attributePaths = {"items", "customer"})
         List<Order> findByStatus(String status);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

167. ### What is @Entity?

     `@Entity` marks a class as a JPA entity mapped to a table. It needs a no-arg constructor, must not be `final`, and must declare an identifier (`@Id` or `@EmbeddedId`).

     ```java
     @Entity
     public class Product {
         @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
         private Long id;
         private String name;
         private BigDecimal price;
         // no-arg constructor + getters/setters
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

168. ### What is @Table?

     `@Table` customizes the mapped table name, schema, and unique constraints/indexes.

     ```java
     @Entity
     @Table(name = "app_users", schema = "public",
            uniqueConstraints = @UniqueConstraint(columnNames = "email"))
     public class User { }
     ```

     **[⬆ Back to Top](#table-of-contents)**

169. ### What is @Id?

     `@Id` marks the primary key field. Each entity must have exactly one `@Id` (or an `@EmbeddedId` for composite keys).

     ```java
     @Id
     private Long id;
     ```

     **[⬆ Back to Top](#table-of-contents)**

170. ### What is @GeneratedValue?

     `@GeneratedValue` defines how the primary key is generated:

     | Strategy | Behavior |
     | --- | --- |
     | `IDENTITY` | DB auto-increment column |
     | `SEQUENCE` | DB sequence (best for Postgres/Oracle) |
     | `TABLE` | Dedicated key table (portable, slow) |
     | `AUTO` | Provider chooses |

     ```java
     @Id
     @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "user_seq")
     @SequenceGenerator(name = "user_seq", sequenceName = "user_sequence", allocationSize = 50)
     private Long id;
     ```

     **[⬆ Back to Top](#table-of-contents)**

171. ### What are JPA relationships?

     JPA models cardinality between entities with `@OneToOne`, `@OneToMany`, `@ManyToOne`, and `@ManyToMany`. You define the owning side (which holds the foreign key) and use `mappedBy` on the inverse side.

     **[⬆ Back to Top](#table-of-contents)**

172. ### Explain One-to-One mapping

     One entity relates to exactly one of another. The owning side holds the `@JoinColumn` (foreign key).

     ```java
     @Entity
     public class User {
         @Id @GeneratedValue private Long id;
         @OneToOne(cascade = CascadeType.ALL)
         @JoinColumn(name = "profile_id")
         private Profile profile;
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

173. ### Explain One-to-Many mapping

     One parent relates to many children. The `@ManyToOne` side owns the foreign key; the `@OneToMany` side uses `mappedBy`.

     ```java
     @Entity
     public class Customer {
         @Id @GeneratedValue private Long id;
         @OneToMany(mappedBy = "customer", cascade = CascadeType.ALL, orphanRemoval = true)
         private List<Order> orders = new ArrayList<>();
     }

     @Entity
     public class Order {
         @Id @GeneratedValue private Long id;
         @ManyToOne(fetch = FetchType.LAZY)
         @JoinColumn(name = "customer_id")
         private Customer customer;
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

174. ### Explain Many-to-One mapping

     The inverse of one-to-many: many children reference one parent. It is the owning side and typically defines `@JoinColumn`.

     ```java
     @ManyToOne(fetch = FetchType.LAZY)
     @JoinColumn(name = "customer_id", nullable = false)
     private Customer customer;
     ```

     **[⬆ Back to Top](#table-of-contents)**

175. ### Explain Many-to-Many mapping

     Entities relate to many of each other via a join table.

     ```java
     @Entity
     public class Student {
         @Id @GeneratedValue private Long id;
         @ManyToMany
         @JoinTable(name = "enrollments",
             joinColumns = @JoinColumn(name = "student_id"),
             inverseJoinColumns = @JoinColumn(name = "course_id"))
         private Set<Course> courses = new HashSet<>();
     }
     ```

     For extra columns on the relationship (e.g., enrollment date), model the join table as its own entity with two `@ManyToOne`s.

     **[⬆ Back to Top](#table-of-contents)**

176. ### What is cascade type?

     **Cascade** controls how operations on a parent propagate to associated children: `PERSIST`, `MERGE`, `REMOVE`, `REFRESH`, `DETACH`, or `ALL`.

     ```java
     @OneToMany(mappedBy = "order", cascade = CascadeType.ALL)
     private List<OrderItem> items; // saving/deleting the order cascades to its items
     ```

     **[⬆ Back to Top](#table-of-contents)**

177. ### What is orphan removal?

     `orphanRemoval = true` deletes a child entity automatically when it is removed from the parent's collection (orphaned). It differs from `CascadeType.REMOVE`: orphan removal also triggers on disassociation, not just parent deletion.

     ```java
     @OneToMany(mappedBy = "order", orphanRemoval = true)
     private List<OrderItem> items;
     // order.getItems().remove(item) -> the item row is deleted
     ```

     **[⬆ Back to Top](#table-of-contents)**

178. ### What is JPQL?

     **Java Persistence Query Language** is an object-oriented query language operating on entities (not tables). The provider translates it to SQL.

     ```java
     @Query("SELECT p FROM Product p WHERE p.price > :min ORDER BY p.name")
     List<Product> findExpensive(@Param("min") BigDecimal min);
     ```

     **[⬆ Back to Top](#table-of-contents)**

179. ### What is Criteria API?

     A **type-safe, programmatic** way to build queries via `CriteriaBuilder`, avoiding string concatenation — useful for dynamic queries, though verbose.

     ```java
     CriteriaBuilder cb = em.getCriteriaBuilder();
     CriteriaQuery<Product> cq = cb.createQuery(Product.class);
     Root<Product> root = cq.from(Product.class);
     cq.select(root).where(cb.greaterThan(root.get("price"), new BigDecimal("100")));
     List<Product> result = em.createQuery(cq).getResultList();
     ```

     **[⬆ Back to Top](#table-of-contents)**

180. ### What are Specifications?

     Spring Data's `Specification<T>` wraps the Criteria API for composable, dynamic queries combined with `and()`/`or()`. The repository extends `JpaSpecificationExecutor`.

     ```java
     public class UserSpecs {
         public static Specification<User> hasStatus(String status) {
             return (root, query, cb) -> cb.equal(root.get("status"), status);
         }
         public static Specification<User> olderThan(int age) {
             return (root, query, cb) -> cb.greaterThan(root.get("age"), age);
         }
     }
     // repo.findAll(hasStatus("ACTIVE").and(olderThan(18)));
     ```

     **[⬆ Back to Top](#table-of-contents)**

181. ### What is QueryDSL?

     **QueryDSL** is a third-party library that generates metamodel "Q" types for compile-time-safe, fluent queries. Spring Data integrates via `QuerydslPredicateExecutor`.

     ```java
     QUser user = QUser.user;
     BooleanExpression predicate = user.status.eq("ACTIVE").and(user.age.gt(18));
     Iterable<User> users = userRepository.findAll(predicate);
     ```

     **[⬆ Back to Top](#table-of-contents)**

182. ### What is a native query?

     A **native query** is raw SQL executed directly, for vendor-specific syntax or performance tuning.

     ```java
     @Query(value = "SELECT * FROM users WHERE email = :email", nativeQuery = true)
     Optional<User> findByEmailNative(@Param("email") String email);
     ```

     **[⬆ Back to Top](#table-of-contents)**

183. ### What is optimistic locking?

     **Optimistic locking** assumes conflicts are rare. A `@Version` field is included in the `UPDATE ... WHERE version = ?`; if the version changed (another transaction updated the row), zero rows match and an `OptimisticLockException` is thrown. No DB lock is held.

     ```java
     @Entity
     public class Account {
         @Id private Long id;
         private BigDecimal balance;
         @Version private long version; // checked and incremented on each update
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

184. ### What is pessimistic locking?

     **Pessimistic locking** locks the row at the database level (`SELECT ... FOR UPDATE`) so other transactions cannot modify it until release. Use it for high-contention writes where conflicts are likely.

     ```java
     public interface AccountRepository extends JpaRepository<Account, Long> {
         @Lock(LockModeType.PESSIMISTIC_WRITE)
         @Query("SELECT a FROM Account a WHERE a.id = :id")
         Account findByIdForUpdate(@Param("id") Long id);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

185. ### What is @Version?

     `@Version` marks a field used for optimistic locking. Hibernate increments it on every update and includes it in the `WHERE` clause. It can be `int`/`Integer`/`long`/`Long`/`Timestamp`.

     **[⬆ Back to Top](#table-of-contents)**

186. ### What are transactions?

     A **transaction** is an atomic unit of work — it either fully commits or fully rolls back, preserving ACID guarantees. In Spring you declare boundaries with `@Transactional`; Spring commits on success and rolls back on unchecked exceptions.

     ```java
     @Service
     public class TransferService {
         @Transactional
         public void transfer(Long from, Long to, BigDecimal amount) {
             accountRepo.debit(from, amount);
             accountRepo.credit(to, amount); // both succeed or both roll back
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

187. ### What is transaction propagation?

     **Propagation** defines how a transactional method behaves relative to an existing transaction.

     | Propagation | Behavior |
     | --- | --- |
     | `REQUIRED` (default) | Join existing, else create new |
     | `REQUIRES_NEW` | Always start a new transaction (suspend current) |
     | `NESTED` | Nested transaction with savepoints |
     | `SUPPORTS` | Join if present, else non-transactional |
     | `MANDATORY` | Must run within an existing transaction |
     | `NEVER` | Must run without a transaction |
     | `NOT_SUPPORTED` | Suspend any existing transaction |

     ```java
     @Transactional(propagation = Propagation.REQUIRES_NEW)
     public void auditLog(String event) { auditRepo.save(new Audit(event)); }
     ```

     **[⬆ Back to Top](#table-of-contents)**

188. ### What is transaction isolation?

     **Isolation** controls visibility of concurrent changes:

     | Level | Prevents |
     | --- | --- |
     | `READ_UNCOMMITTED` | Nothing (dirty reads possible) |
     | `READ_COMMITTED` | Dirty reads |
     | `REPEATABLE_READ` | Dirty + non-repeatable reads |
     | `SERIALIZABLE` | Dirty + non-repeatable + phantom reads |

     Higher isolation reduces anomalies but lowers concurrency.

     ```java
     @Transactional(isolation = Isolation.REPEATABLE_READ)
     public void process() { /* ... */ }
     ```

     **[⬆ Back to Top](#table-of-contents)**

189. ### What is @Transactional?

     `@Transactional` declares transactional boundaries on a class or method. Attributes include `propagation`, `isolation`, `readOnly`, `timeout`, and `rollbackFor`. Spring AOP proxies intercept the call to manage commit/rollback.

     ```java
     @Transactional(readOnly = true, timeout = 5)
     public List<Order> listOrders() { return orderRepo.findAll(); }

     @Transactional(rollbackFor = BusinessException.class) // roll back on checked exception too
     public void process() throws BusinessException { /* ... */ }
     ```

     **[⬆ Back to Top](#table-of-contents)**

190. ### How does transaction management work internally?

     Spring wraps `@Transactional` beans in an AOP proxy. When a transactional method is called through the proxy, the proxy obtains a `PlatformTransactionManager` (e.g., `JpaTransactionManager`), begins a transaction, binds it to the current thread, executes the method, then commits on success or rolls back on an unchecked exception. Self-invocation (`this.method()`) bypasses the proxy, so the transaction won't start — a common pitfall (see Q321).

     **[⬆ Back to Top](#table-of-contents)**


## Spring Security

191. ### What is Spring Security?

     **Spring Security** is a comprehensive framework providing authentication, authorization, and protection against common exploits (CSRF, session fixation, clickjacking). At its core it is a chain of servlet filters that intercept requests, establish identity, and enforce access rules before requests reach your controllers.

     ```java
     @Configuration
     @EnableWebSecurity
     public class SecurityConfig {
         @Bean
         public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
             http
                 .authorizeHttpRequests(auth -> auth
                     .requestMatchers("/public/**").permitAll()
                     .requestMatchers("/admin/**").hasRole("ADMIN")
                     .anyRequest().authenticated())
                 .httpBasic(Customizer.withDefaults());
             return http.build();
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

192. ### How does Spring Security work internally?

     Incoming requests pass through the `FilterChainProxy`, which delegates to an ordered chain of security filters. These filters handle CSRF, extract and verify credentials (authentication), manage the session, and enforce authorization. Only if every filter passes does the request reach the `DispatcherServlet` and your controller. The authenticated `Authentication` is stored in the `SecurityContext`.

     **[⬆ Back to Top](#table-of-contents)**

193. ### What is SecurityFilterChain?

     `SecurityFilterChain` is a bean defining which filters apply to which request patterns. In Spring Security 6 you declare it as a `@Bean` (replacing the deprecated `WebSecurityConfigurerAdapter`), configuring rules through the `HttpSecurity` builder.

     ```java
     @Bean
     public SecurityFilterChain api(HttpSecurity http) throws Exception {
         http
             .securityMatcher("/api/**")
             .csrf(csrf -> csrf.disable())
             .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
             .authorizeHttpRequests(a -> a.anyRequest().authenticated())
             .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()));
         return http.build();
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

194. ### What is authentication?

     **Authentication** verifies *who* a user is — typically by validating credentials (username/password, token, certificate). The `AuthenticationManager` delegates to one or more `AuthenticationProvider`s; on success it produces an `Authentication` object stored in the `SecurityContext`.

     **[⬆ Back to Top](#table-of-contents)**

195. ### What is authorization?

     **Authorization** decides *what* an authenticated user may do. After authentication, Spring checks the user's roles/authorities against the requested resource. If insufficient, it returns **403 Forbidden**; if unauthenticated, **401 Unauthorized**.

     **[⬆ Back to Top](#table-of-contents)**

196. ### What is AuthenticationManager?

     `AuthenticationManager` processes an authentication request. Its main implementation, `ProviderManager`, holds a list of `AuthenticationProvider`s and tries each until one succeeds (e.g., `DaoAuthenticationProvider` for DB users, an LDAP provider, a JWT provider).

     ```java
     @Bean
     public AuthenticationManager authenticationManager(AuthenticationConfiguration cfg)
             throws Exception {
         return cfg.getAuthenticationManager();
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

197. ### What is UserDetailsService?

     `UserDetailsService` retrieves user data during authentication via `loadUserByUsername`, returning a `UserDetails` (username, hashed password, authorities). `DaoAuthenticationProvider` uses it.

     ```java
     @Service
     public class JpaUserDetailsService implements UserDetailsService {
         private final UserRepository repo;
         public JpaUserDetailsService(UserRepository repo) { this.repo = repo; }

         @Override
         public UserDetails loadUserByUsername(String username) {
             User u = repo.findByEmail(username)
                 .orElseThrow(() -> new UsernameNotFoundException(username));
             return org.springframework.security.core.userdetails.User
                 .withUsername(u.getEmail())
                 .password(u.getPasswordHash())
                 .authorities(u.getRoles().toArray(new String[0]))
                 .build();
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

198. ### What is PasswordEncoder?

     `PasswordEncoder` hashes and verifies passwords. Always store strongly hashed passwords (never plaintext). `BCryptPasswordEncoder` is the common default; `DelegatingPasswordEncoder` supports multiple algorithms via an `{id}` prefix.

     ```java
     @Bean
     public PasswordEncoder passwordEncoder() {
         return new BCryptPasswordEncoder(12); // strength/work factor
     }
     // Encode: encoder.encode(rawPassword); Verify: encoder.matches(raw, hash);
     ```

     **[⬆ Back to Top](#table-of-contents)**

199. ### BCrypt vs PBKDF2?

     Both are adaptive, salted hashing algorithms for password storage. **BCrypt** uses the Blowfish cipher with a configurable work factor and is the de facto Java default. **PBKDF2** uses HMAC with many iterations and is often required for FIPS/government compliance. Argon2 and SCrypt are modern, memory-hard alternatives. Choose based on compliance needs; all are far better than fast hashes like SHA-256.

     **[⬆ Back to Top](#table-of-contents)**

200. ### What is JWT?

     A **JSON Web Token** is a compact, URL-safe, signed token for stateless authentication. It has three parts — header, payload (claims), signature. After login, the server issues a JWT; the client sends it as `Authorization: Bearer <token>`. The server verifies the signature to authenticate without server-side session state.

     **[⬆ Back to Top](#table-of-contents)**

201. ### How do JWT-based authentication systems work?

     1. Client sends credentials to an auth endpoint.
     2. Server authenticates and issues a **signed JWT** with claims (subject, expiry, roles).
     3. Client stores the token and sends it in the `Authorization` header.
     4. Server verifies the signature/expiry on each request, builds an `Authentication`, and authorizes — **no session stored** server-side.

     ```java
     @PostMapping("/auth/login")
     public Map<String, String> login(@RequestBody LoginRequest req) {
         Authentication auth = authManager.authenticate(
             new UsernamePasswordAuthenticationToken(req.username(), req.password()));
         String token = jwtService.generateToken(auth);
         return Map.of("token", token);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

202. ### What are JWT claims?

     **Claims** are key-value statements in the token payload. Standard (registered) claims: `iss` (issuer), `sub` (subject), `exp` (expiration), `iat` (issued-at), `aud` (audience), `nbf` (not-before). You can add custom claims like `roles` or `tenantId`.

     ```java
     String token = Jwts.builder()
         .subject(username)
         .claim("roles", List.of("ROLE_USER"))
         .issuedAt(new Date())
         .expiration(Date.from(Instant.now().plus(1, ChronoUnit.HOURS)))
         .signWith(secretKey)
         .compact();
     ```

     **[⬆ Back to Top](#table-of-contents)**

203. ### How do you validate JWT tokens?

     - Verify the **signature** with the secret/public key.
     - Check **`exp`** and **`nbf`** (timing).
     - Verify **`iss`** and **`aud`**.
     - Extract claims and map to Spring authorities.

     Libraries: JJWT (`io.jsonwebtoken`) or Nimbus. With `oauth2ResourceServer().jwt()`, Spring validates automatically.

     ```java
     Jws<Claims> jws = Jwts.parser().verifyWith(secretKey).build().parseSignedClaims(token);
     String subject = jws.getPayload().getSubject(); // throws if invalid/expired
     ```

     **[⬆ Back to Top](#table-of-contents)**

204. ### What is OAuth2?

     **OAuth2** is an authorization framework letting third-party apps obtain limited access to a service on behalf of a resource owner, without sharing credentials. Spring Security supports the client, resource server, and authorization server roles. Common flows: Authorization Code (web apps) and Client Credentials (machine-to-machine).

     **[⬆ Back to Top](#table-of-contents)**

205. ### What is OpenID Connect?

     **OpenID Connect (OIDC)** is an identity layer on top of OAuth2 that adds authentication. It introduces the `id_token` (a JWT with user identity claims). Providers like Google, Okta, and Keycloak implement OIDC, enabling standardized login and SSO.

     **[⬆ Back to Top](#table-of-contents)**

206. ### What is SSO?

     **Single Sign-On** lets a user authenticate once and access multiple applications without re-logging in. It's implemented via SAML, OAuth2/OIDC, or proprietary mechanisms. Spring Security integrates with SSO providers like Keycloak, Okta, and Azure AD.

     **[⬆ Back to Top](#table-of-contents)**

207. ### What is Keycloak?

     **Keycloak** is an open-source identity and access management server supporting SSO, OAuth2, OIDC, and SAML, with user federation and social login. You integrate it with Spring Boot via `spring-boot-starter-oauth2-client` / `oauth2-resource-server` by pointing to the Keycloak realm's issuer URI.

     **[⬆ Back to Top](#table-of-contents)**

208. ### How do you integrate Keycloak with Spring Boot?

     Add the OAuth2 client/resource-server starter and configure the provider.

     ```yaml
     spring:
       security:
         oauth2:
           client:
             registration:
               keycloak:
                 client-id: myclient
                 client-secret: secret
                 scope: openid, profile
                 provider: keycloak
             provider:
               keycloak:
                 issuer-uri: https://auth.example.com/realms/myrealm
     ```
     ```java
     @Bean
     public SecurityFilterChain chain(HttpSecurity http) throws Exception {
         http.authorizeHttpRequests(a -> a.anyRequest().authenticated())
             .oauth2Login(Customizer.withDefaults())
             .oauth2ResourceServer(o -> o.jwt(Customizer.withDefaults()));
         return http.build();
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

209. ### What is CSRF?

     **Cross-Site Request Forgery** tricks an authenticated user's browser into submitting unwanted requests. Spring Security enables CSRF protection by default for stateful (session-based) apps, using a synchronizer token that must accompany each state-changing request (POST/PUT/DELETE). For stateless JWT APIs, CSRF is typically disabled.

     **[⬆ Back to Top](#table-of-contents)**

210. ### What is CORS?

     **Cross-Origin Resource Sharing** is a browser mechanism controlling cross-origin requests made by scripts. The server declares which origins, methods, and headers are allowed via CORS response headers. Spring provides `@CrossOrigin` and global configuration.

     **[⬆ Back to Top](#table-of-contents)**

211. ### How do you configure CORS?

     - Per controller/method: `@CrossOrigin`.
     - Global: a `CorsConfigurationSource` bean wired into the security filter chain.

     ```java
     @Bean
     public CorsConfigurationSource corsConfigurationSource() {
         CorsConfiguration cfg = new CorsConfiguration();
         cfg.setAllowedOrigins(List.of("https://app.example.com"));
         cfg.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
         cfg.setAllowedHeaders(List.of("*"));
         cfg.setAllowCredentials(true);
         UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
         source.registerCorsConfiguration("/**", cfg);
         return source;
     }
     // In the chain: http.cors(Customizer.withDefaults());
     ```

     **[⬆ Back to Top](#table-of-contents)**

212. ### What is session management?

     **Session management** governs how HTTP sessions are created and used. Policies: `ALWAYS`, `IF_REQUIRED` (default), `NEVER`, `STATELESS`. For JWT/REST APIs, use `STATELESS` so no `HttpSession` is created. It also protects against session fixation and limits concurrent sessions.

     ```java
     http.sessionManagement(sm -> sm
         .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
         .maximumSessions(1));
     ```

     **[⬆ Back to Top](#table-of-contents)**

213. ### Stateless vs Stateful authentication?

     | | Stateful | Stateless |
     | --- | --- | --- |
     | Server stores session | ✅ (`HttpSession`) | ❌ |
     | Scalability | Needs sticky sessions / shared store | Scales freely |
     | Token | Session cookie (`JSESSIONID`) | JWT in header |
     | Best for | Traditional web apps | REST APIs, microservices |

     **[⬆ Back to Top](#table-of-contents)**

214. ### What are security filters?

     **Security filters** are servlet filters that intercept requests to enforce security concerns: CSRF, authentication (`UsernamePasswordAuthenticationFilter`, `BearerTokenAuthenticationFilter`), session management, and authorization (`AuthorizationFilter`). They run in a defined order before the request reaches your controller.

     **[⬆ Back to Top](#table-of-contents)**

215. ### What is filter ordering?

     Filters execute in a fixed order within the `SecurityFilterChain` (e.g., CSRF early, then authentication, then authorization last). Insert custom filters relative to built-ins with `addFilterBefore`/`addFilterAfter`.

     ```java
     http.addFilterBefore(new JwtAuthFilter(jwtService),
                          UsernamePasswordAuthenticationFilter.class);
     ```

     **[⬆ Back to Top](#table-of-contents)**

216. ### What is method-level security?

     Method security secures service methods with annotations like `@PreAuthorize`/`@PostAuthorize`, enabled via `@EnableMethodSecurity`.

     ```java
     @Configuration
     @EnableMethodSecurity
     public class MethodSecurityConfig { }

     @Service
     public class AccountService {
         @PreAuthorize("hasRole('ADMIN')")
         public void closeAccount(Long id) { /* ... */ }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

217. ### What is @PreAuthorize?

     `@PreAuthorize` evaluates a SpEL expression **before** the method runs; access is denied if it returns false. It can reference method arguments and the authentication.

     ```java
     @PreAuthorize("#userId == authentication.name or hasRole('ADMIN')")
     public UserDTO getProfile(String userId) { return service.find(userId); }
     ```

     **[⬆ Back to Top](#table-of-contents)**

218. ### What is @PostAuthorize?

     `@PostAuthorize` evaluates a SpEL expression **after** the method returns, able to inspect the returned object (`returnObject`). Useful for ownership checks on the result.

     ```java
     @PostAuthorize("returnObject.ownerId == authentication.name")
     public Document getDocument(Long id) { return repo.findById(id).orElseThrow(); }
     ```

     **[⬆ Back to Top](#table-of-contents)**

219. ### What is RBAC?

     **Role-Based Access Control** grants permissions based on roles assigned to users. You secure endpoints/methods with `hasRole('ADMIN')` or `hasAuthority('READ_PRIVILEGES')`. Simple and widely used, but coarse-grained.

     ```java
     http.authorizeHttpRequests(a -> a
         .requestMatchers("/admin/**").hasRole("ADMIN")
         .requestMatchers("/reports/**").hasAuthority("REPORT_READ"));
     ```

     **[⬆ Back to Top](#table-of-contents)**

220. ### What is ABAC?

     **Attribute-Based Access Control** evaluates attributes of the subject, resource, action, and context for fine-grained decisions (e.g., "managers can approve expenses under $10k in their department"). In Spring you implement it with rich SpEL expressions or custom `AuthorizationManager`s.

     **[⬆ Back to Top](#table-of-contents)**

221. ### How do you secure REST APIs?

     - Use **HTTPS** everywhere.
     - Authenticate with **JWT/OAuth2** (or API keys for internal).
     - Validate tokens; use **stateless** sessions.
     - Disable CSRF for stateless APIs; restrict **CORS**.
     - Apply **role/authority** checks and method security.
     - Add rate limiting, input validation, and security headers.

     **[⬆ Back to Top](#table-of-contents)**

222. ### How do you secure microservices?

     Use Spring Security **OAuth2 Resource Server** in each service to validate JWTs issued by a central identity provider (Keycloak/Auth0). Enforce edge security and rate limiting at an **API Gateway**, propagate tokens between services, and verify scopes/roles per endpoint. Use mTLS for service-to-service trust where needed.

     **[⬆ Back to Top](#table-of-contents)**

223. ### What is token refresh?

     Access tokens are short-lived. A long-lived **refresh token** lets the client obtain a new access token without re-login. Store refresh tokens securely (HTTP-only cookies or secure storage), rotate them, and invalidate on logout or suspected compromise.

     ```java
     @PostMapping("/auth/refresh")
     public Map<String, String> refresh(@RequestBody RefreshRequest req) {
         String newAccess = jwtService.refresh(req.refreshToken()); // validates + reissues
         return Map.of("token", newAccess);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

224. ### What are security best practices?

     - Hash passwords with **BCrypt/Argon2**; never store plaintext.
     - Enforce **HTTPS** and strong TLS.
     - **Validate inputs** (prevent SQLi, XSS).
     - Apply **least privilege** and method security.
     - Keep **dependencies updated**; scan for CVEs.
     - Set **security headers** (CSP, X-Content-Type-Options, HSTS).
     - **Rate-limit** logins; lock accounts after repeated failures.
     - **Audit and monitor** security events.

     **[⬆ Back to Top](#table-of-contents)**

225. ### How do you troubleshoot authentication issues?

     - Enable debug logging: `logging.level.org.springframework.security=DEBUG`.
     - Verify `UserDetailsService`, `PasswordEncoder`, and endpoint matchers.
     - Inspect the `Authentication` via `SecurityContextHolder.getContext()`.
     - Confirm correct **filter ordering** for custom filters.
     - Test flows with `curl`/Postman; check for 401 vs 403 to distinguish auth vs authz.

     **[⬆ Back to Top](#table-of-contents)**


## Spring Boot Testing

226. ### What are the different testing types in Spring Boot?

     - **Unit testing** — test a class in isolation, mocking dependencies (no Spring context).
     - **Slice testing** — load only a slice of the context (`@WebMvcTest`, `@DataJpaTest`).
     - **Integration testing** — start the full context with `@SpringBootTest`.
     - **End-to-end testing** — exercise the running app over HTTP, often with Testcontainers.

     **[⬆ Back to Top](#table-of-contents)**

227. ### What is unit testing?

     Testing a single class/method in isolation, mocking its collaborators with Mockito — fast, no Spring context.

     ```java
     class PricingServiceTest {
         private final DiscountRepository repo = mock(DiscountRepository.class);
         private final PricingService service = new PricingService(repo);

         @Test
         void appliesDiscount() {
             when(repo.findRate("VIP")).thenReturn(0.10);
             assertThat(service.finalPrice(new BigDecimal("100"), "VIP"))
                 .isEqualByComparingTo("90");
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

228. ### What is integration testing?

     Testing that multiple layers work together by loading a Spring context with `@SpringBootTest`. It validates configuration, bean wiring, and interactions; you can start a real server on a random port or use `MockMvc`.

     **[⬆ Back to Top](#table-of-contents)**

229. ### What is end-to-end testing?

     Testing the whole application as a black box — real HTTP calls against the running app, often with a real database via Testcontainers, validating the full stack including persistence and external integrations.

     **[⬆ Back to Top](#table-of-contents)**

230. ### What is @SpringBootTest?

     `@SpringBootTest` loads the complete application context for integration tests. Set `webEnvironment` to control the server.

     ```java
     @SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
     class OrderApplicationTests {
         @Autowired private TestRestTemplate rest;

         @Test
         void contextLoadsAndReturnsOrders() {
             ResponseEntity<String> res = rest.getForEntity("/api/orders", String.class);
             assertThat(res.getStatusCode()).isEqualTo(HttpStatus.OK);
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

231. ### What is @WebMvcTest?

     A slice test for the MVC layer — loads controllers, advice, filters, and `MockMvc`, but **not** services/repositories. Supply collaborators with `@MockBean`.

     ```java
     @WebMvcTest(UserController.class)
     class UserControllerTest {
         @Autowired private MockMvc mvc;
         @MockBean private UserService service;

         @Test
         void returnsUser() throws Exception {
             when(service.find(1L)).thenReturn(new UserDTO(1L, "Alice", "a@x.com"));
             mvc.perform(get("/api/users/1"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.name").value("Alice"));
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

232. ### What is @DataJpaTest?

     A slice test for the JPA layer — configures an in-memory DB (or a real one with `@AutoConfigureTestDatabase`), repositories, and entity scanning; rolls back after each test. Does not load controllers/services.

     ```java
     @DataJpaTest
     class UserRepositoryTest {
         @Autowired private UserRepository repo;

         @Test
         void findsByEmail() {
             repo.save(new User("a@x.com"));
             assertThat(repo.findByEmail("a@x.com")).isPresent();
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

233. ### What is @MockBean?

     `@MockBean` replaces (or adds) a bean in the test context with a Mockito mock, so slice tests can supply controller/service dependencies without loading real ones.

     ```java
     @MockBean private PaymentGateway gateway;
     ```

     **[⬆ Back to Top](#table-of-contents)**

234. ### What is Mockito?

     **Mockito** is a mocking framework for creating test doubles. Stub behavior with `when(...).thenReturn(...)`, verify interactions with `verify(...)`, and capture arguments with `ArgumentCaptor`.

     ```java
     when(repo.findById(1L)).thenReturn(Optional.of(new User("a@x.com")));
     verify(repo, times(1)).findById(1L);
     ```

     **[⬆ Back to Top](#table-of-contents)**

235. ### What is @Mock?

     A Mockito annotation that creates a mock instance, used with `@ExtendWith(MockitoExtension.class)` for pure unit tests (no Spring).

     ```java
     @ExtendWith(MockitoExtension.class)
     class ServiceTest {
         @Mock private UserRepository repo;
         @InjectMocks private UserService service;
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

236. ### What is @InjectMocks?

     `@InjectMocks` constructs the class under test and injects fields annotated with `@Mock` into it, simplifying unit-test setup.

     **[⬆ Back to Top](#table-of-contents)**

237. ### What are Testcontainers?

     **Testcontainers** is a library that spins up real, throwaway Docker containers (databases, brokers, etc.) for integration tests, then tears them down automatically.

     ```java
     @SpringBootTest
     @Testcontainers
     class RepositoryIT {
         @Container
         static PostgreSQLContainer<?> postgres =
             new PostgreSQLContainer<>("postgres:16");

         @DynamicPropertySource
         static void props(DynamicPropertyRegistry reg) {
             reg.add("spring.datasource.url", postgres::getJdbcUrl);
             reg.add("spring.datasource.username", postgres::getUsername);
             reg.add("spring.datasource.password", postgres::getPassword);
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

238. ### Why use Testcontainers?

     They enable realistic integration tests against the **same engine used in production** (e.g., Postgres, not H2), catching dialect/schema issues. Containers are isolated and disposable, so tests are reproducible without manual DB setup.

     **[⬆ Back to Top](#table-of-contents)**

239. ### How do you test REST APIs?

     For slice tests use `MockMvc` (`@WebMvcTest`); for full integration use `TestRestTemplate`/`WebTestClient` with a running server.

     ```java
     @SpringBootTest(webEnvironment = WebEnvironment.RANDOM_PORT)
     class UserApiIT {
         @Autowired private WebTestClient client;

         @Test
         void listsUsers() {
             client.get().uri("/api/users")
                   .exchange()
                   .expectStatus().isOk()
                   .expectBodyList(UserDTO.class);
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

240. ### How do you test repositories?

     Use `@DataJpaTest` with an in-memory or Testcontainers database, then verify queries and mappings (see Q232).

     **[⬆ Back to Top](#table-of-contents)**

241. ### How do you test service layers?

     Prefer plain unit tests with Mockito, mocking repositories and collaborators to verify business logic — fast and focused (see Q227). Use `@SpringBootTest` only when you need real wiring.

     **[⬆ Back to Top](#table-of-contents)**

242. ### What is MockMvc?

     `MockMvc` tests Spring MVC controllers without starting a server, performing requests and asserting responses via a fluent API. Auto-configured in `@WebMvcTest`.

     ```java
     mvc.perform(post("/api/users")
            .contentType(MediaType.APPLICATION_JSON)
            .content("{\"name\":\"Alice\",\"email\":\"a@x.com\"}"))
        .andExpect(status().isCreated());
     ```

     **[⬆ Back to Top](#table-of-contents)**

243. ### What is WebTestClient?

     `WebTestClient` is a fluent, reactive test client for both WebFlux and servlet apps. It can bind to a running server or directly to controllers, with rich response assertions.

     **[⬆ Back to Top](#table-of-contents)**

244. ### What is AssertJ?

     **AssertJ** is a fluent assertion library with readable chains and clear failure messages — the default in Spring Boot tests.

     ```java
     assertThat(users).isNotEmpty().hasSize(3)
                      .extracting(UserDTO::name).contains("Alice", "Bob");
     ```

     **[⬆ Back to Top](#table-of-contents)**

245. ### What is JUnit 5?

     **JUnit 5** (Jupiter) is the current major version with `@Test`, `@BeforeEach`/`@AfterEach`, nested tests, dynamic tests, and a powerful extension model (`@ExtendWith`). Spring Boot uses it by default.

     **[⬆ Back to Top](#table-of-contents)**

246. ### What are parameterized tests?

     Run the same test logic with multiple inputs using `@ParameterizedTest` and sources.

     ```java
     @ParameterizedTest
     @CsvSource({ "VIP, 90", "REGULAR, 100", "STAFF, 80" })
     void appliesDiscountByTier(String tier, BigDecimal expected) {
         assertThat(service.finalPrice(new BigDecimal("100"), tier))
             .isEqualByComparingTo(expected);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

247. ### What are dynamic tests?

     `@TestFactory` generates tests at runtime — useful when the test cases are computed programmatically.

     ```java
     @TestFactory
     Stream<DynamicTest> evenNumberTests() {
         return Stream.of(2, 4, 6)
             .map(n -> dynamicTest(n + " is even", () -> assertThat(n % 2).isZero()));
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

248. ### How do you test transactions?

     `@DataJpaTest` rolls back after each test by default. For service tests, annotate with `@Transactional` so each method runs in a rolled-back transaction. Test rollback behavior by asserting state after a thrown exception.

     ```java
     @SpringBootTest
     @Transactional // each test rolls back
     class TransferServiceIT {
         @Autowired TransferService service;
         @Test void rollsBackOnFailure() {
             assertThatThrownBy(() -> service.transferInvalid()).isInstanceOf(BusinessException.class);
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

249. ### How do you test asynchronous methods?

     Enable `@EnableAsync`, then await the returned `CompletableFuture`/`Future`, or use Awaitility for eventual assertions.

     ```java
     @Test
     void asyncCompletes() throws Exception {
         CompletableFuture<String> future = service.processAsync();
         assertThat(future.get(2, TimeUnit.SECONDS)).isEqualTo("done");
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

250. ### How do you test Kafka consumers?

     Use `spring-kafka-test` with `@EmbeddedKafka`, or Testcontainers for a real broker. Produce with `KafkaTemplate` and assert the consumer's effect.

     ```java
     @SpringBootTest
     @EmbeddedKafka(partitions = 1, topics = "orders")
     class OrderConsumerTest {
         @Autowired private KafkaTemplate<String, String> template;

         @Test
         void consumesMessage() {
             template.send("orders", "order-1", "{\"id\":1}");
             // await and assert the consumer processed it (e.g., via Awaitility)
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

251. ### How do you test security configurations?

     Use `@WithMockUser`/`@WithUserDetails` to simulate authenticated users and `.with(csrf())` for CSRF tokens; assert 401/403 vs 200.

     ```java
     @WebMvcTest(AdminController.class)
     class AdminControllerTest {
         @Autowired MockMvc mvc;

         @Test @WithMockUser(roles = "ADMIN")
         void adminCanAccess() throws Exception {
             mvc.perform(get("/admin/dashboard")).andExpect(status().isOk());
         }

         @Test @WithMockUser(roles = "USER")
         void userForbidden() throws Exception {
             mvc.perform(get("/admin/dashboard")).andExpect(status().isForbidden());
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

252. ### What is code coverage?

     A metric for the percentage of code exercised by tests (statement, branch, line). **JaCoCo** generates reports. Aim for meaningful coverage of behavior rather than chasing a number.

     **[⬆ Back to Top](#table-of-contents)**

253. ### What is mutation testing?

     **Mutation testing** introduces small code changes (mutants) and checks whether tests fail — measuring test *effectiveness*, not just coverage. **PIT (Pitest)** is the common tool; high mutation score means tests truly catch regressions.

     **[⬆ Back to Top](#table-of-contents)**

254. ### What are test slices?

     **Test slices** load only the part of the context relevant to a layer, speeding up tests: `@WebMvcTest` (MVC), `@DataJpaTest` (JPA), `@JsonTest` (Jackson), `@RestClientTest` (REST clients), `@WebFluxTest` (reactive web).

     **[⬆ Back to Top](#table-of-contents)**

255. ### What are Spring Boot testing best practices?

     - Keep unit tests **fast**; mock external dependencies.
     - Use **test slices** to isolate layers.
     - Reserve `@SpringBootTest` for genuine integration tests.
     - Use `@DirtiesContext` only when necessary (it's slow).
     - Use **Testcontainers** for realistic external dependencies.
     - Follow **Arrange-Act-Assert** and name tests clearly.
     - Track **code and mutation coverage** to improve quality.

     **[⬆ Back to Top](#table-of-contents)**


## Microservices & Cloud

256. ### What is a microservice architecture?

     A **microservice architecture** decomposes an application into small, autonomous, independently deployable services, each owning its domain and data and communicating over lightweight protocols (HTTP/messaging). It enables independent scaling, resilience, and team autonomy, at the cost of distributed-systems complexity (consistency, monitoring, networking).

     **[⬆ Back to Top](#table-of-contents)**

257. ### Spring Boot vs Monolith?

     Spring Boot builds **both** monoliths and microservices. A **monolith** packages all modules in one deployable sharing one database — simpler to develop/deploy but harder to scale selectively. **Microservices** run as separate Spring Boot apps with their own datastores, communicating via REST/messaging. Spring Boot's embedded server and minimal config make it well-suited to microservices.

     **[⬆ Back to Top](#table-of-contents)**

258. ### What is Spring Cloud?

     **Spring Cloud** is a suite of tools for distributed systems on top of Spring Boot: service discovery (Eureka/Consul), config management (Config Server), API gateway (Spring Cloud Gateway), circuit breakers (Resilience4j), distributed tracing (Micrometer Tracing), and messaging (Spring Cloud Stream).

     **[⬆ Back to Top](#table-of-contents)**

259. ### What is Service Discovery?

     **Service discovery** lets service instances register themselves and find each other dynamically, instead of hardcoding hostnames/ports. A registry (Eureka, Consul, Zookeeper) tracks live instances; clients query it to locate available services and load-balance across them.

     **[⬆ Back to Top](#table-of-contents)**

260. ### What is Eureka?

     **Eureka** is Netflix's REST-based service registry. The Eureka Server maintains a registry of instances and replicates state across nodes; clients register and send heartbeats, then look up other services by name.

     ```java
     @SpringBootApplication
     @EnableEurekaClient
     public class OrderServiceApp { }
     ```
     ```yaml
     eureka:
       client:
         service-url:
           defaultZone: http://localhost:8761/eureka/
     ```

     **[⬆ Back to Top](#table-of-contents)**

261. ### What is Consul?

     **Consul** (HashiCorp) is a distributed service mesh and configuration system offering service discovery, key-value config storage, and health checking. Spring Cloud Consul integrates it as a registry and config source.

     **[⬆ Back to Top](#table-of-contents)**

262. ### What is an API Gateway?

     An **API Gateway** is a single entry point that routes client requests to backend services and handles cross-cutting concerns — authentication, rate limiting, logging, request aggregation. It decouples clients from internal service topology.

     **[⬆ Back to Top](#table-of-contents)**

263. ### What is Spring Cloud Gateway?

     **Spring Cloud Gateway** is a reactive, non-blocking API gateway built on Spring WebFlux and Project Reactor. You declare routes and filters (path rewriting, load balancing, rate limiting, circuit breakers) in YAML or Java.

     ```yaml
     spring:
       cloud:
         gateway:
           routes:
             - id: user-service
               uri: lb://user-service
               predicates:
                 - Path=/users/**
               filters:
                 - StripPrefix=1
     ```

     **[⬆ Back to Top](#table-of-contents)**

264. ### What is a circuit breaker?

     A **circuit breaker** stops calls to a failing/slow downstream service once a failure threshold is crossed, returning a fast fallback instead. After a cool-down it half-opens to test recovery. This prevents cascading failures across the system.

     **[⬆ Back to Top](#table-of-contents)**

265. ### What is Resilience4j?

     **Resilience4j** is a lightweight fault-tolerance library providing circuit breaker, retry, rate limiter, bulkhead, and time limiter patterns. Spring Cloud Circuit Breaker abstracts over it.

     ```java
     @Service
     public class InventoryClient {
         @CircuitBreaker(name = "inventory", fallbackMethod = "fallback")
         @Retry(name = "inventory")
         public Stock getStock(Long productId) {
             return restClient.get().uri("/stock/{id}", productId).retrieve().body(Stock.class);
         }
         public Stock fallback(Long productId, Throwable t) {
             return Stock.unavailable(productId); // graceful degradation
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

266. ### What is the retry pattern?

     The **retry pattern** reattempts a failed call a configured number of times with backoff, smoothing over transient failures (network blips, brief unavailability). Resilience4j `Retry` or Spring Retry provide it; pair with idempotent operations and a circuit breaker to avoid hammering a dead service.

     **[⬆ Back to Top](#table-of-contents)**

267. ### What is the bulkhead pattern?

     The **bulkhead pattern** isolates resources into separate pools so a failure or saturation in one does not exhaust the others — like watertight compartments in a ship. Resilience4j's `Bulkhead` limits concurrent calls to a dependency, protecting the rest of the app.

     **[⬆ Back to Top](#table-of-contents)**

268. ### What is rate limiting?

     **Rate limiting** caps how many requests a client may make in a time window, protecting services from spikes and abuse. Spring Cloud Gateway offers a Redis-backed `RequestRateLimiter`; Bucket4j is another option.

     **[⬆ Back to Top](#table-of-contents)**

269. ### What is distributed tracing?

     **Distributed tracing** assigns a trace ID to each request and records spans across services, letting you visualize the full call path and latency. Spring Boot 3 uses **Micrometer Tracing** with OpenTelemetry/Zipkin exporters (replacing Sleuth).

     **[⬆ Back to Top](#table-of-contents)**

270. ### What is centralized logging?

     **Centralized logging** aggregates logs from all services into one searchable store (ELK — Elasticsearch/Logstash/Kibana, Loki, or Graylog). Emit structured JSON logs with correlation IDs so you can trace a request across services.

     **[⬆ Back to Top](#table-of-contents)**

271. ### What is a configuration server?

     A **configuration server** centralizes externalized config for all services across environments. Apps fetch their config at startup (and can refresh at runtime), enabling consistent, version-controlled configuration without redeploying.

     **[⬆ Back to Top](#table-of-contents)**

272. ### What is Config Server?

     **Spring Cloud Config Server** serves configuration (from Git, SVN, or a DB) to client apps. Clients add `spring-cloud-starter-config` and point to the server, fetching properties like DB credentials or feature flags, refreshable via `@RefreshScope`.

     ```yaml
     # Config Server
     spring:
       cloud:
         config:
           server:
             git:
               uri: https://github.com/org/config-repo
     ```

     **[⬆ Back to Top](#table-of-contents)**

273. ### What is OpenFeign?

     **OpenFeign** is a declarative HTTP client — define an interface, annotate with `@FeignClient`, and Spring generates the implementation, integrating with discovery and load balancing.

     ```java
     @FeignClient(name = "inventory-service")
     public interface InventoryClient {
         @GetMapping("/stock/{id}")
         Stock getStock(@PathVariable("id") Long id);
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

274. ### What is service-to-service communication?

     Services communicate **synchronously** (REST, gRPC) or **asynchronously** (Kafka, RabbitMQ). Synchronous is simple but couples availability; asynchronous decouples producers/consumers and boosts resilience at the cost of complexity in error handling and tracing.

     **[⬆ Back to Top](#table-of-contents)**

275. ### REST vs gRPC?

     | | REST | gRPC |
     | --- | --- | --- |
     | Transport | HTTP/1.1 + JSON | HTTP/2 + Protobuf |
     | Readability | Human-readable | Binary |
     | Performance | Good | Higher (compact, multiplexed) |
     | Streaming | Limited | Bi-directional streaming |
     | Best for | Public/interop APIs | High-perf internal calls |

     **[⬆ Back to Top](#table-of-contents)**

276. ### Synchronous vs asynchronous communication?

     - **Synchronous** — caller waits for a response; simple but couples services and ties up resources.
     - **Asynchronous** — caller sends a message and continues; improves scalability and resilience but complicates error handling, ordering, and tracing.

     **[⬆ Back to Top](#table-of-contents)**

277. ### What is the Saga Pattern?

     The **Saga pattern** manages distributed transactions as a sequence of local transactions, each with a **compensating action** to undo it if a later step fails. Implemented via **choreography** (events) or **orchestration** (a central coordinator). It provides eventual consistency without distributed locks.

     **[⬆ Back to Top](#table-of-contents)**

278. ### What is Event-Driven Architecture?

     In **event-driven architecture**, services communicate by publishing and subscribing to events rather than direct calls, achieving loose coupling and scalability. Spring Cloud Stream abstracts Kafka/RabbitMQ binders for building event-driven microservices.

     **[⬆ Back to Top](#table-of-contents)**

279. ### What is CQRS?

     **Command Query Responsibility Segregation** separates the write model (commands that change state) from the read model (queries). This lets you optimize each independently — e.g., a denormalized read store for fast queries — and pairs well with event sourcing.

     **[⬆ Back to Top](#table-of-contents)**

280. ### What is Event Sourcing?

     **Event sourcing** persists every state change as an immutable event rather than just the current state. Current state is rebuilt by replaying events, giving full auditability and time-travel, at the cost of event versioning and snapshotting for performance.

     **[⬆ Back to Top](#table-of-contents)**

281. ### How do you handle distributed transactions?

     - Prefer **eventual consistency** via the **Saga pattern** with compensations.
     - Use the **Transactional Outbox** pattern to atomically persist state + an event.
     - Avoid **two-phase commit (XA)** — complex and poor-performing at scale.
     - Frameworks like Axon or Eventuate help orchestrate sagas.

     **[⬆ Back to Top](#table-of-contents)**

282. ### What is idempotency in microservices?

     Because networks retry, services may receive duplicate calls. **Idempotent** operations produce the same result regardless of how many times they're invoked. Achieve it with unique request/idempotency keys and deduplication checks before applying side effects.

     **[⬆ Back to Top](#table-of-contents)**

283. ### What is a service mesh?

     A **service mesh** (Istio, Linkerd) provides infrastructure-level service-to-service features — traffic management, mTLS, observability, retries — via sidecar proxies, without changing application code. It offloads cross-cutting networking concerns from the services.

     **[⬆ Back to Top](#table-of-contents)**

284. ### What is a Kubernetes readiness probe?

     A **readiness probe** tells Kubernetes whether a pod is ready to receive traffic. If it fails, the pod is removed from the service's endpoints until it recovers. Spring Boot exposes `/actuator/health/readiness`.

     ```yaml
     readinessProbe:
       httpGet:
         path: /actuator/health/readiness
         port: 8080
     ```

     **[⬆ Back to Top](#table-of-contents)**

285. ### What is a liveness probe?

     A **liveness probe** tells Kubernetes whether a container is alive; if it fails, Kubernetes restarts the container. Spring Boot exposes `/actuator/health/liveness`. Use liveness for "is it stuck?" and readiness for "can it serve traffic?".

     **[⬆ Back to Top](#table-of-contents)**

286. ### What is horizontal scaling?

     **Horizontal scaling** adds more instances of a service to handle load (vs. vertical scaling = bigger machines). Stateless Spring Boot services with externalized state scale horizontally by increasing replicas behind a load balancer.

     **[⬆ Back to Top](#table-of-contents)**

287. ### What is blue-green deployment?

     **Blue-green deployment** runs two identical environments; only one (blue) is live. Deploy the new version to green, test it, then switch traffic. If problems arise, switch back instantly — minimizing downtime and risk.

     **[⬆ Back to Top](#table-of-contents)**

288. ### What is canary deployment?

     **Canary deployment** rolls a new version out to a small subset of users first. If metrics stay healthy, traffic gradually shifts to the new version; otherwise it's rolled back — reducing blast radius.

     **[⬆ Back to Top](#table-of-contents)**

289. ### What are cloud-native applications?

     **Cloud-native** apps are designed for cloud environments: resilient, elastically scalable, observable, and self-healing. They use microservices, containers, declarative infrastructure, CI/CD, and externalized configuration (per the 12-factor methodology).

     **[⬆ Back to Top](#table-of-contents)**

290. ### What are microservice design best practices?

     - Define clear **bounded contexts** and stable APIs.
     - Keep services **small and focused**; one database per service.
     - Prefer **async messaging** to reduce coupling.
     - Handle failures with **circuit breakers, retries, timeouts**.
     - **Externalize** configuration and secrets.
     - **Centralize logging and tracing**.
     - Automate **deployment and testing**; design for **observability and security**.

     **[⬆ Back to Top](#table-of-contents)**


## Spring Boot Actuator & Monitoring

291. ### What is Spring Boot Actuator?

     **Actuator** adds production-ready endpoints to monitor and manage your application — health, metrics, info, environment, thread dumps, loggers, and more. Add `spring-boot-starter-actuator`.

     ```properties
     management.endpoints.web.exposure.include=health,info,metrics,prometheus
     management.endpoint.health.show-details=when-authorized
     ```

     **[⬆ Back to Top](#table-of-contents)**

292. ### What endpoints are provided by Actuator?

     | Endpoint | Purpose |
     | --- | --- |
     | `/actuator/health` | Application health (UP/DOWN) |
     | `/actuator/metrics` | Metrics (JVM, HTTP, DB) |
     | `/actuator/info` | Arbitrary app info |
     | `/actuator/env` | Environment properties |
     | `/actuator/beans` | All beans in the context |
     | `/actuator/mappings` | Request mappings |
     | `/actuator/threaddump` | Thread dump |
     | `/actuator/loggers` | View/change log levels at runtime |
     | `/actuator/prometheus` | Metrics in Prometheus format |

     Only `health` (and `info`) are exposed over HTTP by default; expose others explicitly and secure them.

     **[⬆ Back to Top](#table-of-contents)**

293. ### What is the /health endpoint?

     Returns the overall application health (UP/DOWN), aggregating `HealthIndicator`s (DB, disk, custom). Supports readiness/liveness groups for Kubernetes. Enabled by default.

     ```json
     { "status": "UP", "components": { "db": { "status": "UP" }, "diskSpace": { "status": "UP" } } }
     ```

     **[⬆ Back to Top](#table-of-contents)**

294. ### What is the /metrics endpoint?

     Exposes metrics collected via **Micrometer** — JVM memory, GC, CPU, HTTP request timings, DB pool stats, and custom metrics. Each metric has a name and tags and can be scraped by Prometheus or shipped to other backends.

     ```
     GET /actuator/metrics/http.server.requests
     ```

     **[⬆ Back to Top](#table-of-contents)**

295. ### What is the /info endpoint?

     Displays arbitrary application info from `info.*` properties or `InfoContributor` beans — version, build, git commit, etc.

     ```properties
     info.app.name=Order Service
     info.app.version=1.2.0
     management.info.git.mode=full
     ```

     **[⬆ Back to Top](#table-of-contents)**

296. ### How do you customize health checks?

     Implement a `HealthIndicator` returning a `Health` object.

     ```java
     @Component
     public class PaymentGatewayHealthIndicator implements HealthIndicator {
         private final PaymentClient client;
         public PaymentGatewayHealthIndicator(PaymentClient client) { this.client = client; }

         @Override
         public Health health() {
             try {
                 client.ping();
                 return Health.up().withDetail("gateway", "reachable").build();
             } catch (Exception e) {
                 return Health.down(e).withDetail("gateway", "unreachable").build();
             }
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

297. ### What is Micrometer?

     **Micrometer** is a vendor-neutral metrics facade (think "SLF4J for metrics"). Actuator uses it to collect and export metrics to Prometheus, Datadog, New Relic, CloudWatch, etc. You record custom metrics via `MeterRegistry`.

     **[⬆ Back to Top](#table-of-contents)**

298. ### How does Micrometer work?

     Micrometer defines meters — counters, gauges, timers, distribution summaries — with tags. Spring Boot auto-configures a `MeterRegistry` based on the dependencies present, and exports collected data to the configured backend.

     ```java
     @Service
     public class OrderService {
         private final Counter ordersPlaced;
         public OrderService(MeterRegistry registry) {
             this.ordersPlaced = registry.counter("orders.placed", "channel", "web");
         }
         public void place(Order o) { ordersPlaced.increment(); /* ... */ }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

299. ### What is Prometheus integration?

     Add `micrometer-registry-prometheus`; Actuator exposes `/actuator/prometheus` in the Prometheus exposition format. Configure Prometheus to scrape it, then visualize in Grafana.

     ```yaml
     # prometheus.yml
     scrape_configs:
       - job_name: 'spring-app'
         metrics_path: '/actuator/prometheus'
         static_configs:
           - targets: ['app:8080']
     ```

     **[⬆ Back to Top](#table-of-contents)**

300. ### What is Grafana integration?

     **Grafana** visualizes time-series metrics. Add Prometheus as a Grafana data source and build dashboards (CPU, heap, request latency, error rates) — using community Spring Boot dashboards as a starting point.

     **[⬆ Back to Top](#table-of-contents)**

301. ### What is distributed tracing (Actuator)?

     Distributed tracing propagates correlation/trace IDs across services. In Spring Boot 3, **Micrometer Tracing** integrates with OpenTelemetry/Zipkin to expose trace and span IDs in logs and HTTP headers, letting you follow a request end-to-end.

     **[⬆ Back to Top](#table-of-contents)**

302. ### What is OpenTelemetry?

     **OpenTelemetry (OTel)** is an open standard unifying traces, metrics, and logs under one API/SDK with pluggable exporters (OTLP). Spring Boot integrates via Micrometer Tracing's OTel bridge, sending telemetry to collectors/backends.

     **[⬆ Back to Top](#table-of-contents)**

303. ### What is Sleuth?

     **Spring Cloud Sleuth** added trace/span IDs to logs and propagated them across services in Spring Boot 2. In Spring Boot 3 it is **replaced by Micrometer Tracing** + OpenTelemetry, though the concept of correlation IDs remains.

     **[⬆ Back to Top](#table-of-contents)**

304. ### What is Zipkin?

     **Zipkin** is a distributed tracing backend that collects and visualizes spans, showing call graphs and latency across services. Micrometer Tracing (or formerly Sleuth) can export spans to Zipkin.

     **[⬆ Back to Top](#table-of-contents)**

305. ### What is a correlation ID?

     A **correlation ID** is a unique identifier attached to a request and propagated across all services and logs it touches, letting you correlate distributed log entries for a single request. It's typically injected into the logging MDC.

     **[⬆ Back to Top](#table-of-contents)**

306. ### How do you implement request tracing?

     Add Micrometer Tracing with an exporter; each request gets a trace/span ID automatically. Include the IDs in your log pattern and export spans to Zipkin/OTel.

     ```properties
     management.tracing.sampling.probability=1.0
     logging.pattern.level=%5p [${spring.application.name},%X{traceId:-},%X{spanId:-}]
     ```

     **[⬆ Back to Top](#table-of-contents)**

307. ### What is structured logging?

     **Structured logging** emits logs as machine-parseable key-value records (usually JSON) instead of plain text, enabling efficient indexing/searching in aggregation tools. Configure Logback with the Logstash encoder (Spring Boot 3.4+ also has built-in structured logging support).

     ```properties
     logging.structured.format.console=ecs   # Spring Boot 3.4+ built-in (e.g., ECS/Logstash/GELF)
     ```

     **[⬆ Back to Top](#table-of-contents)**

308. ### How do you monitor JVM metrics?

     Actuator + Micrometer auto-collect JVM metrics: heap/non-heap memory, GC pauses, thread counts, class loading. Expose `/actuator/metrics` (or `/prometheus`) and visualize in Grafana; JMX tools (VisualVM, JConsole) also help.

     ```
     GET /actuator/metrics/jvm.memory.used
     GET /actuator/metrics/jvm.gc.pause
     ```

     **[⬆ Back to Top](#table-of-contents)**

309. ### How do you monitor database metrics?

     Connection pools like **HikariCP** publish metrics (active/idle connections, acquisition time) that Micrometer binds automatically. Add a custom `HealthIndicator` for connectivity/latency, and alert on pool exhaustion.

     ```
     GET /actuator/metrics/hikaricp.connections.active
     ```

     **[⬆ Back to Top](#table-of-contents)**

310. ### What are production monitoring best practices?

     - Collect key metrics: CPU, memory, request latency (p99), error rates.
     - Implement **liveness/readiness** health checks.
     - **Centralize logs** with structured logging.
     - Use **distributed tracing** for cross-service requests.
     - **Alert** on thresholds and anomalies; review dashboards regularly.
     - **Secure** Actuator endpoints — expose only what's needed and require authentication.

     **[⬆ Back to Top](#table-of-contents)**


## Advanced & Scenario-Based Questions

311. ### How does Spring Boot auto-configuration work internally?

     At startup, `@EnableAutoConfiguration` triggers the `AutoConfigurationImportSelector`, which loads candidate auto-configuration class names from `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (Spring Boot 3) — formerly `META-INF/spring.factories`. Each candidate is annotated with `@AutoConfiguration` and `@ConditionalOn...` guards (`@ConditionalOnClass`, `@ConditionalOnMissingBean`, `@ConditionalOnProperty`) so it applies only when conditions are met. Ordering is controlled by `@AutoConfigureBefore`/`@AutoConfigureAfter`/`@AutoConfigureOrder`.

     ```java
     @AutoConfiguration
     @ConditionalOnClass(DataSource.class)
     @ConditionalOnMissingBean(DataSource.class)
     public class MyDataSourceAutoConfiguration {
         @Bean
         public DataSource dataSource() { return new HikariDataSource(); }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

312. ### What is spring.factories?

     In Spring Boot 2.x, `META-INF/spring.factories` listed auto-configuration classes (and other SPI components like `EnvironmentPostProcessor`) loaded by `SpringFactoriesLoader`. For auto-configuration specifically, it is **deprecated in Spring Boot 3** in favor of `AutoConfiguration.imports`.

     **[⬆ Back to Top](#table-of-contents)**

313. ### What is AutoConfiguration.imports in Spring Boot 3?

     Spring Boot 3 lists auto-configuration classes in `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports` (one fully qualified class name per line). This dedicated file is read by `AutoConfigurationImportSelector` and improves startup performance over the older `spring.factories` mechanism.

     ```text
     com.example.starter.MyServiceAutoConfiguration
     com.example.starter.MyMetricsAutoConfiguration
     ```

     **[⬆ Back to Top](#table-of-contents)**

314. ### How do custom starters work?

     A **custom starter** bundles dependencies plus auto-configuration for a feature. It contains an `@AutoConfiguration` class (guarded by `@ConditionalOn...`) listed in `AutoConfiguration.imports`. Consumers simply add the starter dependency and the beans configure themselves, overridable by user-defined beans.

     **[⬆ Back to Top](#table-of-contents)**

315. ### How do you create a custom starter?

     1. Create a module with the required dependencies.
     2. Add an `@AutoConfiguration` class defining beans, guarded by conditions.
     3. Provide `@ConfigurationProperties` for tunables (+ metadata JSON for IDE hints).
     4. List the class in `AutoConfiguration.imports`.
     5. Build/publish; consumers add `spring-boot-starter-yourfeature`.

     ```java
     @AutoConfiguration
     @EnableConfigurationProperties(GreetingProperties.class)
     public class GreetingAutoConfiguration {
         @Bean
         @ConditionalOnMissingBean
         public GreetingService greetingService(GreetingProperties props) {
             return new GreetingService(props.getPrefix());
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

316. ### What is AOP?

     **Aspect-Oriented Programming** separates cross-cutting concerns (logging, security, transactions, metrics) from business logic into **aspects**. Spring AOP applies advice (`@Before`, `@After`, `@Around`) at join points matched by pointcut expressions, via proxies.

     ```java
     @Aspect
     @Component
     public class TimingAspect {
         @Around("@annotation(Timed) || within(@org.springframework.stereotype.Service *)")
         public Object time(ProceedingJoinPoint pjp) throws Throwable {
             long start = System.nanoTime();
             try { return pjp.proceed(); }
             finally { System.out.println(pjp.getSignature() + " took " + (System.nanoTime() - start) + "ns"); }
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

317. ### How does Spring AOP work?

     Spring AOP creates a **proxy** around the target bean (JDK dynamic proxy or CGLIB). When a method matching a pointcut is called **through the proxy**, the proxy runs the advice around the actual invocation. Enable with `@EnableAspectJAutoProxy` (auto-enabled by Spring Boot when AspectJ is present).

     **[⬆ Back to Top](#table-of-contents)**

318. ### What are proxies in Spring?

     **Proxies** are wrapper objects that intercept method calls to add behavior (AOP advice, transactions, caching, lazy loading). Spring chooses JDK dynamic proxies for interface-based beans and CGLIB subclass proxies otherwise.

     **[⬆ Back to Top](#table-of-contents)**

319. ### JDK Dynamic Proxy vs CGLIB?

     | | JDK Dynamic Proxy | CGLIB |
     | --- | --- | --- |
     | Requires interface | ✅ | ❌ |
     | Mechanism | `Proxy.newProxyInstance` | Runtime subclass generation |
     | `final` classes/methods | N/A | ❌ Cannot proxy |
     | Default when | Bean implements an interface | No interface present |

     **[⬆ Back to Top](#table-of-contents)**

320. ### What is the self-invocation problem in Spring?

     When a bean method calls another method on the **same instance** (`this.method()`), the call bypasses the proxy, so proxy-based features (`@Transactional`, `@Cacheable`, `@Async`) **don't apply**. Fix by moving the method to a separate bean, or self-injecting the proxy.

     ```java
     @Service
     public class ReportService {
         @Autowired @Lazy private ReportService self; // inject the proxy

         public void run() { self.generate(); } // goes through the proxy -> @Transactional applies

         @Transactional
         public void generate() { /* ... */ }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

321. ### Why does @Transactional fail sometimes?

     - **Self-invocation** — calling the method internally bypasses the proxy.
     - **Non-public method** — proxy-based transactions only apply to public methods.
     - **`final` class/method** — CGLIB can't proxy it.
     - **Checked exception** — by default only unchecked exceptions roll back; use `rollbackFor`.
     - **Wrong transaction manager** or no transactional resource configured.

     **[⬆ Back to Top](#table-of-contents)**

322. ### Why does @Async fail sometimes?

     - **Self-invocation** bypasses the proxy.
     - `@EnableAsync` not present.
     - Method is **non-public** or `final`.
     - Return type must be `void`, `Future`, or `CompletableFuture`.
     - No suitable `TaskExecutor` configured for the workload.

     ```java
     @Configuration
     @EnableAsync
     public class AsyncConfig {
         @Bean
         public Executor taskExecutor() {
             ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
             ex.setCorePoolSize(8); ex.setMaxPoolSize(16); ex.initialize();
             return ex;
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

323. ### How do you implement caching?

     Enable `@EnableCaching`, annotate methods with `@Cacheable`/`@CacheEvict`/`@CachePut`, and configure a `CacheManager`.

     ```java
     @Configuration
     @EnableCaching
     public class CacheConfig {
         @Bean
         public CacheManager cacheManager() { return new CaffeineCacheManager("users", "products"); }
     }

     @Service
     public class UserService {
         @Cacheable("users")
         public User findById(Long id) { return repo.findById(id).orElseThrow(); }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

324. ### What is @Cacheable?

     `@Cacheable` caches a method's result keyed by its arguments; subsequent calls with the same args return the cached value without executing the method. Supports `key`, `condition`, `unless`, and `cacheManager`.

     ```java
     @Cacheable(value = "products", key = "#id", unless = "#result == null")
     public Product getProduct(Long id) { return repo.findById(id).orElse(null); }
     ```

     **[⬆ Back to Top](#table-of-contents)**

325. ### What is @CacheEvict?

     `@CacheEvict` removes entries from a cache, typically on update/delete, to avoid serving stale data. Use `allEntries = true` to clear the whole cache.

     ```java
     @CacheEvict(value = "products", key = "#id")
     public void deleteProduct(Long id) { repo.deleteById(id); }
     ```

     **[⬆ Back to Top](#table-of-contents)**

326. ### What is Redis caching integration?

     Add `spring-boot-starter-data-redis`; Spring Boot auto-configures a `RedisCacheManager`, so cache annotations store entries in Redis. This gives **distributed caching** shared across all instances — essential for horizontally scaled deployments.

     ```properties
     spring.data.redis.host=redis
     spring.data.redis.port=6379
     spring.cache.type=redis
     ```

     **[⬆ Back to Top](#table-of-contents)**

327. ### How would you optimize a slow Spring Boot application?

     - **Profile** to find bottlenecks (VisualVM, async-profiler, YourKit).
     - Check **Actuator metrics** — CPU, heap, GC, request latency.
     - **Tune DB access** — indexes, fetch joins, pagination, fix N+1.
     - **Cache** expensive computations/lookups.
     - Use **async** processing for long tasks.
     - Tune **JVM** and **connection pool** sizes.
     - Reduce **startup** time (exclude unused auto-config, lazy init, AOT/GraalVM native).

     **[⬆ Back to Top](#table-of-contents)**

328. ### How would you troubleshoot high memory usage?

     - Capture and analyze **heap dumps** (Eclipse MAT).
     - Monitor **GC** metrics via Actuator/JFR.
     - Look for **leaks** in caches, static collections, or unclosed resources.
     - Avoid loading huge datasets into memory — **stream or paginate**.
     - Tune **heap size** and GC algorithm (e.g., G1/ZGC).

     **[⬆ Back to Top](#table-of-contents)**

329. ### How would you debug bean creation failures?

     - Enable debug: `logging.level.org.springframework=DEBUG` and run with `--debug` for the condition report.
     - Read the root cause in the stack trace — which bean and why.
     - Check the dependency is on the **classpath** and a matching bean exists.
     - Look for **circular dependencies** or ambiguous beans.

     **[⬆ Back to Top](#table-of-contents)**

330. ### How would you diagnose startup delays?

     - Use the **`/actuator/startup`** endpoint (`BufferingApplicationStartup`) to see bean init timings.
     - Enable `spring.main.log-startup-info=true`.
     - Profile class loading with **Java Flight Recorder**.
     - **Exclude unused** auto-configuration and consider **lazy initialization** or **AOT/native** builds.

     **[⬆ Back to Top](#table-of-contents)**

331. ### How would you handle database connection leaks?

     - Use **HikariCP** with `leakDetectionThreshold` to log leaks.
     - Ensure connections close via **try-with-resources** / framework-managed transactions.
     - Monitor pool metrics (`hikaricp.connections.active`) via Actuator.
     - Right-size the pool and set sensible timeouts.

     ```properties
     spring.datasource.hikari.leak-detection-threshold=2000
     spring.datasource.hikari.maximum-pool-size=20
     ```

     **[⬆ Back to Top](#table-of-contents)**

332. ### How would you troubleshoot deadlocks?

     - Capture a **thread dump** (`/actuator/threaddump` or `jstack`) and inspect BLOCKED threads.
     - Review **synchronized blocks** and DB lock ordering.
     - Establish a **consistent lock acquisition order**.
     - Prefer **optimistic locking** and avoid long/nested transactions.

     **[⬆ Back to Top](#table-of-contents)**

333. ### How would you handle high API latency?

     - Monitor latency and **trace** slow endpoints.
     - **Optimize queries** and add caching.
     - Use **async** processing and proper thread/connection pool sizing.
     - Add **circuit breakers/timeouts** for slow downstreams.
     - **Scale horizontally** and use a CDN for static content.

     **[⬆ Back to Top](#table-of-contents)**

334. ### How would you implement rate limiting?

     Use an API gateway filter or a library like Bucket4j.

     ```yaml
     spring:
       cloud:
         gateway:
           routes:
             - id: user-service
               uri: lb://user-service
               predicates:
                 - Path=/users/**
               filters:
                 - name: RequestRateLimiter
                   args:
                     redis-rate-limiter.replenishRate: 5
                     redis-rate-limiter.burstCapacity: 10
     ```
     ```java
     // Or per-endpoint with Bucket4j
     Bucket bucket = Bucket.builder()
         .addLimit(Bandwidth.classic(100, Refill.greedy(100, Duration.ofMinutes(1))))
         .build();
     if (!bucket.tryConsume(1)) throw new ResponseStatusException(HttpStatus.TOO_MANY_REQUESTS);
     ```

     **[⬆ Back to Top](#table-of-contents)**

335. ### How would you secure secrets in production?

     - Never store secrets in source control.
     - Use a **vault** (HashiCorp Vault, AWS Secrets Manager, Azure Key Vault) via Spring Cloud Vault/Config.
     - Inject via **environment variables** or mounted files in containers.
     - **Encrypt at rest** (e.g., Jasypt) and decrypt at startup.
     - Apply **least privilege** and rotate secrets regularly.

     **[⬆ Back to Top](#table-of-contents)**

336. ### How would you design a highly available Spring Boot application?

     - Run **multiple stateless instances** behind a load balancer.
     - Externalize state (DB, Redis); use **replicated, managed** databases.
     - Add **health/readiness probes** for automated failover.
     - Use **circuit breakers, retries, timeouts**.
     - Deploy on **Kubernetes** for self-healing and autoscaling, across **multiple zones**.
     - Support **graceful shutdown** to drain in-flight requests.

     **[⬆ Back to Top](#table-of-contents)**

337. ### How would you implement multi-tenancy?

     Three common strategies:

     - **Database/schema per tenant** — resolve the `DataSource` by tenant ID using `AbstractRoutingDataSource`.
     - **Shared schema with discriminator** — a `tenant_id` column, filtered automatically (Hibernate `@Filter`/tenant identifier).
     - **Separate deployment per tenant** — strongest isolation, highest cost.

     ```java
     public class TenantRoutingDataSource extends AbstractRoutingDataSource {
         @Override
         protected Object determineCurrentLookupKey() {
             return TenantContext.getTenantId(); // set per request from a header/JWT claim
         }
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

338. ### How would you implement audit logging?

     - Add audit fields and use **Spring Data JPA auditing** (`@CreatedBy`, `@CreatedDate`, `@LastModifiedBy`, `@LastModifiedDate`).
     - Store business audit events in a separate table.
     - Pull the user from the `SecurityContext` via an `AuditorAware`.

     ```java
     @Configuration
     @EnableJpaAuditing(auditorAwareRef = "auditorAware")
     public class AuditConfig {
         @Bean
         public AuditorAware<String> auditorAware() {
             return () -> Optional.ofNullable(SecurityContextHolder.getContext().getAuthentication())
                 .map(Authentication::getName);
         }
     }

     @MappedSuperclass
     @EntityListeners(AuditingEntityListener.class)
     public abstract class Auditable {
         @CreatedBy   private String createdBy;
         @CreatedDate private Instant createdDate;
         @LastModifiedBy   private String modifiedBy;
         @LastModifiedDate private Instant modifiedDate;
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

339. ### How would you migrate from Spring Boot 2.x to 3.x?

     1. Upgrade to **Java 17+** (minimum for Spring Boot 3).
     2. Migrate `javax.*` → **`jakarta.*`** packages.
     3. Replace `WebSecurityConfigurerAdapter` with **`SecurityFilterChain`** beans.
     4. Move auto-config from `spring.factories` to **`AutoConfiguration.imports`**.
     5. Update **Spring Cloud** and third-party libraries to compatible versions.
     6. Update build plugins (`spring-boot-maven-plugin` 3.x).
     7. Run tests and fix deprecations; use the migration tooling/OpenRewrite recipes.

     **[⬆ Back to Top](#table-of-contents)**

340. ### What Jakarta namespace changes were introduced in Spring Boot 3?

     Spring Boot 3 aligns with **Jakarta EE 9+**, moving packages from `javax.*` to `jakarta.*`:

     | Old | New |
     | --- | --- |
     | `javax.servlet.*` | `jakarta.servlet.*` |
     | `javax.persistence.*` | `jakarta.persistence.*` |
     | `javax.validation.*` | `jakarta.validation.*` |
     | `javax.annotation.*` | `jakarta.annotation.*` |

     Update imports and ensure all dependencies are Jakarta-compatible.

     **[⬆ Back to Top](#table-of-contents)**

341. ### How would you migrate Java 8 applications to Java 17?

     - Update JDK and build toolchains to **Java 17**.
     - Replace **deprecated/removed APIs** (e.g., move off `Date`/`Calendar` to `java.time`).
     - Adopt **records, sealed classes, text blocks, switch expressions** where helpful.
     - Verify **all dependencies** support Java 17.
     - Compile (`mvn clean package`) and run the full test suite.
     - Update **CI pipelines** and container base images.

     **[⬆ Back to Top](#table-of-contents)**

342. ### How would you implement event-driven communication using Kafka?

     Add `spring-kafka`, configure producer/consumer, send with `KafkaTemplate`, and receive with `@KafkaListener`.

     ```java
     @Service
     public class OrderEventPublisher {
         private final KafkaTemplate<String, OrderCreatedEvent> template;
         public OrderEventPublisher(KafkaTemplate<String, OrderCreatedEvent> template) {
             this.template = template;
         }
         public void publish(OrderCreatedEvent event) {
             template.send("orders", String.valueOf(event.orderId()), event);
         }
     }

     @Component
     public class OrderEventListener {
         @KafkaListener(topics = "orders", groupId = "inventory-service")
         public void onOrderCreated(OrderCreatedEvent event) {
             // reserve inventory; handle retries and route failures to a DLT
         }
     }
     ```

     Use a schema registry/Avro for contracts and dead-letter topics for failures.

     **[⬆ Back to Top](#table-of-contents)**

343. ### How would you implement distributed caching?

     - Use **Redis** (or Hazelcast/Ignite) with `RedisCacheManager`.
     - Annotate methods with `@Cacheable`/`@CacheEvict`.
     - Namespace keys by tenant/user to avoid collisions.
     - Set **TTLs** to bound staleness.

     ```java
     @Bean
     public RedisCacheManager cacheManager(RedisConnectionFactory cf) {
         RedisCacheConfiguration config = RedisCacheConfiguration.defaultCacheConfig()
             .entryTtl(Duration.ofMinutes(10));
         return RedisCacheManager.builder(cf).cacheDefaults(config).build();
     }
     ```

     **[⬆ Back to Top](#table-of-contents)**

344. ### How would you scale a Spring Boot application to millions of requests?

     - **Horizontal scaling** with containers/Kubernetes + autoscaling.
     - **Load balancers** and stateless services.
     - Tune **JVM** and **connection pools**.
     - Use **non-blocking I/O (WebFlux)** for high concurrency.
     - Add **caching** and a **CDN** for static content.
     - Offload heavy work to **async messaging**.
     - Continuously **monitor** to find bottlenecks.

     **[⬆ Back to Top](#table-of-contents)**

345. ### How would you implement zero-downtime deployment?

     - Use **blue-green** or **canary** deployments.
     - Use **rolling updates** in Kubernetes (`kubectl rollout`).
     - Enable **graceful shutdown** (`server.shutdown=graceful`) to drain connections.
     - Use **readiness probes** to route traffic away from terminating instances.
     - Ensure **backward-compatible** schema and API changes during rollout.

     ```properties
     server.shutdown=graceful
     spring.lifecycle.timeout-per-shutdown-phase=30s
     ```

     **[⬆ Back to Top](#table-of-contents)**

346. ### How would you troubleshoot production incidents?

     - Check **logs** for exceptions and surrounding context.
     - Use Actuator: `/actuator/health`, `/threaddump`, `/metrics`.
     - **Correlate** logs with tracing IDs across services.
     - For performance issues, analyze CPU/heap/latency metrics.
     - **Reproduce** in staging with masked production data.
     - Apply a tested fix; **roll back** quickly if needed.

     **[⬆ Back to Top](#table-of-contents)**

347. ### How would you design a payment processing system?

     - **Microservices**: order, payment, fraud-detection services.
     - **Async messaging** (Kafka) to decouple services.
     - **Transactional Outbox** or **Saga** for reliability across services.
     - **Idempotent** operations (idempotency keys) to prevent double charges.
     - Secure with **OAuth2** + field-level **encryption**; enforce **PCI DSS**.
     - Maintain a long-retention **audit trail**; integrate payment gateways via SDKs.

     **[⬆ Back to Top](#table-of-contents)**

348. ### How would you design an e-commerce backend?

     - Services: **catalog, cart, order, inventory, payment, notification**.
     - Relational DB for orders; **caching** for catalog; search via Elasticsearch.
     - **Spring Data JPA** for persistence; REST/GraphQL APIs.
     - **Spring Security** for authn/authz; **Spring Cloud** for discovery/gateway/config.
     - **Async events** for fulfillment and notifications; **event sourcing** for audit/compensation.

     **[⬆ Back to Top](#table-of-contents)**

349. ### How would you design an authentication platform?

     - **Spring Security** with JWT or OAuth2 for token issuance.
     - Registration, login, password-reset flows; **BCrypt**-hashed passwords.
     - Users/roles in a database; `/auth/login` returns tokens; `/auth/refresh` rotates them.
     - Validate tokens on protected endpoints via a `OncePerRequestFilter`.
     - Optionally federate with external IdPs (Keycloak/Okta) for **SSO**.

     **[⬆ Back to Top](#table-of-contents)**

350. ### What are the most common FAANG-level Spring Boot interview questions?

     Interviewers commonly probe:

     - **Auto-configuration internals** and customization.
     - **DI and the IoC container**; bean scopes and lifecycle.
     - **REST API design** and robust exception handling.
     - **Spring Data JPA**, transactions, locking, and performance (N+1).
     - **Spring Security** fundamentals (authn/authz, JWT, OAuth2).
     - **Testing strategy** with `@SpringBootTest` and slices.
     - **Microservice patterns** (discovery, circuit breakers, sagas, idempotency).
     - **Actuator and production monitoring**.
     - **System design** scenarios (payments, e-commerce, auth platforms).

     Explaining *why* a pattern is used and *how to troubleshoot* matters more than rote memorization.

     **[⬆ Back to Top](#table-of-contents)**

---

### Disclaimer

The questions and answers in this repository are a curated summary of commonly asked Spring Boot interview questions. They cover concepts from foundational through FAANG-level depth, with Java code examples throughout. There is no guarantee that these exact questions will appear in any given interview — the purpose is to help you rapidly review key concepts and build deep understanding. Examples target Spring Boot 3.x / Java 17+ unless otherwise noted. Contributions and corrections are welcome.

Good luck with your interview 😊

---
