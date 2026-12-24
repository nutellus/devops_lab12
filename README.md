# Лабораторная работа 12. Terraform и Yandex Cloud

Ubuntu 1, пользователь andre. Нужен интернет. Все команды выполняю в одном терминале. Файлы уже лежат в ~/lab12.

## 1. Подключение к облаку

```bash
cd ~/lab12
export YC_TOKEN=$(yc iam create-token)
export YC_CLOUD_ID=$(yc config get cloud-id)
export YC_FOLDER_ID=$(yc config get folder-id)
yc compute instance list
```

Если таблица пустая, значит виртуалки после прошлого запуска удалены. Если все четыре уже работают, повторно создавать их не нужно.

## 2. Что показать в файлах

```bash
cat main.tf
cat modules/dev/main.tf
cat modules/prod/main.tf
cat modules/vpc/main.tf
cat modules/compute/main.tf
```

В main.tf подключаю провайдер Яндекса и два окружения, вывожу IP. В каждом окружении есть front и back.

- dev использует сеть и подсеть из модуля vpc в зоне ru-central1-a.
- prod берёт готовую подсеть default-ru-central1-d через data. Так уложился в квоту на сети.
- compute создаёт виртуалку, подключает диск и добавляет открытый ключ SSH. Публичный IP выдаётся только фронту через nat.

## 3. Проверка и запуск

```bash
terraform init
terraform validate
terraform plan
```

С нуля ожидаю 6 to add. Это 4 ВМ, сеть и подсеть dev. Если всё уже запущено и изменений нет, перехожу к пункту 4.

```bash
terraform apply
```

Проверяю план и ввожу yes.

## 4. Проверка адресов

```bash
yc compute instance list
terraform output
```

У всех четырёх ВМ статус RUNNING. У front есть внешний и внутренний IP, у back только внутренний.

## 5. Проверка SSH

Беру текущие адреса из Terraform. При новом запуске они могут поменяться.

dev-front

```bash
ssh -i ~/.ssh/id_ed25519 "ubuntu@$(terraform output -json dev | python3 -c 'import json,sys; print(json.load(sys.stdin)["front_public"])')" hostname -I
```

prod-front

```bash
ssh -i ~/.ssh/id_ed25519 "ubuntu@$(terraform output -json prod | python3 -c 'import json,sys; print(json.load(sys.stdin)["front_public"])')" hostname -I
```

Каждая команда подключается по SSH, выводит внутренний IP и сама завершает сеанс. Сравниваю адрес с front_private своего окружения.

## 6. Удаление после показа

```bash
terraform destroy
```

Проверяю, что удаляются 4 ВМ, dev-network и dev-subnet. Ввожу yes. Сеть default и её подсети остаются.

## 7. Проверка удаления

```bash
yc compute instance list
yc compute disk list
yc vpc network list
yc vpc subnet list
```

В консоли Яндекс Облака открываю каталог default. В Compute Cloud проверяю, что ВМ и дисков лабы не осталось. В Virtual Private Cloud проверяю, что dev-network и dev-subnet удалены.
