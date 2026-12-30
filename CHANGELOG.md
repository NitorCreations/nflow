## 11.1.1 (future release)

**Highlights**

**Details**

- Dependency updates
  - apache cxf 4.2.5
  - commons-lang3 3.22.0
  - guava 33.8.0-jre
  - hibernate validator 9.2.0.Final
  - jackson 2.23
  - jackson-databind, jackson-joda and jackson-jakarta-rs-json-provider 3.3.1
  - jetty 12.1.16
  - joda-time 2.15.2
  - logback 1.6.10
  - mssql 13.6.3.jre11
  - ojdbc11 23.26.4.0.0
  - postgresql 42.7.15
  - reactor-core 3.9.1
  - reactor-netty 1.4.1
  - spring 7.1.1
  - swagger 2.2.56
  - h2 2.6.260
  - mockito 5.25.0
- nflow-explorer dependency updates
  - nodejs 26.15.1
  - pnpm 12.31.0
  - typescript 7.1.2
  - vite 8.4.6
  - vitest 5.1.2
  - @vitejs/plugin-react 6.4.0
  - @mui/material and @mui/icons-material 5.18.0
  - react-router-dom 7.18.8
  - @fontsource/roboto 5.3.1
  - d3 7.9.2
  - dagre-d3-es 7.1.0
  - sass 1.109.0
  - prettier 3.10.3
  - lint-staged 17.7.1
  - @types/lodash 4.17.28
  - @types/node 26.6.12
  - @types/react 18.3.33
  - @types/react-dom 18.3.7

## 11.1.0 (2026-10-25)

**Highlights**

- Use Spring Boot 4 in `nflow-examples`
- Fix #735: workflow instances stuck after graceful shutdown
- Recover workflow instances from dead executors in configurable chunks to avoid too large SQL `IN` clauses
- Fix #731: refuse to start when the default Spring transaction manager does not manage nFlow's DataSource
- Fix #670: `swagger-annotations` is no longer a transitive dependency of the REST API modules
- Add support to query archived workflow instances in `nflow-explorer` (#539)

**Details**

- `nflow-engine`
  - Fix race condition that could leave workflow instances being stuck during graceful shutdown (#735).
    - Instances claimed by an executor just before a graceful shutdown could be left owned by that executor, and since the shutdown was marked graceful, no other node recovered them.
    - Such instances are now released when the executor's thread pool has finished shutting down, so other nodes can pick them up.
  - Recover workflow instances from dead executors in chunks controlled by `nflow.db.max_sql_in_parameters`.
    This avoids oversized SQL `IN` clauses, especially on SQL Server.
  - Fix startup check for transaction support (#731).
    The check only verified that some transaction was active, so it passed when the host application's `@Primary` `PlatformTransactionManager` managed a different DataSource than nFlow's.
    In that case nFlow's multi-statement writes were not atomic, e.g. a workflow instance could be processed before its state variables were committed.
    The check now also requires that the active transaction disables auto commit on nFlow's DataSource.
    If startup now fails with `Transaction support must be enabled`, the application's transaction manager does not manage nFlow's DataSource. Either:
    - use the same DataSource for the application and nFlow, or
    - keep nFlow's own DataSource, define a `DataSourceTransactionManager` on the `@NFlow DataSource` as the `@Primary` transaction manager. The application must then define its own named transaction manager and use it explicitly in its `@Transactional` code.
      Note that with separate DataSources, changes to application tables and nFlow tables cannot be made atomically in one transaction, unless a JTA/XA transaction manager spans both DataSources.
- `nflow-rest-api-common`, `nflow-rest-api-spring-web`, `nflow-rest-api-jax-rs`
  - Fix #670: `io.swagger.core.v3:swagger-annotations` now has `provided` scope, so it is not added to the runtime classpath of applications using these modules.
    Applications that generate OpenAPI docs need it on their classpath.
- `nflow-explorer`
  - Only allow `http` and `https` URLs in the `returnUrl` query parameter of the return link.
  - Update `@azure/msal-browser` to 4.30.0 and `@azure/msal-react` to 3.0.29. This may affect `msalConfig` in `config.js`:
    - `system.allowNativeBroker` is renamed to `system.allowPlatformBroker`.
    - With `cache.cacheLocation: 'localStorage'`, MSAL now encrypts cached tokens using a key stored in a session cookie. Users may need to sign in again after closing the browser.
  - Add support to query archived workflow instances (#539).
    - Add "Include archived instances" checkbox to the workflow instance search form. The archive is searched only if the main tables return fewer instances than the maximum number of results.
    - Archived workflow instances can be opened from the search results. They are shown as read-only and cannot be updated.
    - Show an error message instead of an endless spinner when a workflow instance cannot be loaded.
- Dependency updates
  - apache cxf 4.2.4
  - asm 9.11.1
  - commons-lang3 3.21.0
  - guava 33.7.2-jre
  - db2 jcc 12.1.5.0
  - hibernate validator 9.1.5.Final
  - HikariCP 7.1.0
  - jackson 2.22
  - jackson-databind, jackson-joda and jackson-jakarta-rs-json-provider 3.2.4
  - javassist 3.33.0-GA
  - jersey 4.0.3
  - jetty 12.1.14
  - joda-time 2.15.0
  - logback 1.6.5
  - mariadb 4.0.0
  - metrics 4.2.40
  - mssql 13.6.1.jre11
  - mysql-connector 26.10.0
  - ojdbc11 23.26.3.0.0
  - postgresql 42.7.14
  - reactor-core 3.8.8
  - reactor-netty 1.3.8
  - slf4j 2.0.20
  - spring 7.0.10
  - swagger 2.2.55
  - spotbugs 4.10.5
  - h2 2.5.252
  - junit5 6.1.3
  - mockito 5.24.0
  - jersey-container-simple-http replaced with jersey-container-jdk-http
- nflow-explorer dependency updates
  - nodejs 26.12.1
  - pnpm 12.15.0
  - typescript 7.0.2
  - vite 8.3.5
  - @vitejs/plugin-react 6.1.2
  - @azure/msal-browser 4.30.0 and @azure/msal-react 3.0.29
  - react-router-dom 7.18.4
  - @fontsource/roboto 5.3.0
  - date-fns 4.4.0
  - moment 2.31.0
  - sass 1.106.1

## 11.0.0 (2026-05-28)

**Highlights**

- POTENTIALLY BREAKING CHANGE: `StateExecution.setVariable(...)` throws error when called for `@StateVar` state variables (see details below)
- Add optional expected state and state transition validations for workflow instance updates
- Upgrade to Spring 7
- BREAKING CHANGE: Replace `ObjectMapper` with `JsonMapper` (see details below)
- License changed from EUPL to Apache License, Version 2.0

**Details**

- `nflow-engine`
  - `StateExecution.setVariable(...)` now throws error if called for any `@StateVar` state variable of the method.
    - Either stop calling `StateExecution.setVariable(...)` or remove `@StateVar` state variable from the method.
    - Previous behavior: `StateExecution.setVariable(...)` was silently ignored.
  - Add optional expected state and state transition validations for workflow instance updates.
    - Add optional `expectedState` parameter to `WorkflowInstanceService.updateWorkflowInstance`; return `false` when expected state does not match the workflow instance state in the database.
    - Add optional `validationMode` parameter to `WorkflowInstanceService.updateWorkflowInstance`; return `false` when transition from expected state to requested new state is not allowed by the workflow definition.
    - `validationMode` must be `doNotValidate` when `expectedState` is not given.
    - Keep `WorkflowInstanceService.updateWorkflowInstance` that does not take `expectedState` and `validationMode` parameters to maintain backwards compatibility, but mark it as deprecated.
    - Add `WorkflowDefinition.isAllowedStateTransition` helper for checking allowed transitions.
  - Replace `ObjectMapper` with `JsonMapper`
    - `EngineObjectMapperSupplier` renamed to `EngineJsonMapperSupplier`
    - `EngineConfiguration.nflowObjectMapper()` renamed to `EngineConfiguration.nflowJsonMapper()`
    - `EngineModule.nflowObjectMapper()` renamed to `EngineModule.nflowJsonMapper()`
- `nflow-rest-api`
  - Add optional expected state and state transition validations for workflow instance updates.
    - Workflow instance update endpoints now take optional `expectedState` query parameter, pass it through to `WorkflowInstanceService.updateWorkflowInstance`, and return `HTTP 409 Conflict` when expected state does not match the workflow instance state in the database.
    - Workflow instance update endpoints now take optional `validationMode` query parameter, pass it through to `WorkflowInstanceService.updateWorkflowInstance`, and return `HTTP 409 Conflict` when transition from expected state to requested new state is not allowed by the workflow definition.
    - `validationMode` must be `doNotValidate` when `expectedState` is not given.
  - Replace `ObjectMapper` with `JsonMapper`
    - `RestConfiguration.nflowRestObjectMapper()` renamed to `RestConfiguration.nflowRestJsonMapper()`
    - `RestConfiguration.REST_OBJECT_MAPPER` renamed to `RestConfiguration.REST_JSON_MAPPER`
    - `RestConfiguration.objectMapper()` renamed to `RestConfiguration.jsonMapper()`
    - `RestClientConfiguration.objectMapper()` renamed to `RestClientConfiguration.jsonMapper()`
- Dependency updates
  - spring 7.0.7
  - jackson 3.1.3
  - jetty 12.1.9

## 10.0.2 (2026-05-23)

**Highlights**

- Dependency updates

**Details**

- Dependency updates
  - spring 6.2.18
  - jetty 11.0.26
  - apache cxf 4.2.1
  - logback 1.5.32
  - jackson 2.21
  - hibernate validator 9.1.0.Final
  - h2 2.4.240
  - db2 jcc 12.1.4.0
  - mssql-jdbc 13.4.0.jre11
  - mariadb 3.5.8
  - mysql-connector 9.7.0
  - ojdbc11 23.26.2.0.0
  - postgresql 42.7.11
  - HikariCP 7.0.2
  - joda-time 2.14.2
  - commons-lang3 3.20.0
  - metrics 4.2.38
  - slf4j 2.0.18
  - reactor-netty 1.3.5
  - reactor-core 3.8.5
  - swagger 2.2.50
  - javassist 3.31.0
  - asm 9.10
  - jersey 3.1.11
- nflow-explorer dependency updates
  - Migrate from npm to pnpm
  - Migrate from jest to vitest
  - d3 7.9.0
  - dagre-d3-es 7.0.14
  - date-fns 4.1.0
  - lodash 4.18.1
  - react-router-dom 7.15.0
  - vite 8.0.12
  - typescript 6.0.3
- Fix locked worker thread if a null value was passed to `setVariable(String name, String value)`
- Example projects
  - Java/maven example projects updated to use Java 25 and Spring Boot 4
  - Java/gradle and Kotlin example projects are not working, contributions to get them updated would be appreciated

## 10.0.1 (2025-04-21)

**Highlights**

**Details**

- `nflow-explorer`
  - Make the selection lists searchable and display in alphabetic order (<https://github.com/NitorCreations/nflow/pull/678>)
  - Bug fix: handle empty actions list (<https://github.com/NitorCreations/nflow/pull/676>)
  - Remove `web-vitals` dependency
  - Switch from obsolete `dagre-d3` to `dagre-d3-es`
  - Maintenance library updates
- Dependency updates
  - Jetty 11.0.24
  - Apache CFX 4.1.0
  - logback 1.5.12
  - jackson 2.18.1
  - h2 2.2.224
  - db2 jcc 12.1.0.0
  - mssql-jdbc 12.8.1
  - mariadb 3.5.2
  - mysql-connector 9.2.0
  - ojdbc11 23.6.0.24.10
  - postgresql 42.7.5
  - HikariCP 6.2.1
  - joda-time 2.13.1
  - commons-lang3 3.17.0
  - metrics 4.2.30
  - slf4j 2.0.16
  - reactor-netty 1.2.0
  - reactor-core 3.7.3
  - swagger 2.2.28
  - asm 9.7.1
  - servlet-api 6.1.0
  - metrics 4.2.30
  - validation-api 3.1.1

## 10.0.0 (2024-10-04)

**Highlights**

- `nflow-explorer`
  - POTENTIALLY BREAKING CHANGE: uses hash (`#`) instead of hashbang (`#!`) as web path prefix ([react-router no longer supports `hashType`](https://github.com/remix-run/react-router/pull/11310))
  - Improved responsiveness on smaller displays

**Details**

- `nflow-explorer`
  - Setup [demo deployment](https://nflow.io/nflow/ui/explorer/index.html)
  - Support Azure AD authentication in Explorer (see nflow-explorer/src/config.js for configuration options)
  - Improve REST API error response handling
  - Sort state variables by name
  - indicate workflow states used in graph and show active state in graph
  - Use ReactJS 18.x, material UI 5.x
  - Replace Create React App -build by Vite
- `nflow-engine`
  - Update postgres db schema table id's to bigserial instead of serial
- Dependency updates
  - Jetty 11.0.20
  - Apache CFX 4.0.4
  - Dropwizard metrics 4.2.19
  - logback 1.5.4
  - jackson 2.17.0
  - h2 2.2.224
  - protobuf 3.25.1
  - db2 jcc 11.5.9.0
  - mssql-jdbc 12.6.1
  - mysql-connector 8.3.0
  - ojdbc11 23.2.0.0
  - postgresql 42.7.3
  - mariadb-java-client 3.3.3
  - HikariCP 5.1.0
  - netty 4.1.107
  - joda-time 2.12.5
  - commons-lang3 3.14.0
  - slf4j 2.0.12
  - spring 6.0.23
  - reactor-netty 1.1.18
  - reactor-core 3.6.5

## 9.0.0 (2023-08-30)

**Highlights**

- Update to Spring Framework 6
  - BREAKING CHANGE: Support for Java 11 is dropped
  - BREAKING CHANGE: Migrated from `javax` namespace to `jakarta` namespace
  - Lot of dependency updates/changes related to `jakarta` changes
    - Guice 7.0.0
    - Jersey 3.1.3
    - Jetty 11.0.15
    - Apache CFX 4.0.2
    - Dropwizard metrics 4.2.19 and switch to jakarta servlets
    - Jackson jaxrs to jakarta-rs
    - Switch swagger jaxrs2 to jaxrs2-jakarta
    - Hibernate validator 8.0.1.Final
    - Annotation API to jakarta version 2.1.1
    - Servlet API to jakarta version 6.0.0
    - Glassfish EL to jakarta version 4.0.2
    - Inject API to jakarta version 2.0.1
    - Jaxb API to jakarta bind-api 4.0.0
    - WS RS API to jakarta 3.1.0
- `nflow-engine`
  - POTENTIALLY BREAKING CHANGE: Add support to manage workflow instances without having the workflow implementation classes in the classpath.
  - Clean up old workflow executors that have expired configured time ago (default 1 year).
  - Optimize SQL queries used for dead node detection and workflow instance recovery.
  - Add `recovered` timestamp to executor info (database, Java API and REST API).
  - Remove obsolete mysql legacy ddl sql scripts.
  - Include generated mariadb.create.ddl.sql in sources.jar.
- `nflow-metrics`
  - export the nflow.database.type as a metric
- `nflow-netty`
  - POTENTIALLY BREAKING CHANGE: Netty configuration might need `Jackson2ObjectMapperBuilder` to have `findModulesViaServiceLoader` enabled as joda time module is not in wellknown modules anymore
- `nflow-explorer`
  - POTENTIALLY BREAKING CHANGE: old `nflow-explorer` was removed and `nflow-explorer-ng` was renamed to `nflow-explorer`

**Details**

- `nflow-engine`
  - POTENTIALLY BREAKING CHANGE: Add support to manage (create, update and read, but not execute) workflow instances without having the workflow implementation classes in the classpath.
    - Implemented in [#53](https://github.com/NitorCreations/nflow/pull/531).
    - If a workflow definition is not found from the classpath, it is loaded from the database and stored in memory.
    - Workflow definitions that are loaded from the database are refreshed at most at configured interval (`nflow.definition.refreshStoredFromDatabase.interval.seconds`, default 60).
    - This change enables managing workflows that have been removed from the classpath. You can disable this (potentially backwards incompatible) functionality by setting the refresh interval to -1.
    - Potential use cases:
      - Creating workflow instances in a separate application that does not need to be updated when the workflow implementations are changed
      - Generic nFlow REST service that does not need to be updated when the workflow implementations or definitions are changed
      - Having a cluster of nFlow executors that just execute the workflows and have no other business logic
  - Improve shutdown sequence.
    - Workflows that were acquired from the database but have not started executing can now be resumed immediately by another executor.
    - Executing workflows are interrupted 5 seconds before shutdown timeout so that they get a chance to persist their state to the database. This also allows other executors to immediately resume the processing of the successfully interrupted workflows. The interrupting can be disabled by setting `nflow.executor.interrupt` to false.
    - Log a warning if updating workflow instance to the database fails because the instance has been recovered by another executor. Also avoid modifying state variables, adding new workflows and adding new child workflows if the workflow instance update fails.
  - Add support to `MaintenanceWorkflow` for cleaning up old workflow executors that have expired configured time ago (default 1 year).
    - On the first startup, time period is read from `nflow.maintenance.executors.initial.deleteExpiredExecutors.olderThan` configuration option and stored in the `config` state variable of the created maintenance workflow instance.
    - If the maintenance workflow instance has already been created, cleanup can be enabled by adding `"deleteExpiredExecutorsOlderThan": "P1Y"` to the JSON value of the `config` state variable of the instance.
  - Optimize SQL queries used for dead node detection and workflow instance recovery.
    - Find only dead nodes that have not been recovered yet.
    - Update current timestamp to `nflow_executor.recovered` after the workflow instances of the dead node have been recovered.
  - Add `recovered` timestamp to executor info (database, Java API and REST API).
  - Fix bug archiving when bigserial and bigint id types are used (on some databases)
  - Remove obsolete mysql legacy ddl sql scripts.
  - Include generated mariadb.create.ddl.sql in sources.jar.
  - Added tests against Oracle now that there is a working docker image of Oracle XE
- `nflow-rest-api`
  - POTENTIALLY BREAKING CHANGE: Remove `@Primary` annotation from `nflowRestObjectMapper` in `RestConfiguration` to allow overriding default mapper. Spring Boot applications may need to define the mapper explicitly now.
- `nflow-metrics`
  - export the nflow.database.type as a metric
- `nflow-netty`
  - POTENTIALLY BREAKING CHANGE: `Jackson2ObjectMapperBuilder` might need configuration for jodatime
    - Spring Framework 6 doesn't have Joda time module in wellknown anymore, so might need to configure `findModulesViaServiceLoader` to enable it (or some other way)
- `nflow-explorer`
  - POTENTIALLY BREAKING CHANGE: old `nflow-explorer` was removed and `nflow-explorer-ng` was renamed to `nflow-explorer`
  - Improved formatting timestamps
  - Fix retry on endpoint change
  - Fix querying with parent instance id
  - Fix loading custom instance content for child workflow
  - Fix state variables showing false values
- Dependency updates
  - Guice 7.0.0
  - Jersey 3.1.3
  - Jetty 11.0.15
  - Apache CFX 4.0.2
  - Dropwizard metrics 4.2.19
  - Hibernate validator 8.0.1.Final
  - Annotation API to jakarta version 2.1.1
  - Servlet API to jakarta version 6.0.0
  - Glassfish EL to jakarta version 4.0.2
  - Inject API to jakarta version 2.0.1
  - Jaxb API to jakarta bind-api 4.0.0
  - WS RS API to jakarta 3.1.0
  - javassit 3.29.2
  - logback-classic 1.4.6
  - Commons lang3 3.13.0
  - H2 2.2.220
  - Jackson 2.15.2
  - Joda-time 2.12.5
  - Junit5 5.10.0
  - MariaDB 3.1.2
  - Mockito 5.4.0
  - MSSQL 12.4.0-jre11
  - MySQL 8.1.0
  - OJDBC 23.2.0.0
  - PostgreSQL 42.6.0
  - Reactor core 3.5.9
  - Reactor netty 1.1.10
  - SLF4J 2.0.7
  - Swagger 2.2.15
- Maven build plugin updates
  - Assembly plugin 3.6.0
  - Clean plugin 3.3.1
  - Deploy plugin 3.1.1
  - Download plugin 1.7.1
  - Enforcer plugin 3.3.0
  - Frontend plugin 1.13.4
  - GPG plugin 3.1.0
  - Install plugin 3.1.1
  - Jacoco plugin 0.8.10
  - PMD plugin 3.21.0
  - Project info plugin 3.4.5
  - Release plugin 3.0.1
  - Resources plugin 3.3.1
  - Shade plugin 3.5.0
  - Site plugin 4.0.0-M9
  - Source plugin 3.3.0
  - Surefire plugin 3.1.2
  - Spotbugs plugin 4.7.3.5
  - Versions plugin 2.16.0

## 8.0.0 (2022-06-09)

**Highlights**

- Add support for Java 17.
- Add new user interface `nflow-explorer-ng` deprecating `nflow-explorer` see [migration instructions](https://github.com/NitorCreations/nflow/wiki/Migration-from-legacy-Explorer-to-next-generation-Explorer)
  - implemented using modern Javascript libraries (e.g. ReactJS instead of AngularJS)
  - only minor changes changes to functionality (e.g. create workflow instance added, much improved workflow instance search, removed radiator graph)
- BREAKING CHANGE: Remove support for Java 8.
- `nflow-engine`
  - BREAKING CHANGE: Replace old `WorkflowDefinition` and `AbstractWorkflowDefinition` with a new `WorkflowDefinition`.
  - BREAKING CHANGE: Remove deprecated `WorkflowState.isRetryAllowed`, set exception analyzer for workflow definition instead (if needed).
  - BREAKING CHANGE: Change transition delay fields data types in `WorkflowSettings` and remove unused `immediateTransitionDelay` setting.
- `nflow-rest-api`
  - BREAKING CHANGE: Remove `ListWorkflowDefinitionResponse.TransitionDelays.immediate` field, it is not used by nFlow anymore.
  - Deprecate `include` query parameter (fetch / list workflow instances).
  - Add `includes` query parameter (fetch / list workflow instances).
  - Enable maintenance (archiving and deleting old workflow instances) by default.
  - Enable workflow instance history clean-up (deleting old actions and state variables) by default.
  - Add support to query also archived workflow instances.
  - Define `maven.compiler.release = 11`

**Details**

- Add support for Java 17, keep support for Java 11 and remove support for Java 8.
- Minimum supported Maven version for building is 3.6.
- `nflow-engine`
  - All workflow definitions should now extend the new `WorkflowDefinition` class.
    - Workflow state type does not need to be defined as a generic type parameter anymore. The states can now be any classes that implement `WorkflowState`.
    - POTENTIALLY BREAKING CHANGE: It is not recommended to define the workflow states as an enum anymore. This makes extending workflows definition classes and reusing states across different workflows easier.
      - All enum states might not be registered anymore
    - You can define the states as instances of `io.nflow.engine.workflow.curated.State` or anything else that implements the required `WorkflowState` interface.
    - The workflow definitions must now register all possible states as described in `io.nflow.engine.workflow.definition.WorkflowDefinition`.
  - `WorkflowState.isRetryAllowed` was removed. If it was overridden, you can use `new WorkflowSettings.Builder().setExceptionAnalyzer(...)` to change the behavior. The default behavior was not changed.
  - `WorkflowSettings`
    - Change `WorkflowSettings.Builder.setShortTransitionDelay`, `WorkflowSettings.Builder.setMinErrorTransitionDelay` and `WorkflowSettings.Builder.setMaxErrorTransitionDelay` parameter type from `int` to `org.joda.time.Duration`.
    - Remove `WorkflowSettings.Builder.setImmediateTransitionDelay` method.
    - Change `WorkflowSettings.shortTransitionDelay`, `WorkflowSettings.minErrorTransitionDelay` and `WorkflowSettings.maxErrorTransitionDelay` field type from `int` to `long`.
    - Remove `WorkflowSettings.immediateTransitionDelay` field. It is not used by nFlow.
  - Maintenance workflow instance is added to nFlow database by default in startup. Instances that have been in final state longer than 45 days are archived. Archived instances that have been in final state longer than one year are deleted. Maintenance is run every night. Use `nflow.maintenance` configuration options to change the defaults before startup, or update the maintenance workflow instance state variables after the instance has been created.
  - Workflow instance actions and state variables that are older than 45 days are automatically cleaned up occasionally when the instance is processed. Use workflow settings to change the default time period (`setHistoryDeletableAfter`) and condition (`setDeleteHistoryCondition`) of the clean-up.
  - Add support to query also archived workflow instances when not enough non-archived matches are found.
  - Add `WorkflowInstance.Builder.setState(WorkflowState)` convenience method.
  - Detect state methods with duplicate @StateVar names
  - Allow simple generics objects in Mutable state variables
  - Support instantiating Collection,List and Map interfaces to empty in state variables
  - Dependency updates
    - logback-classic update to version 1.2.11
      - <http://mailman.qos.ch/pipermail/announce/2021/000164.html>
      - <https://jira.qos.ch/browse/LOGBACK-1591>
    - apache cxf 3.5.2
    - commons.lang3 3.12.0
    - guice 5.1.0
    - hibernate validator 6.2.3
    - hikaricp 5.0.1
    - jackson 2.13.3
    - jackson-databind 2.13.3
    - javassist 3.29.0
    - jodatime 2.10.14
    - slf4j 1.7.36
    - spring 5.3.18
- `nflow-rest-api`
  - BREAKING CHANGE: Remove `ListWorkflowDefinitionResponse.TransitionDelays.immediate` field, it is not used by nFlow.
  - Deprecate `include` query parameter (fetch / list workflow instances) that supported multiple values provided as comma separated string, i.e. like `include=actions,childWorkflows`.
  - Add `includes` query parameter (fetch / list workflow instances) that supports multiple query parameters, i.e. like `include=actions&include=childWorkflows`.
  - Add `queryArchive` query parameter. If set to `true`, also archived workflow instances are searched when not enough non-archived matches are found. Default value is false.
  - Dependency updates
    - swagger 2.2.0
    - jersey 2.35
- `nflow-jetty`
  - Dependency updates
    - jetty 10.0.9
    - reflections 0.10.2
- `nflow-netty`
  - Dependency updates
    - reactor-core 3.4.18
    - reactor-netty 1.0.19
- `nflow-metrics`
  - Dependency updates
    - metrics 4.2.9
- `nflow-explorer`
  - Query and show also archived workflow instances when not enough non-archived matches are found. Querying and showing archived instances can be disabled in `config.js`.
  - Dependency updates
    - nodejs 16.15.1
    - npm 8.11.0
    - lodash 4.17.21
    - momentjs 2.29.1
    - removed IE browser support
- `nflow-tests`
  - Dependency updates
    - h2 2.1.212
      - Note: If you have persisted any h2 databases you must take a backup and restore. Also the nFlow h2 schema changed to work with 2.x release of h2.
    - mssql 10.2.1
    - mysql 8.0.29
    - mariadb 3.0.5
    - postgresql 42.3.6

## 7.4.0 (2021-12-27)

**Highlights**

- `nflow-explorer`
  - Customizable workflow search result table columns

**Details**

- `nflow-engine`
  - logback-classic update to version 1.2.9
    - <http://mailman.qos.ch/pipermail/announce/2021/000164.html>
    - <https://jira.qos.ch/browse/LOGBACK-1591>
- `nflow-explorer`
  - Make some external urls https instead of http

## 7.3.1 (2021-09-15)

**Highlights**

- `nflow-engine`
  - Optimize fetching workflow with large action history with many modified state variables.

**Details**

- `nflow-jetty`
  - Explicitly depend on jackson-databind so that projects including the nflow-jetty do not have to specify the version explicitly
  - Dependency updates:
    - jetty 9.4.41.v20210516
- `nflow-engine`
  - Improve SQL performance by using workflowId in the query which fetches the state of actions from `nflow_workflow_state`
- `nflow-explorer`
  - Disable karma tests

## 7.3.0 (2021-04-05)

**Highlights**

- `nflow-explorer`
  - Sortable workflow definitions, workflow instance search result and executors tables
  - Persist workflow instance query parameters to URL
  - Support wildcard characters when searching workflow instances by business key or external id
- Database scripts
  - Fix issues in Oracle scripts

**Details**

- `nflow-jetty`
  - Dependency updates:
    - jetty 9.4.38.v20210224
- `nflow-explorer`
  - Added missing `executing` status to workflow instance search criteria
  - Included child workflows when auto-refreshing workflow instance actions table
  - Added more child workflow details to workflow instance actions
  - Dependency updates:
    - urijs 1.19.6
    - is-svg 4.3.1
    - y18n 4.0.1
- `nflow-engine`
  - Support SQL wildcards in workflow instance queries by business key or external id
- Database scripts:
  - Disable cache for Oracle sequences
  - Fix `nflow_workflow_action_insert` trigger in Oracle database scripts
  - Fix syntax error in `create table nflow_workflow` statement in `oracle.create.ddl.sql`

## 7.2.4 (2021-02-25)

**Highlights**

- Support disabling `CronWorkflow`s.

**Details**

- `nflow-engine`
  - Add `disabled` state (type `manual`) to `CronWorkflow` to support disabling the work. By default there is no state method for the `disabled` state, but it can added in your workflow definition that extends `CronWorkflow` to execute custom logic when the workflow enters the `disabled` state.
- `nflow-rest-api-common` and `nflow-rest-api-spring-web`
  - Fix exception to HTTP status conversion issue when using Netty

## 7.2.3 (2021-02-22)

**Highlights**

- Support updating workflow instance business key.
- Support for searching workflow instances by state variable key and value.
- Added optional properties for tuning parts of nFlow Explorer
- Facelift for workflow instance properties in nFlow Explorer
- Control retryable exception handling via `WorkflowSettings` (replaces deprecated `WorkflowState.isRetryAllowed(...)`)
- Control retrying and logging of an exception thrown by a state method via `WorkflowSettings` (replaces deprecated `WorkflowState.isRetryAllowed(...)`)
- Control retrying and logging of an exception thrown by a state method via `WorkflowSettings` (replaces deprecated `WorkflowState.isRetryAllowed(...)`).
- Control logging and sleeping after exceptions in `WorkflowDispatcher`.
- Control logging and sleeping after a failure to save workflow instance state.
- Support in `CronWorkflow` to wait for created child workflow instances to finish before scheduling the next work.

**Details**

- `nflow-engine`
  - Use `WorkflowInstanceService.updateWorkflowInstance` to update the business key of the workflow instance.
  - Use `StateExecution.setBusinessKey` to update the business key of the workflow instance after processing a state.
  - Use `QueryWorkflowInstances.setStateVariable` to limit search query by state variable name and key. Only the latest value of the state variable of the workflow instance is used.
  - Control retrying and logging of an exception thrown by a state method via `WorkflowSettings.Builder.setExceptionAnalyzer(...)` / `ExceptionHandling`:
    - Control whether the exception is considered retryable or not (replaces deprecated `WorkflowState.isRetryAllowed(...)`).
    - Control which log level is used to log the retryable exception.
    - Control whether the stack trace of the retryable exception is logged or not.
  - Control logging and sleeping after exceptions in `WorkflowDispatcher` by providing a `DispatcherExceptionHandler` that returns `DispatcherExceptionHandling` objects:
    - Control whether the exception is logged or not.
    - Control which log level is used to log the exception.
    - Control whether the stack trace of the exception is logged or not.
    - Control whether dispatcher should sleep after the exception or not.
    - Control whether the sleep time should be randomized or not.
  - Control logging after a failure to save workflow instance state by providing a `StateSaveExceptionHandler` that returns `StateSaveExceptionHandling` objects:
    - Control which log level is used to log the exception.
    - Control whether the stack trace of the exception is logged or not.
    - Control how long the `WorkflowStateProcessor` should sleep before retrying.
  - Support in `CronWorkflow` to wait for child workflow instances created in `doWork` state method to finish before scheduling the next work. Return `NextAction.moveToStateAfter(waitForWorkToFinish, ...)` with some fail-safe waiting time instead of `NextAction.moveToState(schedule, ...)` to avoid immediate re-scheduling. When child workflows finish, they will wake up the parent workflow automatically, if it is still in the waiting state. Default implementation will check if any child workflows are still running, and keep waiting until they are all finished. Override `CronWorkflow.waitForWorkToFinishImpl` for custom logic.
  - Add `hasUnfinishedChildWorkflows` helper in `StateExecution` and `WorkflowInstanceService` to check if the workflow instance has any child workflow instances with any other status than `WorkflowInstanceStatus.finished`.
- `nflow-rest-api-common`, `nflow-rest-api-jax-rs`, `nflow-rest-api-spring-web`
  - `UpdateWorkflowInstanceRequest.businessKey` field was added to support updating workflow instance business key via REST API.
  - Added support for new query parameters `stateVariableKey` and `stateVariableValue` to `GET /v1/workflow-instance` to limit search query by state variable name and key. Only the latest value of the state variable of the workflow instance is used.
  - Fix REST API serialization of state variable values that are not valid JSON by failing the serialization on trailing tokens and resorting to string representation as expected.
- `nflow-explorer`
  - Added optional `config.js` properties (`htmlTitle`, `nflowLogoFile`, `hideFooter`)
  - Facelift for workflow instance properties
  - Dependency updates:
    - urijs 1.19.5
    - socket.io 2.4.1
- Database
  - Change `text` data types to `varchar(max)` for MS SQL Server

## 7.2.2 (2020-12-25)

**Highlights**

- `nflow-engine`
  - Handle exceptions if waking up parent workflow fails after updating workflow instance state.
- `nflow-explorer`
  - Remove "Save as PNG" button as it produced empty images. PR to restore functionality would be appreciated.

**Details**

- `nflow-engine`
  - Catch and log error when waking up parent workflow fails after updating workflow instance state. Failure in waking up parent workflow should not trigger a retry for the workflow instance update, as the update has already been done. As the parent is expected to handle situations where child workflow does not explicitly wake up the parent, it is ok to just log this error and continue.

## 7.2.1 (2020-12-23)

**Highlights**

- `nflow-engine`
  - Optimize fetching workflow instance with large history with many modified state variables.

- `nflow-rest-api-spring-web` and `nflow-netty`
  - Change REST API calls to use a dedicated thread pool for all blocking database operations to avoid blocking the netty EventLoop thread.

**Details**

- `nflow-engine`
  - Fix SQL performance / memory issue when getting single workflow instance with action state variables, when the instance has lots of actions with lots of state variables. The old code fetched all state variables of all actions of the instance, the new code only fetches the state variables for the actions that will be returned.
  - Fix instantiation of `@StateVar(instantiateIfNotExists=true) Mutable<Type>` - the result was incorrectly a Mutable wrapped in Mutable.
  - Fix potential resource leaks
  - Dependency updates:
    - spring 5.2.8
    - jackson 2.12.0
    - hikaricp 3.4.5
    - jodatime 2.10.8
    - mysql 8.0.20
    - node 12.16.2
    - netty 0.9.11
    - apache cxf 3.4.1
    - commons-lang3 3.11
    - hibernate validator 6.1.7.Final
    - mariadb 2.7.1
    - metrics 4.1.16
    - mssql 8.4.1.jre8
    - mysql 8.0.22
    - postgresql 42.2.18
    - swagger 1.6.2
    - jetty 9.4.35.v20201120
    - mockito 3.6.28
    - spotbugs 4.2.0
- `nflow-explorer`
  - Dependency updates:
    - autoprefixer 9.7.6
    - node-sass 4.14.1
    - http-proxy 1.18.1
    - ini 1.3.7
    - bl 1.2.3
- nflow-rest-api-spring-web
  - Change deendency from spring-web to spring-webflux to be able to use Project Reactor's types.
  - Introduce a thread pool in SchedulerService and wrap all blocking database calls in the REST API to it.

## 7.2.0 (2020-04-27)

**Highlights**

- Expedited clean shutdown for workflows that run many consequtive states.
- Add support for custom logic when nFlow engine thinks the workflow state processing may be stuck.
- Convert all exceptions to proper error response messages in all nFlow REST API endpoints. Applies to both `nflow-rest-api-jax-rs` and `nflow-rest-api-spring-web`.
- Support for Guice.

**Details**

- `nflow-engine`
  - When shutdown is requested, stop processing workflows immediately after the current state has been executed.
  - Add `WorkflowExecutorLister.handlePotentiallyStuck(Duration processingTime)` to support custom handling when nFlow engine thinks the workflow state processing may be stuck. If any registered listener implementation returns true from this method, nFlow will interrupt the processing thread. The default implementation returns false.
  - Throw `IllegalArgumentException` instead of `IllegalStateException` when trying to update workflow instance state to an invalid value.
  - Throw `IllegalArugmentException` instead of `RuntimeException` when trying to insert workflow instance with unknown type or with a state that is not a start state.
  - Make `StateVariableTooLongException` extend `IllegalArgumentException` instead of `RuntimeException`.
  - Fix SQL deadlocks in workflow instance polling for PostgreSQL with skip locked.
  - Add `EngineEnvironmentModule` and `EngineModule` for Guice support. Call `NflowController.start()` and `NflowController.stop()` to start and stop nFlow engine, as `nflow.autostart` and `nflow.autoinit` configuration options are not supported with Guice.
  - MySQL/MariaDB: use compressed table format for archives.
  - PostgreSQL/SQLServer: use partial (not null) indices for parent hierarchy.
  - PostgreSQL: tune fillfactors of tables and indices.
  - PostgreSQL: reorder table column order to minimize space lost on padding. Only affects new tables.
  - Drop `(type, external_id, executor_group)` unique constraint from `nflow_archive_workflow` table. Allows archiving workflow instances with same values multiple times. Only one instance is allowed in production table though.
  - Dependency updates:
    - spring 5.2.5
    - jackson 2.10.3
    - javassist 3.27.0
    - jetty 9.4.28
    - cxf 3.3.6
    - metrics 4.1.6
    - netty 0.9.6
    - swagger 1.6.1
    - lang3 3.10
    - mariadb 2.6.0
    - mssql 8.2.2
    - postgresql 42.2.10
    - junit 5.6.2
    - mockito 3.3.3
    - spotbugs 4.0.2
    - hibernate 6.1.4
    - commons-lang3 3.10
- `nflow-rest-api-jax-rs` and `nflow-rest-api-spring-web`
  - Convert `IllegalArgumentException` to `HTTP 400 Bad Request` with a valid JSON response body in all endpoints.
  - Convert `NflowNotFoundException` to `HTTP 404 Not Found` with a valid JSON response body in all endpoints.
  - Convert all other throwables to `HTTP 500 Internal Server Error` with a valid JSON response body in all endpoints.
- `nflow-explorer`
  - Dependency updates:
    - swagger-ui 2.2.10
    - es5-shim 4.5.14
    - npm 6.14.4
    - autoprefixer 9.7.5
    - grunt 1.1.0
    - grunt-contrib-imagemin 4.0.0

## 7.1.0 (2020-03-25)

**Highlights**

- `nflow-engine`
  - Add support for marking exceptions and workflow states as non-retryable. If processing the state method throws an exception, nFlow engine will check if it
    is allowed to retry. If not, the workflow instance will go directly to a failure/error state. See `NoRetryWorkflow` for example.

**Details**

- `nflow-engine`
  - Exceptions can be annotated with `@NonRetryable` to prevent retrying the state processing.
  - Add `isRetryable(Throwable thrown)` method to the `WorkflowState` interface with a default implementation that returns true when the thrown exception is not
    annotated with `@NonRetryable`.
  - Add default implementation for `WorkflowState.getDescription()` that returns the name of the state.

## 7.0.0 (2020-03-05)

**BREAKING CHANGES**

- Drop `nflow_workflow.root_workflow_id` column.
- Remove, add and update foreign key constraints and indices in nFlow database tables.
- `ArchiveService` and `ArchiveResource` (`/v1/archive`) are replaced by `MaintenanceService` and `MaintenanceResource` (`/v1/maintenance`).
- Change `WorkflowSettings.setHistoryDeleteableAfterHours(Integer)` to `WorkflowSettings.setHistoryDeleteableAfter(ReadablePeriod)` for more flexible configuration.
- `StateExecution.getAllChildWorkflows` does not return current state variables of child workflows anymore.
- `WorkflowStateProcessor` does not read child workflow IDs of processed workflow instances anymore.
- `QueryWorkflowInstances.Builder` does not query for current state variables by default anymore.
- `BulkWorklow` moved to `io.nflow.engine.workflow.curated` java package.

**Highlights**

- `nflow-engine`
  - Improve workflow instance archiving performance. Archiving has been in practice unusable in some scenarios.
  - Add support for deleting workflow instances, actions and state variables from production and archive tables.
  - Remove support for `nflow.executor.fetchChildWorkflowIds` configuration property.
  - Fix bug in stuck workflow instance processing detection when multiple states are processed consecutively by the same processor thread. Now the time counter is reset between each state.
  - Added abstract `CronWorkflow` that can be used to periodically execute a task.
  - Built-in support for periodically running maintenance to clean up workflow instances.

**Details**

- `nflow-engine`
  - `nflow_workflow.root_workflow_id` was only used in old archiving code, so it was removed as the new archiving logic does not need it anymore.
  - Removed unnecessary indices and foreign keys and added missing indices to improve nFlow database performance. See database update scripts for details.
  - Added name for all existing and new constraints in create scripts, if they did not have one yet. This is to make modify operations easier in future. All of these may not be covered in database update scripts.
  - See `MaintenanceService` and `MaintenanceConfiguration` for details on how to archive and delete workflow instances. The maintenance operations can now be limited by workflow type as well.
  - As ArchiveService is removed, the old functionality of `ArchiveService.archiveWorkflows(DateTime olderThan, int batchSize)` can now be achieved with
    `MaintenanceService.cleanupWorkflows(new MaintenanceConfiguration.Builder()
      .setArchiveWorkflows(new ConfigurationItem.Builder()
        .setOlderThanPeriod(new Period(olderThan, DateTime.now())
        .setBatchSize(batchSize)
        .build())
      .build)`
  - For example, `WorkflowSettings.setHistoryDeleteableAfterHours(12)` can now be achieved by `WorkflowSettings.setHistoryDeleteableAfter(Period.hours(12))`.
  - To get child workflows with state variables in a state method, use `StateExecution.queryChildWorkflows`.
  - To get all child workflow IDs in a state method, use `StateExecution.getAllChildWorkflows`.
  - New `MaintenanceWorkflow` that can be enabled by setting `nflow.maintenance.insertWorkflowIfMissing` property to true. On the first run the workflow is inserted and it will start to run periodically. Further configuration must be done by editing the two state variables of the workflow: `cron` for the scheduling and `config` for the `MaintenanceConfiguration` to execute.
    - The first time configuration can also be tuned with `nflow.maintenance.initial.cron`, `nflow.maintenance.initial.delete.olderThan`, `nflow.maintenance.initial.archive.olderThan` and `nflow.maintenance.initial.deleteArchived.olderThan`
  - Dependency updates:
    - spring 5.2.4
    - jersey 2.30.1
    - metrics 4.1.3
    - netty 0.9.5
    - mockito 3.3.0
    - spotbugs 4.0.0
- `nflow-explorer`
  - Dependency updates:
    - angular extra libraries 1.7.9
    - angular-ui-router 1.0.25
    - dagre-d3 0.6.4
    - node-sass 9.7.4
    - karma-jasmine 3.1.1
    - autoprefixer 9.7.4
    - node v12.16.1
    - npm 6.13.7

## 6.2.0 (2020-02-11)

**Highlights**

- `nflow-engine`
  - Improve child workflow final state execution speed by caching the parent workflow type. See configuration details below.
  - Add optional performance improvement to state execution. See configuration details below.
  - Optimize workflow instance polling code.

**Details**

- `nflow-engine`
  - Workflow type cache size can be set using `nflow.db.workflowInstanceType.cacheSize` property. Default is 10000.
  - Set property `nflow.executor.fetchChildWorkflowIds` to `false` (recommended) to avoid reading child workflow IDs when executing a state. If access to child workflow instances is needed, they can be fetched using `StateExecution` interface. This will be the default in 7.0.0 release.
  - Automatically disable batch updates if batch update returns unsupported values.
  - Fetch optimistic locked list of workflow instance IDs in a separate transaction from the modify phase. This should reduce the risk of deadlocks in databases.
  - Tune batch status handling to consider status a failure if more than one row were modified.
- Dependency updates:
  - spotbugs-annotations 4.0.0-RC3
  - mssql 8.2.0.jre8
  - jetty 9.4.26.v20200117
  - mariadb 2.5.4
  - postgresql 42.2.10
  - hibernate-validator 6.1.2.Final
- Maven plugin updates:
  - spotbugs 4.0.0-RC3

## 6.1.0 (2020-01-23)

**Highlights**

- `nflow-engine`
  - Check that state variable value fits into the database column
  - Fix performance problems when querying workflows by only fetching state variables when requested

**Details**

- `nflow-engine`
  - Verify on startup that connections returned by `DataSource` used by nFlow have auto commit enabled. nFlow may not work correctly without it.
  - Throw `StateVariableValueTooLongException` if a state variable value that does not fit into the database column is detected. Checked in `StateExecution.setVariable`, `StateExecution.addWorkflows`, `StateExecution.addChildWorkflows`, `WorkflowInstanceService.insertWorkflowInstance` and when creating a new or updating an existing instance via REST API.
    If the exception is thrown during state processing and not handled by the state implementation, nFlow engine will catch the exception and retry state processing after delay configured by property `nflow.executor.stateVariableValueTooLongRetryDelay.minutes` (default is 60).
  - Fix honoring of `includeCurrentStateVariables` flag in `WorkflowInstanceService.listWorkflowInstances`. This caused major slowness when using bulk workflows.
    To preserve the existing (incorrect) default behaviour in backwards compatible way the default value in `QueryWorkflowInstances.Builder` is changed to `true`. The REST API is unaffected.
    Especially in workflows with many children that use the `StateExecution.getAllChildWorkflows` method the performance impact can be high. Before 7.0.0 release, it is recommended to use `StateExecution.queryChildWorkflows(new QueryWorkflowInstances.Builder().setIncludeCurrentStateVariables(false).build())` if state variables are not needed.
  - Dependency updates:
    - jetty 9.4.25.v20191220
    - junit4 4.13
    - mariadb 2.5.3
    - spotbugs 4.0.0-beta4
    - spotbugs-annotations 4.0.0-beta4
    - swagger 1.6.0
    - hikaricp 3.4.2
    - jackson 2.10.2
    - jersey 2.30
    - mockitor-junit-jupiter 3.2.4
    - metrics 4.1.2
    - mockito 3.2.4
    - mysql 8.0.19
    - postgresql 42.2.9
    - netty 0.9.4.RELEASE
    - reflections 0.9.12
    - spring 5.2.3.RELEASE
    - junit5 5.6.0
    - apache-cxf 3.3.5
- `nflow-rest-api`
  - REST API returns HTTP 400 in case the state variable value is too long when inserting a new or updating an existing workflow instance
  - Exception mappers return JSON objects instead of raw strings
- `nflow-explorer`
  - Dependency updates:
    - angular 1.7.9
    - chart.js 2.9.3
    - karma 4.4.1
    - node-sass 4.13.0
    - node v12.13.1
    - npm 6.13.1
- Maven plugins
  - Dependency updates:
    - frontend 1.9.0
    - assembly 3.2.0
    - asciidoctor 2.0.0-RC.1
    - deploy 3.0.0-M1
    - enforcer 3.0.0-M3
    - install 3.0.0-M1
    - jar 3.2.0
    - site 3.8.2
    - source 3.2.1
    - surefire 3.0.0-M4

## 6.0.0 (2019-11-26)

**Highlights**

- Add priority to workflow instances
- Use constructor injection instead of field or setter injection in nFlow classes
- Separate workflow definition scanning from `WorkflowDefinitionService`
- Remove deprecated `WorkflowInstanceInclude.STARTED` enum value
- Remove deprecated `AbstractWorkflowExecutorListener`, use `WorkflowExecutorListener` instead
- Remove deprecated `WorkflowInstance.setStarted`, use `WorkflowInstance.setStartedIfNotSet` instead
- Add MariaDB support
- Add Kotlin example using nFlow with Spring Boot, and integrated nFlow Explorer
- Expose wakeup via REST-API
- Update database indices to match workflow instance polling code
- Add new configuration option `nflow.db.disable_batch_updates` to work around some Galera oddities

**Details**

- `nflow-engine`
  - Add `priority` two byte integer to the `nflow_workflow` table. When the dispatcher chooses from many available scheduled workflow instances it primarily (unfairly) picks the workflow instances with the largest priority values, and for workflows with the same priority, the ones with oldest `next_activation` timestamp. Priority defaults to 0 and can also be negative. Default priority value for the new workflow instances can be set per workflow definition (`WorkflowSettings.Builder.setDefaultPriority`), and overridden per workflow instance (`WorkflowInstance.Builder.setPriority`). Requires database migration, see database update scripts for details.
  - Separate workflow definition scanning from `WorkflowDefinitionService` by introducing `WorkflowDefinitionSpringBeanScanner` and `WorkflowDefinitionClassNameScanner`. This allows breaking the circular dependency when a workflow definition uses `WorkflowInstanceService` (which depends on `WorkflowDefinitionService`, which depended on all workflow definitions). This enabled using constructor injection in all nFlow classes.
  - Add `disableMariaDbDriver` to default MySQL JDBC URL so that in case there are both MySQL and MariaDB JDBC drivers in the classpath then MariaDB will not steal the MySQL URL.
  - Add support for `nflow.db.mariadb` profile.
  - Update database indices to match current workflow instance polling code.
  - Create indices for foreign keys in MS SQL database.
  - Fix create database scripts to work with empty database.
  - Add `nflow.db.disable_batch_updates` (default `false`) configuration parameter to make it possible to force use of multiple updates even if batch updates are supported by the database. This is needed on some Galera systems that cannot handle batch updates correctly.
  - Dependency updates:
    - reactor.netty 0.9.1.RELEASE
    - jackson 2.10.1
    - mysql-connector-java 8.0.18
    - mariadb jdbc 2.4.4
    - postgresql jdbc 42.2.8
    - mssql-jdbc 7.4.1.jre8
    - metrics 4.1.1
    - junit5 5.5.2
    - hikaricp 3.4.1
    - jetty 9.4.20.v20190813
    - apache-cxf 3.3.4
    - slf4j 1.7.29
    - spring 5.2.1.RELEASE
    - hibernate-validator 6.1.0.Final
    - joda-time 2.10.5
    - swagger 1.5.24
    - mockito 3.1.0
    - hamcrest 2.2
    - h2 1.4.200
    - javassist 3.26.0-GA
    - jetty 9.4.21.v20190926
- `nflow-explorer`
  - Dependency updates
    - nodejs 10.16.3
    - npm 6.11.3
    - lodash 4.7.15
- `nflow-examples`
  - Update Spring Boot examples' dependencies
    - Spring Boot 2.1.7.RELEASE
    - nFlow 5.7.0
    - Gradle 5.5.1
- New REST-API endpoint to wake up workflow instance sleeping in specified states:
  PUT /nflow/api/v1/workflow-instance/5/wakeup
- Improve error logging in WorkflowStateProcessor.
- Replace FindBugs with SpotBugs.
- Drop index from main table that was only used for archiving purposes.
- Increase workflow instance and action identifiers in code to 64 bits for future proofing. Database schema is not changed for now, but the columns can be altered later (to bigints) if needed.

## 5.7.0 (2019-06-06)

**Highlights**

- Added `started` timestamp to workflow instance table (requires database update)
- Deprecated WorkflowInstanceInclude.STARTED enum value
- Deprecated `AbstractWorkflowExecutorListener`, use `WorkflowExecutorListener` instead
- Allow easily starting nflow-engine for embedding via `NflowEngine` class
- Added `WorkflowLogContextListener` for setting generic workflow properties to SLF4J log context and logging state variables when processing any state of any workflow instance

**Details**

- `nflow-engine`
  - Add started timestamp to workflow instance table. This makes the instance queries much faster when instances have lots of actions, as there is no need to join the nflow_workflow_action table to the query anymore.
  - Deprecated WorkflowInstanceInclude.STARTED enum value. This is not needed anymore, since the started timestamp is always read from the database when the instance is loaded.
  - Moved default implementations for `WorkflowExecutorListener` interface methods from the abstract class to the interface.
  - Fixed bug with dropping non-existent index in PostgreSQL create script.
- Dependency updates:
  - reactor.netty 0.8.8.RELEASE
  - jetty 9.4.18.v20190429
  - javassist 3.25.0-GA
  - mysql-connector-java 8.0.16
  - mssql-jdbc 7.2.2.jre8
  - metrics 4.1.0
  - spring 5.1.7.RELEASE
  - hibernate.validator 6.0.15.Final
  - cxf 3.3.2
  - joda-time 2.10.2
  - commons-lang3 3.9
  - jackson 2.9.9
  - junit 5.4.1
  - mockito 2.27.0
- `nflow-explorer`
  - Dependency updates

## 5.6.0 (2019-05-21)

**Highlights**

- Support non-enum WorkflowStates to enable, for example, Kotlin workflow definitions by extending AbstractWorkflowDefinition.

**Details**

- Dependency and plugin updates:
  - spring 5.1.6.RELEASE
  - reactor.netty 0.8.6.RELEASE
  - jetty 9.4.17.v20190418
- `nflow-engine`
  - Retry workflow state processing until all steps in nFlow-side are executed successfully. This will prevent workflow instances from being locked in `executing` status, if e.g. database connection fails after locking the instance and before querying the full workflow instance information (`WorkflowStateProcessor`).
  - Fix #306: create empty ArrayList with default initial size.
  - Log more executor details on startup.
  - Fix #311: Replace references to WorkflowDefinition with AbstractWorkflowDefinition to support non-enum WorkflowStates
  - Use name() instead of toString() when getting workflow instance initial state name.

## 5.5.0 (2019-04-04)

**CRITICAL BUG**
This release contains a bug (#306, introduced in 5.4.1) which may cause OutOfMemory errors while fetching child workflow IDs. We recommend to update to 5.6.0 as soon as possible.

**Highlights**

- Introduce possibility to temporarily stop polling for new workflow instances by invoking pause() on WorkflowLifecycle, continue polling with resume(), and check pause status with isPaused().

**Details**

- Update libraries for nFlow Explorer. Includes fix for morgan library security issue.
  - <https://github.com/NitorCreations/nflow/network/alert/nflow-explorer/package-lock.json/morgan/open>
- Fix travis build to actually run unit tests for nflow-explorer module.
- Add pause(), resume() and isPaused() to WorkflowLifecycle, to pause and resume workflow instance polling in a running nFlow.

## 5.4.1 (2019-03-18)

**CRITICAL BUG**
This release introduced issue #306 which may cause OutOfMemory errors while fetching child workflow IDs. We recommend to update to 5.6.0 as soon as possible.

**Highlights**

- Introduce BulkWorkflow which can be used or extended to handle mass of child workflows without overloading the system.
- Introduce new workflow instance state type `wait`. Child workflow instances automatically wake up the parent when the parent is in a `wait` state and the child enters an `end` state.
- Allow creating workflows via REST API with null activation time (by setting `activate = false`).
- Allow creating child workflows via REST API (by setting `parentWorkflowId`).

**Details**

- See `BulkWorkflowTest` and `DemoBulkWorkflow` for examples on how to use bulk workflows
- Support boxed primitives (Integer, Float etc) with @StateVar
- nFlow Explorer: Library updates to `lodash` 4.17.11, `moment` 2.24.0 and `extend` 3.0.2
  Earlier lodash versions had this security vulnerability: <https://nvd.nist.gov/vuln/detail/CVE-2018-16487>
- Use select distinct when getting preserved actions while cleaning workflow instance history
- Dependency and plugin updates:
  - slf4j 1.7.26
  - spring 5.1.5.RELEASE
  - hamcrest 2.1
  - reactor.netty 0.8.5.RELEASE
  - swagger 1.5.22
  - mockito 2.24.5
  - io.dropwizard.metrics 4.0.5
  - mysql-connector-java 8.0.15
  - mssql-jdbc 7.2.1.jre8
  - hikaricp 3.3.1
  - maven-surefire 2.22.1
  - jetty 9.4.15.v20190215
  - h2 1.4.199
- Fix workflow history cleanup to keep the actions that hold the latest values of state variables
- nFlow Explorer: Custom content to workflow definition and workflow instance pages.
- nFlow Explorer: Executors page to use standard time formatting in tooltips
- nFlow netty: Add support for registering Spring ApplicationListeners
- nFlow jetty: Replace deprecated NCSARequestLog with CustomRequestLog
- Fix `WorkflowLifecycle.stop()` blocking forever if `nflow.autostart=false` and `WorkflowLifecycle.start()` not called

## 5.3.3 (2019-02-04)

**Details**

- Build using correct Java class version (was broken in 5.3.2)

## 5.3.2 (2019-02-04)

**Details**

- Fix workflow history cleanup to work also with MySQL 5.7
- Upgraded Spring to version 5.1.4.RELEASE

## 5.3.1 (2019-01-13)

**Details**

- Expose workflow instance history cleanup delay in REST API and show it in Explorer (workflow definition -> settings)
- Preserve actions that are parent actions for child workflows in workflow history cleanup (otherwise cascade foreign key deletes also the children)

## 5.3.0 (2019-01-03)

**Highlights**

- Add experimental DB2 support

**Breaking changes**

- nFlow `Datasource` uses now underlying database specific `Driver`s instead of `DataSource`s.
  Make a corresponding change, if you have customized `nflow.db.*.driver` parameters.

**Details**

- Popup notifications from workflow instance updates, network and authentication issues in Explorer
- Upgraded Spring to version 5.1.3.RELEASE
- Workflow instance history (actions, states) cleanup as part of state processing, configurable through `WorkflowSettings`

## 5.2.0 (2018-11-20)

**Highlights**

- Add `stopped` field to executor data. In database, REST API and nFlow Explorer. Requires database migration.
- Support Azure AD authentication in Explorer (see `nflow-explorer/src/config.js` for configuration options)

**Details**

- Travis CI no longer runs tests with Oracle JDK 10. Only oraclejdk8 and openjdk11 are currently running Travis CI tests.
- Upgraded Spring to version 5.1.2.RELEASE
- Explorer displays a link in the header based on `returnUrl` and `returnUrlLabel` parameters in the Explorer opening URL
- nflow-netty's StartNflow interface changed to match nflow-jetty's
- Automatic refresh for workflow instance page in Explorer
- Downgrade org.reclections:reflections to 0.9.10 due to excessive logging in nflow-jetty startup when using 0.9.11

## 5.1.0 (2018-10-18)

**Highlights**

- Multiple bug fixes to nFlow Explorer, including Google Chrome crash fix
- Merge nFlow Explorer to nFlow repository

**Details**

- `nflow-engine`
  - Allow non-final error states in workflow definitions
- nFlow Explorer
  - Fix Google Chrome crash on workflow graph visualization (e.g. switching between parent and child workflow instances crashed Chrome)
  - Fix interaction between selected workflow graph node, action history row and manage state selection
  - Fix execution phases -graph in radiator of workflow definition
  - Bar chart in active instances of workflow definition: vertical to horizontal orientation, removed filters and formatting options
  - Enable pan and zoom in workflow graphs
- Run tests in Travis CI also with OpenJDK 11
- Upgraded Spring to version 5.1.0.RELEASE

## 5.0.1 (2018-09-14)

**Highlights**

- Use [nFlow Explorer version 1.2.8](https://github.com/NitorCreations/nflow-explorer/releases/tag/v1.2.8)

## 5.0.0 (2018-09-11)

**Highlights**

- Fix to work with Spring Boot 2.x and Spring 5.x
- Support for MS SQL database
- Support REST API based on spring-web in addition to JAX-RS.
- Experimental support for the [Netty server](https://netty.io/)

**Breaking changes**

- Renamed JAX-RS REST API project from `nflow-rest-api` to `nflow-rest-api-jax-rs`.
  - By default, the JAX-RS paths were changed from `/nflow/v1/*` to `/v1/*`.
- `nflow-jetty` now serves all paths under `/nflow/*`. The new paths are as follows:
  - /nflow/api/v1           -> API v1 (was: /api/nflow/v1)
  - /nflow/api/swagger.json -> Swagger config (was: /api/swagger.json)
  - /nflow/ui               -> nFlow statics assets
  - /nflow/ui/explorer      -> nFlow UI (was: /explorer)
  - /nflow/ui/doc           -> Swagger UI (was: /doc)
  - /nflow/metrics          -> metrics and health checks (was: /metrics)
- Removed the following `nflow-jetty` configuration properties:
  - `nflow.swagger.basepath`
  - `nflow.api.basepath`
- `nflow-jetty` Swagger UI no longer by default searches the entire classpath for Swagger annotations.
  - The behaviour can be controlled via the parameter `nflow.swagger.packages`.

**Details**

- Split nflow-rest-api into `nflow-rest-api-jax-rs` and `nflow-rest-api-spring-web` to reflect the targeted framework
- Add configuration parameter `nflow.autoinit` (defaults to true) that can be used to prevent database access on Spring inialization.
- `nflow-rest-api-jax-rs`:
  - Change endpoint paths for workflow instance: /v1/workflow-instance/{id} -> /v1/workflow-instance/id/{id}
- `nflow-server-common`:
  - Use nFlow Explorer version 1.2.7 (nFlow REST API path changes)
- Experimental new module `nflow-netty`
  - Based on [Spring WebFlux](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html#webflux) and Netty.
  - Serves a limited subset of `nflow-jetty` paths with REST API under `/nflow/api/v1` and nflow explorer under `/nflow/ui/explorer`.
- `nflow-jetty`
  - Added configuration parameter `nflow.swagger.packages` (defaults to `io.nflow.rest`), that controls which packages are searched for Swagger annotations.
  - Removed parameters `nflow.swagger.basepath` and `nflow.api.basepath` as everything is now prefixed under `/nflow/*`, which should remove the need to control the basepaths.

## 4.2.0 (2017-05-16)

**Highlights**

- Set state variables when inserting or updating workflow instance via REST API
- Control which properties are loaded when getting workflow instance with WorkflowInstanceService

**Details**

- nflow-engine:
  - Control which properties are loaded when getting workflow instance with WorkflowInstanceService: workflow started timestamp, child workflow identifiers, current state variables, actions and action state variables.
- nflow-jetty:
  - Use nFlow Explorer version 1.2.5 (support for setting workflow instance state variables)
  - Fix <https://github.com/NitorCreations/nflow/issues/212>: make JAXRS server address configurable
- nflow-rest-api:
  - Set state variables when inserting or updating workflow instance

## 4.1.0 (2017-03-31)

**Highlights**

- Support workflow instance signals (see details below)
- Make MAX_SUBSEQUENT_STATE_EXECUTIONS configurable per workflow definition and state
- Workflow instance builder now supports putting state variables with optional value
- Add typed getStateVariable methods to WorkflowInstance (similar to StateExecution.getStateVariable methods)
- Add method to get the (optional) parent workflow instance id to StateExecution
- Fix <https://github.com/NitorCreations/nflow/issues/217>

**Details**

- nflow-engine:
  - Support for getting and setting workflow instance signal value. Signals may be used by workflow state implementations, for example for interrupting long running workflow state executions. Workflow definitions may document supported signal values. When an unsupported signal value is set, a warning is logged.
- nflow-jetty:
  - Use nFlow Explorer version 1.2.4 (support for workflow instance signals)
- nflow-rest-api:
  - Support for getting and setting workflow instance signal value
  - Support for getting supported signal values of workflow definition
  - When getting workflow actions, return empty array instead of null when instance has no actions

## 4.0.0 (2016-10-28)

**Highlights**

- Rename com.nitorcreations.nflow package to io.nflow
- Require Java 8 (e.g. Java 7 is not supported anymore)
- Wake up parent workflow only if it is in expected state

**Details**

- nflow-engine:
  - Add human-readable toString method to all DTO classes
  - When waking up parent workflow, expected states can be defined. If the state is not as expected, parent workflow is not woken up.
- nflow-jetty:
  - Use nFlow Explorer version 1.2.3

## 3.3.0 (2016-05-27)

**Highlights**

- Fixes to nflow-rest-api CORS header filter
- Fixes to query workflow instances service

**Details**

- nflow-engine:
  - Filter query workflow instances result by executor group
  - Query workflow instances returns latest instances first
- nflow-rest-api:
  - CorsHeaderContainerResponseFilter is applied to nFlow REST API resources only
  - CorsHeaderContainerResponseFilter can be disabled via configuration (nflow.rest.cors.enabled=false)
  - Allowed CORS headers can be configured by setting nflow.rest.allow.headers
- nflow-jetty:
  - Use nFlow Explorer version 1.2.1

## 3.2.0 (2016-04-29)

**Highlights**

- Support for not saving an action when workflow instance is processed
- Support for limiting the number of actions returned when getting workflow instance via REST API
- Add StateExecution.getVariable(name, type, default) method

**Details**

- nflow-engine:
  - Support for not saving an action when workflow instance is processed by calling StateExecution.setCreateAction(false)
  - Add StateExecution.getVariable(name, type, default) method. Also change StateExecution.getVariable(name, type) so that it returns null when variable is not set instead of throwing a NullPointerException.
  - Adding a new workflow instance wakes the dispatcher thread if it is sleeping and the queue is not full
  - Set nflow_executor.active and nflow_executor_expires when inserting new executor to database, do not accept null values for these columns anymore
- nflow-rest-api:
  - Support for limiting the number of actions returned when getting workflow instance via REST API. The latest actions are returned first.
- Other:
  - Fix or suppress all FindBugs warnings

## 3.1.1 (2016-04-08)

**Details**

- nflow-engine:
  - Do not block shutdown when marking node as not running fails
  - Use batch updates when Oracle database server version is 12.1 or newer
  - Fix automatic database creation to work with Oracle database

## 3.1.0 (2016-04-01)

**Highlights**

- Log stack traces of executors that may be stuck
- Oracle fixes

**Details**

- nflow-engine:
  - Log stack traces for executor threads that may be stuck (nflow.executor.stuckThreadThreshold.seconds)
  - Mark node not running on graceful shutdown
  - Do not use batch updates when using Oracle database
  - Do not set nflow.db.username and nflow.db.password properties in nflow-engine.properties because they override database type specific properties
  - Lower log levels of some log entries that are not that important
- nflow-jetty:
  - Use nFlow Explorer version 1.2.0
- source:
  - Add package level javadocs

## 3.0.0 (2016-02-26)

**Highlights**

- Easier to embed nflow-rest-api to applications
- Production use support features for nflow-jetty

**Details**

- nflow-engine:
  - Independent workflows can be created in state methods (StateExecution.addWorkflows())
  - Added service for checking database connection status (HealthCheckService)
  - Support for MySQL database 5.7.x
  - fixed: workflow instance recovery functionality (broken by version 2.0.0)
  - fixed: Oracle database schema
- nflow-rest-api:
  - **_breaking change:_** Prefixed operation paths by "/nflow" (e.g. /v1/statistics -> /nflow/v1/statistics)
  - Support for Jersey JAX-RS implementation
  - **_breaking change:_** Moved exception mappers to nflow-jetty (BadRequestExceptionMapper, CustomValidationExceptionMapper, NotFoundExceptionMapper)
  - Improved Swagger documentation
- nflow-jetty:
  - New configuration properties:
    - nflow.jetty.accesslog.directory: access log directory (default "log")
    - nflow.swagger.basepath: Swagger basepath for services (default "/api")
    - nflow.external.config: location for external configuration (default undefined)
  - Added metrics and health check endpoints from [Dropwizard](http://metrics.dropwizard.io/) to /metrics -context
- nflow-metrics:
  - **_breaking change:_** No longer defines MetricRegistry bean (must be injected from outside)
  - Added database check feature for health checks (DatabaseConnectionHealthCheck)

## 2.0.0 (2015-11-06)

**Highlights**

- Support for child workflows
- WorkflowExecutorListeners are now implemened as a listener chain. The listeners may now skip the actual execution of a state method. Useful e.g. for locking.
- Support for archiving old, finished workflow instances

**Details**

- Increase nflow_executor.host length to 253 characters in database. It can now contain a full DNS name.
- When a database is created, nFlow writes a log message about it
- Experimental support for Oracle database
- Added new Maven module for performance tests
- Added WorkflowInstanceAction.id
- Final state methods cannot return value anymore
- Remove deprecated fields: WorkflowInstanceAction.workflowId, WorkflowInstanceService.updateWorkflowInstanceAfterExecution, WorkflowInstance.processing, WorkflowInstance.owner, WorkflowState.getName()
- Small bug fixes and enhancements

## 1.3.0 (2015-04-14)

**Highlights**

- Introduced workflow instance status, which indicates the execution state (created, inProgress, executing, paused, stopped, finished, manual) of workflow instance
- Added REST API services for pausing, resuming and stopping workflow instances
- Restructured workflow definition statistics to return workflow instance status counts for workflow instance states

**Details**

- nflow-engine:
  - Use more optimal SQL when polling workflows when database supports update returning syntax
  - Only rollback poll operation when no workflows could be allocated for executing (when multiple pollers compete for same workflows)
  - Allow configuring executor queue length with _nflow.dispatcher.executor.queue.size_
  - nflow.transition.delay.waiterror.ms parameter was splitted to nflow.transition.delay.error.min.ms and nflow.transition.delay.error.max.ms
  - Add field `nflow_instance_action.type` that contains type of action:
    - _stateExecution_ - for actions created with normal execution. This is also set for old actions created before this feature.
    - _stateExecutionFailed_ - for actions where execution failed due thrown exception or retry count was exceeded.
    - _externalChange_ - for changes created externally via API.
    - _recovery_ - to indicate that the workflow instance was recovered after some executor died.
  - Use more optimal SQL when updating workflows when database supports updateable cte syntax
  - Automatically abbreviate state text for workflow instance and workflow instance action based on field size in database
  - Added WorkflowInstance.status (created, in_progress, executing, manual, finished, paused, stopped) for workflow instances
  - Removed WorkflowInstance.processing which is now replaced by WorkflowInstance.status
  - Workflow instance state text is now always set to a meaningful value when the instance is updated
  - Make most configuration properties required and remove the default values from the source code
  - Added missing default values to the configuration files
  - Improved workflow definition statistics query performance and results
  - Retry processing of a workflow instance that has unknown state after some delay (one hour by default, configurable)
  - Move workflow instance to error state when a state processing method returns an invalid next state
- nflow-rest-api:
  - Added support for user-provided action description when updating a workflow instance
  - Added missing configuration options with default values
  - Added support for Action.type
  - Added service to pause, resume and stop the execution of the workflow instance
  - Make most configuration properties required and remove the default values from the source code
  - Added missing default values to the configuration files
  - Moved workflow definitions statistics to /statistics/workflow/{workflow-definition-type} and return statistics per workflow state and status
- nflow-jetty:
  - added missing configuration options with default values
  - Make most configuration properties required and remove the default values from the source code
  - Added missing default values to the configuration files
  - Use nFlow Explorer version 0.0.7

## 1.2.0 (2014-12-23)

**Highlights**

- nFlow explorer (user interface) beta-version added
- workflow definitions are persisted, and persisted undeployed definitions are returned by REST API
- services for querying executor group and workflow definition statistics

**Details**

- nflow-engine:
  - workflow initial state must be of type "start"
  - workflow error state must be of final ("end" or "manual")
  - workflow instance cannot be externally updated (WorkflowInstanceService.updateWorkflowInstance), when being processed by nFlow executor
  - persists workflow definitions to database during startup (nflow_workflow_definition-table required)
  - internal components annotated by @NFlow (required e.g. for injecting application datasource to nflow)
  - does not start anymore, if transactions are not enabled
  - defining contradictory failure transitions using permit() no longer allowed
  - bug fixes:
    - theoretical problem in optimistic locking of instance polling
    - binary backoff integer overflow when calculating next activation after 15 retries
- nflow-rest-api:
  - return http code 404, when the requested object is not found
  - /v1/workflow-definition (GET)
    - returns persisted workflow definition, if the definition exists (or has existed) within the executor group, but is not deployed to the queried nFlow installation
  - /v1/workflow-definition/{type}/statistics (GET)
    - new resource for retrieving counts of workflow instances in different states
  - /v1/workflow-instance, /v1/workflow-instance/{type} (GET)
    - returns new workflow instance fields: started, created, modified, retries and actions[n].executor_id
    - added query parameter limit search result size (maxResults)
  - /v1/workflow-instance (PUT)
    - returns http code 409, if the instance is currently being processed by nFlow executor
    - bug fix: updating only next activation without state change works now
  - /v1/statistics (GET)
    - new resource for retrieving workflow instance queue size and lag from target activation times
- nflow-jetty:
  - added nflow-explorer user interface beta-version
    - search, manage and visualize workflow instances
    - visualize workflow definitions
    - visualize and monitor instance statistics per definition
  - Swagger runtime dependency removed: service descriptions are generated in compile time to nflow-rest-api -module and served by nflow-jetty
  - tuned web contexts
    - /api/v1/: nFlow REST API version 1
    - /doc/: nFlow REST API Swagger descriptions
    - /explorer/: nflow-explorer user interface

## 1.1.0 (2014-10-16)

- nflow-engine
  - added executor_id to table nflow_workflow_action and exposed executor_ids in WorkflowInstanceService
  - exposed workflow executors through WorkflowExecutorService
  - state handling logic changes:
    - stop in non-final state puts workflow to error state
    - process error state handler method after exceeding max retries, unless workflow instance was already in error state
    - fix: obey maxRetries when NextAction.retryAfter(...) is used
    - final state handler methods should return void instead of NextAction (in 2.0.0 returning NextAction will throw exception)
  - expose new fields through StateExecution: workflow instance id, workflow instance external id
  - insert WorkflowInstanceAction for each recovered WorkflowInstance
  - deprecated (removed in 2.0.0):
    - WorkflowState.getName() (use name() instead)
    - workflow instance "owner" (new term: "executor group")
    - WorkflowInstanceAction.workflowId (new field: workflowInstanceId)
  - internal:
    - renamed WorkflowExecutor->WorkflowStateProcessor, WorkflowExecutorFactory->WorkflowStateProcessorFactory
    - use configured value for workflow dispatcher awaitTermination
- nflow-rest-api
  - added filter for adding CORS headers
  - exposed state variables in REST API
  - exposed workflow executors through REST API
  - store requestData under key "requestData" (previously: "req")
- nflow-jetty
  - enabled transactions using DataSourceTransactionManager
  - swagger-tuning:
    - nFlow branding (titles, favicons, links, etc)
    - configure basepath through swagger.basepath.* -properties

## 1.0.0 (2014-09-13)

- nflow-engine
  - New API between nflow-engine and workflow implementations (StateExecution --> NextAction)
  - Added JavaDoc to public API
  - Support for multiple start states
  - Disallow overloading state methods in WorkflowDefinitions
  - Add executor_group to nflow_workflow_uniq index
  - Change nflow_workflow.external_id to not null in database
  - Use binary backoff for errors by default. Add builder for WorkflowSettings.
  - Set nflow_workflow.state_text only when retrying
  - Rename instantiateNull to instantiateIfNotExists (@StateVar annotation)
  - Check that busy loop next activation is never before now plus small activation delay
- nflow-rest-api
  - REST API from v0 to v1 context
  - Add externalId to ListWorkflowInstanceResponse
- nflow-tests
  - Use fail-fast rule for integration tests
- Code cleanup
  - Changed bean names to camelCase
  - Replace System.currentTimeMillis with DateTimeUtils.currentTimeMillis

## 0.3.1 (2014-08-19)

- Do not log exception, when "Race condition in polling workflow instances detected" happens
- Make dispatcher wait "random(0,1) * short wait time" after race condition (so that probability for race condition lowers in the next poll)
- Sort workflow instances by id before trying to reserve them in dispatcher (otherwise deadlocks may occur)
- Removed pollNextWorkflowInstanceIds from nflow-engine public API

## 0.3.0 (2014-08-14)

- Spring 3.2.x compatibility (previously only 4.0.x)
- Divided nflow-engine API to internal and public java packages
- Added 'executor group' concept: nFlow engines update heartbeat in database; workflow instances reserved for dead engines are auto-recovered
- integration to metrics library <http://metrics.codahale.com/>
- Starting nFlow engine through Spring lifecycle listener
- Allow custom ThreadFactory for creating nFlow threads
- Handle request data attached to workflow instances as state variable
- Timestamps (created, modified, etc) always set by database
- Splitted RepositoryService into WorkflowInstanceService and WorkflowDefinitionService
- Service for waking up workflow instances
- REST API: always return timestamps in ISO-8601 format
- Use 'official' JodaModule for DateTime (de)serialization
- Workflow instance idempotency management moved from nflow-rest to nflow-engine
- Support for legacy MySql databases (5.5 or below)
- Support for MariaDB 5.5.5
- Coveralls - GitHub integration
- Manual and end states no longer require handler methods; unexistent handler method causes workflow instance to be descheduled
- If no next state defined, workflow instance is put to error state
- Bug fix: state variables were saved multiple times, if the next workflow step was immediately executed

## 0.2.0 (2014-06-14)

- Choose database through Spring profile (nflow.db.h2, nflow.db.mysql, nflow.db.postgresql)
- Improved workflow instance dispatcher
- Improved integration test framework (nflow-tests)
- Increased unit test coverage
- Travis CI build against all supported databases for both openjdk7 and oraclejdk8
- Custom serialization through JacksonJodaModule instead of NflowJacksonObjectMapper
- Support for MySql 5.5.x

## 0.1.0 (2014-05-30)

- Initial public version
