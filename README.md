# terraform-github

Terraform-конфигурация учебного репозитория GitHub `devops-terraform-lab`
(практическая работа № 13, «Инструменты DevOps»).

Управляемые ресурсы:

- `github_repository.lab` — публичный репозиторий с README и Issues;
- `github_branch_protection.main` — защита `main`: 1 одобрение, сброс устаревших одобрений, `enforce_admins`;
- `github_repository_collaborator.reviewer` — коллаборатор с правом `push`;
- `github_repository_webhook.events` — webhook на события `issues` и `pull_request` (сейчас отключён: `active = false`).

## Запуск

```bash
umask 077
cp terraform.tfvars.example terraform.tfvars
nano terraform.tfvars            # заменить заглушки своими значениями
read -r -s -p 'GitHub token: ' GITHUB_TOKEN; printf '\n'; export GITHUB_TOKEN
terraform init
terraform plan -out=lab.tfplan   # проверить add/change/destroy
terraform apply lab.tfplan
unset GITHUB_TOKEN
```

Токен — personal access token (classic) с областями `public_repo`, `admin:repo_hook`, `read:org`
и коротким сроком действия (без `read:org` провайдер не может прочитать правило защиты ветки).

Провайдер закреплён на `integrations/github` 6.7.1: в 6.7.2 есть ошибка InternalValidate
(`github_actions_secret`, `destroy_on_drift`), см. integrations/terraform-provider-github#2832.
Токен, `terraform.tfvars`, state и планы в Git не хранятся (см. `.gitignore`).

Для новой инфраструктуры имя `devops-terraform-lab` должно быть свободно. Для уже существующей
нужен исходный state либо `terraform import`. Клонирование этого репозитория state не восстанавливает.
