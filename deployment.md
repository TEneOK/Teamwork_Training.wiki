# Развертывание проекта

## 1. Диаграмма размещения (Deployment Diagram)

### 1.1. PlantUML диаграмма

![alt](https://www.plantuml.com/plantuml/png/dLRTRXD75BxVfpWDDucHVtPZGvgBYjY9IQdZfh4HwbKriSVsDhiprkui45L82I2r5QeeKgLABMhB6vXGKoVGz1LctwXdZjTnl8O8abZspFdvvlnyUsPlX8e5Al8zwnFLupw7liTSOOLxhkYpWFaWP9l3TnP0cRNske6CHBiYFHd0bGsxMgfk68qCsZn8f0LdPMNTHcbL2ZMHsQNhdvQj1-TWsqonNHQ-1xfQhIvl5DBG6zTATg4m2rskBbyhL6QWCH-tmrhgtT08NAgMqj3NotPrpPc5BgxPnHK3RIbNUHmMCXdzYnxfWNuL7-3tM_mV02t_mUKm_b4FzRzw53-59cV-FHdiPJ8BbaKLND2_wJVeZ1Rnm_XGd-XJFOJuKNo8smFS79kLFjAd2y12g7Wk5vJ1D9q5_SmS5Z_2uuRn0UHXizdSJap9gnp8Uo4FPfosPQXy9j2w5GKUcIKYardBar4RaV_GB_KRnFuU4nXW0dg4SJwcuoX0FFG4VnyP2In-pKIRtuSAEUTXxKvZQO5YnK-IxJCzC828SgX7bE0HrcUaJm1Fe0fI7YTwH27LokH_Fl1wrnNt3NgjJ2Qq9niX5OV0xVOKRG7qd_eK0H-kmaeXNomk9-96emQA1xuhc7AbIAGx3BqzrtULAxeauw9DcBXvC9F42rDdVKJLrl_XSeGvdUhNupxhOxXYKsXh_Ruz5xzAE90jv0evEzkehsqtDhzivhvb0JdTOe6TSc7zlkUsADXSFv1zZXeUZWaXHSVjfXrkiRiCxEkm4mdb-fmiZMniHryJziK_nJz0XNKwt1LaY9jMZoTnpw1-Bh8-zsMm3orZCZNUuZuXftkGTE6v7Y1B3dFdduc3LR0B-7TcrMpMK0J8DAGMIbCDm1PSeWtEf0tEPThWV6mRd0ziW_F1RN0-iWtEfKjLdvIgFbUgN2v7odMfmYdosQIcKT8DUEEh6jYbgsIQYC8vhFQ-OBxR-YQ8lAHqEsQLjagmMpqckjoJtN6IazrxdlQ_C9lNcCtRLTZXh9sz4xYApus2Kd7PIOJRF0ZTK9c96YePiEwPzS_w2AVkgPda-3j2LWxDSAPIxUBL4VNd9qIgAfiEh2SRYdvpdeDHY06GyhPPfHaQC17Y2kasDcfE1MbRf6CxQgcntNQo-S0oIU7j9xefjV8GFzO3VKmqEOgVwEE9-wzdO_erheRcregV9gG2kgm6fj1wUF4CVOwuI3rJPUE9wrSK_9OKBlPYhbQObCzLZqSXndOpO1qcs2HRFsMhVqVmLnZEuaRjYoMogiakSTTSRiabcir-PkwNLRek6x285yIIXGAKq-HED7Xth1JEoPttoEipSiiWa6hoAA3wrdgv0ek6W4iM8Lsihr-adnwmwIIg13Cjgi-Affx9f2UtwTwnhCcH94mQWjvRN0LkAoJ_bCgKD-zFzSv5UeiugMGVP0SxO05aCkzwCT0dUh2QoQ0-2plcLIqRo5rNqBx1mz2L0d1YkdZ8FY21Xa3lJ4Fz4icP49ECDpdpL0ymkTRUAkIH8n73kF8zabiJZYQ1xKgbf8-n4Gl6qRtG8wBsKB_529-SEue27OpVxoR1Ed2tidsRbaMuMOQTjQsnl61s-cy3Pf8ZOSqLqNrOlBqR2HMXIQvGlBeqZUa6hYBV-ny0)

### 1.2. Описание компонентов размещения

| Компонент | Технология | Назначение |
|:----------|:-----------|:-----------|
| **Балансировщик** | Nginx / ALB | Распределение трафика, SSL termination |
| **Сервер приложений** | Spring Boot JAR | Бизнес-логика приложения |
| **PostgreSQL** | 15+ | Хранение динамических правил |
| **H2** | 2.2.224 | Транзакционные данные пользователей |
| **Caffeine Cache** | In-memory | Кэширование запросов к H2 |
| **Мониторинг** | Prometheus/Grafana | Сбор метрик и логов |

## 2. Текстовые требования по развертыванию

### 2.1. Системные требования

#### Минимальные требования для сервера приложений

| Ресурс | Минимально | Рекомендуется |
|:-------|:-----------|:--------------|
| **CPU** | 1 vCPU | 2 vCPU |
| **RAM** | 2 GB | 4 GB |
| **Диск** | 10 GB | 20 GB SSD |
| **ОС** | Ubuntu 20.04 / CentOS 8 | Ubuntu 22.04 |

#### Требования к PostgreSQL

| Ресурс | Минимально | Рекомендуется |
|:-------|:-----------|:--------------|
| **CPU** | 1 vCPU | 2 vCPU |
| **RAM** | 1 GB | 2 GB |
| **Диск** | 10 GB | 20 GB SSD |
| **Версия** | 14+ | 15+ |

### 2.2. Программные зависимости

#### Необходимое ПО на сервере приложений

| Компонент | Версия | Назначение |
|:----------|:-------|:-----------|
| **Java** | 17 (OpenJDK) | Среда выполнения приложения |
| **Maven** | 3.8+ | Сборка проекта (опционально на production) |
| **PostgreSQL клиент** | - | Диагностика БД (опционально) |

**Команда установки на Ubuntu:**
```bash
sudo apt update
sudo apt install openjdk-17-jdk maven postgresql-client -y
Проверка версий:

bash
java -version
mvn -version
Требуемые переменные окружения
Обязательные переменные:

bash
export SERVER_PORT=8080
export SPRING_DATASOURCE_DYNAMIC-RULES_URL=jdbc:postgresql://localhost:5432/rules_db
export SPRING_DATASOURCE_DYNAMIC-RULES_USERNAME=app_user
export SPRING_DATASOURCE_DYNAMIC-RULES_PASSWORD=secure_password
Опциональные переменные:

bash
export APPLICATION_RECOMMENDATIONS-DB_URL=jdbc:h2:file:./data/recommendations;MODE=PostgreSQL
export LOGGING_LEVEL_ORG_SKYPRO=DEBUG