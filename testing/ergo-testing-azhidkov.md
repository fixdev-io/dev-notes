# Эргономичное тестирование — конспект статей А. Жидкова

Справочный конспект по статьям о тестировании с сайта [azhidkov.pro](https://azhidkov.pro)
(автор — Алексей Жидков, «Эргономичный подход»). Источник идей для тестов через внешнее
API без моков и для настройки Testcontainers.

> Сквозная идея всех статей: **тестировать через внешнее (публичное) API, на реальной
> инфраструктуре (Testcontainers / WireMock / GreenMail) вместо моков, держа скорость
> тестов высокой инфраструктурными трюками.**

## Оглавление
- [Список статей](#список-статей)
- [Выжимки «для чего / как»](#выжимки-для-чего--как)
- [Настройка Testcontainers — полная сводка](#настройка-testcontainers--полная-сводка)

---

## Список статей

| Дата | Статья | Ссылка |
|------|--------|--------|
| фев 2026 | Глобальное состояние и тестирование через внешнее API | https://azhidkov.pro/posts/26/02/global-state-and-api-testing/ |
| мар 2025 | Эксперты об интеграционном тестировании и моках | https://azhidkov.pro/posts/25/03/experts-about-it-and-mocks/ |
| июл 2024 | Как поднимать свежую фикстуру БД на 300+ таблиц за 1.5 секунды | https://azhidkov.pro/posts/24/07/project-r-test-setup/ |
| май 2024 | Тестирование Trainer Advisor: подготовка тестовых дублей | https://azhidkov.pro/posts/24/05/trainer-advisor-testing-test-setup-test-doubles/ |
| апр 2024 | Тестирование Trainer Advisor: подготовка хранилищ (фикстуры) | https://azhidkov.pro/posts/24/04/trainer-advisor-testing-test-setup-generate-fixture/ |
| апр 2024 | Тестирование Trainer Advisor: сетап test suite / SUT | https://azhidkov.pro/posts/24/04/trainer-advisor-testing-test-suite-setup/ |
| мар 2024 | Тестирование Trainer Advisor: теория | https://azhidkov.pro/posts/24/03/trainer-advisor-testing-theory/ |
| 2022 | Стратегия тестирования, которая сработает для большинства проектов | https://azhidkov.pro/posts/22/10/universal-testing-strategy/ |
| мар 2021 | Тесты, которым можно доверять | https://azhidkov.pro/posts/21/03/210321-project-l-testing/ |

Тег на сайте: [ergo-testing](https://azhidkov.pro/tags/ergo-testing/).

---

## Выжимки «для чего / как»

### Философия и стратегия

#### Тесты, которым можно доверять (2021)
- **Для чего:** показать, как тесты могут полностью заменить ручное тестирование
  (результат автора — 1 баг и 0 регрессий за 2 месяца).
- **Как:** 6 видов тестов с упором на API-тесты «конец-в-конец» (37 из 104); полный
  отказ от мок-библиотек классов; изоляция через Testcontainers + WireMock; разбиение
  на Gradle-группы `allTest` / `scenarioTest`; тесты не выделять отдельной строкой в
  оценке, начинать фичу с теста.

#### Стратегия тестирования, которая сработает для большинства проектов (2022)
- **Для чего:** максимум покрытия при минимуме усилий.
- **Как:** приоритет тестов «пользовательские → подкожные → компонентные → юнит»;
  начинать с тестов через публичный интерфейс, юнитами добивать только непокрытые пути;
  мокать внешние системы напрямую (WireMock / GreenMail), а не их обёртки; не бояться
  удалять юнит-тесты, мешающие рефакторингу.

#### Эксперты об интеграционном тестировании и моках (2025)
- **Для чего:** свод мнений классиков (Бек, Фаулер, Мартин) — почему не стоит
  злоупотреблять моками.
- **Как:** моки делают тесты хрупкими и привязывают к деталям реализации; мокать только
  архитектурные границы; для управляемых зависимостей — реальные экземпляры; писать
  простые собственные дубли; центр тяжести — интеграционные / системные тесты.

### Серия «Тестирование Trainer Advisor» (читать по порядку)

#### 1. Теория (март 2024)
- **Для чего:** что такое «показательный» тест — верно отражающий готовность продукта и
  ловящий регрессии без ложных срабатываний.
- **Как:** конфигурация близко к боевой, минимум моков, взаимодействие только через
  публичное API; 11 типов вспомогательного кода (генераторы, Object Mother, Page Object,
  Assertions, API-клиенты); именование `...Test` + group-by-SUT, метод = требование к
  поведению, Given/When/Then; цель — 100% HTTP-эндпоинтов без моков.

#### 2. Сетап test suite / SUT (апрель 2024)
- **Для чего:** быстро и воспроизводимо поднимать сложную инфраструктуру (бюджет — 10 сек).
- **Как:** ленивые Testcontainers + tmpfs (Postgres почти in-memory); fallback — сначала
  подключиться к уже запущенным контейнерам через Docker Compose, иначе поднять новые;
  Spring-контекст один раз на весь набор; переопределить sensitive-бины (BCrypt → Noop);
  параметры через `TestPropertyValues` / `ApplicationContextInitializer`.

#### 3. Подготовка хранилищ / фикстуры (апрель 2024)
- **Для чего:** организовать подготовку тестовых данных без замедления тестов.
- **Как:** SQL-сброс состояния в `@BeforeEach` + одноразовая общая фикстура; Object Mother
  со случайными дефолтами (минимальные vs полные объекты); три вида ID — захардкоженные
  (частые), внедрённые (генерим через Background), фейковые (для негативных / юнит);
  вставку делегировать продовому коду через Background-ы.

#### 4. Подготовка тестовых дублей (май 2024)
- **Для чего:** настраивать дубли экономно, не отклоняясь от боевой конфигурации.
- **Как:** контроллеры-дубли в исходниках тестов для проверки ошибок Spring; регистрация
  бинов руками через `GenericBeanDefinition` вместо `@MockBean` (чтобы не пересоздавать
  контекст); SMTP → GreenMail; внешние HTTP → WireMock с хелперами на эндпоинт; брокеры
  (RabbitMQ / Kafka / MQTT) → собственные слушатели с таймаутами.

### Производительность и подводные камни

#### Как поднимать фикстуру БД на 300+ таблиц за 1.5 сек (июль 2024)
- **Для чего:** убрать тормоз TDD — инициализацию большой схемы (было ~25 сек).
- **Как:** переиспользование контейнеров; tmpfs (Linux); Template Database — снимок БД со
  старыми миграциями, который быстро копируется; применять только новые миграции текущего
  года. Итог: ~1.5 сек на схему, 4–5 сек на тест.

#### Глобальное состояние и тестирование через внешнее API (фев 2026)
- **Для чего:** предупреждение — зелёные интеграционные тесты не гарантируют отсутствие
  багов.
- **Как:** разбор инцидента — 14 интеграционных тестов `patch()` зелёные, но юнит ловит
  `IllegalAccessException` (Spring Data JDBC глобально ставит `constructor.isAccessible =
  true`); глобальное изменяемое состояние = временная связанность и потеря локальности
  рассуждений; критичный код нужно добивать юнит-тестами — фокус на API-тестах верен, но
  нужен баланс.

---

## Настройка Testcontainers — полная сводка

Сведено из статей «Сетап test suite / SUT» (апр 2024) и «Фикстура БД за 1.5 сек» (июл 2024).

### Контейнеры в проекте
```kotlin
PostgreSQLContainer("postgres:15.2")
MinIOContainer("minio/minio")
RabbitMQContainer("rabbitmq:3-management-alpine")
KafkaContainer(DockerImageName.parse("confluentinc/cp-kafka:6.2.1"))
HiveMQContainer(DockerImageName.parse("hivemq/hivemq-ce:latest"))
// HTTP-интеграции — не контейнер, а @WireMockTest(httpPort = 8081)
```

### 1. Ленивая инициализация (`by lazy`)
Контейнеры и зависимые ресурсы поднимаются при первом обращении, а не на старте JVM:
```kotlin
val pgContainer: PostgreSQLContainer<*> by lazy { /* ... */ }
val jdbcUrl: String by lazy { /* проверка предзапущенных + запуск */ }
val testDataSource by lazy { HikariDataSource(config) }
```

### 2. Reuse — один контейнер на все ран'ы
Экономит 2+ сек на тест:
```kotlin
.withReuse(true)
// или через JDBC URL:
// jdbc:tc:postgresql:16.3:///db?TC_REUSABLE=true&TC_TMPFS=/var:rw
```

### 3. tmpfs (RAM-диск) — Postgres почти in-memory
```kotlin
.withTmpFs(mapOf("/var" to "rw"))
.withEnv("PGDATA", "/var/lib/postgresql/data-not-mounted")
```
⚠️ Работает только на Linux. На macOS / Windows — вручную поднимать RAM-диск.

### 4. Fallback на предзапущенную инфраструктуру
Сначала пробуем подключиться к контейнерам из Docker Compose, иначе поднимаем через
Testcontainers:
```kotlin
try {
    val con = DriverManager.getConnection(PROVIDED_DB_URL, DB_USER, DB_PASSWORD)
    // пересоздать БД, вернуть PROVIDED_DB_URL
} catch (e: SQLException) {
    pgContainer.jdbcUrl // поднять контейнер
}
```
Compose для разработки:
```
docker compose -f deploy/.../docker-compose-infra-tests.yml up --detach
# тома qg-pg-tests / qg-minio-tests с tmpfs
```

### 5. Быстрая БД на 300+ таблиц: Template Database
Дамп со старыми миграциями кладётся в контейнер, на каждый тест БД создаётся копированием
шаблона (не раскаткой схемы):
```kotlin
.withCopyFileToContainer(
    MountableFile.forClasspathResource("db/...-db-dump.sql"),
    "/docker-entrypoint-initdb.d/init.sql"
)
```
```sql
DROP DATABASE IF EXISTS project_u;
CREATE DATABASE project_u TEMPLATE project_u_template;
```
Плюс применять только миграции текущего года (не весь changelog).

**Результат:** раскатка схемы 25 сек → ~1.5 сек на свежую БД (контейнер ~0.5 + копия из
шаблона ~0.2 + миграции ~0.7), полный тест 4–5 сек.

### 6. Spring-контекст — один раз на весь набор
```kotlin
val context: ConfigurableApplicationContext by lazy {
    SpringApplicationBuilder(TestsConfig::class.java).profiles("test").build().run()
}
```
Базовый класс `QYogaAppBaseTest` внедряет бины и в `@BeforeEach` зовёт `setupDb()`.

### 7. Проброс параметров подключения
**ApplicationContextInitializer** (порты контейнеров → properties):
```kotlin
class TestContainerMqContextInitializer : ApplicationContextInitializer<ConfigurableApplicationContext> {
    override fun initialize(ctx: ConfigurableApplicationContext) {
        ctx.environment.propertySources.addFirst(
            MapPropertySource("rabbit test props",
                mapOf("spring.rabbitmq.port" to rabbitMqContainer.getMappedPort(5672)))
        )
    }
}
// @ContextConfiguration(initializers = [TestContainerMqContextInitializer::class])
```
**TestPropertyValues** (утилита-расширение):
```kotlin
fun ConfigurableApplicationContext.overrideProperties(vararg properties: Pair<String, String>) {
    TestPropertyValues.of(properties.toMap()).applyTo(this)
}
```

### 8. Очистка состояния перед каждым тестом
- **Postgres** — пересоздание БД в `setupDb()`
- **MinIO** — `dropBuckets(client)`
- **Kafka** — `AdminClient.deleteTopics()` в инициализаторе

### 9. Точечные настройки
- **Postgres:** `.withInitScript("db/...-db-init.sql")`, переключение на целевую БД после
  создания
- **RabbitMQ:** `.withEnv(...)` (user / vhost `eventbus`), порт через `getMappedPort(5672)`
- **Kafka:** `KafkaTestConfig` с `@EnableKafka`, слушатель-бин `TestKafkaListener` с
  `@KafkaListener`

---

### Связка приоритетов автора
- **reuse + tmpfs + template DB** → скорость;
- **lazy + fallback на Compose** → удобство локальной разработки;
- **один Spring-контекст + очистка в `@BeforeEach`** → изоляция без пересоздания контекста.
