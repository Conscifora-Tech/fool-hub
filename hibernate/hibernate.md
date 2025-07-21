---
layout: default
title: Hibernate
nav_order: 3
has_children: true
---

# Вопросы по Hibernate

[Hibernate](./hibernate/01-essential-questions-hibernate.md)

#### Что такое JPA? Что такое Hibernate ? [X]

- JPA (Java Persistence API) — это спецификация Java для работы с реляционными базами данных, которая позволяет работать с базами данных с помощью объектно-ориентированного подхода. JPA описывает стандартные интерфейсы и аннотации для создания и управления персистентными объектами. JPA не является реализацией, а лишь спецификацией, и требует реализации, такой как Hibernate.
- Hibernate — это фреймворк, который реализует спецификацию JPA и предоставляет дополнительные возможности для работы с базой данных, такие как кеширование, расширенные функции запросов и оптимизация производительности. Hibernate — это одна из самых популярных реализаций JPA.

#### Что такое JDBC ? [X]

JDBC (Java Database Connectivity) — это низкоуровневая технология для работы с базами данных в Java. Через JDBC программисты пишут SQL-запросы вручную и управляют соединениями, транзакциями и результатами запросов.
#### Что такое Hibernate ? [X]

Hibernate — это высокоуровневая библиотека, которая управляет персистентностью объектов Java и их маппингом в реляционные базы данных. Hibernate автоматически генерирует SQL-запросы, упрощая работу с базой данных и позволяя фокусироваться на бизнес-логике.

#### JDBC vs Hibernate ? [X]

Преимущества JDBC:
- Полный контроль над SQL-запросами и производительностью.
- Подходит для простых случаев без необходимости в сложной логике работы с объектами.
    
Недостатки JDBC:
- Требуется много кода для работы с результатами запросов и объектами.
- Нет автоматической маппинга между объектами Java и записями в базе данных.

Преимущества Hibernate:
- Автоматический маппинг объектов в записи базы данных.
- Поддержка различных стратегий кеширования, ленивой загрузки и других оптимизаций.
- Упрощение работы с транзакциями и запросами.

Недостатки Hibernate:
- Менее гибок в плане производительности, если требуется полный контроль над SQL-запросами.

#### Какие требования к Entity [X]

[Требования Entity](../../../_inforage/Hibernate/Требования%20Entity.md)
#### Какие есть состояния Entity [X]

[Состояние entity](../../../_inforage/Hibernate/Состояние%20entity.md)

#### Какие типы отношений вы знаете ? [X]

1. @OneToOne (один к одному)
    - Пример: User ↔ Passport (у одного пользователя один паспорт и наоборот).
2. @OneToMany (один ко многим)
    - Пример: Department ↔ Employee (в одном отделе много сотрудников).
3. @ManyToOne (многие к одному)
    - Обратная сторона @OneToMany. Пример: Employee ↔ Department (многие сотрудники работают в одном отделе).
4. @ManyToMany (многие ко многим)
    - Пример: Student ↔ Course (студент может записаться на много курсов, и на одном курсе много студентов).

#### В чем разница между однонаправленными и двунаправленными отношениями ? [X]

| Характеристика | Однонаправленное (Unidirectional)                    | Двунаправленное (Bidirectional)                            |
| -------------- | ---------------------------------------------------- | ---------------------------------------------------------- |
| Навигация      | Доступ только с одной стороны.                       | Доступ с обеих сторон.                                     |
| Аннотации      | Только на одной сущности.                            | На обеих сущностях (+ `mappedBy`).                         |
| Пример         | `User` → `Address` (но `Address` не знает о `User`). | `User` ↔ `Address` (обе сущности ссылаются друг на друга). |
| Плюсы          | Проще в реализации.                                  | Удобнее для запросов (можно идти от любой стороны).        |
| Минусы         | Ограниченная гибкость.                               | Требует синхронизации (например, при `cascade`).           |
Пример двунаправленного `@OneToMany`:

```java
@Entity
public class Department {
    @Id private Long id;

    @OneToMany(mappedBy = "department")  // "department" — поле в Employee
    private List<Employee> employees;
}

@Entity
public class Employee {
    @Id private Long id;

    @ManyToOne
    @JoinColumn(name = "department_id")
    private Department department;  // Владелец отношения (содержит внешний ключ)
}
```

#### Как лучше всего сделать отношение @OneToMany ? [X]

Рекомендации для `@OneToMany`:

1. Используйте `List` вместо `Set` (если порядок важен).
2. Добавьте `@JoinColumn` (если не хотите промежуточную таблицу):

```java
@OneToMany
@JoinColumn(name = "department_id")  // Создаст столбец в таблице Employee
private List<Employee> employees;
```
    
3. Или используйте `mappedBy` в двунаправленной связи.

```java
@ManyToOne
@JoinColumn(name = "department_id")
private Department department; 
```

4. Избегайте `EAGER` (лучше `LAZY` + `JOIN FETCH` в запросах).
5. Для производительности можно:
    - Использовать `@BatchSize` для ленивой загрузки.
    - Добавить `@OrderBy` для сортировки.

#### В чем разница между eager и lazy ? [X]

| Характеристика | `FetchType.EAGER`                                    | `FetchType.LAZY`                                                                 |
| -------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------- |
| Загрузка       | Данные загружаются сразу с сущностью.                | Данные загружаются только при обращении.                                         |
| Использование  | По умолчанию для `@ManyToOne`, `@OneToOne`.          | По умолчанию для `@OneToMany`, `@ManyToMany`.                                    |
| Плюсы          | Удобно, если данные всегда нужны.                    | Экономит память и ускоряет загрузку.                                             |
| Минусы         | Может вызывать N+1 проблему.                         | Может привести к `LazyInitializationException` (если обращаться вне транзакции). |
| Рекомендация   | Почти всегда лучше `LAZY` + `JOIN FETCH` в запросах. | Используйте `LAZY` и явные запросы с `JOIN FETCH`.                               |

#### Какой дефолтный fetchType в Hibernate ? [X]

- Для @OneToMany и @ManyToMany: LAZY.
- Для @ManyToOne и @OneToOne: EAGER.

#### Что лучше set или list указывать в ассоциации Hibernate [X]

Выбор между Set и List для указания в ассоциации зависит от конкретных требований и ситуации.  **Для ассоциаций ManyToMany обычно предпочтительнее Set**. Он не содержит дубликатов и генерирует более эффективные SQL-запросы. **List** **может быть более эффективным** **для ассоциаций OneToMany**, так как не требует дополнительных проверок на дублирование данных, если список может содержать их. Также стоит учитывать, что тип данных влияет на то, как Hibernate управляет ассоциацией в базе данных. Например, для ассоциаций ManyToMany не рекомендуется использовать List, так как при этом Hibernate неэффективно удаляет связанные объекты.

#### Есть ли разница в том использовать в качестве коллекции Set или List для отношений ? [X]

| Критерий                     | `List`                                                       | `Set`                                                      |
| ---------------------------- | ------------------------------------------------------------ | ---------------------------------------------------------- |
| Дубликаты                    | Разрешены.                                                   | Запрещены (уникальность по `equals/hashCode`).             |
| Порядок                      | Сохраняет порядок вставки (если не использовать `@OrderBy`). | Не гарантирует порядок (если не `LinkedHashSet`).          |
| Производительность           | Медленнее при проверке дубликатов (`contains()` — O(n)).     | Быстрее (`contains()` — O(1) для `HashSet`).               |
| Использование в `@OneToMany` | Требует `@JoinColumn` или `@OrderColumn`.                    | Часто используется с `mappedBy` (лучше для `@ManyToMany`). |
| Ленивая загрузка             | Может загружать элементы по индексу частично.                | Всегда загружает весь `Set` сразу.                         |

#### Что такое механизм dirty checking ? [X]

Dirty Checking — это автоматическое отслеживание изменений в сущностях Hibernate и генерация SQL-запросов для обновления только изменившихся полей.

1. При загрузке сущности (например, через `session.get()` или `entityManager.find()`) Hibernate сохраняет её "снимок" (snapshot) в кеше первого уровня (Persistence Context).
2. Перед коммитом транзакции Hibernate сравнивает текущее состояние сущности с этим снимком.
3. Если есть изменения — автоматически генерируется SQL `UPDATE` только для изменённых полей.

```java
User user = session.get(User.class, 1L);  // Загружаем и сохраняем снимок
user.setName("New Name");               // Меняем поле → Dirty Checking обнаружит это
transaction.commit();                   // Автоматически выполнит UPDATE users SET name = ? WHERE id = 1
```

#### Как запретить изменения dirty checking ? [X]

```java
// 1 updatable = false
@Entity
public class User {
    @Column(updatable = false)  // Это поле нельзя изменить через Dirty Checking
    private String registrationDate;
}

// 2 evict()
User user = session.get(User.class, 1L);
user.setName("New Name");
session.evict(user);  // Удаляем из контекста → изменения не сохранятся
transaction.commit(); // Никакого UPDATE не будет
```

#### Что такое connection pool и зачем нужен ? [X]

Connection Pool — это пул заранее созданных подключений к БД, которые переиспользуются.

- Установка нового подключения к БД — дорогая операция (TCP-рукопожатие, аутентификация).
- Пул избегает создания/закрытия соединений для каждого запроса.

Как работает:
1. При старте приложения создается N подключений.
2. Когда приложение запрашивает соединение — берется из пула.
3. После использования — возвращается в пул (а не закрывается).

#### Как лучше всего сделать equals и hashCode в Hibernate ? [X]

1. Не использовать `id` в `equals/hashCode`, если он `@GeneratedValue` (до сохранения `id == null`).
2. Использовать неизменямое бизнес-поле (например, `email` для `User`).
3. Синхронизация с БД: Методы должны давать одинаковый результат до/после сохранения.

#### Какие вы знаете стратегии генерации ID, предоставляемые JPA ? [X]

```java
---- 1
@GeneratedValue(strategy = GenerationType.IDENTITY)

---- 2
@GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "user_seq")
@SequenceGenerator(name = "user_seq", sequenceName = "user_sequence", allocationSize = 1)

---- 3
@GeneratedValue(strategy = GenerationType.TABLE, generator = "user_table")
@TableGenerator(name = "user_table", table = "id_generator", pkColumnName = "gen_name", valueColumnName = "gen_val", allocationSize = 1)

---- 4
@GeneratedValue(strategy = GenerationType.AUTO)

---- 5 since Hiber 5.4+
@GeneratedValue(strategy = GenerationType.UUID)
```

#### Стратегия генерации по умолчанию?

- @GeneratedValue(strategy = GenerationType.AUTO)

#### Как наиболее эффективно реализовать генерацию Id?

#### Почему нельзя создать final класс Entity ? [X]

Если у вас есть `final` сущность (entity) в JPA, вы не сможете использовать такие функции, как наследование или проксирование, которые часто требуются для различных оптимизаций JPA, таких как ленивую загрузку.

- JPA зависит от возможности создавать прокси (особенно для ленивой загрузки) и подклассы. Поставщик JPA (например, Hibernate) часто создает прокси-подкласс сущности для выполнения определенных операций, таких как ленивое подключение ассоциаций.
- Спецификация JPA предполагает, что сущности могут быть подклассифицированы или динамически изменены поставщиком постоянства (persistence provider). Если класс помечен как `final`, это ограничивает гибкость. Кроме того, поставщики постоянства часто используют рефлексию для проверки и манипуляции с сущностями. Если класс `final`, некоторые операции, основанные на рефлексии, могут быть ограничены или не работать как ожидалось, особенно в случаях, связанных с наследованием или определенными механизмами конфигурации, которые должны быть расширяемыми.
- Поставщики JPA, такие как Hibernate, используют улучшение байткода (особенно во время выполнения) для оптимизации и изменения классов сущностей. Если класс сущности помечен как `final`, это предотвращает подобное улучшение, так как ограничивает возможность изменения поведения класса или добавления функциональности динамически.

#### Что такое JPQL/HQL ? [X]

Hibernate Query Language (HQL) и Java Persistence Query Language (JPQL) - оба являются объектно-ориентированными языками запросов, схожими по природе с SQL. JPQL - это подмножество HQL. JPQL-запрос всегда является допустимым HQL- запросом, однако обратное неверно.

- JPQL — это язык запросов, который является частью спецификации JPA. Он используется для создания запросов к объектам Java.
- HQL — это аналогичный язык запросов в Hibernate, но с некоторыми особенностями, ориентированными на работу с Hibernate.

```sql
SELECT b FROM Book b WHERE b.title = :title
```

#### Что такое Criteria API ? [X]

Criteria API — [это другой способ работы с запросами в JPA и Hibernate](https://telegra.ph/36CHto-takoe-Criteria-API-i-dlya-chego-on-ispolzuetsya-01-29), который основан на Java-объектах и типизированных запросах, а не на строках запросов. Criteria API позволяет создавать запросы программным путем, без использования строковых выражений, что помогает избежать ошибок при компиляции запросов и улучшает рефакторинг кода.

```java
CriteriaBuilder cb = entityManager.getCriteriaBuilder();
CriteriaQuery<Book> cq = cb.createQuery(Book.class);
Root<Book> book = cq.from(Book.class);
cq.select(book).where(cb.equal(book.get("title"), title));
TypedQuery<Book> query = entityManager.createQuery(cq);
```

#### JPQL/HQL vs Criteria API ? [X]

- JPQL/HQL — строковые запросы, которые читаются и пишутся, как SQL.
- Criteria API — позволяет строить запросы программно, что помогает избежать ошибок синтаксиса и улучшает автодополнение в IDE.


#### Как перехватить изменения в Entity ? [X]

Для перехвата изменений в сущности в JPA/Hibernate можно использовать Entity Listeners и @PrePersist, @PostPersist, @PreUpdate, @PostUpdate аннотации.

Entity Listeners — это классы, которые содержат методы, которые перехватывают события жизненного цикла сущности (например, сохранение, обновление, удаление).


```java
@Entity
@EntityListeners(MyEntityListener.class)
public class MyEntity {
    // поля и методы
}

public class MyEntityListener {
    @PrePersist
    public void prePersist(MyEntity entity) {
        // действия до сохранения сущности
    }

    @PostPersist
    public void postPersist(MyEntity entity) {
        // действия после сохранения сущности
    }
}

```

Аннотации жизненного цикла: `@PrePersist`, `@PostPersist`, `@PreUpdate`, `@PostUpdate`, `@PreRemove`, `@PostRemove` могут быть использованы для выполнения операций до или после конкретных изменений сущности (например, перед сохранением или после обновления).

```java
@Entity
public class Book {
    @Id
    private Long id;
    
    @PrePersist
    public void onPrePersist() {
        System.out.println("Entity is about to be persisted.");
    }
}
```

#### Что такое Hibernate envers ? [X]

Hibernate Envers — это компонент Hibernate, который позволяет отслеживать изменения сущностей с течением времени и сохранять историю изменений. Это помогает организовать аудит изменений в приложениях, где важно знать, кто и когда изменил данные.

Основные возможности Hibernate Envers:
- Автоматическое отслеживание изменений в сущностях (сохранение истории изменений).
- Поддержка создания версий сущностей.
- Возможность получения предыдущих состояний сущностей.

```java
@Entity
@Audited  // Включает аудит изменений для этой сущности
public class Book {
    @Id
    private Long id;
    private String title;
    private String author;
}
```

После того как вы добавите аннотацию `@Audited` и сделаете несколько изменений в сущности (например, сохраните, обновите или удалите объект), Hibernate Envers будет автоматически записывать изменения в таблицу аудита.

| REVISION | REVISION_TYPE | ID  | TITLE     | AUTHOR     |
| -------- | ------------- | --- | --------- | ---------- |
| 1        | ADD           | 1   | "Book A"  | "Author 1" |
| 2        | MOD           | 1   | "Book A+" | "Author 1" |
| 3        | ADD           | 2   | "Book B"  | "Author 2" |
- REVISION: это идентификатор ревизии, уникальный для каждой операции изменения.
- REVISION_TYPE: тип операции — `ADD` (добавление), `MOD` (изменение), `DEL` (удаление).
- ID, TITLE, AUTHOR: это значения полей сущности на момент изменения.

[Entity auditing with Hibernate Envers](https://golb.hplar.ch/2019/08/envers.html)
#### Какие основные преимущества использования JPA по сравнению с JDBC ? [X]

- JPA предоставляет абстракцию над базой данных, скрывая детали реализации SQL-запросов, соединений и транзакций. С помощью JPA можно работать с объектами Java (сущностями) вместо того, чтобы напрямую управлять строками SQL-запросов.
- JDBC требует явного написания SQL-запросов для выполнения операций с базой данных. Это увеличивает количество кода и делает его сложным для обслуживания.

#### Какая связь JPA с Hibernate?

- JPA - спецификация, Hibernate - реализация, которая строиться на спецификаци
#### Что появилось раньше JPA или Hibernate

- Hibernate, потом JPA, после чего Hibernate зарефакторился под спецификацию

#### Какие виды кэша есть в Hibernate и как их использовать [X]

- Первый уровень (Session Cache)
	- Это кэш, связанный с текущей сессией. Он используется для хранения сущностей, загруженных в рамках одной сессии.
- Второй уровень (Second-level Cache)
	- Это кэш, который работает на уровне фабрики сессий, виден всем сессиям.
	- hibernate.cache.use_second_level_cache=true
	- нужен сторонний провайдер (ex. ehcache, Infinispan)
- Кэш запросов (Query Cache)
	- Этот кэш используется для хранения результатов запросов, чтобы избежать повторных выполнений тех же запросов в БД.
	- `hibernate.cache.use_query_cache=true`.
	
- https://www.baeldung.com/hibernate-second-level-cache
- [Как работать с кэшем 2 уровня?](https://telegra.ph/34-Kak-rabotat-s-kehshem-2-urovnya-01-29)

#### Стратегии кэширования кэша 2 уровня [X]

- _READ_ONLY_: Used only for entities that never change (an exception is thrown if an attempt to update such an entity is made). It’s very simple and performative. It’s suitable for static reference data that doesn’t change.
- _NONSTRICT_READ_WRITE_: Cache is updated after the transaction that changed the affected data has been committed. Thus, strong consistency isn’t guaranteed, and there’s a small time window in which stale data may be obtained from the cache. This kind of strategy is suitable for use cases that can tolerate eventual consistency.
- _READ_WRITE_: This strategy guarantees strong consistency, which it achieves by using ‘soft’ locks. When a cached entity is updated, a soft lock is stored in the cache for that entity as well, which is released after the transaction is committed. All concurrent transactions that access soft-locked entries will fetch the corresponding data directly from the database.
- _TRANSACTIONAL_: Cache changes are done in distributed XA transactions. A change in a cached entity is either committed or rolled back in both the database and cache in the same XA transaction.

```java
@Entity
@Cacheable
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)  // Стратегия кэширования
public class Product {
    @Id
    private Long id;
    // ...
}
```

```java
@Entity
public class Order {
    @Id
    private Long id;

    @OneToMany
    @Cache(usage = CacheConcurrencyStrategy.READ_WRITE) // для коллекции
    private List<OrderItem> items;
}
```

#### Для чего нужна аннотация @Access? [X]

Hibernate использует два способа доступа к данным сущности:
1. Field access – аннотации (`@Id`, `@Column` и др.) ставятся над полями, Hibernate работает с ними напрямую.
2. Property access – аннотации ставятся над геттерами, Hibernate использует геттеры/сеттеры для доступа к полям.

По умолчанию тип доступа определяется тем, где стоит `@Id`:
- Над полем → `AccessType.FIELD`.
- Над геттером → `AccessType.PROPERTY`.

Зачем нужна `@Access`?
- Чтобы явно указать тип доступа (`FIELD` или `PROPERTY`) для сущности или отдельных полей.
- Позволяет смешивать оба типа в одной иерархии классов (например, у родителя `FIELD`, а у наследника `PROPERTY`).

#### Для чего нужна аннотация @Cacheable ? [X]

@Cacheable  -  аннотация  JPA,  используется  для  указания  того,  должна  ли сущность храниться в кэше второго уровня, в случае, если в файле persistence.xml (или в  свойстве  javax.persistence.sharedCache.mode  конфигурационного  файла)  для элемента shared-cache-mode установлено одно из значений:

- ENABLE_SELECTIVE: только сущности с аннотацией @Cacheable (равносильно значению  по  умолчанию  @Cacheable(value=true))  будут  сохраняться  в  кэше второго уровня.
- DISABLE_SELECTIVE: все сущности будут сохраняться в кэше второго уровня, за  исключением  сущностей,  помеченных  аннотацией  @Cacheable(value=false) как некэшируемые.
- ALL: сущности всегда кэшируются, даже если они помечены как некэшируемые.
- NONE: ни одна сущность не кэшируется, даже если помечена как кэшируемая. При данной опции имеет смысл вообще отключить кэш второго уровня.
- UNSPECIFIED: применяются значения по умолчанию для кэша второго уровня, определенные Hibernate. Это эквивалентно тому, что вообще не используется shared-cache-mode,  так  как  Hibernate  не  включает  кэш  второго  уровня,  если используется режим UNSPECIFIED.

Аннотация  @Cacheable  размещается  над  классом  сущности.  Её  действие распространяется на эту сущность и её наследников, если они не определили другое поведение.

```yml
spring:
  jpa:
    properties:
      hibernate:
        cache:
          use_second_level_cache: true
          region.factory_class: org.hibernate.cache.jcache.JCacheRegionFactory
      javax.persistence.sharedCache.mode: ENABLE_SELECTIVE
```

#### По какому значению кэшируются сущности по первому уровня кэша?

- Хибернейт кэширует по id, и кладет в мапу
#### Какие варианты настройки есть для второго уровня кэша ? [X]

- по дефолту включён, но т.к. нету провайдера используется `NoCachingRegionFactory` т.е. обращения к кэшу игнорятся.
- для использования нужно подрубить `hibernate-jcache` + провайдер кэша, например `ehcache`, и добавить соответствующие проперти в `application.yaml`
- hibernate игнорирует аннотацию `@Cacheable`, совсем. Он смотрит на @Cached
- перед загрузкой Entity генерируется `LoadEevent`, `DefaultLoadEventListener` перехватывает и хэндлит его:
    - Если искомое есть в кэше сесси и оно консистентно и не удалено, то берём оттуда;
    - Если искомое есть в кэше второго уровня, то берём из второго кэша.
    - Иначе делаем запрос в базку данных.

- Выбор провайдера кэширования
    - Ehcache (устаревший)
    - Infinispan
    - Hazelcast
    - Redis (через Redisson или другие адаптеры)
    - Caffeine
    - JCache (JSR-107) совместимые реализации

- Конфигурация в [persistence.xml/hibernate.cfg.xml]

```xml
<property name="hibernate.cache.use_second_level_cache">true</property>
<property name="hibernate.cache.region.factory_class">org.hibernate.cache.jcache.JCacheRegionFactory</property>
```

- Конфигурация в properties

```properties
hibernate.cache.region_prefix=myapp
hibernate.cache.infinispan.product.config=product-cache.xml
hibernate.cache.use_query_cache=true
spring.jpa.properties.hibernate.cache.use_second_level_cache=true
spring.jpa.properties.hibernate.cache.region.factory_class=org.hibernate.cache.jcache.JCacheRegionFactory
hibernate.generate_statistics=true
hibernate.cache.region.factory_class=org.hibernate.cache.infinispan.InfinispanRegionFactory
hibernate.cache.use_structured_entries=true
```

- Аннотации для сущностей

```java
@Entity
@Cacheable
@Cache(usage = CacheConcurrencyStrategy.READ_WRITE)
public class Product { ... }
```

- Стратегии кэширования
    - READ_ONLY (только для неизменяемых данных)
    - READ_WRITE (чтение+запись с блокировками)
    - NONSTRICT_READ_WRITE (без строгих блокировок)
    - TRANSACTIONAL (для JTA-транзакций)

#### Как с помощью Hibernate делать валидацию сущностей ? [X]

- Использовать JSR-380 (Bean Validation) – аннотации @NotNull, @Size, @Email и др.
- Аннотировать поля сущностей – например, @Column(nullable = false) + @NotNull.
- Ручная валидация через Validator – ValidatorFactory и Validator из javax.validation.
- Кастомные валидаторы – создание своих аннотаций (например, @ValidPhone).
- Группы валидации – @Validated(Group.class) для разных сценариев.
- Валидация перед сохранением – через PrePersist, PreUpdate (JPA-колбэки).
- Исключения при невалидности – ловить ConstraintViolationException.
- Hibernate Validator – расширение Bean Validation с доп. аннотациями.
- Проверка в сервисном слое – явный вызов валидации перед save().
- Валидация в DTO – если сущности отделены от API.
- Кастомные ConstraintValidator – логика сложных проверок.
- Валидация коллекций – @Valid для элементов списка.
- Кросс-полевая валидация – проверка нескольких полей (например, даты начала и конца).
- Валидация через Hibernate Events – PreInsertEvent, PreUpdateEvent.
- Интеграция с GraphQL – валидация входных данных запросов.
- Ошибки в JSON – настройка MessageInterpolator для понятных сообщений.
#### Какие есть стратегии наследования ? [X]

- [Hibernate наследование](../../../_inforage/Hibernate/Hibernate%20наследование.md)
##### Single Table
- Если не использовать никаких доп. аннотаций, будет использоваться стратегия `InheritanceType.SINGLE_TABLE`. Нужно унаследовать нужные энтити от базовой.
- `InheritanceType.SINGLE_TABLE` создаст таблицу в которой будут колонки для всех полей, всех классов иерархии + колонка дискриминатора(по дефолту с именем _DTYPE_, строкового типа и хранящая имя энтити).
- `@DiscriminatorColumn` настраивает колонку дискриминатора, по дефолту будет `DTYPE`.
- `@DiscriminatorValue` настраивает значение, по которому будут различаться Энтити в таблице, по дефолту будет имя класса.
##### Table per Classes
- Нужно использовать `@Inheritance`, чтобы поменять стратегию наследования.
- На каждый класс иерархии будет своя таблица. Каждая таблица будет содержать аттрибуты базовой(-ых) сущности(-ей) + аттрибуты самой сущности.
- Не нужна колонка дискриминатора
- Если базовая Энтити абстарктный класс, то ему не нужна будет доп таблица для хранения записей.
##### Joined
- Нужно использовать `@Inheritance`, чтобы поменять стратегию наследования.
- На каждый класс иерархии будет своя таблица. Общие аттрибуты будут в таблице базовой сущности. Аттрибуты дочерних сущностей в своих собственных.
- Колонка дискриминатора будет находится в базовой таблице.	- При поиске по базовому классу используется `LEFT JOIN`, При поиске бо расширенному классу используется `INNER JOIN`

#### Расскажите что такое FetchType?

**`FetchType`** — это параметр, который управляет стратегией загрузки данных в JPA

#### Какие основные причины возникновения LazyInitializationException ? [X]

1. Обращение к ленивой коллекции или прокси-объекту после закрытия сессии Hibernate
2. Попытка загрузить связанные сущности с FetchType.LAZY вне транзакционного контекста
3. Использование отключенных объектов (detached entities) без повторного присоединения
4. Сериализация/десериализация сущности с ленивыми полями без их предварительной инициализации
5. Доступ к ленивым полям после завершения метода @Transactional в Spring
6. Использование ленивых коллекций в JSP/Thymeleaf шаблонах без открытой сессии
7. Неправильная настройка Open Session in View (OSIV) в веб-приложении
8. Попытка использовать ленивую загрузку в потоке, отличном от создавшего сессию
9. Явное закрытие EntityManager/Session до обращения к ленивым полям
10. Использование DTO/проекций без предварительной инициализации нужных связей
11. Ошибки в кэшировании (второй уровень кэша не содержит инициализированных данных)
12. Неправильная обработка ленивых полей в REST-контроллерах (после маппинга в JSON)
13. Использование entityManager.clear() без последующей повторной загрузки сущности
14. Проблемы с контекстом безопасности (например, асинхронные вызовы в Spring Security)
15. Неправильная настройка fetch-стратегии в маппинге сущностей
#### Как решается LazyInitializationException ? [X]

1. Открытие сессии Hibernate или транзакции при обращении к ленивым полям
2. Использование JOIN FETCH в запросах для предварительной загрузки связей
3. Применение EntityGraph для управления загрузкой ассоциаций
4. Включение режима Open Session in View (OSIV) для веб-приложений
5. Принудительная инициализация коллекций через Hibernate.initialize()
6. Использование FetchType.EAGER для критически важных ассоциаций
7. Предварительная загрузка данных в сервисном слое перед возвратом сущностей
8. Использование DTO вместо сущностей с копированием нужных полей
9. Настройка второго уровня кэша для ленивых ассоциаций
10. Применение @Transactional в Spring для методов, работающих с ленивыми полями
11. Использование FetchMode.SELECT с @BatchSize для пакетной загрузки
12. Реализация интерцепоров для автоматической инициализации перед сериализацией
13. Использование проекций JPA (interface-based) вместо полных сущностей
14. Настройка фильтров в веб-приложениях для управления жизненным циклом сессии
15. Применение паттерна Unit of Work для контроля времени жизни сессии
16. Использование Hibernate.enableFetchProfile() для динамического управления загрузкой
17. Замена ленивых коллекций на запросы с явным указанием нужных данных
18. Использование EntityManager.merge() для повторного присоединения отключенных сущностей
19. Реализация кастомных методов в репозиториях для загрузки сущностей со связями

[Lazy-load в Hibernate](../../../_inforage/Hibernate/Lazy-load%20в%20Hibernate.md)

#### Как возникает N+1 [X]

- Сначала загружается основная сущность (например, родительская сущность). Для каждой родительской сущности выполняется отдельный запрос для загрузки связанных сущностей (например, дочерних).
- Например, если у вас есть сущности `Order` и `OrderItem`, то для каждого `Order` может быть выполнен отдельный запрос для загрузки `OrderItem`, что приведет к большому числу запросов, если заказов много.
- Другими словами: когда у нас есть список хрени, и мы в цикле по этому списку начинаем теребонькать другие ленивые связи. Получается что на каждую запись из списка, генерится ещё +1 запрос в базу;

#### Как решать проблему N+1 [X]

- JOIN FETCH в HQL – явное указание в запросе.
- EntityGraph – аннотации для жадной загрузки.
- @Fetch(FetchMode.SUBSELECT) – подзапросы для коллекций.
- @BatchSize – пакетная загрузка ленивых коллекций.
- Criteria API с Fetch – типобезопасный аналог JOIN FETCH.
- NamedEntityGraph – предопределённые графы загрузки.
- DTO-проекции – загрузка только нужных полей.
- Hibernate.initialize() – принудительная инициализация прокси.
- FetchProfile – динамическое управление загрузкой (устаревший аналог entity graph).
- Кеш второго уровня – для повторяющихся запросов.
- Оптимизация маппинга – пересмотр FetchType.LAZY/ EAGER.
- Spring Data Projections – интерфейсные проекции.
- Ручной кеш – сохранение данных в контексте приложения.

[Проблема N+1. Решения](../../../_inforage/Hibernate/Проблема%20N+1.%20Решения.md)
[Расскажите про проблему N+1 Select и путях ее решения.](https://telegra.ph/37-Rasskazhite-pro-problemu-N1-Select-i-putyah-ee-resheniya-01-29)
#### Назовите альтернативы Hibernate [X]

- JPA (Java Persistence API) – стандарт, который реализует Hibernate.
- EclipseLink – эталонная реализация JPA от Eclipse.
- Spring Data JPA – абстракция над JPA для удобной работы.
- MyBatis – SQL-маппинг без HQL, больше контроля над запросами.
- jOOQ – типобезопасный DSL для работы с SQL.
- Apache Cayenne – ORM с графическим интерфейсом.
- ActiveJDBC – легковесный ORM с convention over configuration.
- Ebean – ORM с автоматической выборкой графов объектов.
- QueryDSL – типобезопасные запросы для JPA и SQL.
- Micronaut Data – ORM и репозитории для Micronaut.
- Vert.x SQL Client – реактивный доступ к БД без ORM.
- JDBC Template – низкоуровневый доступ через Spring JDBC.
- Exposed – Kotlin-библиотека для работы с БД.
- Slick – FRM (Functional Relational Mapping) для Scala.
- Dapper – .NET-библиотека, иногда используется в Java через IKVM.
- JDBI – удобная обертка над JDBC.
- H2 Database Engine – встраиваемая БД с ORM-возможностями.
- Requery – легковесная ORM и SQL-генератор.
- Speedment – ORM с кодогенерацией и потоковой обработкой.
- Kotlin Exposed – DSL для работы с БД на Kotlin.
- Spring Data MongoDB – для MongoDB.  
- Spring Data Cassandra – для Apache Cassandra.  
- JNoSQL – унифицированный API для NoSQL.  
- Hibernate OGM – JPA для NoSQL (поддерживает MongoDB, Neo4j и др.).

#### Что такое EntityManager ? [X]

`EntityManager` — это основной интерфейс для взаимодействия с базой данных в JPA (Java Persistence API). Он выполняет аналогичную роль, что и `Session` в Hibernate, но в контексте стандарта JPA.

- `persist(Object entity)`: Сохраняет новую сущность в базу данных.
- `find(Class<T> entityClass, Object primaryKey)`: Находит сущность по первичному ключу.
- `remove(Object entity)`: Удаляет сущность из базы данных.
- `merge(Object entity)`: Обновляет (сливает) состояние сущности с базой данных.
- `createQuery(String qlString)`: Создает запрос на основе JPQL или SQL.
- `getTransaction()`: Возвращает транзакцию для явного управления.

#### Чем отличаются NamedEntityGraph от EntityGraph ? [X]

- `NamedEntityGraph` позволяет заранее определить граф сущностей и его атрибуты, который затем можно использовать в разных частях приложения. Этот граф может быть заранее именован, а затем ссылаться на него через аннотацию `@EntityGraph` в методах репозитория.

```java
@Entity
@NamedEntityGraph(name = "Item.characteristics",
    attributeNodes = @NamedAttributeNode("characteristics")
)
public class Item {
...

public interface ItemRepository extends JpaRepository<Item, Long> {
    @EntityGraph(value = "Item.characteristics")
    Item findByName(String name);
}
```

- Здесь используется `EntityGraph` с атрибутом `attributePaths`, чтобы указать, что нужно загрузить `characteristics` при выполнении запроса.

```java
@Entity
public class Item {
...
@OneToMany(mappedBy = "item")
    private Set<Characteristic> characteristics;
...
public interface ItemRepository extends JpaRepository<Item, Long> {
    @Query("SELECT i FROM Item i WHERE i.name = :name")
    @EntityGraph(attributePaths = {"characteristics"})
    Item findByNameWithCharacteristics(@Param("name") String name);
}
```

#### JPA CascadeType.REMOVE vs orphanRemoval [X]

- As stated earlier, marking a reference field with _CascadeType.REMOVE_ is a way to delete a child entity or entities whenever the deletion of its parent happens.
- `orphanRemoval` — это свойство, которое указывает, что дочерняя сущность должна быть удалена, если она больше не связана с родительской сущностью. То есть, если объект был отсоединен от родителя, он автоматически будет удален в базе.
- https://www.baeldung.com/jpa-cascade-remove-vs-orphanremoval

```java
@Entity
public class OrderRequest {

    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long id;

    @OneToOne(cascade = { CascadeType.REMOVE, CascadeType.PERSIST })
    private ShipmentInfo shipmentInfo;

    @OneToMany(orphanRemoval = true, cascade = CascadeType.PERSIST, mappedBy = "orderRequest")
    private List<LineItem> lineItems;

    public void removeLineItem(LineItem lineItem) {
        lineItems.remove(lineItem);
    }
}
```

#### Как реализовать динамический запрос с фильтрацией и с опцианальными параметрами?

- JPA Specification
- Creteria API
- Query DSL

#### Если у нас поле установлено как Lazy, как хибер понимает что нужно заполнить коллекцию дочерних?

- Прокси объект сам делает новый запрос к бд за элементами, когда включена сессия

#### Что хиберейнт использует для создания прокси Dynamic or CGLIB?

- Смотрит есть ли интерфейс, тогда Dynamic
- Нету, наследуется от класс
- После 5.2 версии хибера, использует Byte Buddy — для создания прокси через байт-код, что позволяет лучше управлять созданием проксей и улучшать производительность.

#### Что делает оператор SELECT FOR UPDATE и для чего он используется?

- если запросить явно `FOR SHARE` - то читать мы сможем в много потоков с этой `FOR SHARE` блокировкой не блокируя друг друга. Но вот если кто-то захочет обновить эту строку - то он встанет в очередь ожидания пока не завершатся все транзакции удерживающие читающую блокировку и вместе с тем задержит все последующие `FOR SHARE` транзакции.
- если запросить `FOR UPDATE` - то мы можем быть уверены, что ни одна другая транзакция не сможет обновить эту строку до конца нашей транзакции.


#### Как реализовать оптимистичную блокировку в Hibernate ? [X]

1. `LockModeType.OPTIMISTIC` - блокировка по умолчанию для всех сущностей, помеченных аннотацией `@Version`.
2. `LockModeType.OPTIMISTIC_FORCE_INCREMENT` - блокировка полностью аналогичная прошлой, но проверяет версии дочерних элементов (например, связных с помощью отношений один ко многим).

- использовать, в случае с малым уровнем конкуренции транзакции. Блокировка на уровне приложения, т.е. в БД ничего не блокируется.
- поле с `@Version` обязательно, иначе `HibernateException: [OPTIMISTIC_FORCE_INCREMENT] not supported for non-versioned entities`
- если вручную меняем занчение колонки `@Version`, хибернейт всё равно отрабатывает корректно. Он не смотрит на изменённое значение.
- для `@Version` не должно быть сеттера, хибер сам инкрементит счётчик(он должен быть целочисленным);
- `@Version` не инкрементится, если изменение произошло в `@OneToMany` и `@ManyToMany` настроенных только на чтение и с аттибутом _mappedBy_;
- чтобы номер версии не увеличивался при изменении конкретного поля, его можно пометить аннотацией `@OptimisticLock(excluded = true)`;
- Хибер может проверять версии с помощью поля со временем, но это не безопасно. т.к. точность определения времени в JVM недостаточна. `@Type(type="dbtypestamp")` заставляет использовать время БД сервера, но тут будут доп запросы к бд, что не ОК;
- Можно организовать оптимистическую блокировку без доп колонок, нужна аннотация `@OptimisticLocking` и `@DinamicUpdate`, смысл в том, что в начале хибер запомнит исходное состояни записи, а потом перед коммитом он сделает апдейт с условием `WHERE` в котором будут все колонки и их значения до изменения. Если запись менялась, к-во обновлённых записей будет 0, тогда хибер это увидит и кинет исключение. Можно заюзать `OptimisticLockType.DIRTY`- хибер увидит конфликт, только если параллельные транзакции изменят одно и тоже поле.
- Оптимистическая блокировка без доп колонки не ок в случае слиянй и detached состояниями, т.к. неизвестны начальные значения полей.

#### Как реализовать пессимистичную блокировку в Hibernate ? [X]

1. `LockModeType.PESSIMISTIC_READ` - блокирует любое изменение записи до тех пор пока транзакция не завершит свою работу, но при этом разрешает другим сущностям её читать. Позволяет не допустить “грязное чтение”. Это называется общей блокировкой, так как блокируется запись одной транзакцией, но доступ для чтения разрешен для всех.
2. `LockModeType.PESSIMISITIC_WRITE` - блокирует любое чтение и изменение записи до тех пор пока транзакция не завершит свою работу. Это называется эксклюзивная блокировка, так как предоставляет запись только для одной транзакции.
3. `LockModeType.PESSIMISTIC_FORCE_INCREMENT` - совмещение пессимистической `write` блокировки и оптимистической. Позволяет предотвратить ситуации, когда сначала первая транзакция считала сущность, затем мы пессимистично захватили эту же запись во второй транзакции, завершились быстрее чем первая транзакция, то первая транзакция перетрет наши данные.

Также в рамках пессимистической блокировки есть понятие `PessimisticLockScope`. Поэтому чисто символически я его упомяну. У него есть два значения:

1. `PessimisticLockScope.NORMAL` - блокирует исключительно саму запись (если есть наследование, то блокируются все субтаблицы).
2. `PessimisticLockScope.SHARED` - блокирует саму запись и все её связи.

```java
Session session = sessionFactory.openSession();
try {
    session.beginTransaction();
    
    // Блокировка PESSIMISTIC_READ (SELECT ... FOR SHARE в PostgreSQL)
    User user = session.get(User.class, 1L, LockMode.PESSIMISTIC_READ);
    
    // Работа с данными...
    session.getTransaction().commit();
} finally {
    session.close();
}

// Вариант 2: Использование JpaRepository + @Lock
@Repository
public interface UserRepository extends JpaRepository<User, Long> {
    @Lock(LockModeType.PESSIMISTIC_READ)
    @Query("SELECT u FROM User u WHERE u.id = :id")
    User findByIdWithPessimisticRead(@Param("id") Long id);

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    Optional<User> findById(Long id); // Автоматически применит блокировку
}
```

#### Что знаешь об EntityManager ? [X]

- Получить конкретную реализацию _EM_ можно так: `EntityManager#unwrap`;
- С помощью `PersistenceUnitUtil` можно определить загрузилась Entity или нет(существует в качестве прокси объекта).
- _EntityManager_ выступает в роли кеша первого уровня;
- Кэш первого уровня никогда не уменьшается;
- Последовательные вызовы `EntityManager#find` для одного и тогоже _EntityManager_ вернут одинаковый результат.
- Кеш первого уровня гарантирует:
    - Уровень хранения не подвержен переполнению стека из-за циклических ссылок;
    - В конце транзакции не может существовать несколько конфликтующих представлений одной и той же сущности.
- _EntityManager_ не извлекает соединения _JDBC_ из пула пока не нужно будет выполнить _SQL_ запрос, т.е. можно создать и закрыть _EntityManager_ без единого запроса в БД;
- хороший тон помещать вызов _EntityManager#close_ в блок _finally_
- _EntityManager#persist_ только присвоит _id_ сущности. !!Но, если генератор создаёт id при вставке, то _EntityManager#persist_ сделает _INSERT_
- Перед персистом желательно полностью инициализировать сущность, Прикол в том, что хибер может попытаться сразу же сохранить сущность и если потом досетывать поля, то произойдёт дополнительный _UPDATE_. Или же может быть _ConstraintViolationException_ из-за непроинициализированных полей.
- `EntityManager#find` всегда инициализирует нормальный объект, не прокси.
- `EntityManager#getReference` вернёт прокси если записи нету в кеше, или норм объект если он в кеше есть;
- Если вызвать `EntityManager#remove` для _Proxy_ объекта, хибер сделает SELECT в БД для загрузки полноценного объекта. Нужно для того, чтобы сущность прошла через весь жизненный цикл, чтобы повызывались всякие callback методы;
- `EntityManager#refresh` загрузит из бд и перетрёт в памяти все хранимые сущности. Если записи в бд больше нету, _refresh_ кинет `EntityNotFoundException`. Полезно, если пользователь отменил введённые данные или типа того;
- `EntityManager#merge` - возьмёт из кэша, а если там нету, загрузит из бд и намержит поверх поля из detached объекта и вернёт новыую Энтити;
- Если экземпляр временный (без Id) передать `EntityManager#merge`, сосздасться пустой объект и на нового помержится временный, созданный метод будет в хранимом состоянии;
- Можно юзать _EntityManager_ вне транзакции для чтения данных(режим автоматического подтверждения). Но Тогда Контекст будет в разсинхронизированном состоянии, т.е. хибер не будет выталкивать изменения даже при рукописном JPQL Query, он прочитает старые значения из кеша. стр 328;
- режим автоматического подтверждения полезен для подготовки всех изменений перед транзакцией. Можно сделать _persist_ вне транзакции чтобы получить ID(кроме случаев когда id генерируется при **INSERT**) насохранять всяких полей, а потом присоеденить `EntityManager` к транзакции и закоммитить её. Тоже можно провернуть и для _merge_ или _remove_.

#### Что знаешь о Session ? [X]

- `Session#replicate` позволяет копипастить данные из одной бд в другую. Управляется с помощью `ReplicationMode`;
- `ReplicationMode` бывает:
    - IGNORE - не копипастить, если в бд уже есть такая запись;
    - OWERWRITE - перетереть существующую запись;
    - EXCEPTION - кинет исключение если в БД есть уже такая запись;
    - LATEST_VERSION - перезаписать, если в бд старая версия. Работает только с оптимистически управлением конкурентным доступом;
- `Session#setDefaultReadOnly` позволяет перевести Persistence Context в режим только для чтения, что отключит Dirty Checking который не будет дублировать информацию, также хибер не будет сохранять изменения в БД;
- `Session#setReadOnly` переводит в режим для чтения отдельную сущность(вроде для org.hibernate.Query такое тоже может быть);
- `Session#saveOrUpdate` в отличии от merge, в хранимое состояние переводится переданный экземпляр;

#### Что такое профили извлечения ? [X]

- устаревший аналог EntityGraph;
- для одной энтити можно применять разные профили в разных запросах;

```java
@FetchProfiles({
    @FetchProfile( name = "profileName",
        fetchOverrides = @FetchProfile.FetchOverride(
            entity = SomeEntity.class,               // для какой энтити
            association = 'seller',                  // к какому полю или коллекции
            mode = FetchMode.JOIN                    // режим загрузки, раньше был доступен только JOIN, сейчас ХЗ
            ))
})
```
#### Что такое type в EntityGraph ? [X]

Параметр `type` в `@EntityGraph` управляет тем, как Hibernate загружает поля, не указанные в `attributePaths`:

- `LOAD` = оставляет их как есть (по умолчанию в сущности).
- `FETCH` = загружает лениво, даже если они `EAGER`.

```java
@NamedEntityGraphs({
    @NamedEntityGraph(
        name = "ItemSeller",            // название графа, по дефолту имя Энтити над которой стоит аннотация
        attributeNotes = {
        @NamedAttributeNode("seller")   // атрибут котороый вытащить при запросе
        }
    )
})
```

#### Что знаешь о прокси объектах ? [X]

- Прокси объект, экземпляр класса хранящий только id, чтобы всё работало, оборачиваемый класс должен иметь _public_ или _protected_ дефолтный конструктор.
- любой метод не помеченой аннотацией @Id будет тригерить инициализацию прокси;
- `HibernateProxyHelper.getClassWithoutInicializationProxy` позволяет получить тип(класс) прокси;
- `PersistenceUtil.isLoaded` позволяет проверить, является ли объект прокси или нет, также есть версия с параметром имени поля в сущности, чтобы проверить поле внутри энтити;
- `PersistenceUtil` может работать вне персистенс контекста;
- Для `@OneToOne` с общим ПК, _LAZY_ загрузка будет работать только при `optional = false`, чтобы хиберу не пришлось обращаться к базе и не проверять, есть связь или нету;
- ленивая загрузка не только для зашрузки. с помощью _getReference_ можно получить прокси и этот прокси просетать в связь новой энтити. В итоге будет только 1 **INSERT**. стр 338.
- ленивая загрузка коллекций происходит благодаря специальным обёрткам коллекций. _PersistenceSet_ вместо _HashSet_ и тд; Эти спец коллекции могут обнаруживать обращение к ним и сразу загружать данные.
- `@LazyCollection (LazyCollectionOption.EXTRA)` позволяет выполнять некоторые операции с коллекцией которые не вызовут её инициализации. Т.е. для каждой операции в бд будет отдельный запрос. Например можно узнать размер коллекции, или взять конкретный элемент по индексу, проерить естьли ключ в мапе и тд;
- `@Proxy(lazy = false)` отключает генерацию прокси класов. Т.е. даже _getReference_ вернёт целую энтитю;

#### Сколько потоков Hiraki?

`spring.datasource.hikari.maximum-pool-size=10` 
`spring.datasource.hikari.minimum-idle=10` 
#### Настройки hikari

```java
spring.datasource.hikari.connection-timeout=50000 
spring.datasource.hikari.idle-timeout=300000 
spring.datasource.hikari.max-lifetime=900000 
spring.datasource.hikari.maximum-pool-size=10 
spring.datasource.hikari.minimum-idle=10 
spring.datasource.hikari.pool-name=ConnPool 

spring.datasource.hikari.connection-test-query=select 1 from dual spring.datasource.hikari.data-source-properties.cachePrepStmts=true spring.datasource.hikari.data-source-properties.prepStmtCacheSize=250 spring.datasource.hikari.data-source-properties.prepStmtCacheSqlLimit=2048 spring.datasource.hikari.data-source-properties.useServerPrepStmts=true spring.datasource.hikari.data-source-properties.useLocalSessionState=true spring.datasource.hikari.data-source-properties.rewriteBatchedStatements=true spring.datasource.hikari.data-source-properties.cacheResultSetMetadata=true spring.datasource.hikari.data-source-properties.cacheServerConfiguration=true spring.datasource.hikari.data-source-properties.elideSetAutoCommits=true spring.datasource.hikari.data-source-properties.maintainTimeStats=false
```


#### Embeddable vs embedded [X]

- Embeddable - ставиться над классом который хотим встроить в другой;
- Embedded - ставиться на полем встраиваемого класса;
- По умолчанию Hibernate добавляет префикс `имяПоля_` (т.е. `address_`).
- Можно изменить поведение Embeddable через `@AttributeOverride`

```java
@Entity
public class User {
    @Id
    private Long id;
    
    @Embedded  // Указывает, что это встроенный объект
    private Address address;  // Address — @Embeddable
}

@Embeddable  // Объявляет класс встраиваемым
@AttributeOverrides({
    @AttributeOverride(name = "city", column = @Column(name = "home_city")),
    @AttributeOverride(name = "street", column = @Column(name = "home_street"))
})
public class Address {
    private String city;
    private String street;
}

in sql

CREATE TABLE User (
    id BIGINT PRIMARY KEY,
    home_city VARCHAR(255),  // Переименовано
    home_street VARCHAR(255) // Переименовано
);
```

#### Как можно джоинить таблицы в Hibernate?

- Используя `@JoinColumn` для указания внешнего ключа.
- Используя `@OneToOne`, `@OneToMany`, `@ManyToOne`, `@ManyToMany`.
- Через HQL или Criteria API.
- EntityGraph

#### List vs Set в JPA (OneToMany)

- `Set`:
    - Гарантирует уникальность (через `equals()`/`hashCode()`).
    - Проблемы: Если `hashCode()` зависит от полей сущности — поведение Hibernate нарушится.
- `List`:
    - Допускает дубликаты.
    - Под капотом: Hibernate использует `PersistentBag`.
    - Коллизии: При удалении элемента из середины — обновляет все индексы (неэффективно для больших коллекций).
- Батчи: Для `List` с `@OrderColumn` батчи могут работать некорректно. Рекомендуется `Set` или `@OrderBy`.

#### Проблема декартова произведения [X]

- появляется, когда 1 запросом EAGER загружают сразу несколько коллекций; Т.е. если у айтема 50 ставок и 5 картинок, то селект в базу вернёт 250 записей, большая часть инфы в которых не нужна; Так получается, так как таблицы в запросе соединяются через JOIN и получается декартово произведение всех значений; Хибер их конечно потом выкинет, но ненужные данные уже были переданы по сети и тп;
- решение 1: `@Fetch(FetchMode.SELECT)`, хибер будет тащить зависимые записи дополнительными запросами в базу;

#### Как загружать данные батчами ? [X]

- `hibernate.default_batch_fetch_size` глобальный параметр, а `@BatchSize(size = 10)` локальный, переопределяющий глобальный;
- `hibernate.batch_fetch_style`,
    - значени LEGACY дефолтное, создаст несколько запросов.
    - PADDED - один запрос, если нужно загрузить меньше элементов, вакантные места будут заполнены дубликатами.
    - DYNAMIC - на лету будет генерить SQL по количеству объектов в коллекции;
- при загрузке батчами будет использоваться _SELECT ... WHERE ... IN ..._;
- для батча например 1000 хибер сгенерирует зарпосы с количеством параметров от 1 до 10 и дальше по степеням двойки, 16, 32, 64, 128, 256, 512. В итоге хибернейт будет выполнять 6 запросов в базу, на 512, 256, 128, 64, 32 и 8 записей в батче;
- размер батча очень сильно влияет на потребление памяти: батч в 32 элемента есть дополнительно 62МБ, а батч в 1000 уже 156МБ примерно, как я понимаю память тратится на хранение кверей или типа того.

#### Как сделать пагинацию? Pageable

В Spring Data пагинация реализуется через интерфейс `Pageable` и класс `PageRequest`:

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Page<User> findByName(String name, Pageable pageable); // Метод с пагинацией
}

// Создание запроса (страница 0, размер 10, сортировка по id)
Pageable pageable = PageRequest.of(0, 10, Sort.by("id").ascending());
Page<User> page = userRepository.findByName("Alex", pageable);
```

- `page.getContent()`: Список элементов текущей страницы.
- `page.getTotalPages()`: Общее количество страниц.
- `page.getTotalElements()`: Общее количество элементов.

#### Какие виды пагинации существуют ?

- Offset-based (традиционная):  
    Использует `LIMIT` и `OFFSET` (например, `SELECT * FROM table LIMIT 10 OFFSET 20`).
- Keyset (Cursor-based):  
    Использует условие на основе последнего элемента предыдущей страницы (например, `SELECT * FROM table WHERE id > 100 LIMIT 10`).
- Seek Pagination:  
    Seek Pagination (также известная как "Keyset + Seek Method") — это продвинутая техника пагинации, которая сочетает преимущества KeySet и дополнительную оптимизацию для сложных случаев сортировки.

### В чем основная проблема LIMIT OFFSET пагинации ?

- Производительность:  
    При большом `OFFSET` БД сканирует все строки до начала страницы (O(N) сложность). Например, для `OFFSET 10000` БД перебирает 10000 строк.
- Неконсистентность:  
    При изменении данных во время пагинации (добавление/удаление) страницы "плывут": записи дублируются или пропускаются.

### KeySet pagination

По сути привязываемся к какому-то полю, к примеру id, дата создания и тд. Затем начинаем итерироваться по нему.

```SQL
SELECT * FROM orders 
WHERE created_at < '2023-10-01'  -- Значение последней записи предыдущей страницы
ORDER BY created_at DESC 
LIMIT 10;
```

Преимущества:
- Высокая производительность (использует индекс).
- Устойчивость к изменению данных во время запроса.  

Недостатки:
- Нельзя перейти на произвольную страницу (только последовательный обход).

```JAVA
Pageable pageable = PageRequest.of(0, 10);
Slice<Order> slice = orderRepository.findByCreatedAtBefore(LocalDateTime.now(), pageable);
```

[Более подробный пример использования](../../../_inforage/Hibernate/Пример%20использования%20KeySet%20Pageable.md)
### Seek Pagination

| **Критерий**           | **KeySet Pagination**         | **Seek Pagination**                                  |
| ---------------------- | ----------------------------- | ---------------------------------------------------- |
| **Сортировка**         | По одному полю (`id`, `date`) | По **нескольким полям** (например, `date, id, name`) |
| **Производительность** | Быстро, но ограничено         | Ещё быстрее за счёт точного позиционирования         |
| **Сложность**          | Простая реализация            | Требует аккуратного SQL-условия                      |
| **Гибкость**           | Подходит для простых случаев  | Решает сложные сценарии (дубликаты, составные ключи) |

Главная идея Seek Pagination:  
Использовать все поля сортировки в условии `WHERE`, чтобы точно позиционироваться на последнем элементе предыдущей страницы.

Когда использовать Seek Pagination?

- Сортировка по нескольким полям (например, `published_at DESC, title ASC, id DESC`).
- Большие таблицы с дубликатами в сортировке (много книг с одной датой публикации).
- Критична производительность (избегаем `OFFSET`).

[Пример использования](../../../_inforage/Hibernate/Пример%20использования%20Seek%20Pagination.md)
### Что такое retry? Spring retry

Retry — стратегия обработки сбоев: повторная попытка выполнить операцию при временных ошибках (сети, базы данных).

```XML
<dependency>
    <groupId>org.springframework.retry</groupId>
    <artifactId>spring-retry</artifactId>
</dependency>
```

```JAVA
@EnableRetry
@SpringBootApplication
public class App { ... }
```

```java
@Retryable(
  value = {SQLException.class}, // При каких исключениях повторять
  maxAttempts = 3,              // Максимум попыток
  backoff = @Backoff(delay = 1000) // Задержка 1 сек
)
public void saveData() { ... }
```

```java
@Recover
public void recover(SQLException e) { ... } // Вызывается после неудачных попыток
```

### Мягкое удаление (Soft Delete) в JPA/Hibernate

Записи не удаляются физически, а помечаются как удалённые (например, через флаг `deleted`

```JAVA
@Entity
public class User {
    @Column(name = "is_deleted")
    private boolean isDeleted = false; // Флаг удаления
}
```

```JAVA
@Repository
public class UserRepository {
    @Transactional
    public void softDelete(Long id) {
        User user = entityManager.find(User.class, id);
        user.setDeleted(true);
    }
}
```

Фильтрация удалённых записей:

```JAVA
@Entity
@Where(clause = "is_deleted = false")
public class User { ... }
```

```JAVA
@Query("SELECT u FROM User u WHERE u.isDeleted = false")
List<User> findAllActive();
```

### Зачем нужна аннотация @Immutable?

- Помечает сущность как неизменяемую. Hibernate игнорирует изменения таких объектов (нет dirty checking).
- Оптимизация: Снижает нагрузку на память и CPU, так как объекты не отслеживаются в контексте.

```JAVA
@Entity
@Immutable // Hibernate не будет выполнять UPDATE для этой сущности
public class LogEntry {
    // Поля без сеттеров
}
```

### Что такое Persistence Context?

Что это:
- Контекст хранения (JPA) — набор управляемых (`managed`) сущностей, которые Hibernate отслеживает на предмет изменений.
    
Особенности:
- 1-й уровень кэша: Все сущности в контексте — кэшированы.
- Автоматическая синхронизация: Изменения сущностей автоматически переносятся в БД при коммите транзакции (flush).
- Область видимости:
    - Transaction-scoped: Контекст живёт в рамках транзакции (по умолчанию).
    - Extended: Контекст существует дольше (например, в stateful EJB).
        
Управление:
- `EntityManager.persist()`: Добавляет сущность в контекст.
- `EntityManager.detach()`: Удаляет сущность из контекста.

### Что такое cascade? Какие есть cascade types?

Распространение операций (например, сохранение, удаление) с родительской сущности на дочерние.

```JAVA
public enum CascadeType {
    ALL,      // Все операции
    PERSIST,  // Сохранение (session.persist())
    MERGE,    // Обновление (session.merge())
    REMOVE,   // Удаление (session.delete())
    REFRESH,  // Обновление из БД (session.refresh())
    DETACH    // Отсоединение (session.detach())
}
```

Сценарий: При сохранении `Order` автоматически сохранить все его `OrderItem`.

```JAVA
@Entity
public class Order {
    @Id
    @GeneratedValue
    private Long id;

    @OneToMany(mappedBy = "order", cascade = CascadeType.PERSIST)
    private List<OrderItem> items = new ArrayList<>();

    // Добавляем метод для удобной связи
    public void addItem(OrderItem item) {
        items.add(item);
        item.setOrder(this); // Устанавливаем обратную ссылку
    }
}

@Entity
public class OrderItem {
    @Id
    @GeneratedValue
    private Long id;

    @ManyToOne
    private Order order;
}

Order order = new Order();
OrderItem item1 = new OrderItem();
OrderItem item2 = new OrderItem();

order.addItem(item1);
order.addItem(item2);

// Достаточно сохранить только Order — OrderItem сохранятся автоматически
entityManager.persist(order);
```

### Resources

- [Аннотации Java для работы с базой данных](https://javastudy.ru/spring-data-jpa/annotation-persistence/)
- [Entity auditing with Hibernate Envers](https://golb.hplar.ch/2019/08/envers.html)
- [Вячеслав Круглов — Введение в Hibernate: что, зачем, и где стандартные ловушки](https://www.youtube.com/watch?v=C-wEZjEOhWc)
- 