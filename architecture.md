# Архитектура проекта

## 1. Общая архитектура системы

### 1.1. Диаграмма компонентов (PlantUML)

```plantuml
@startuml
!theme plain
skinparam componentStyle rectangle
skinparam backgroundColor #FEFEFE
skinparam component {
  BackgroundColor #E1F5FE
  BorderColor #0288D1
  FontColor #01579B
}
skinparam database {
  BackgroundColor #FFF3E0
  BorderColor #E65100
  FontColor #BF360C
}
skinparam node {
  BackgroundColor #F3E5F5
  BorderColor #7B1FA2
  FontColor #4A148C
}

title "**Компонентная архитектура Teamwork**"

package "Клиентская часть" {
  [HTTP Client] as Client
  [Swagger UI] as Swagger
}

node "Сервер приложений" {
  package "**Controller Layer**" {
    [RecommendationController] as RC
    [DynamicRuleController] as DRC
  }
  
  package "**Service Layer**" {
    [RecommendationService] as RS
    [DynamicRuleService] as DRS
    [RuleEvaluator] as RE
  }
  
  package "**Repository Layer**" {
    [TransactionRepository] as TR
    interface "DynamicRuleRepository" as DRR
  }
  
  package "**Cache Layer**" {
    [Caffeine Cache] as Cache
  }
}

database "**База знаний (H2)**" as H2 {
  [users] as Users
  [transactions] as Transactions
  [products] as Products
  note right
    Read-only доступ
    JdbcTemplate
  end note
}

database "**База правил (PostgreSQL)**" as PG {
  [dynamic_rules] as Rules
  [databasechangelog] as Changelog
  note right
    Read-write доступ
    JPA + Liquibase
  end note
}

Client --> RC : GET /recommendation/{id}
Client --> DRC : POST /rule
Client --> DRC : GET /rule
Client --> DRC : DELETE /rule/{id}
Client --> Swagger : /swagger-ui.html

RC --> RS : getRecommendations()
DRC --> DRS : createRule()
DRC --> DRS : getAllRules()
DRC --> DRS : deleteRule()

RS --> DRS : getApplicableRulesForUser()
RS --> RE : evaluateRule()
RS --> TR : findRecommendationsForUser()
RS --> Cache : @Cacheable

DRS --> DRR : save()/findAll()/delete()
DRS --> RE : evaluateRule()

RE --> TR : existsByUserIdAndProductType()
RE --> TR : countTransactionsByUserIdAndProductType()
RE --> TR : getSumByUserIdAndProductTypeAndTransactionType()

TR --> H2 : JdbcTemplate
TR --> Cache : get()/put()

DRR ..> PG : Spring Data JPA

note top of RS
  **RecommendationService**
  1. Получает статические рекомендации
  2. Получает все динамические правила
  3. Проверяет правила через RuleEvaluator
  4. Объединяет результаты
  5. Кэширует ответ
end note

note top of RE
  **RuleEvaluator**
  Поддерживает 4 типа запросов:
  - USER_OF
  - ACTIVE_USER_OF
  - TRANSACTION_SUM_COMPARE
  - TRANSACTION_SUM_COMPARE_DEPOSIT_WITHDRAW
end note
@enduml