# Домашнее задание к занятию 11 «Teamcity»

## Подготовка к выполнению

Для выполнения задания использовал локальную инфраструктуру VMware Workstation вместо Yandex Cloud. Компоненты CI/CD развернул на трёх виртуальных машинах с Ubuntu Server 24.04 LTS.

| Компонент | Адрес | Способ развёртывания |
| --- | --- | --- |
| TeamCity Server | `10.50.0.135:8111` | Docker, образ `jetbrains/teamcity-server` (2026.3.1) |
| TeamCity Agent | `10.50.0.136` | Docker, образ `jetbrains/teamcity-agent:2026.3.1` |
| Nexus Repository Manager | `10.50.0.137:8081` | Ansible, учебный playbook, Nexus OSS 3.14.0-04, Java 8 |

Выполнил первоначальную настройку TeamCity Server. Для TeamCity Agent указал переменную окружения `SERVER_URL=http://10.50.0.135:8111`, после чего авторизовал агент в TeamCity. Агент подключён, включён и готов к выполнению сборок.

![Авторизованный TeamCity Agent](screenshots/01-agent.webp)

Создал fork исходного репозитория [aragastmatb/example-teamcity](https://github.com/aragastmatb/example-teamcity) в своём аккаунте: [elikk-cpu/example-teamcity](https://github.com/elikk-cpu/example-teamcity).

Для установки Nexus адаптировал предоставленный учебный Ansible playbook под Ubuntu 24.04. Сервисы находятся в локальной сети. Устаревшая версия Nexus используется только в рамках учебного стенда. Для повторной публикации одной и той же версии в `maven-releases` на время работы задания разрешена повторная загрузка (Allow redeploy).

## Основная часть

### 1. Создание проекта в TeamCity

Создал проект `Example Teamcity` на основании своего fork. Настроил конфигурацию сборки `Build` и подключение к GitHub. Основная ветка — `refs/heads/master`, спецификация отслеживаемых веток — `+:refs/heads/*`.

![Создание проекта из GitHub](screenshots/02-project.webp)

### 2. Автоматическое определение конфигурации

TeamCity обнаружил Maven-проект на основании файла `pom.xml` и предложил шаг сборки с целями `clean test`.

![Auto-detected Build Steps](screenshots/03-autodetect.webp)

### 3. Первая сборка master

Сохранил найденный Maven-шаг и запустил сборку №1. Сборка ветки `master` завершилась успешно, все 5 исходных тестов прошли.

![Первая успешная сборка](screenshots/04-first-build.webp)

### 4. Условия запуска шагов сборки

Настроил два Maven-шага с условиями на основе параметра `teamcity.build.branch.is_default`.

| Шаг | Maven goals | Значение параметра | Ветка |
| --- | --- | --- | --- |
| test | `clean test` | `false` | Любая неосновная ветка |
| deploy | `clean deploy` | `true` | `master` |

Отдельный шаг `test` для основной ветки не запускается, но тесты выполняются в рамках жизненного цикла Maven при вызове `deploy`.

![Условия выполнения Maven-шагов](screenshots/05-build-steps.webp)

### 5. Настройка доступа Maven к Nexus

Подготовил файл `settings.xml` для публикации артефактов и загрузил его в набор Maven-конфигураций TeamCity. В шаге `deploy` выбрал загруженный файл.

Учётные данные передаются через параметры TeamCity:

- `env.NEXUS_USERNAME` — имя пользователя Nexus;
- `env.NEXUS_PASSWORD` — защищённый параметр типа Password.

Вместо хранения пароля непосредственно в XML используются переменные окружения:

```xml
<server>
    <id>nexus</id>
    <username>${env.NEXUS_USERNAME}</username>
    <password>${env.NEXUS_PASSWORD}</password>
</server>
```

Идентификатор сервера `nexus` совпадает с идентификатором репозитория в `pom.xml`.

![Защищённые параметры авторизации](screenshots/06-nexus-parameters.webp)

### 6. Изменение pom.xml

В [pom.xml](pom.xml) настроил адреса собственного GitHub-репозитория и локального Nexus. Для публикации использовал Maven-репозиторий `maven-releases`:

```xml
<distributionManagement>
    <repository>
        <id>nexus</id>
        <url>http://10.50.0.137:8081/repository/maven-releases/</url>
    </repository>
</distributionManagement>
```

Координаты артефакта: `org.netology:plaindoll:0.0.2`.

### 7. Сборка master и публикация в Nexus

После исправления синтаксической ошибки XML, обнаруженной при сборке №2, успешно завершилась сборка №3 (5 тестов).

![Успешная сборка №3](screenshots/07-master-deploy.webp)

В Nexus, в репозитории `maven-releases` по пути `org/netology/plaindoll/0.0.2`, появились JAR-файл, POM-файл и файлы контрольных сумм. Это подтверждает успешную публикацию через Maven.

![Артефакт в Nexus](screenshots/08-nexus-artifact.webp)

### 8. Миграция конфигурации сборки в репозиторий

В разделе Versioned Settings включил синхронизацию настроек проекта с GitHub и выбрал формат Kotlin DSL. Конфигурация хранится в каталоге [`.teamcity`](.teamcity).

![Настройки Kotlin DSL](screenshots/09-versioned-settings.webp)

![Каталог .teamcity в репозитории GitHub](screenshots/10-kotlin-in-github.webp)

При первоначальной генерации DSL на агенте возникли проблемы с загрузкой Maven-зависимостей: адрес TeamCity был задан через localhost, а затем HTTP-репозиторий блокировался Maven; внешний репозиторий JetBrains возвращал HTTP 451. Исправил URL TeamCity Server на его сетевой адрес и перевёл исполнение Kotlin DSL на сервер. Настройки были успешно загружены из VCS, при этом обычные сборки проекта продолжили выполняться на агенте.

![Успешная синхронизация Versioned Settings](screenshots/11-vcs-sync-success.webp)

### 9. Создание отдельной ветки

Создал ветку [`feature/add_reply`](https://github.com/elikk-cpu/example-teamcity/tree/feature/add_reply) на основе `master`.

![Ветка feature/add_reply](screenshots/12-feature-branch.webp)

### 10. Новый метод класса Welcomer

В файле [Welcomer.java](src/main/java/plaindoll/Welcomer.java) добавил метод `sayReply()`, возвращающий реплику со словом `hunter`.

### 11. Тест нового метода

В файле [WelcomerTest.java](src/test/java/plaindoll/WelcomerTest.java) добавил JUnit-тест `welcomerSaysReply()`, проверяющий наличие слова `hunter` в результате вызова нового метода:

```java
@Test
public void welcomerSaysReply() {
    assertThat(welcomer.sayReply(), containsString("hunter"));
}
```

Количество тестов увеличилось с 5 до 6.

### 12. Отправка изменений в feature-ветку

Изменения исходного кода, теста и документации метода сохранены в отдельных коммитах ветки `feature/add_reply` на GitHub.

- [74c4fd6 — feat: add hunter reply to Welcomer](https://github.com/elikk-cpu/example-teamcity/commit/74c4fd6)
- [2ab477c — test: verify hunter reply](https://github.com/elikk-cpu/example-teamcity/commit/2ab477c)
- [cbea5b4 — docs: document hunter reply method](https://github.com/elikk-cpu/example-teamcity/commit/cbea5b4)

![Коммиты разработки в истории сборок](screenshots/14-feature-commits.webp)

### 13. Автоматический запуск сборки

VCS Trigger отслеживает изменения в GitHub. После изменения кода в ветке `feature/add_reply` запустилась сборка TeamCity. Итоговая сборка №6 прошла успешно за 21 секунду: все 6 тестов пройдены.

![Успешная сборка №6 в feature-ветке](screenshots/13-feature-build.webp)

Сборки №4 и №5 остались в истории со статусом ошибки загрузки настроек из VCS. Сборка №6 подтверждает, что после исправления синхронизации ошибка устранена.

### 14. Слияние изменений с master

Создал [Pull Request №1](https://github.com/elikk-cpu/example-teamcity/pull/1) и выполнил Merge из `feature/add_reply` в собственную ветку `master`. GitHub отображает статус Merged. Коммит слияния — `2717e0b`.

![Успешно объединённый Pull Request](screenshots/15-merged-pr.webp)

### 15. Проверка отсутствия артефактов в TeamCity

После слияния изменений завершилась сборка №7 ветки `master`. Все 6 тестов пройдены, статус Success.

Во вкладке Artifacts отображалось сообщение `No user-defined artifacts in this build`, общий размер — 0 B. На этом этапе Maven публиковал результат в Nexus, но пользовательские артефакты TeamCity ещё не были настроены.

![Сборка №7 без артефактов TeamCity](screenshots/16-no-artifacts.webp)

### 16. Настройка публикации JAR в TeamCity

В общих настройках конфигурации Build заполнил поле Artifact paths:

```text
target/plaindoll-*.jar
```

Правило публикует итоговый JAR из каталога `target`, не захватывая промежуточный файл с префиксом `original-`.

В Kotlin DSL настройка сохранена как:

```kotlin
artifactRules = "target/plaindoll-*.jar"
```

### 17. Повторная сборка master

Запустил повторную сборку №8 ветки `master`. Сборка завершилась успешно за 33 секунды, все 6 тестов пройдены. В разделе Artifacts появился файл `plaindoll-0.0.2.jar` размером 3,12 КБ.

![Сборка №8 с опубликованным JAR](screenshots/17-jar-artifact.webp)

### 18. Проверка конфигурации в репозитории

Проверил итоговый файл [`.teamcity/settings.kts`](.teamcity/settings.kts) в ветке `master`. В нём сохранены:

- конфигурация Build и подключение VCS;
- Maven-шаги `test` и `deploy` и их условия выполнения;
- выбор Maven `settings.xml` для deploy;
- параметры доступа к Nexus, пароль представлен ссылкой `credentialsJSON`;
- VCS Trigger;
- правило публикации JAR-артефакта.

Фрагмент итоговой конфигурации:

```kotlin
version = "2026.3"

object Build : BuildType({
    name = "Build"
    artifactRules = "target/plaindoll-*.jar"

    vcs {
        root(DslContext.settingsRoot)
    }

    steps {
        maven {
            name = "test"
            id = "Maven2"
            conditions {
                equals("teamcity.build.branch.is_default", "false")
            }
            goals = "clean test"
        }
        maven {
            name = "deploy"
            id = "deploy"
            conditions {
                equals("teamcity.build.branch.is_default", "true")
            }
            goals = "clean deploy"
            userSettingsSelection = "settings.xml"
        }
    }
    triggers {
        vcs {}
    }
})
```

Блок параметров с идентификатором секрета здесь не дублируется; полный DSL доступен в репозитории. При развёртывании на другом сервере потребуется отдельно настроить учётные данные Nexus и Maven user settings (секреты не должны храниться открытым текстом в Git).

### 19. Ссылка на репозиторий

- [Репозиторий с выполненным заданием](https://github.com/elikk-cpu/example-teamcity)
- [Конфигурация Kotlin DSL](https://github.com/elikk-cpu/example-teamcity/blob/master/.teamcity/settings.kts)
- [Pull Request №1](https://github.com/elikk-cpu/example-teamcity/pull/1)

## Результат

Настроен учебный CI/CD-процесс, в котором TeamCity автоматически выполняет тесты при изменениях в неосновных ветках, а для ветки `master` собирает проект, выполняет тесты и публикует артефакт в Nexus. Итоговый JAR также доступен среди артефактов TeamCity.

| Сборка | Ветка | Результат |
| --- | --- | --- |
| №1 | master | 5 тестов успешно |
| №3 | master | 5 тестов успешно, публикация в Nexus |
| №6 | feature/add_reply | 6 тестов успешно |
| №7 | master | 6 тестов успешно, 0 B пользовательских артефактов TeamCity |
| №8 | master | 6 тестов успешно, JAR в TeamCity (3,12 КБ) |

Конфигурация сборки хранится в Git в формате Kotlin DSL.
