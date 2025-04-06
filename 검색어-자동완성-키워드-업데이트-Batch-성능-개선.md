<br>

## 들어가며

프로젝트에서 구현했던 검색어 자동완성 기능은 사용자가 자주 검색하는 인기 검색어 Top 10을 제안해주는 것이었습니다. 이를 위해 저희는 사용자가 검색 API를 호출할 때마다 검색 로그를 RDB에 적재하였습니다. 검색 로그에는 다음과 같은 내용이 포함되었습니다.
- 검색 키워드
- 검색 필터 적용 여부 (카테고리, 브랜드, 가격 범위 등)
- 검색 결과 개수
- 유저 식별자

이를 기반으로 매일 인기 검색어 정보를 업데이트하는 Spring Batch를 개발함으로써 검색어 자동완성 기능을 구현할 수 있었습니다. 단순히 표현하자면 아래 그림처럼 `SearchLog`의 데이터를 `AutoCompleteKeyword` 테이블에 반영하는 것입니다.

<img width="700" alt="검색어_자동완성_키워드" src="https://github.com/user-attachments/assets/c742dba8-6f3a-4c56-b2b0-ef2486d763ef" />

<br>
<br>

그러나 이커머스 서비스의 경우 하루 1,000만 건 이상의 검색 로그가 발생할 수 있습니다. 그래서 저희는 매일 1,000만 건의 검색 로그가 발생한다는 가정 하에 Spring Batch의 성능 테스트를 진행하였습니다. 이번 포스팅에서는 그 과정에서 발견한 문제점과 해결 방안을 중심으로 Spring Batch의 성능을 개선한 사례를 소개하겠습니다.

<br>
<br>

## 검색어 자동완성 키워드 업데이트 Batch
<img width="700" alt="Batch Step 구조" src="https://github.com/user-attachments/assets/de33c15b-b92f-4e8a-a3d6-e49fa6acfb61" />

<br>
<br>

구현한 Batch Step 구조는 위 그림과 같습니다.

1. `ItemReader`에서는 `SearchLog`라는 테이블에서 데이터를 읽어 오는데, 이 때 필터링 과정을 거치게 됩니다. 한 명의 유저가 같은 키워드로 여러 번 검색하는 경우를 한 번으로 카운팅하기 위함이었습니다. 그 외에도 검색 결과가 존재하는 검색 로그만 필터링해서 온전한 검색어만 검색어 자동완성 정보에 반영되도록 하였습니다.
2. `ItemProcessor`에서는 검색 로그 데이터의 키워드를 통해 해당하는 검색어 자동완성 키워드를 찾습니다. 이 때, 처음 검색된 키워드에 대해서는 새로운 레코드를 생성할 준비를 합니다. 그리고 검색 횟수(frequency)를 업데이트합니다.
3. 이 작업을 chunk size만큼 반복한 후 `ItemWriter`는 업데이트된 레코드를 `AutoCompleteKeyword` 테이블에 반영합니다.

그리고 MVP 단계에서는 SpringBatch를 JPA를 이용해 구현하였습니다. 그래서 Dirty Checking 업데이트 방식을 통해 Batch가 실행되었습니다. 

`ItemReader`, `ItemProcessor`, `ItemWriter`에 대한 코드를 간략하게 나타내면 다음과 같습니다.


```java

// ItemReader: 검색 로그 읽기
public JpaPagingItemReader<SearchLogEntity> searchLogItemReader(
    EntityManagerFactory entityManagerFactory,
    @Value("#{jobParameters['startDate']}") String startDateStr,
    @Value("#{jobParameters['endDate']}") String endDateStr) {

    LocalDateTime startDate = LocalDateTime.parse(startDateStr);
    LocalDateTime endDate = LocalDateTime.parse(endDateStr);

    JpaPagingItemReader<SearchLogEntity> reader = new JpaPagingItemReader<>();
    reader.setEntityManagerFactory(entityManagerFactory);
    reader.setQueryString("SELECT DISTINCT s FROM SearchLogEntity s " +
        "WHERE s.timestamp BETWEEN :startDate AND :endDate " +
        "AND s.filterApplied = false " +
        "AND s.resultCount > 0");
    reader.setParameterValues(Map.of("startDate", startDate, "endDate", endDate));
    reader.setPageSize(1000);

    return reader;
}

// ItemProcessor: 검색어 빈도 계산
public ItemProcessor<SearchLogEntity, AutoCompleteKeywordEntity> autoCompleteKeywordProcessor(
    AutoCompleteKeywordJpaRepository autoCompleteKeywordRepository) {
    Map<String, AutoCompleteKeywordEntity> chunkCache = new HashMap<>();

    return item -> {
        String keyword = item.getKeyword();
        AutoCompleteKeywordEntity cached = chunkCache.get(keyword);
        if (cached != null) {
            cached.incrementFrequency();
            return null;
        }

        AutoCompleteKeywordEntity autoCompleteKeyword = autoCompleteKeywordRepository.findByKeyword(keyword)
            .orElse(null);

        if (autoCompleteKeyword == null) {
            autoCompleteKeyword = AutoCompleteKeywordEntity.builder()
                .keyword(keyword)
                .frequency(1L)
                .createdAt(LocalDateTime.now())
                .updatedAt(LocalDateTime.now())
                .build();
            chunkCache.put(keyword, autoCompleteKeyword);
        } else {
            autoCompleteKeyword.incrementFrequency();
            chunkCache.put(keyword, autoCompleteKeyword);
        }
        return autoCompleteKeyword;
    };
}

// ItemWriter: 검색어 자동완성 키워드 저장
public JpaItemWriter<AutoCompleteKeywordEntity> autoCompleteKeywordWriter(
    EntityManagerFactory entityManagerFactory) {
    JpaItemWriter<AutoCompleteKeywordEntity> writer = new JpaItemWriter<>();
    writer.setEntityManagerFactory(entityManagerFactory);
    return writer;
}
```
<br>
<br>

## 1단계 성능 측정 결과

MVP 단계에서 구현된 Batch의 성능을 측정해보았습니다. 결과적으로는 실행 속도가 너무 느려서 전체 데이터를 처리하는 데 걸리는 시간을 측정할 수는 없었습니다. 그래서 1,000만 개가 아닌 2만 개의 데이터를 기준으로 실행 시간을 측정하여 전체 데이터 처리 시간을 추산하였습니다. 결과는 **66.7시간**이 걸릴 것으로 추정되었습니다. (2만 개 기준은 대략 8분 정도 소요)

<img width="700" alt="spring_batch_v0_execution_time" src="https://github.com/user-attachments/assets/47b43291-babd-4e41-a19c-7d011b8132fe" />

<br>
<br>

## 성능 저하의 원인 및 개선 방법

사실 JPA의 Dirty Checking 방식으로 업데이트를 진행했기 때문에 성능이 굉장히 좋지 않을 것이라 예상은 했지만, 이 정도까지 좋지 않을 것이라고는 예상하지 못했습니다. 
`ItemProcessor`에서는 `AutoCompleteKeyword`의 데이터를 조회하고, 이를 영속성 컨텍스트로 관리하기 때문에 엔티티의 상태가 변경되면 Dirty Checking이 발생합니다. 만약 chunk size(=1000)만큼의  상태 변경이 감지됐다면 업데이트 쿼리가 1,000번 발생하게 될 것입니다. 이는 DB I/O가 1,000번 발생하는 셈입니다.

그래서 성능 개선의 첫 단계로 시도했던 방법은 DB I/O를 줄이기 위해 `JpaItemWriter` 대신  `JdbcBatchItemWriter`를 사용하였습니다. 이를 통해 chunk size만큼 bulk insert 혹은 bulk update가 이루어지도록 했습니다.
```java
public JdbcBatchItemWriter<AutoCompleteKeywordEntity> autoCompleteKeywordWriter() {  
    return new JdbcBatchItemWriterBuilder<AutoCompleteKeywordEntity>()  
        .dataSource(dataSource)  
        .sql("INSERT INTO auto_complete_keyword (keyword, frequency, created_at, updated_at) " +  
            "VALUES (?, ?, ?, ?) " +  
            "ON DUPLICATE KEY UPDATE frequency = frequency + VALUES(frequency), updated_at = VALUES(updated_at)")  
        .itemPreparedStatementSetter((item, ps) -> {  
            ps.setString(1, item.getKeyword());  
            ps.setLong(2, item.getFrequency());  
            ps.setObject(3, item.getCreatedAt());  
            ps.setObject(4, item.getUpdatedAt());  
        })        
        .build();  
}
```

그리고 이에 대한 성능 측정을 진행하였습니다. 결과는 약 **7.92**시간이었습니다. 실행 시간이 대폭적으로 줄어들었지만, 단순 업데이트 작업임을 생각한다면 만족스럽지 않은 결과입니다.

그래서 추가적으로 멀티 쓰레드 환경에서 Batch 작업을 병렬적으로 처리하였습니다. 핵심적으로는 1일 1,000만 개의 데이터를 6개로 분할하여 6개의 쓰레드가 각각 작업하도록 하였습니다. 

<img width="700" alt="멀티 쓰레드_batch" src="https://github.com/user-attachments/assets/e05335a1-e249-4542-aebb-94884f092b09" />

<br>
<br>

이를 구현하기 위해 아래와 같이 Spring Batch에서 제공하는 `Partitioner`를 활용하였습니다. 이는 각 쓰레드가 작업할 단위를 할당해주는 역할을 합니다.
<br>
```java
public Partitioner searchLogPartitioner(  
    @Value("#{jobParameters['startDate']}") String startDateStr,  
    @Value("#{jobParameters['endDate']}") String endDateStr) {  
    return gridSize -> {  
        LocalDateTime startDate = LocalDateTime.parse(startDateStr);  
        LocalDateTime endDate = LocalDateTime.parse(endDateStr);  
        long totalSeconds = ChronoUnit.SECONDS.between(startDate, endDate);  
        long partitionSize = totalSeconds / gridSize;  
  
        Map<String, ExecutionContext> partitions = new HashMap<>();  
        for (int i = 0; i < gridSize; i++) {  
            LocalDateTime partitionStart = startDate.plusSeconds(i * partitionSize);  
            LocalDateTime partitionEnd = (i == gridSize - 1) ? endDate : partitionStart.plusSeconds(partitionSize);  
  
            ExecutionContext context = new ExecutionContext();  
            context.putString("partitionStart", partitionStart.toString());  
            context.putString("partitionEnd", partitionEnd.toString());  
            partitions.put("partition" + i, context);  
        }        
        return partitions;  
    };
}
```
<br>

그리고 멀티 쓰레드 환경에서 `JdbcBatchItemWriter`를 적용했을 때의 성능을 측정해보았습니다. 이전 결과보다 조금 더 나은 **4.03시간**이라는 결과가 나왔습니다. 역시나 줄어들긴 하였지만, 쓰레드를 6개나 사용한 것에 비해 실행 시간이 49% 밖에 감소하지 못했다는 점을 고려하면 다른 해결 방법을 시도해야 될 것 같다는 생각이 들었습니다.

<br>
<br>

## 중간 정리

그런데 사실 지금까지 시도했던 방법은 잘못된 방법입니다. 문제 해결 과정을 고스란히 보여주기 위해 오류가 있는 부분을 짚고 넘어가지는 않았지만 앞선 방식들은 굉장한 비효율적인 문제를 내포하고 있고, 어떤 상황에서는 데이터 정합성에 문제를 일으키거나 에러를 발생시킬 수 있는 잘못된 방식입니다.

크게 두 가지 문제가 있었습니다. 첫 번째는 `ItemProcessor`에서 JPA를 사용할 때 발생하는 문제였고, 두 번째는 멀티 쓰레드로 Batch를 병렬 실행할 때의 문제였습니다. 이에 대해 자세히 다뤄보도록 하겠습니다.

<br>
<br>

## ItemProcessor에서 JPA 사용 시 문제점

Spring Batch는 chunk 단위로 트랜잭션을 관리하며, `ItemReader`, `ItemProcessor`, `ItemWriter`가 순차적으로 데이터를 처리한 뒤 chunk 단위 작업이 끝날 때 커밋됩니다.

그리고 저희는 MVP 단계에서 JPA의 Dirty Checking을 활용하기 위해 `JpaTransactionManager`를 기본 트랜잭션 매니저로 설정했습니다. 그런데 이 설정이 `JdbcBatchItemWriter`와 엮이면서 문제가 생겼습니다.

`ItemProcessor`에서는 `JpaRepository`를 통해 데이터를 조회하고, 이를 영속성 컨텍스트에서 관리하게 됩니다. 그리고 `ItemWriter`의 구현체로서 `JdbcBatchItemWriter`를 사용하게 될 경우 영속성 컨텍스트와 무관하게 SQL을 실행합니다. 

그런데 저희는 기본 트랜잭션 매니저로 `JpaTransactionManager`를 사용했기 때문에 트랜잭션 커밋 전에 `EntityManager`의 `flush()`를 호출함으로써 Dirty Checking에 의한 업데이트 쿼리가 발생하게 됩니다. 다시 말해 `JdbcBatchItemWriter`에 의한 쿼리와 Dirty Checking에 의한 쿼리가 중복으로 발생한다는 것입니다.

<img width="700" alt="" src="https://github.com/user-attachments/assets/832e8391-3945-48e9-bd43-58815cc27cb2" /><br>

이러한 문제로 인해서 불필요한 쿼리가 발생할 뿐만 아니라 키워드의 검색 횟수가 올바르게 반영되지 않는 문제가 있었습니다. 특히, 불필요한 쿼리가 발생함으로써 Batch 실행에도 굉장히 큰 병목으로 작용하고 있었습니다.

이 문제를 해결하려면 `ItemProcessor`에서 JPA를 사용하지 않거나, 트랜잭션 매니저를 `JpaTransactionManager`가 아닌 `DatasourceTransactionManager`를 사용해야 합니다. 또는, `JpaTransactionManager`를 그대로 사용하되, `flush`를 수동으로 제어하거나 비활성화 할 수 있는 방법도 있을 것입니다.

<br>
<br>

## 멀티 쓰레드로 Batch Job 병렬 실행 시 문제점

Batch를 병렬로 실행할 때도 심각한 문제가 있었습니다. 그 문제는 `Deadlock` 현상이었습니다.

처음 병렬 실행을 위한 코드를 작성하면서 이 문제에 대해 전혀 고려하지 못한 이유는 Batch를 실행했을 때에도 아무런 에러가 발생하지 않았기 때문입니다. 그런데 우연히 chunk size를 늘리며 테스트를 진행하면서 `Deadlock Exception`이 발생하는 것을 알게 되었습니다.

<img width="700" alt="deadlock" src="https://github.com/user-attachments/assets/e71b6971-07f2-4999-9a8d-e52406f573d8" />

<br>
<br>

그 이유는 하나의 트랜잭션에서 여러 키워드를 대상으로 데이터를 업데이트할 때 대상 레코드에 대한 x-lock들이 필요한데, 동시에 다른 트랜잭션에서도 같은 상황이므로 서로의 x-lock에 대해 대기하는 경우가 발생할 수 있기 때문입니다. 따라서 이에 대한 상황을 아래 그림처럼 나타낼 수 있을 것입니다.

<img width="700" alt="스크린샷 2025-04-06 오후 3 05 44" src="https://github.com/user-attachments/assets/41f97686-5294-4868-ad52-e16215f98d0d" />

<br>
<br>

결국 멀티 쓰레드로 성능 개선을 시도했지만, 성능 문제와는 별개로 `Deadlock`으로 인한 Batch 작업이 종료될 수 있는 문제가 있었던 것입니다. 이와 같은 문제를 해결하려면 서로 다른 트랜잭션이 같은 자원을 바라보지 않도록 하는 방법이 있습니다. 예를 들어, 현재와 같은 상황에서 Batch 작업을 시간대별로 나누고 있는데, 그보다는 키워드별로 나누어서 각 쓰레드가 할당받은 키워드들에 대해서만 Batch 작업을 실행하는 것입니다. 그러면 서로 다른 트랜잭션 간에 충돌이 발생할 일이 없습니다.

<br>
<br>

## 문제 해결과 2단계 성능 개선

앞서 기존 방법들에 대한 문제점 2가지를 살펴보았습니다. 저희는 `ItemProcessor`에서의 JPA 사용에 대한 문제를 해결하기 위해 JPA를 사용하지 않는 방법을 선택하였습니다. 그러나 `Deadlock`에 대한 문제를 해결하기 위해 키워드별로 작업 단위를 나누는 것은 또다른 문제를 야기할 수 있었습니다.

키워드별로 작업 단위를 나누게 되면, chunk 단위(=page size)로 로그 데이터(`SearchLog`)를 읽을 때 키워드에 대해 정렬을 해야 하기 때문에 읽기 성능이 매우 저하될 것입니다. (chunk 단위가 항상 page size와 동일한 것은 아니지만 동일하게 할 것을 공식 문서에서 권장함)

<img width="700" alt="키워드별_분할" src="https://github.com/user-attachments/assets/4a9a1637-31c6-4f21-b1e3-64b2293044d6" />

<br>
<br>

그렇다고 읽기 성능을 향상시키기 위해 키워드 컬럼에 인덱스를 추가하는 것은 우려되는 부분이 있었습니다. 로그 데이터의 경우에는 DB에 매우 빈번한 쓰기 작업을 요구하기 때문에 인덱스까지 추가하게 된다면 DB에 많은 부하를 줄 수 있기 때문입니다.

그래서 저희는 멀티 쓰레드로 Batch를 병렬 실행하지 않고 싱글 쓰레드 환경에서 읽기 성능을 향상시키는 방향으로 해결책을 찾게 되었습니다. 그것은 바로 `클러스터 인덱스(Clustered Index)`를 사용하는 방법입니다. 쉽게 말해 where 조건으로 PK를 사용하겠다는 것입니다.

로그 데이터이기 때문에 보조 인덱스를 생성하는 것은 어렵더라도, 클러스터 인덱스는 이미 생성되어 있으므로 쉽게 활용할 수 있을 것입니다. 그리고 로그 데이터는 시간 순대로 쌓이고, PK 컬럼인 ID 값도 자동 증가 방식으로 할당되기 때문에 PK에 대한 범위 조건으로 1일 로그 데이터(`SearchLog`)를 간단하게 조회할 수 있습니다.

하지만 조건이 하나 필요합니다. Batch 실행 종료 후에 마지막으로 처리된 `SearchLog` 레코드의 ID(PK)를 Batch 메타 테이블에 저장해야 합니다. 이를 통해 다음 Batch 실행 시에 해당 ID 값 이후부터 작업을 시작하면 됩니다.

<img height="400" alt="batch_job_metadata" src="https://github.com/user-attachments/assets/a5944641-1c6d-4753-b962-f76e17e8005e" />

<br>
<br>

그리고 이와 같이 클러스터 인덱스를 사용할 경우 다른 조건이나 연산이 추가되더라도 데이터 처리 범위를 줄인 상태에서 연산을 적용할 수 있습니다. 그래서 아래와 같은 집계 쿼리와 정렬 연산도 빠른 속도로 실행할 수 있습니다. 이는 MySQL 엔진이 실행 계획을 세울 때, 클러스터 인덱스를 통해 데이터 처리 범위를 먼저 줄여주기 때문입니다.

```SQL
SELECT keyword, COUNT(*) as frequency FROM search_log
WHERE id BETWEEN @startId and @endId 
	AND filter_applied = false AND result_count > 0
GROUP BY keyword
ORDER BY keyword ASC
```

<br>

이를 바탕으로 아래와 같이 `ItemReader`를 구현하였습니다.

```java
public JdbcPagingItemReader<KeywordCount> keywordCountItemReader(  
    @Value("#{stepExecutionContext['lastProcessedId']}") Long lastProcessedId,  
    @Value("#{stepExecutionContext['maxId']}") Long maxId) throws Exception {  
  
    Map<String, Object> parameterValues = new HashMap<>();  
    parameterValues.put("startId", lastProcessedId + 1);  
    parameterValues.put("endId", maxId);  
  
    return new JdbcPagingItemReaderBuilder<KeywordCount>()  
        .name("keywordCountItemReader")  
        .dataSource(dataSource)  
        .queryProvider(createKeywordCountQueryProvider())  
        .parameterValues(parameterValues)  
        .pageSize(CHUNK_SIZE)  
        .rowMapper(new BeanPropertyRowMapper<>(KeywordCount.class))  
        .build();  
}  
  
private PagingQueryProvider createKeywordCountQueryProvider() throws Exception {  
    SqlPagingQueryProviderFactoryBean queryProvider = new SqlPagingQueryProviderFactoryBean();  
    queryProvider.setDataSource(dataSource);  
    queryProvider.setSelectClause("SELECT keyword, COUNT(*) as frequency");  
    queryProvider.setFromClause("FROM search_log");  
    queryProvider.setWhereClause("WHERE id BETWEEN :startId AND :endId " +  
        "AND filter_applied = false " +  
        "AND result_count > 0");  
    queryProvider.setGroupClause("GROUP BY keyword");  
    queryProvider.setSortKeys(Map.of("keyword", Order.ASCENDING));  
    return queryProvider.getObject();  
}
```

<br>
<br>

## 2단계 성능 측정 결과

그래서 저희는 최종적으로 아래와 같은 조합으로 성능 테스트를 진행하였습니다.

1. 싱글 쓰레드
2. JdbcPagingItemReader (집계 쿼리 사용 o/x)
3. ItemProcessor (JPA 사용 x)
4. JdbcBatchItemWriter

그 결과 `JdbcPagingItemReader`에서 집계 쿼리를 사용하지 않은 경우의 측정 결과는 약 `11분 5초`였고, 집계 쿼리를 사용한 경우는 약 `25초`였습니다.

<img width="700" alt="spring_batch_v3 0_execution_time" src="https://github.com/user-attachments/assets/6197c726-498a-4caa-a234-d71b96252b57" />
<img width="700" alt="spring_batch_v4 0_execution_time" src="https://github.com/user-attachments/assets/4ed46b42-1a99-4a97-8c21-517ca423042b" />

<br>
<br>

싱글 쓰레드임에도 불구하고, 실행 시간을 매우 많이 단축하게 되었습니다. MVP 단계에서 구현된 기능에 비하면 9600배 이상의 성능 개선을 이루었습니다. 이렇게 2단계 성능 개선에서 대폭적인 시간 단축이 가능했던 이유는 1,000만 개의 로그 데이터를 chunk 단위로 읽을 때 발생하는 병목 현상을 줄였기 때문입니다. 1단계 성능 개선에서 네트워크 비용(DB I/O)을 줄이면서 쓰기 성능을 향상시켰지만, 이보다는 읽기 작업에서 매우 큰 병목이 있었던 것입니다. 따라서 저희는 클러스터 인덱스를 적극 활용해 Batch 성능을 유의미하게 줄일 수 있었습니다.

<br>
<br>

## 성능 개선 정리

지금까지 시도한 성능 개선의 방법들을 아래와 같이 정리해보았습니다.

<img width="700" alt="spring_batch_성능개선_정리" src="https://github.com/user-attachments/assets/9f0dac97-1f27-479a-af31-48b386f20df3" />
<br>
<img height="400" alt="spring_batch_성능개선_정리" src="https://github.com/user-attachments/assets/ff0be924-81ac-4346-9886-56ffcf0f3a45" />

<br>
<br>

## 마치며

기존 구조에서는 DB I/O 작업을 개별적으로 처리할 뿐만 아니라 데이터 정합성 문제, 데드락 문제 등을 내포하고 있었습니다. 그래서 1단계 성능 개선에서는 비효율적인 쓰기 작업을 줄였지만, 정합성 문제와 데드락은 해결하지 못했었습니다.

하지만 2단계에서는 JPA를 완전히 배제하고 클러스터 인덱스를 통해 읽기 성능을 향상시킴으로써, 모든 문제들을 해결함과 동시에 폭발적인 성능 향상을 이루었습니다. 이것은 싱글 쓰레드 기반으로도 충분히 달성할 수 있었습니다. 이를 통해 병렬 처리를 시도하기 이전에 다른 부분에서 비효율적인 현상이 발생하고 있지는 않은지 항상 체크해야 함을 인식하게 되었습니다.

