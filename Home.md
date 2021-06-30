# Workshop :: Microservices with Go
* Account services
* Image service
* Data service
* Other service

## Properties of services
* REST API
* Health check
* Circuit breaker
* Application metric
* Distributed tracing
* Centralize logging

## 1. Run Account services
```
$docker-compose build
$docker-compose up -d rabbitmq
$docker-compose up -d zipkin
$docker-compose up -d prometheus
$docker-compose up -d grafana
$docker-compose up -d account-service
$docker-compose ps
$docker-compose logs --follow
```
**List of url for testing**
* REST APIs
  * [Get account by id](http://localhost:6767/accounts/1)
* [Health check](http://localhost:6767/health)
* [Application metric]((http://localhost:6767/metrics))
  * [Prometheus](http://localhost:9090/)
  * [Grafana](http://localhost:3000/)
* [Distributed tracing with Zipkin](http://localhost:9411/zipkin/)