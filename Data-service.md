## Run Data service
```
$docker-compose build
$docker-compose up -d db
$docker-compose up -d data-service
$docker-compose ps
$docker-compose logs --follow
```
**List of url for testing**
* REST APIs
  * [Get account by id](http://localhost:8787/accounts/1)
* [Health check](http://localhost:8787/health)
* [Application metric](http://localhost:6767/metrics)