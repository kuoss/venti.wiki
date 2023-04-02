## AS-IS (2023-04-02)

| Directory          | File                    |
|--------------------|-------------------------|
| /                  | main.go                 |
| /pkg               | handleSPA.go            |
| /pkg               | server.go               |
| /pkg/alert         | alert.go                |
| /pkg/auth          | user.go                 |
| /pkg/configuration | config.go               |
| /pkg/configuration | config_test.go          |
| /pkg/handler       | alert.go                |
| /pkg/handler       | auth.go                 |
| /pkg/handler       | config.go               |
| /pkg/handler       | dashboard.go            |
| /pkg/handler       | datasources.go          |
| /pkg/handler       | lethe.go                |
| /pkg/handler       | prometheus.go           |
| /pkg/query         | querier.go              |
| /pkg/query         | query.go                |
| /pkg/store         | alertrulestore.go       |
| /pkg/store         | dashboard.go            |
| /pkg/store         | dashboardStore.go       |
| /pkg/store         | datasource.go           |
| /pkg/store         | datasourceStore.go      |
| /pkg/store         | datasourceStore_test.go |
| /pkg/store         | store.go                |
| /pkg/store         | userStore.go            |


## TO-BE

| Directory       | File                 | Description                                               |
|-----------------|----------------------|-----------------------------------------------------------|
| /server         | main.go              | load config, init db/service, and start alerter & handler |
| /server/alerter | alerter.go           | use alertRuleService, queryService                        |
| /server/config  | config.go            |                                                           |
| /server/config  | config_test.go       |                                                           |
| /server/handler | alert.go             | use alertService                                          |
| /server/handler | auth.go              | use authService, methods:[login, logout, tokenRequired]   |
| /server/handler | config.go            |                                                           |
| /server/handler | dashboard.go         | use dashboardService                                      |
| /server/handler | datasources.go       | use datasourceService                                     |
| /server/handler | handler.go           | list all routes and link handlers                         |
| /server/handler | handleSPA.go         | handle SPA                                                |
| /server/handler | lethe.go             | use queryService                                          |
| /server/handler | prometheus.go        | use queryService                                          |
| /server/service | alertRuleService.go  |                                                           |
| /server/service | authService.go       |                                                           |
| /server/service | dashboardService.go  |                                                           |
| /server/service | datasourceService.go |                                                           |
| /server/service | queryService.go      |                                                           |
