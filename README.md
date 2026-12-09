# PetClinic API Gateway

Vue.js UI and aggregation APIs for the [Spring PetClinic](https://github.com/spring-petclinic/spring-petclinic-microservices) microservices demo. It routes `/api/customer/**` and `/api/visit/**` to the customers and visits services, and aggregates owner details across services.

## Run locally

Start **customers** (8081) and **visits** (8082) first, then:

```bash
./mvnw spring-boot:run
```

Gateway: **http://localhost:8080** · Owner aggregate API: `GET /api/gateway/owners/{id}`

## Tests

```bash
./mvnw -q -B test
```

## Origin and license

Extracted from [spring-petclinic/spring-petclinic-microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) (Apache License 2.0). See [LICENSE](LICENSE).