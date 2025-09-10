Flyway CI/CD demo

Структура
- .github/workflows/migration.yaml
- sql/migrations/V1__create_users_table.sql
- sql/migrations/V2__alter_users_table.sql
- sql/migrations/V3__add_posts_table.sql

Триггер запуска
- push в main
- pull_request в main (opened, synchronize, reopened)
