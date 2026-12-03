This document is meant to help you migrate your applications to Spring Batch 6.0. Spring Batch 6 does *not* change the minimum required Java version which remains Java 17+.

❗ Heads-up: While we tried to carefully list all changes here, we might have missed an API or two. If that is the case, then please open an issue by reporting the missing information and we will update this migration guide accordingly.

❗ Migration support: if you still need help migrating your application to Spring Batch 6, please open a "Migration Support" request in [GitHub Discussions](https://github.com/spring-projects/spring-batch/discussions/categories/migration-support) and we will help you there.

# Major changes

## Dependencies upgrade

Spring Batch 6 upgrades its Spring dependencies to the following versions:

* Spring Framework 7
* Spring Integration 7
* Spring Data 4
* Spring AMQP 4
* Spring for Apache Kafka 4
* Micrometer 1.16

## Batch domain model changes

The Batch domain model was redesigned towards immutability. This had the following consequences in terms of API changes:

- It is not possible to re-assign an ID to any class extending `org.springframework.batch.core.Entity` (ie `JobInstance`, `JobExecution`, etc)
- Entity IDs have been changed from the wrapper `Long` type to the primitive `long` type. This is to avoid nullability issues in the `JobRepository` and `JobOperator` APIs
- It is not possible to create orphan entities anymore (ie a job execution without a parent job instance, or a step execution without a parent job execution)
- It is not possible to query for "shallow" entities anymore (as in v5). Querying the job repository for an entity will return the entity and its siblings. We do not recommend keeping references to many job instances in memory, and a careful retention policy is now required on the client side. This issue is a no problem when following the best practice of running a single job in its own JVM.
- It is not possible to create batch artefacts (item readers, writers, etc) with default constructors + setters + `afterPropertiesSet` call. Required dependencies must now be specified at construction time.
- `JobParameter` is now a record (immutable by design/construction) and encapsulates the parameter name (which was previously the key of the `Map<String, JobParameter>` that backs the `JobParameters` class)

## Infrastructure beans configuration

### Changes related to `@EnableBatchProcessing`

Before v6, the `@EnableBatchProcessing` annotation was tied to a JDBC-based infrastructure. This is not the case anymore. Two new annotations have been introduced to configure the underlying job repository: `@EnableJdbcJobRepository` and `@EnableMongoJobRepository`.

Starting from v6, `@EnableBatchProcessing` allows you to configure common attributes for the batch infrastructure, while store-specific attributes can be specified with the new dedicated annotations. Here is an example to migrate a JDBC configuration from v5 to v6:

```java
// v5
@EnableBatchProcessing(dataSourceRef = "batchDataSource", taskExecutorRef = "batchTaskExecutor")
class MyJobConfiguration {

	@Bean
	public Job job(JobRepository jobRepository) {
		return new JobBuilder("job", jobRepository)
                    // job flow omitted
                    .build();
	}
}
```

```java
// v6
@EnableBatchProcessing(taskExecutorRef = "batchTaskExecutor")
@EnableJdbcJobRepository(dataSourceRef = "batchDataSource")
class MyJobConfiguration {

	@Bean
	public Job job(JobRepository jobRepository) {
		return new JobBuilder("job", jobRepository)
                    // job flow omitted
                    .build();
	}
}
```

### Changes related to the modular batch configurations through `@EnableBatchProcessing(modular = true)`

Modular batch configurations through `@EnableBatchProcessing(modular = true)` have been deprecated in favor of using Spring's context hierarchies and `GroupAwareJob`s. This section explains how to migrate the usage of that feature to v6.

Job configurations that might result in bean naming clashes should be separated in different classes (same as v5):

```java
@Configuration
@Import(CommonBatchConfiguration.class)
public class FooJobConfiguration {

    @Bean
    public Job job(JobRepository jobRepository) {
        Tasklet tasklet = (contribution, chunkContext) -> {
            System.out.println("Executing Foo Job");
            return RepeatStatus.FINISHED;
        };
        return new JobBuilder("foo", jobRepository)
                .start(new StepBuilder("step", jobRepository)
                        .tasklet(tasklet)
                        .build()).build();
    }
}

@Configuration
@Import(CommonBatchConfiguration.class)
public class BarJobConfiguration {

    @Bean
    public Job job(JobRepository jobRepository) {
        Tasklet tasklet = (contribution, chunkContext) -> {
            System.out.println("Executing Bar Job");
            return RepeatStatus.FINISHED;
        };
        return new JobBuilder("bar", jobRepository)
                .start(new StepBuilder("step", jobRepository)
                        .tasklet(tasklet)
                        .build()).build();
    }
}
```

In this example, note how the job bean name is the same. Common batch configuration can be defined in a shared class, for example `CommonBatchConfiguration`:

```java
@EnableBatchProcessing
@EnableJdbcJobRepository
public class CommonBatchConfiguration {

    @Bean
    public DataSource dataSource() {
        return new EmbeddedDatabaseBuilder()
                .setType(EmbeddedDatabaseType.H2)
                .addScript("/org/springframework/batch/core/schema-drop-h2.sql")
                .addScript("/org/springframework/batch/core/schema-h2.sql")
                .build();
    }

    @Bean
    public JdbcTransactionManager transactionManager(DataSource dataSource) {
        return new JdbcTransactionManager(dataSource);
    }

}
```

Once that in place, you can define two Spring application contexts (one for each job configuration) having a base context with the common configuration as parent:

```java
ApplicationContext baseContext = new AnnotationConfigApplicationContext(CommonBatchConfiguration.class);
JobOperator jobOperator = baseContext.getBean(JobOperator.class);

AnnotationConfigApplicationContext fooContext = new AnnotationConfigApplicationContext(FooJobConfiguration.class);
fooContext.setParent(baseContext);
Job fooJob = fooContext.getBean(Job.class);
jobOperator.start(fooJob, new JobParameters());

AnnotationConfigApplicationContext barContext = new AnnotationConfigApplicationContext(BarJobConfiguration.class);
barContext.setParent(baseContext);
Job barJob = barContext.getBean(Job.class);
jobOperator.start(barJob, new JobParameters());
```

### Changes related to `DefaultBatchConfiguration`

Similar to the annotation-based approach, the programmatic model based on `DefaultBatchConfiguration` has been updated by introducing two new configuration classes to define store-specific attributes: `JdbcDefaultBatchConfiguration` and `MongoDefaultBatchConfiguration`.

Here is an example to migrate a JDBC configuration from v5 to v6:

```java
// v5
class MyJobConfiguration extends DefaultBatchConfiguration  {

    @Bean
    public Job job(JobRepository jobRepository) {
        return new JobBuilder("job", jobRepository)
                // job flow omitted
                .build();
    }

    @Override
    protected DataSource getDataSource() {
        return new MyBatchDataSource();
    }
}
```

```java
// v6
class MyJobConfiguration extends JdbcDefaultBatchConfiguration  {

    @Bean
    public Job job(JobRepository jobRepository) {
        return new JobBuilder("job", jobRepository)
                // job flow omitted
                .build();
    }

    @Override
    protected DataSource getDataSource() {
        return new MyBatchDataSource();
    }
}
```

### Changes related to the default batch configuration

- The `DefaultBatchConfiguration` now configures a "resourceless" batch infrastructure (ie a `ResourcelessJobRepository` and a `ResourcelessTransactionManager`). This is to remove the need for an additional dependency to an in-memory database for those who do not need batch meta-data.
- The configuration of a `JobExplorer` bean has been removed. This is due to the fact that `JobRepository` now extends `JobExplorer` and there is no need for a `JobExplorer` bean anymore, which is now deprecated (See "Deprecated APIs" section).
- The configuration of a `JobLauncher` has been replaced with a `JobOperator`. This is due to the fact that `JobOperator` now extends `JobLauncher` and there is no need for a `JobLauncher` bean anymore, which is now deprecated (See "Deprecated APIs" section).
- The configuration of a `JobRegistrySmartInitializingSingleton` bean has been removed. The `MapJobRegistry` is now optional as well , and is smart enough to populate itself with jobs from the application context on startup. `JobRegistrySmartInitializingSingleton` is now deprecated (See "Deprecated APIs" section).
- The configuration of a transaction manager in `JobOperatorFactoryBean` is now optional
- The configuration of a transaction manager in tasklet and chunk-oriented steps is now optional

## New chunk-oriented model implementation 

The new implementation can be used by changing the following method call:

```
// legacy implementation (v5)
Step step = new StepBuilder("myStep", jobRepository)
                .chunk(5, transactionManager)
                // ...
                .build();

// new implementation (v6)
Step step = new StepBuilder("myStep", jobRepository)
                .chunk(5)
                .transactionManager(transactionManager)
                // ...
                .build();
```

The legacy implementation will be available in a deprecated form for the entire v6 generation to give our users time to upgrade, but it will not be evolved or maintained in any way. Please consider moving to the new implementation in a timely manner during the lifetime of v6.

### Listener exceptions in fault-tolerant steps

Step listeners (`ItemReadListener`, `ItemProcessListener`, `ItemWriteListener`, etc.) are **not** designed to throw exceptions: none of their methods declare one, and errors are expected to be handled in the listener implementation. Those are extension points to add custom code around the read/process/write phase, but are not part of the read/process/write phase itself. Therefore, an exception in a listener should not be treated by the framework as a read/process/write failure (and hence subject to the retry/skip policy), but rather should be considered fatal.

v5 was inconsistent about that: an exception thrown by a listener was wrapped in a `StepListenerFailedException`. It was then treated like a failure of the item being processed: it could be retried, and, if the skip policy allowed it, the item was skipped and the step completed.

In v6, an exception thrown by a listener is not considered a read, process or write failure anymore. It is never subject to the retry or skip policies of the step, and it fails the step with a `FatalStepExecutionException` (the job can still be restarted). As a consequence, `StepListenerFailedException` is no longer thrown by the new implementation. It is deprecated for removal (see "Deprecated APIs" section). When migrating to v6:

- Make sure listeners handle their own errors (for example, by catching and logging them) instead of relying on the step to skip or retry them.
- If you need to skip or retry an item when something goes wrong, do it in the `ItemReader`, `ItemProcessor` or `ItemWriter` instead of a listener, and configure the retry and skip policies of the step accordingly.

### `ChunkListener` callbacks are now called inside the chunk transaction

In v5, `ChunkListener#beforeChunk(ChunkContext)` was called inside the chunk transaction, while `ChunkListener#afterChunk(ChunkContext)` was called **after** the chunk transaction had been committed and completed. `ChunkListener#afterChunkError(ChunkContext)` was called from the transaction's `afterCompletion` callback, after the rollback, but with transactional resources still bound. The three callbacks therefore ran in three different transactional contexts.

In v6, `beforeChunk(Chunk)`, `afterChunk(Chunk)` and `onChunkError(Exception, Chunk)` are all called inside the chunk transaction:

- `beforeChunk(Chunk)` is called after the chunk is read and before it is processed.
- `afterChunk(Chunk)` is called after the chunk is written and **before** the transaction is committed.
- `onChunkError(Exception, Chunk)` is called when processing or writing the chunk fails, before the transaction is rolled back.

The main reason for this change is consistency. Anything a listener did in v5's `afterChunk` ran outside of the chunk transaction, so it could get out of sync with the state of the chunk: if the chunk transaction committed but the listener's own transaction rolled back, the listener's data and the chunk's data diverged. An exception thrown by `afterChunk` could not undo the chunk either: the chunk was already committed, but the step was reported as failed. In v6, whatever a listener does participates in the chunk transaction. If the listener fails, the chunk is rolled back and the step execution is restored to its previous state, so the chunk can be restarted.

When migrating to v6:

- Do not use `afterChunk` to run code that must only happen once the chunk is committed (for example, notifying an external system). The commit can still fail after `afterChunk` has been called.
- Data access in `onChunkError` runs within the transaction that is about to be rolled back. Use `PROPAGATION_REQUIRES_NEW` for any transactional operation that must survive the rollback.

If you need to run code after a chunk transaction has completed, use the extension points of the transaction manager of the step (ie `TransactionExecutionListener`) instead of `ChunkListener`. Otherwise, wrap the transaction manager in a decorator that runs the code after `commit` or `rollback` returns.

### Retry runs in place, in the chunk transaction

In 5.x, a failed write rolled the chunk transaction back and replayed the chunk in a new transaction until the retry was exhausted (a stateful retry, based on Spring Retry). In 6.x, the retry is based on the core retry support of Spring Framework 7, which is stateless: `ChunkOrientedStep` re-invokes the processor or writer in the same chunk transaction, without rolling it back between attempts. The deprecated `chunk(int, PlatformTransactionManager)` builder method keeps the 5.x behavior.

As a result:

- An exception that makes the chunk transaction unusable (for example a JPA flush failure, or any failed statement on a database such as PostgreSQL that aborts the whole transaction) cannot be recovered by a retry. Declare it as skippable instead: the chunk is rolled back and its items are re-attempted one per transaction.
- The side effects of a failed attempt are not undone before the next attempt. Declare an exception as retryable for a writer only if a failed attempt has no side effect in the transaction (all or nothing, or idempotent). Otherwise, declare it as skippable.
- Exceptions thrown by writes must not be swallowed, so that the step can roll back and apply the retry and skip policies.

See [Retry and Transactions](https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/retry-logic.html#retryAndTransactions) for details.

### The retry limit now counts retries, not attempts

In Spring Batch 5.x, the retry limit of a fault-tolerant step was the total number of attempts, including the first one: `retryLimit(3)` meant that a failing call was attempted at most three times (two retries), and `retryLimit(1)` meant no retry at all.

In Spring Batch 6.0, the new chunk-oriented step (configured with `StepBuilder#chunk(int)`) uses the retry support of Spring Framework 7, where the limit is the number of retries after the first attempt (`RetryPolicy.Builder#maxRetries`). `retryLimit(3)` now means that a failing call is attempted at most four times (three retries).

To keep the same number of attempts as in 5.x, decrease the limit by one:

```java
// Spring Batch 5.x: up to 3 attempts
new StepBuilder("step", jobRepository)
    .<String, String>chunk(10, transactionManager)
    .faultTolerant()
    .retry(TransientDataAccessException.class)
    .retryLimit(3)
    // ...

// Spring Batch 6.0: up to 3 attempts
new StepBuilder("step", jobRepository)
    .<String, String>chunk(10)
    .transactionManager(transactionManager)
    .faultTolerant()
    .retry(TransientDataAccessException.class)
    .retryLimit(2)
    // ...
```

The same applies to a custom retry policy passed to `retryPolicy(...)`: use `RetryPolicy.builder().maxRetries(n)`, where `n` is the number of retries.

The previous behavior is unchanged with XML configuration (`retry-limit`) and with the deprecated `StepBuilder#chunk(int, PlatformTransactionManager)` method, which still use the 5.x step implementation: there, the limit is still the total number of attempts.

Note that, in both cases, the retry of a write covers the whole chunk: the items of a chunk share the same limit when writing, while reading and processing have a limit per item. See the [Retry Logic](https://docs.spring.io/spring-batch/reference/step/chunk-oriented-processing/retry-logic.html) section of the reference documentation for details.

## Changes related to job parameters

### API changes

Before v6, the name of a job parameter lived outside the `JobParameter` class. It was used as a key of the internal map of `JobParameters` while it should be part of the `JobParameter` concept. This had a couple issues:
- Part of the state of an entity/value object is "detached" and lives outside the entity/value object
- As a Spring Batch user, when you have a reference to a `JobParameter`, you cannot get its name without having to look into the parent `JobParameters`

The main change in v6 is that the name of a job parameter is now part of the `JobParameter` class *which is now a record* and the `JobParameters` class now holds a `Set<JobParameter>` instead of a Map from "name" -> "nameless job parameter".

More details about this change can be found in https://github.com/spring-projects/spring-batch/issues/5010.

### JobParametersIncrementer changes

The `JobParametersIncrementer` concept is a useful abstraction to use when there is a natural sequence of job instances (hourly, daily, etc). The goal of this abstraction is to bootstrap the initial set of job parameters and let the framework calculate the parameters of the next instance in the sequence. This was clear since the initial design of the `JobOperator#startNextInstance(String jobName)` method (notice the lack of job parameters in the signature). The concept is similar to database sequences that are initialized once by the user and incremented automatically by the database system (ie not altered by the user anymore). Therefore, it does not make sense to provide job parameters when using an incrementer. If someone starts to modify the sequence's logic and altering job parameters in between instances, (s)he should not use an incrementer in the first place.

Starting from v6, When a job parameters incrementer is attached to a job definition, the parameters of the next instance will be calculated by the framework, and any additional parameters supplied by the user will be ignored with a warning.

Please refer to https://github.com/spring-projects/spring-batch/issues/4910 for more details about this change.

### Historical data access implications

Due to the change to job parameters in v6, the serialisation format of parameters is different from the one in v5. Therefore, it is not possible to restart failed job instances that were launched with v5 using v6. It is expected that failed v5 job instances are either restarted to success or abandoned _before_ the migration to v6 is done.

## Database schema changes

- The sequence `BATCH_JOB_SEQ` was renamed to `BATCH_JOB_INSTANCE_SEQ`

Migration scripts to v6 can be found here: https://github.com/spring-projects/spring-batch/tree/main/spring-batch-core/src/main/resources/org/springframework/batch/core/migration/6.0

NB: The `migration-db2.sql` script is only applicable to Informix servers. IBM DB2 LUW (10.1+) does [not](https://www.ibm.com/docs/en/db2/12.1.x?topic=statements-rename) support sequence renaming. To address this limitation, use a stored procedure or a Java-based program that retrieves the last sequence number and creates a new sequence starting from that value.

## Observability changes

The usage of Micrometer's global static meter registry was removed. It is now required to configure an `ObservationRegistry` as a bean in the application context to collect batch metrics. Here is a typical configuration:

```
@Configuration
@EnableBatchProcessing
static class MyJobConfiguration {

    @Bean
    public Job job(JobRepository jobRepository) {
        return new JobBuilder(jobRepository)
                   // job flow omitted
                   .build();
    }

    @Bean
    public ObservationRegistry observationRegistry(MeterRegistry meterRegistry) {
        ObservationRegistry observationRegistry = ObservationRegistry.create();
        observationRegistry.observationConfig()
            .observationHandler(new DefaultMeterObservationHandler(meterRegistry));
        return observationRegistry;
    }

    // Defining the MeterRegistry as a bean is up to the user
    @Bean
    public SimpleMeterRegistry meterRegistry() {
        return new SimpleMeterRegistry();
    }

}
```

A complete example can be found in [ChunkOrientedStepObservabilityIntegrationTests](https://github.com/spring-projects/spring-batch/blob/main/spring-batch-core/src/test/java/org/springframework/batch/core/step/item/ChunkOrientedStepObservabilityIntegrationTests.java)

## Jackson 3 support

Spring Batch 6.0 has been upgraded to support Jackson 3.x for JSON processing as well as for serialising the execution context. This upgrade ensures compatibility with the latest features and improvements in the Jackson library, while also providing better performance and security. All JSON-related components in Spring Batch, such as the `JsonItemReader` and `JsonFileItemWriter`, as well as the `JacksonExecutionContextStringSerializer` have been updated to use Jackson 3.x by default. These APIs were not duplicated to support both Jackson 2 and Jackson 3, meaning there is _**no**_ `Jackson2JsonItemReader` and `Jackson3JsonItemReader` for instance (except the `Jackson2ExecutionContextStringSerializer` which is kept in deprecated form). If you want to use Jackson 2 with Spring Batch 6 for JSON processing (ie other than serialising the execution context), then you need to configure custom components that are based on Jackson 2 ([this change set](https://github.com/spring-projects/spring-batch/commit/70865c1805763c3c6118b1adede32b1cb0fcec7c) should help).

The support for Jackson 2.x to serialise the execution context has been deprecated and will be removed in a future release. If you are currently using Jackson 2.x in your Spring Batch applications, it is recommended to upgrade to Jackson 3.x (ie replace `Jackson2ExecutionContextStringSerializer` with `JacksonExecutionContextStringSerializer`) to take advantage of the latest features and improvements.

# Deprecated features and APIs

## Deprecated features

- The `batch:` and `batch-integration:` XML namespaces are deprecated in favor of the Java configuration style. You can continue using the XML configuration style, but the XML namespaces will not evolve anymore and are scheduled for removal in v7
- Modular configurations through the `@EnableBatchProcessing(modular = true)` is deprecated in favor of Spring's context hierarchies and `GroupAwareJob`s, and is scheduled for removal in v6.2, see [this section](https://github.com/spring-projects/spring-batch/wiki/Spring-Batch-6.0-Migration-Guide#changes-related-to-the-modular-batch-configurations-through-enablebatchprocessingmodular--true)
- JUnit 4 support is now deprecated when using `@SpringBatchTest` in favor of JUnit 5+ (we recommend upgrading to JUnit 6).

## Deprecated APIs

The following APIs have been deprecated in version 6.0:

### Deprecated classes and interfaces

- `org.springframework.batch.core.step.item.SkipOverflowException`
- `org.springframework.batch.core.step.item.ForceRollbackForWriteSkipException`
- `org.springframework.batch.core.step.StepLocatorStepFactoryBean`
- `org.springframework.batch.support.transaction.TransactionAwareProxyFactory`
- `FaultTolerantStepBuilder`
- `SimpleStepBuilder`
- `BatchListenerFactoryHelper`
- `FaultTolerantStepFactoryBean`
- `SimpleStepFactoryBean`
- `BatchRetryTemplate`
- `ChunkMonitor`
- `ChunkOrientedTasklet`
- `ChunkProcessor`
- `ChunkProvider`
- `DefaultItemFailureHandler`
- `FaultTolerantChunkProcessor`
- `FaultTolerantChunkProvider`
- `KeyGenerator`
- `SimpleChunkProcessor`
- `SimpleChunkProvider`
- `SimpleRetryExceptionHandler`
- `LimitCheckingItemSkipPolicy`
- `StepListenerFailedException`
- `org.springframework.batch.core.repository.support.JobRepositoryFactoryBean`: renamed to `JdbcJobRepositoryFactoryBean `
- `org.springframework.batch.core.repository.explore.support.JobExplorerFactoryBean`: renamed to `JdbcJobExplorerFactoryBean `
- `org.springframework.batch.core.configuration.annotation.AutomaticJobRegistrarBeanPostProcessor`
- `org.springframework.batch.core.configuration.support.AbstractApplicationContextFactory`
- `org.springframework.batch.core.configuration.support.ApplicationContextFactory`
- `org.springframework.batch.core.configuration.support.ApplicationContextJobFactory`
- `org.springframework.batch.core.configuration.support.AutomaticJobRegistrar`
- `org.springframework.batch.core.configuration.support.ClasspathXmlApplicationContextsFactoryBean`
- `org.springframework.batch.core.configuration.support.GenericApplicationContextFactory`
- `org.springframework.batch.core.configuration.support.JobFactoryRegistrationListener`
- `org.springframework.batch.core.configuration.support.ReferenceJobFactory`
- `org.springframework.batch.core.configuration.JobFactory`
- `org.springframework.batch.core.configuration.JobLocator`
- `org.springframework.batch.core.configuration.ListableJobLocator`
- `org.springframework.batch.core.configuration.support.JobLoader`
- `org.springframework.batch.core.configuration.support.DefaultJobLoader`
- `org.springframework.batch.core.launch.support.CommandLineJobRunner`
- `org.springframework.batch.core.launch.support.JvmSystemExiter`
- `org.springframework.batch.core.launch.support.RuntimeExceptionTranslator`
- `org.springframework.batch.core.launch.support.SystemExiter`
- `org.springframework.batch.core.launch.support.TaskExecutorJobLauncher`
- `org.springframework.batch.core.launch.JobLauncher`
- `org.springframework.batch.core.repository.explore.support.AbstractJobExplorerFactoryBean`
- `org.springframework.batch.core.repository.explore.support.JdbcJobExplorerFactoryBean`
- `org.springframework.batch.core.repository.explore.support.JobExplorerFactoryBean`
- `org.springframework.batch.core.repository.explore.support.MongoJobExplorerFactoryBean`
- `org.springframework.batch.core.repository.explore.support.SimpleJobExplorer`
- `org.springframework.batch.core.repository.explore.JobExplorer`
- `org.springframework.batch.core.resource.StepExecutionSimpleCompletionPolicy`
- `org.springframework.batch.support.PropertiesConverter`
- `org.springframework.batch.test.StepRunner`
- `org.springframework.batch.item.SkipWrapper`

### Deprecated methods

- `org.springframework.batch.core.repository.JobRepository#getStepExecution(long, long)`
- `StepBuilder#chunk(int chunkSize, PlatformTransactionManager transactionManager)`
- `StepBuilder#chunk(CompletionPolicy completionPolicy, PlatformTransactionManager transactionManager)`
- `StoppableTasklet#stop()`
- `JobExplorer#isJobInstanceExists(String jobName, JobParameters jobParameters)`
- `JobExplorer#findJobExecutions(JobInstance jobInstance)`
- `JobExplorer#findJobInstancesByJobName(String jobName, int start, int count)`
- `JobExplorer#findJobInstancesByName(String jobName, int start, int count)`
- `SimpleJobExplorer#findJobInstancesByJobName(String jobName, int start, int count)`
- `JobInstanceDao#findJobInstancesByName(String jobName, final int start, final int count)`
- `JdbcJobInstanceDao#findJobInstancesByName(String jobName, final int start, final int count)`
- `MongoJobInstanceDao#findJobInstancesByName(String jobName, final int start, final int count)`
- `JobOperator#getExecutions(long instanceId)`
- `JobOperator#getJobInstances(String jobName, int start, int count)`
- `JobOperator#getJobInstance(String jobName, JobParameters jobParameters)`
- `JobOperator#getRunningExecutions(String jobName)`
- `JobOperator#getParameters(long executionId)`
- `JobOperator#getSummary(long executionId)`
- `JobOperator#getStepExecutionSummaries(long executionId)`
- `JobOperator#start(String jobName, Properties parameters)`
- `JobOperator#getJobNames`
- `JobOperator#restart(long executionId)`
- `JobOperator#startNextInstance(String jobName)`
- `JobOperator#stop(long executionId)`
- `JobOperator#abandon(long jobExecutionId)`
- `SimpleJobOperator#start(String jobName, Properties parameters)`
- `SimpleJobOperator#getJobNames`
- `SimpleJobOperator#restart(long executionId)`
- `SimpleJobOperator#startNextInstance(String jobName)`
- `SimpleJobOperator#stop(long executionId)`
- `SimpleJobOperator#abandon(long jobExecutionId)`
- `SimpleJobOperator#getExecutions(long instanceId)`
- `SimpleJobOperator#getJobInstances(String jobName, int start, int count)`
- `SimpleJobOperator#getJobInstance(String jobName, JobParameters jobParameters)`
- `SimpleJobOperator#getRunningExecutions(String jobName)`
- `SimpleJobOperator#getParameters(long executionId)`
- `SimpleJobOperator#getSummary(long executionId)`
- `SimpleJobOperator#getStepExecutionSummaries(long executionId)`
- `SimpleJobOperator#setJobParametersConverter(JobParametersConverter jobParametersConverter)`
- `DefaultBatchConfiguration#getJobParametersConverter()`
- `EnableBatchProcessing#modular`
- `Chunk#Chunk(List<? extends W> items, List<SkipWrapper<W>> skips)`
- `Chunk#getSkips()`
- `Chunk#getErrors()`
- `Chunk#skip(Exception e)`
- `Chunk#getSkipsSize()`
- `Chunk#isEnd()`
- `Chunk#setEnd()`
- `Chunk#isBusy()`
- `Chunk#setBusy(boolean)`
- `Chunk#clearSkips()`
- `Chunk#getUserData()`
- `Chunk#setUserData(Object)`
- `Chunk#chunk(CompletionPolicy, PlatformTransactionManager)`
- `ChunkListener#beforeChunk(ChunkContext)`
- `ChunkListener#afterChunk(ChunkContext)`
- `ChunkListener#afterChunkError(ChunkContext)`
- `CompositeChunkListener#beforeChunk(ChunkContext)`
- `CompositeChunkListener#afterChunk(ChunkContext)`
- `CompositeChunkListener#afterChunkError(ChunkContext)`

Please refer to the Javadoc of each API for more details about the suggested replacement.

# Moved APIs

- All APIs defined in the `spring-batch-infrastructure` module were moved from `org.springframework.batch.*` to `org.springframework.batch.infrastructure.*`
- All APIs under `org.springframework.batch.core.explore` package have been moved under `org.springframework.batch.core.repository.explore`
- `JdbcExecutionContextDao`, `JdbcJobExecutionDao`, `JdbcJobInstanceDao` and `JdbcStepExecutionDao` have been moved from `org.springframework.batch.core.repository.dao` to `org.springframework.batch.core.repository.dao.jdbc`
- `MongoExecutionContextDao`, `MongoJobExecutionDao`, `MongoJobInstanceDao`, `MongoStepExecutionDao` and `MongoSequenceIncrementer` have been moved from `org.springframework.batch.core.repository.dao` to `org.springframework.batch.core.repository.dao.mongo`
- `Partitioner`, `PartitionNameProvider`, `PartitionStep` and `StepExecutionAggregator` have been moved from `org.springframework.batch.core.partition.support` to `org.springframework.batch.core.partition`
- `ChunkListener`, `ItemProcessListener`, `ItemReadListener`, `ItemWriteListener`, `JobExecutionListener`, `SkipListener`, `StepExecutionListener` and `StepListener` have been moved from `org.springframework.batch.core` to `org.springframework.batch.core.listener`
- `Job`, `JobExecution`, `JobExecutionException`, `JobInstance`, `JobInterruptedException`, `JobKeyGenerator`, `DefaultJobKeyGenerator`, `StartLimitExceededException` and `UnexpectedJobExecutionException` have been moved from `org.springframework.batch.core` to `org.springframework.batch.core.job`
- `CompositeJobParametersValidator`, `DefaultJobParametersValidator`, `JobParameter`, `JobParameters`, `JobParametersBuilder`, `JobParametersIncrementer`, `InvalidJobParametersException` and `JobParametersValidator` have been moved from `org.springframework.batch.core` to `org.springframework.batch.core.job.parameters`
- `Step`, `StepContribution` and `StepExecution` have been moved from `org.springframework.batch.core` to `org.springframework.batch.core.step`
- `RunIdIncrementer` was moved from `org.springframework.batch.core.job.launch.support` to `org.springframework.batch.core.job.parameters`
- `DataFieldMaxValueJobParametersIncrementer` was moved from `org.springframework.batch.core.job.launch.support` to `org.springframework.batch.core.job.parameters`

# Removed APIs

The following APIs were deprecated in previous versions and have been removed in this release:

- method `org.springframework.batch.core.configuration.support.DefaultBatchConfiguration#getLobHandler`
- Attribute `lobHandlerRef` in `@EnableBatchProcessing`
- Attribute `lob-handler` in XML element `step`
- method `org.springframework.batch.core.repository.dao.JdbcExecutionContextDao#setLobHandler`
- method `org.springframework.batch.core.repository.dao.JdbcJobInstanceDao#setJobIncrementer`
- method `org.springframework.batch.core.repository.support.JobRepositoryFactoryBean#setLobHandler`
- method `org.springframework.batch.core.configuration.support.DefaultBatchConfiguration#jobLauncher`
- method `org.springframework.batch.core.configuration.support.DefaultBatchConfiguration#jobOperator`
- method `org.springframework.batch.core.configuration.support.DefaultBatchConfiguration#jobRegistryBeanPostProcessor`
- class `org.springframework.batch.core.configuration.support.JobRegistryBeanPostProcessor`
- method `org.springframework.batch.core.explore.support.JobExplorerFactoryBean#setLobHandler`
- constructor `org.springframework.batch.core.job.builder.JobBuilder#JobBuilder(String name)`
- class `org.springframework.batch.core.listener.ChunkListenerSupport`
- class `org.springframework.batch.core.listener.JobExecutionListenerSupport`
- class `org.springframework.batch.core.listener.SkipListenerSupport`
- class `org.springframework.batch.core.listener.StepExecutionListenerSupport`
- method `org.springframework.batch.core.step.builder.AbstractTaskletStepBuilder#throttleLimit`
- constructor `org.springframework.batch.core.step.builder.StepBuilder#StepBuilder(String name)`
- method `org.springframework.batch.core.step.builder.TaskletStepBuilder#tasklet(Tasklet tasklet)`
- method `org.springframework.batch.core.step.factory.SimpleStepFactoryBean#setThrottleLimit`
- classes `org.springframework.batch.item.data.MongoItemReader` and `org.springframework.batch.item.data.builder.MongoItemReaderBuilder`
- method `org.springframework.batch.item.data.MongoItemWriter#setDelete`
- method `org.springframework.batch.item.data.builder.MongoItemWriterBuilder#delete(boolean delete)`
- class `org.springframework.batch.item.data.Neo4jItemReader` and `org.springframework.batch.item.data.Neo4jItemWriter`
- method `org.springframework.batch.item.database.support.SqlPagingQueryUtils#generateLimitGroupedSqlQuery(AbstractSqlPagingQueryProvider provider, boolean remainingPageQuery, String limitClause)`
- class `org.springframework.batch.item.database.support.SqlWindowingPagingQueryProvider`
- class `org.springframework.batch.repeat.listener.RepeatListenerSupport`
- method `org.springframework.batch.repeat.support.TaskExecutorRepeatTemplate#setThrottleLimit`
- class `org.springframework.batch.support.SystemPropertyInitializer`
- constructor `org.springframework.batch.integration.chunk.RemoteChunkingManagerStepBuilder#RemoteChunkingManagerStepBuilder(String stepName)`
- method `org.springframework.batch.integration.chunk.RemoteChunkingManagerStepBuilder#RemoteChunkingManagerStepBuilder repository(JobRepository jobRepository)`
- constructor `org.springframework.batch.integration.partition.RemotePartitioningManagerStepBuilder#RemotePartitioningManagerStepBuilder(String stepName)`
- constructor `org.springframework.batch.integration.partition.RemotePartitioningWorkerStepBuilder#RemotePartitioningWorkerStepBuilder(String name)`
- method `org.springframework.batch.integration.partition.RemotePartitioningWorkerStepBuilder#RemotePartitioningWorkerStepBuilder repository(JobRepository jobRepository)`
- method `org.springframework.batch.integration.partition.RemotePartitioningWorkerStepBuilder#tasklet(Tasklet tasklet)`
- method `org.springframework.batch.integration.partition.RemotePartitioningWorkerStepBuilder#chunk(CompletionPolicy completionPolicy)`

# Renamed APIs

- The class `org.springframework.batch.integration.chunk.ChunkHandler` was renamed to `org.springframework.batch.integration.chunk.ChunkRequestHandler`
- The setter `org.springframework.batch.core.step.job.JobStep#setJobLauncher(JobLauncher jobLauncher)` was renamed to `setJobOperator(JobOperator jobOperator)` and now requires a `JobOperator` instead of a `JobLauncher`
- The setter `org.springframework.batch.core.step.builder.JobStepBuilder#launcher(JobLauncher jobLauncher)` was renamed to `operator(JobOperator jobOperator)` and now requires a `JobOperator` instead of a `JobLauncher`
- The attribute `job-launcher` of the XML element `step.job` in `spring-batch.xsd` was renamed to `job-operator` and now requires a `JobOperator` instead of a `JobLauncher`
- The constructor `org.springframework.batch.integration.launch.JobLaunchingGateway(JobLauncher jobLauncher)` now accepts a `JobOperator` instead of a `JobLauncher`
- `org.springframework.batch.integration.launch.JobLaunchingMessageHandler(JobLauncher jobLauncher)` now accepts a `JobOperator` instead of a `JobLauncher`
- The attribute `job-launcher` of the XML element `job-launching-gateway` in `spring-batch-integration.xsd` was renamed to `job-operator` and now requires a `JobOperator` instead of a `JobLauncher`
- The setter `org.springframework.batch.core.step.tasklet.SystemCommandTasklet#setJobExplorer(JobExplorer jobExplorer)` was renamed to `setJobRepository(JobRepository jobRepository)` and now requires a `JobRepository` instead of a `JobExplorer`
- The constructor `org.springframework.batch.core.partition.support.RemoteStepExecutionAggregator(JobExplorer jobExplorer)`  now accepts a `JobRepository` instead of a `JobExplorer`
- The setter `org.springframework.batch.core.partition.support.RemoteStepExecutionAggregator#setJobExplorer(JobExplorer jobExplorer)` was renamed to `setJobRepository(JobRepository jobRepository)` and now requires a `JobRepository` instead of a `JobExplorer`

## Documentation changes

The Javadocs are now generated and collected as part of the Antora-based documentation process and are located under the same versioned directory of the reference documentation:

```diff
--https://docs.spring.io/spring-batch/docs/${version}/api/index.html
++https://docs.spring.io/spring-batch/reference/${version}/api/index.html
```

Starting from v6, you can find references docs and Java docs in the following locations:

- Reference docs: https://docs.spring.io/spring-batch/reference/6.0/index.html
- Javadocs: https://docs.spring.io/spring-batch/reference/6.0/api/index.html

Those can be accessed directly from the home page of the project: https://spring.io/projects/spring-batch#learn