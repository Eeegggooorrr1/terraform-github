# Управление учебным репозиторием GitHub через Terraform

Конфигурация создаёт публичный репозиторий с Issues, защищает ветку `main`, приглашает проверяющего с правом записи и описывает webhook для `issues` и `pull_request`. В итоговой конфигурации webhook отключён.

Требуется Terraform 1.6 или новее. Используется провайдер `integrations/github` 6.7.5. Подготовьте новый репозиторий со свободным именем, действующий GitHub PAT classic и учебный HTTPS-адрес. Для существующих объектов потребуется исходный state либо явный импорт. Клонирование кода из Git не восстанавливает состояние Terraform.

```bash
umask 077
cp terraform.tfvars.example terraform.tfvars
read -r -s -p 'GitHub token: ' GITHUB_TOKEN
printf '\n'
export GITHUB_TOKEN
```

Замените заглушки в `terraform.tfvars`. Для публичного репозитория используется `public_repo`; в ходе работы для чтения правила защиты через GraphQL дополнительно потребовался `read:org`. Храните токен в окружении текущего сеанса и не публикуйте `terraform.tfvars`, state или план.

```bash
terraform init
terraform fmt
terraform validate
terraform plan -out=lab.tfplan
terraform show lab.tfplan
```

Проверьте владельца, имена ресурсов и все действия. Если план соответствует ожидаемым изменениям, примените сохранённый план командой `terraform apply lab.tfplan`. По окончании удалите использованный план и выполните `unset GITHUB_TOKEN`.

Lock-файл зафиксирован для Ubuntu `linux_amd64` при установке из локального зеркала. Для другой платформы обновите контрольные суммы из официального источника провайдера.
