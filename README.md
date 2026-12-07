# Laboratory: Harbor, Docker, Falco, Rsyslog
Этот репозиторий содержит документацию и конфигурацию для тестового стенда.
- **docs:** Указания по установке и подготовке тестового стенда.
- **docs_harbor:** Указания по установке доп. возможностей для харбор, предусмотренных сообществом.
## Архитектура
![Схема архитектуры](Documents/arc.jpg)
Стенд состоит из двух виртуальных машин в приватной сети:

1. **`harbor.local` (192.168.56.11)** — 4 GB RAM, 2 CPU.
   - Приватный реестр образов (Harbor).
   - Сканер уязвимостей (Trivy).
   - Falco и Rsyslog.
2. **`docker.local` (192.168.56.12)** — 2 GB RAM, 1 CPU.
   - Docker Engine (клиент).
   - Falco и Rsyslog.

## Используемые версии

- **Vagrant:** 2.4.9
- **VirtualBox:** 7.2
- **OS:** Ubuntu 24.04 LTS (bento/ubuntu-24.04)
- **Docker Engine:** 29.1.3
- **Docker Compose:** 2.40.3
- **Harbor:** v2.14.2

## Быстрый старт (как поднять заново)

## 🚀 Быстрый старт (как поднять заново)

1. Убедитесь, что установлены Vagrant и VirtualBox.
2. Склонируйте репозиторий.
3. Выполните `vagrant up` (поднимутся **три** ВМ: `harbor`, `docker`, `storage`).
4. **Если при установке пакетов возникает ошибка `Temporary failure resolving`**, выполните фикс DNS на всех ВМ (см. [docs/00-dns-fix.md](docs/00-dns-fix.md)).
5. Пропишите в `/etc/hosts` на **всех трех ВМ** (и на вашем ПК для доступа к веб-интерфейсу):
	```text
	192.168.56.10 storage.local
	192.168.56.11 registry.harbor.local
	192.168.56.12 docker.local 
	```
6. Настройте NFS-хранилище на ВМ storage и подключите его к Harbor (см. docs/03-storage-nfs.md) *Необходимо далее для storage.local.
7. На ВМ harbor: установите Docker, сгенерируйте TLS-сертификаты, установите и запустите Harbor (см. docs/01-harbor-setup.md).
8. На ВМ docker: установите Docker, настройте доверие к сертификату и сделайте первый docker push (см. docs/02-docker-client-setup.md).
9. На обоих ВМ: установите Falco и добавьте репозиторий (см. docs/04-falco_setup.md).
10. На обоих ВМ: установите Rsyslog, настройте ВМ Harbor на сбор логов, ВМ Docker на отправку (см. docs/05-rsyslog-setup.md).

- [x] Созданы 2 ВМ (Ubuntu 24.04) через Vagrant.
![VirtualBox](Documents/VM.png)
- [x] Настроена сеть и пропиcаны /etc/hosts на всех узлах.
![hosts](Documents/hosts.png)
- [x] Установлен Docker и Docker Compose на ВМ harbor.
- [x] Сгенерированы TLS-сертификаты (CA, harbor.crt, harbor.key).
![Certs](Documents/certs.png)
- [x] Установлен Harbor (v2.14.2) с Trivy. Доступен по адресу https://registry.harbor.local.
![Harbor](Documents/harbor_status.png)
![Дашборд Harbor](Documents/harborApi.png)
- [x] Настроен Docker на ВМ `docker`.
![Проверка работоспособности докера](Documents/docker_work.png)
- [x] Настроено доверие к сертификату Harbor.
![Certs](Documents/dockercerts.png)
- [x] Создан проект `test` в Harbor.
![Проект test](Documents/test.png)
- [x] Выполнен первый успешный `docker push` (образ alpine:v1.0).
![Докер пуш](Documents/docker_push_harbor.png)
![Успешный пуш (Дашборд Харбор](Documents/pushAlp.png)
- [x] Установлен и испытан Falco 
![Успешный пуш (Дашборд Харбор](Documents/falco_test.png)
- [x] Установлен и испытан Rsyslog
![Успешный сбор логов rsyslog на ВМ harbor](Documents/rsyslog(read).png)

##  Функционал Harbor по защите контейнеризации

##  Подпись образов (Cosign):
Для чего используют: Чтобы гарантировать, что образ не был подменен или изменен злоумышленником.
Как это работает: 
1. Разработчик создает образ и подписывает его своим приватным ключом (как ставит личную печать).
2. Подпись сохраняется в Harbor рядом с образом .
3. Когда кто-то пытается скачать (pull) этот образ, Harbor проверяет печать. Если образ был изменен после подписи, печать сломается, и Harbor заблокирует скачивание.
4. Если влючен Cosign, Harbor разрешает скачивать только образы с подтвержденной-подписью. Неподписанные образы (как ubuntu в примере) скачать будет нельзя .
 Настроена проверка подписей. Образ `alpine` подписан ключом Cosign, в Harbor включен режим `Cosign` (Content Trust). 
  *Проверка:* Попытка скачать неподписанный образ `ubuntu` завершается ошибкой `signature not found`.
  ![install](Harbor_func/cosign_install.png)
  ![cosign_key](Harbor_func/cosigne_key.png)
  ![Prevent vulnerable](Harbor_func/prevent.png)
  ![sign](Harbor_func/cosign_sign.png))
  ![signed](Harbor_func/signed_alpine.png)
  ![unsigned](Harbor_func/no_signed.png)
  *Примечание:* Из-за бага совместимости Cosign 3.x и Harbor 2.14 подпись пришлось создавать с флагами `--new-bundle-format=false --use-signing-config=false`, чтобы иконка отображалась в UI.

## Блокировка уязвимых образов:
Для чего используют: Чтобы не дать запустить (или скачать) образ, в котором есть известные дыры в безопасности (CVE).
Как это работает:
1. Trivy сканирует образ и находит уязвимости (например, в старой версии библиотеки).
2. Ты в настройках проекта выбираешь порог (например, High).
3. Если в образе есть уязвимость уровня High или Critical, Harbor запрещает его скачивание (pull) .
4. Разработчик будет вынужден обновить библиотеку, пересобрать образ и запушить его заново.
В настройках проекта включена опция `Prevent vulnerable images from running` (уровень `Low` и выше).
Попытка скачать уязвимый образ завершается ошибкой `412 Precondition Failed`, что подтверждает работу политики `Prevent vulnerable images from running`
![Prevent vulnerable](Harbor_func/prevent.png)
![Prevent vulnerable](Harbor_func/trivy_vulnerability.png)
![Prevent vulnerable](Harbor_func/Vulner_docker.png)

## Управление доступом (RBAC):

В Harbor рассмотрено разграничение прав на основе ролей.

- **Матрица прав доступа (RBAC) по ролям в Harbor**

В Harbor разграничение прав происходит на уровне проекта. Ниже приведено описание ролей и их ключевые возможности (на основе официальной документации Harbor v2.14) .

- **Краткое описание ролей (от меньших прав к большим)**

*   **Limited Guest (Ограниченный гость):** Может только скачивать (pull) образы. Не видит логи проекта и список участников. Идеально для внешних подрядчиков или автоматизированных систем, которым нужно только забирать образы .
*   **Guest (Гость):** Имеет права только на чтение. Может скачивать (pull) и перетегировать (retag) образы, но не может ничего загружать (push) .
*   **Developer (Разработчик):** Имеет права на чтение и запись. Может загружать (push) и скачивать образы. **Не может** удалять образы или менять настройки безопасности проекта (сканирование, подписи).
*   **Maintainer (Сопровождающий):** Расширенные права. Может всё, что Developer, а также **сканировать образы**, просматривать задачи репликации и **удалять** образы/Helm-чарты .
*   **Project Admin (Администратор проекта):** Полный контроль над проектом. Может редактировать конфигурацию проекта, **добавлять/удалять участников**, запускать сканирование и удалять проект целиком .

- **Таблица ключевых разрешений**

| Действие | Limited Guest | Guest | Developer | Maintainer | Project Admin |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Просмотр списка образов | ✓ | ✓ | ✓ | ✓ | ✓ |
| **Скачивание (Pull) образов** | ✓ | ✓ | ✓ | ✓ | ✓ |
| Перетегирование (Retag) | | ✓ | ✓ | ✓ | ✓ |
| **Загрузка (Push) образов** | | | ✓ | ✓ | ✓ |
| **Сканирование / Удаление образов** | | | | ✓ | ✓ |
| Создание/удаление правил тегов | | | | ✓ | ✓ |
| Просмотр логов проекта | | | ✓ | ✓ | ✓ |
| **Редактирование настроек проекта** | | | | | ✓ |
| **Управление участниками (Members)** | | | | | ✓ |
| Удаление проекта | | | | | ✓ |

*(Примечание: Системный администратор `admin` имеет все права на всё, независимо от проекта).*

- **Системные роли (вне проектов)**

*   **Harbor System Administrator (Системный администратор):** Может создавать/удалять пользователей, назначать других админов, видеть все проекты и управлять глобальными политиками сканирования .
*   **Anonymous (Анонимный пользователь):** Пользователь, который не залогинился. Не имеет доступа к приватным проектам. В публичных проектах может только просматривать и скачивать образы .

1. Создан пользователь `dev1` с ролью **Developer**.
![RBAC](Harbor_func/new_user.png)
![RBAC](Harbor_func/add_user_project.png)
2. Роль **Developer** позволяет загружать (push) и скачивать (pull) образы в проекте `test`, но **не позволяет** изменять настройки безопасности проекта (Configuration), удалять проект или управлять другими пользователями.
![RBAC](Harbor_func/login_docker_dev.png)
![RBAC](Harbor_func/pull_dev.png)
3. Проверено: при входе под `dev1` вкладка `Configuration` недоступна для редактирования, а попытка изменить политики безопасности завершается ошибкой `403 Forbidden`.
![RBAC](Harbor_func/dev_role.png)

## Неизменяемость тегов (Tag Immutability)

Для защиты от перезаписи релизных версий в проекте `test` включено правило неизменяемости для всех тегов (`**`).
![tag_immutability](Harbor_func/tag_im1.png)
![tag_immutability](Harbor_func/tag_im2.png)
![tag_immutability](Harbor_func/tag_im3.png)

**Проверка:** Попытка перезаписать существующий тег (`alpine:v1.0`) другим образом завершается ошибкой `configured as immutable.`. Это гарантирует, что под одним и тем же тегом всегда лежит один и тот же образ.
![tag_immutability](Harbor_func/tag_im4.png)

## Квоты на проекты (Project Quotas)

Для проверки механизма квот был создан отдельный проект `quota-test` с лимитом 10 MiB.
![quota](Harbor_func/quota-test1.png)
![quota](Harbor_func/quota-test2.png)

**Проверка:** Попытка запушить образ `nginx` (24.4 МБ) в проект `quota-test` завершилась ошибкой `error from registry: adding 24.4 MiB of storage resource, which when updated to current usage of 0 B will exceed the configured upper limit of 10.0 MiB.`. Harbor заблокировал загрузку, так как образ превышает установленный лимит. Это подтверждает работу защиты диска от переполнения.
![quota](Harbor_func/quota-test3.png)

## Политики очистки (Retention)

Для автоматического удаления старых образов в проекте `test` настроено правило Retention:
![Retention](Harbor_func/Retention1.png)
![Retention](Harbor_func/Retention2.png)
- **Repository:** `**` (все репозитории)
- **Quantity to retain:** `2` (оставлять только 2 последних тега)
- **Schedule:** вручную

**Проверка:** Выполнен `Dry Run` 
![Retention](Harbor_func/Retention3.png)
который показал, что Harbor удалит старые теги (например, `alpine:v1.0`). 
После реального запуска правила: 
![Retention](Harbor_func/Retention4.png) старый тег был удален, что подтверждает работу автоочистки.
Также возможен просмотр логов:
![Retention](Harbor_func/Retention5.png)

# Реализация безопасного CI/CD пайплайна на базе Buildah

## 1. Концепция: Отказ от Docker-in-Docker (DinD)

Изначально для сборки контейнеров в GitLab CI использовался стандартный подход **Docker-in-Docker (DinD)**. Однако в процессе тестирования я столкнулся с архитектурным ограничением: для работы DinD требуется флаг `privileged = true` в конфигурации GitLab Runner.

Этот флаг дает контейнеру сборки практически неограниченный доступ к ядру хост-системы. В случае компрометации CI/CD пайплайна (например, внедрения вредоносного кода в зависимости), злоумышленник может выйти из контейнера (Container Escape) и получить контроль над всей инфраструктурой. 

Поскольку наш проект посвящен безопасности (Zero Trust), принято осознанное решение отказаться от **DinD** и перейти на инструмент, не требующий привилегий — **Buildah**.

Помимо вопроса безопасности (необходимость флага `privileged`), подход Docker-in-Docker (DinD) создал ряд серьезных технических проблем, которые делали пайплайн нестабильным или нерабочим:

1.  **Проблема сетевого взаимодействия (Alias conflict):**
    При попытке запустить DinD-сервис, GitLab Runner выдавал предупреждение `Skipping alias "docker" for service "docker:24.0.5-dind" ... alias is already in use by another service`. 
    Из-за этого клиент `docker` внутри задачи не мог найти демон и падал с ошибкой `Cannot connect to the Docker daemon at tcp://docker:2375`.
	![bug](Gitlab/skip.png)
2.  **Проблема с DNS-резолвингом (Lookup failed):**
    Когда мы пытались исправить это через изменение алиаса (на `dind`), контейнер сборки не мог разрешить имя сервиса в IP-адрес (ошибка `lookup dind on 192.168.0.1:53: no such host`). Встроенная сеть Docker, создаваемая раннером, конфликтовала с настройками DNS виртуальной машины.
	![bug](Gitlab/53.png)

3.  **Проблема с `/etc/hosts` (Изоляция):**
    Контейнерам DinD и клиентским контейнерам раннера не был виден файл `/etc/hosts` хоста, в котором был прописан IP корпоративного GitLab (`git02.loodsen.ru`). Нам приходилось вручную пробрасывать файл через `volumes`, чтобы пайплайн мог хотя бы склонировать репозиторий.

4.  **Нестабильность при старте:**
    DinD-сервису требуется время на инициализацию (запуск `dockerd`). Часто раннер начинал выполнять скрипт (`docker build`) раньше, чем демон был готов принимать соединения, что приводило к случайным падениям пайплайна (race condition).

**Вывод:** Совокупность этих проблем показала, что DinD — это «хрупкое» решение, требующее множества костылей (проброс сокетов, правка DNS, ожидание таймаутов). Переход на Buildah решил все эти проблемы одним махом, так как он не использует сетевые демоны и работает напрямую с файловой системой.

### 1.1. Проблемы, при переходе

1.  **Проблема с `unshare` (Operation not permitted):** Buildah пытался создать изолированную среду, но политики безопасности Docker блокировали системные вызовы. Решение: добавление параметров `STORAGE_DRIVER=vfs` и `BUILDAH_ISOLATION=chroot` в `.gitlab-ci.yml`.
	![bug](Gitlab/1pr.png)
2.  **Проблема с `fuse-overlayfs`:** Для работы Buildah в непривилегированном режиме требовался доступ к устройству `/dev/fuse`. Решение: добавление `devices = ["/dev/fuse"]` в конфиг раннера.
3.  **Проблема с самоподписанным сертификатом Harbor:** Buildah отказывался пушить образ. Решение: использование флага `--tls-verify=false` в командах `login` и `push`.

## 2. Итоговая конфигурация

В результате получен рабочий и безопасный пайплайн, который собирает образ и отправляет его в Harbor без использования привилегированных контейнеров.

2.1
Установка buildah
![god](Gitlab/bulidah1.png)

2.2. Конфигурация GitLab Runner (`/etc/gitlab-runner/config.toml`)
```toml
[runners.docker]
  tls_verify = false
  image = "quay.io/buildah/stable"
  privileged = false
  devices = ["/dev/fuse"]
  volumes = ["/cache", "/etc/hosts:/etc/hosts:ro"]
  ```
2.3. Файл .gitlab-ci.yml
Сборка и пуш объединены в один этап, чтобы собранный образ не терялся при переходе между задачами.

```yaml
stages:
  - build_and_push

variables:
  IMAGE_NAME: "registry.harbor.local/test/my-app"
  STORAGE_DRIVER: vfs
  BUILDAH_ISOLATION: chroot

build_and_push:
  stage: build_and_push
  tags:
    - docker
  image: quay.io/buildah/stable
  script:
    - echo "Собираем образ через Buildah..."
    - buildah bud -t $IMAGE_NAME:$CI_COMMIT_SHORT_SHA .
    
    - echo "Логинимся в Harbor через Buildah..."
    - buildah login -u $HARBOR_USER -p $HARBOR_PASSWORD --tls-verify=false registry.harbor.local
    
    - echo "Пушим образ..."
    - buildah push --tls-verify=false $IMAGE_NAME:$CI_COMMIT_SHORT_SHA
  ```
3. Доказательства успешной работы (Скриншоты)
3.1. Успешный запуск пайплайна в GitLab
На скриншоте видно, что этап build_and_push завершился успешно (Job succeeded). В логах отображается процесс сборки слоев Buildah, успешный логин в Harbor и процесс пуша.
![god](Gitlab/passed.png)


3.2. Результат в Harbor
После завершения пайплайна образ автоматически появился в приватном реестре Harbor в проекте test.

![god](Gitlab/testinharbor.png)

3.3. Конфигурация раннера
Скриншот конфигурации раннера, подтверждающий, что мы используем Buildah без привилегий (privileged = false) и с проброшенным устройством /dev/fuse.

![god](Gitlab/toml.png)
