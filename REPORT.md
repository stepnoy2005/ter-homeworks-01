# Домашнее задание к занятию «Введение в Terraform»

**Скриншот вывода команды `terraform --version`:**

![terraform version](img/terraform_version.png)

---

## Задание 1

### 1. Изучение `.gitignore` и хранение секретов

**Вопрос:** *В каком terraform-файле, согласно `.gitignore`, допустимо сохранить личную, секретную информацию (логины, пароли, ключи, токены и т.д.)?*

**Ответ:**
Согласно файлу `.gitignore`, для хранения конфиденциальной и личной информации предназначен файл **`personal.auto.tfvars`**. Он добавлен в исключения Git, поэтому не попадёт в репозиторий при коммите, а Terraform автоматически считывает переменные из файлов с расширением `.auto.tfvars` при выполнении команд.

---

### 2. Секретное содержимое ресурса `random_password` в state-файле

**Вопрос:** *Найдите в state-файле секретное содержимое созданного ресурса `random_password`, пришлите в качестве ответа конкретный ключ и его значение.*

**Ответ:**
После выполнения `terraform apply` в файле `terraform.tfstate` внутри блока `resources` (тип `random_password`, имя `random_string`) секретное значение хранится в ключе **`"result"`**:

```json
"result": "JdIwsh06NjS3Lj5h"
```

---

### 3. Поиск и исправление ошибок в `main.tf`

**Вопрос:** *Раскомментируйте блок кода, примерно расположенный на строчках 29–42 файла `main.tf`. Выполните команду `terraform validate`. Объясните, в чём заключаются намеренно допущенные ошибки.*

**Ответ:**
При проверке конфигурации командой `terraform validate` выявлены следующие намеренно допущенные ошибки:
1. **Отсутствует локальное имя ресурса `docker_image`:** В Terraform каждый блок `resource` требует два идентификатора — тип ресурса и его уникальное имя в конфигурации. Было указано `resource "docker_image"`, исправлено на `resource "docker_image" "nginx"`.
2. **Некорректное имя ресурса `docker_container`:** Имя ресурса было задано как `"1nginx"`. Согласно синтаксису HCL, имя ресурса в Terraform не может начинаться с цифры (допускаются только буквы, цифры после первого символа, дефисы и подчёркивания). Исправлено на `"nginx"`.
3. **Ошибки в ссылке (интерполяции) на ресурс `random_password`:** В параметре `name` контейнера было написано `random_password.random_string_FAKE.resulT` — указано несуществующее имя ресурса (`random_string_FAKE` вместо `random_string`) и допущена опечатка в регистре атрибута (`resulT` вместо `result`).

**Исправленный фрагмент кода (`main.tf`):**

```hcl
resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "nginx" {
  image = docker_image.nginx.image_id
  name  = "example_${random_password.random_string.result}"

  ports {
    internal = 80
    external = 9090
  }
}
```

**Вывод команды `docker ps` после запуска контейнера:**

```text
$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED             STATUS             PORTS                  NAMES
eb2681a04d97   84f7876d21d1   "/docker-entrypoint.…"   About an hour ago   Up About an hour   0.0.0.0:9090->80/tcp   example_JdIwsh06NjS3Lj5h
```

---

### 4. Изменение имени контейнера на `hello_world` и флаг `-auto-approve`

**Вопрос:** *Объясните своими словами, в чём может быть опасность применения ключа `-auto-approve`. Догадайтесь или нагуглите, зачем может пригодиться данный ключ?*

**Ответ:**
* **В чём опасность:** Ключ `-auto-approve` пропускает этап интерактивного подтверждения действий (`Enter a value: yes`) после формирования плана изменений (`terraform plan`). В реальной инфраструктуре это опасно тем, что из-за случайной опечатки или изменения критического параметра Terraform может без предупреждения удалить или пересоздать важные ресурсы (например, базы данных, диски с данными или сетевые интерфейсы), что приведёт к простою сервисов и потере данных.
* **Зачем он нужен:** Этот флаг необходим для автоматизации развёртывания инфраструктуры в **CI/CD-пайплайнах** (например, GitHub Actions, GitLab CI, Jenkins), где команды выполняются автоматически без участия человека и нет возможности ввести `yes` в интерактивном терминале.

**Вывод команды `docker ps` после переименования контейнера в `hello_world`:**

```text
$ docker ps
CONTAINER ID   IMAGE          COMMAND                  CREATED         STATUS         PORTS                  NAMES
607ca28ab4ab   84f7876d21d1   "/docker-entrypoint.…"   6 seconds ago   Up 5 seconds   0.0.0.0:9090->80/tcp   hello_world
```

---

### 5. Уничтожение ресурсов и анализ `keep_locally`

После выполнения команды `terraform destroy -auto-approve` все созданные контейнеры и ресурсы удалены (проверено командами `terraform show` и `docker ps -a`).

```text
$ terraform show
The state file is empty. No resources are represented.
```
```text
$ docker ps -a
CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
```
**Содержимое файла `terraform.tfstate` после удаления ресурсов:**

```json
{
  "version": 4,
  "terraform_version": "1.17.3",
  "serial": 28,
  "lineage": "2edd230f-c96d-711e-0869-66fe41a550d0",
  "outputs": {},
  "resources": [],
  "check_results": null
}
```

**Вопрос:** *Объясните, почему при этом не был удалён docker-образ `nginx:latest`. Ответ обязательно найдите в предоставленном коде, а затем обязательно подкрепите строчкой из документации terraform провайдера docker (`resource docker_image`).*

**Ответ:**
1. **В предоставленном коде (`main.tf`):** В блоке `resource "docker_image" "nginx"` задан аргумент:
   ```hcl
   keep_locally = true
   ```
2. **Подтверждение из официальной документации провайдера `kreuzwerker/docker` (`resource docker_image`):**
   > `keep_locally` (Boolean) If true, then the Docker image won't be deleted on destroy operation. If this is false, it will delete the image from the docker local storage on destroy operation.

   *(Если аргумент `keep_locally` установлен в значение `true`, Docker-образ сохраняется в локальном хранилище и не удаляется при выполнении операции `terraform destroy`).*
