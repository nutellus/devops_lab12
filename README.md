# Лабораторная работа 12. Terraform и Yandex Cloud

## 1. Авторизация

```bash
cd ~/lab12
export YC_TOKEN=$(yc iam create-token)
export YC_CLOUD_ID=$(yc config get cloud-id)
export YC_FOLDER_ID=$(yc config get folder-id)
yc compute instance list
```

## 2. Конфигурация Terraform

```bash
cat main.tf
cat modules/dev/main.tf
cat modules/prod/main.tf
cat modules/vpc/main.tf
cat modules/compute/main.tf
```

- `main.tf` подключает провайдер и модули dev и prod, выводит IP-адреса.
- `vpc` создаёт сеть и подсеть для dev в зоне ru-central1-a.
- `prod` использует существующую подсеть default-ru-central1-d.
- `compute` задаёт параметры ВМ, диска, сетевого интерфейса и SSH-ключа.

## 3. Проверка и развёртывание

```bash
terraform init
terraform validate
terraform plan
```

```bash
terraform apply
```

При первом запуске создаются 4 ВМ, сеть и подсеть. Подтверждение запуска через `yes`.

## 4. Проверка ВМ и IP-адресов

```bash
yc compute instance list
terraform output
```

В каждом окружении работают две ВМ. У front есть публичный и приватный IP, у back только приватный.

## 5. Проверка SSH

dev-front

```bash
ssh -i ~/.ssh/id_ed25519 "ubuntu@$(terraform output -json dev | python3 -c 'import json,sys; print(json.load(sys.stdin)["front_public"])')" hostname -I
```

prod-front

```bash
ssh -i ~/.ssh/id_ed25519 "ubuntu@$(terraform output -json prod | python3 -c 'import json,sys; print(json.load(sys.stdin)["front_public"])')" hostname -I
```

Вывод `hostname -I` должен содержать адрес `front_private` соответствующего окружения.

## 6. Удаление ресурсов

```bash
terraform destroy
```

После подтверждения через `yes` удаляются 4 ВМ, dev-network и dev-subnet. Сеть default сохраняется.

## 7. Проверка удаления

```bash
yc compute instance list
yc compute disk list
yc vpc network list
yc vpc subnet list
```

В консоли Yandex Cloud проверка ВМ и дисков выполняется в Compute Cloud, сетей и подсетей в Virtual Private Cloud.
