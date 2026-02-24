# Архитектура проекта

## 1. Общая архитектура системы

### 1.1. Диаграмма компонентов (PlantUML)

![alt](https://www.plantuml.com/plantuml/png/ZLNRRjj647tdLspTbqI5BtBi9Cr345cYOXTEh99qyr0KmffSoqGeabskaWf1W2H6BsXJ17tDGul-WMfOYPgB_GlBF-hPNQeITK4BmzHmvyoPCyETtJkPe5pqkf7rYJXXNKRIY8QnbJqCuvHosYL-qasJcCN25Vs84SvyGUDEnAOWHzH_sE59BmxgIPHmycdJLd-BICWJYv2TMRnTRMu33q_20yQBrOtDcpSRLQmsarYCrwhRDpxViPvESGTKq2EQiSNKpMRpchqnIsrVtwvkR9IfTvhNhc_KIzHn4YoX1UbsStkMziPEjLdRBDDkrQfRDnMj9KA11gvKAlArl90Vv2MU7-LGVinVu7UGlo9uFCk_boCi3EMx_4L-cZ-J0-8nsdsSy8ULoefbfP12E-01otivCl7vS_bEC-G_ukSv5bwkQE5VxtfUYzIZ4Bt_Xj2iC9N7VKmx7SR9uPvs5AzAACfM_7_A8TAVgIUHbp17I7WXtwYKiFys6OmUNLSTLVCaYa2wJ_kCGw-689d3i0MwBCR72fDu0jIfdRe1DVenxOQ-qulO3AAX8K_nNyxeCluezDb_f2jG9fSxbslQtHZxbSD-HACU5KcXqbuemM5faeK0zUTKU9p66VMLX0bAStcEHeInOFoO-Y2QqZF1hXX9piB4TUgVp5TUfyV7B8mPqMwTJ5kQ0j-sc1RD87-J0_aM6mmFR43pLScLtSshYX2Hkvjc4_KonZFDTQWijIGcjHdFLB4QaF8awFd2E5l52nnn8XZXOUT4QC4Eey5g4aTz8i_bXTwwf_9Ikxu8ZdoFTTE82YKVNrC7Bwy2UnJccTgdv4ehoKI7C_VB_N4rhRkcci2qkitHQoFFKPPs5Rp-2OqxB4ewfe7ZjoNo7_CGY_FwMpNo6TaFl-s5u9mjmGmYMLszZVrFRf6xjaVMUMdVhZy9WwVJm8P6jWvS1ONcUHzObhaQzhxjsSOxnrnCFs3hcJ5NU-7QYS2zO25QgtJXxJ1HdgtiobKB_2QFXlYSKS5KI-TSYAv5aNBDXmKiOl-6MLWgXwLf5FhqA68wkfbmjHE1B82E3HmpyweX4vVdm7KSna5P-3o7dXDWxsX3vRAWSIn4iMJq4OZN5HdgWAL5cpgNwx0SUoA4VHTc8jlfgzHxGIqEYj7m-Ycm9QYF-qPCZzN_YaApt5vtCHHlKtn5i8Km5OrXlrMQEJXAVG4pIavxGWMfXgojtSPGmUEcF8mxf87fKRlUilIKY2GboR4vSIkLXKTofG9VTOt8Ft2nlCzFrVM5--O5KOCa1_WVOMcehpTSTGG3FeI9srDVGkU0_03722oR2rZa6IA71BYHFk0-bEbA9uOSWEIQ8i7QXRdsybUQfWmZca89UKjAjmJYjn3_k_mh_nbUdRHWCF3y5EfUciBoNm3V1lnr_cl-4tGzWrSdkm3WJ9dM-BYOwQUj-rbAhVkeop_7drBt1jdFYZPi4TL8UMbE-e4k1qULgl8MubR9eMixxOEcjcjrR-yhkpszv3cr-wvQFxZVTW_ljUi7zrerBMEfhzsmSKpjUUq7Uzvkmwazc1Hp1rQl6_q3)

### Новые компоненты

| Компонент | Технология | Назначение |
|:----------|:-----------|:-----------|
| **TelegramBotService** | Telegram Bots API | Telegram интерфейс для пользователей |
| **UserService** | JdbcTemplate | Поиск пользователей по имени |
| **RuleStat** | JPA Entity | Статистика срабатываний правил |
| **RuleStatRepository** | Spring Data JPA | Хранение статистики |
| **ManagementController** | Spring MVC | Управление кешем и информация |
| **InfoController** | Spring MVC | Информация о сервисе |