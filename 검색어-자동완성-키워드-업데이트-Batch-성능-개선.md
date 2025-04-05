<br>

## 들어가며

프로젝트에서 구현했던 검색어 자동완성 기능은 사용자가 자주 검색하는 인기 검색어 Top 10을 제안해주는 것이었습니다. 이를 위해 저희는 사용자가 검색 API를 호출할 때마다 검색 로그를 RDB에 적재하였습니다. 검색 로그에는 다음과 같은 내용이 포함되었습니다.
- 검색 키워드
- 검색 필터 적용 여부 (카테고리, 브랜드, 가격 범위 등)
- 검색 결과 개수
- 유저 식별자

이를 기반으로 매일 인기 검색어 정보를 업데이트하는 Spring Batch를 개발함으로써 검색어 자동완성 기능을 구현할 수 있었습니다. 단순히 표현하자면 아래 그림처럼 SearchLog의 데이터를 AutoCompleteKeyword 테이블에 반영하는 것입니다.

<img width="700" alt="검색어_자동완성_키워드" src="https://github.com/user-attachments/assets/c742dba8-6f3a-4c56-b2b0-ef2486d763ef" />


그러나 이커머스 서비스의 경우 하루 1,000만 건 이상의 검색 로그가 발생할 수 있습니다. 그래서 저희는 매일 1,000만 건의 검색 로그가 발생한다는 가정 하에 Spring Batch의 성능 테스트를 진행하였습니다. 이번 포스팅에서는 그 과정에서 발견한 문제점과 해결 방안을 중심으로 Spring Batch의 성능을 개선한 사례를 소개하겠습니다.

<br>
<br>

## 검색어 자동완성 키워드 업데이트 Batch
<img width="1024" alt="Batch Step 구조" src="https://github.com/user-attachments/assets/de33c15b-b92f-4e8a-a3d6-e49fa6acfb61" />

<br>구현한 Batch Step 구조는 위 그림과 같습니다.

1. ItemReader에서는 **SearchLog**라는 테이블에서 데이터를 읽어 오는데, 이 때 필터링 과정을 거치게 됩니다. 한 명의 유저가 같은 키워드로 여러 번 검색하는 경우를 한 번으로 카운팅하기 위함이었습니다. 그 외에도 검색 결과가 존재하는 검색 로그만 필터링해서 온전한 검색어만 검색어 자동완성 정보에 반영되도록 하였습니다.
2. ItemProcessor에서는 검색 로그 데이터의 키워드를 통해 해당하는 검색어 자동완성 키워드를 찾습니다. 이 때, 처음 검색된 키워드에 대해서는 새로운 레코드를 생성할 준비를 합니다. 그리고 검색 횟수(frequency)를 업데이트합니다.
3. 이 작업을 chunk size만큼 반복한 후 ItemWriter는 업데이트된 레코드를 **AutoCompleteKeyword** 테이블에 반영합니다.

그리고 MVP 단계에서는 SpringBatch를 JPA를 이용해 구현하였습니다. 그래서 Dirty Checking 업데이트 방식을 통해 Batch가 실행되었습니다. 

ItemReader, ItemProcessor, ItemWriter에 대한 코드를 간략하게 나타내면 다음과 같습니다.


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
<img width="800" alt="spring_batch_v0_execution_time" src="https://github.com/user-attachments/assets/47b43291-babd-4e41-a19c-7d011b8132fe" />

<br>
<br>

## 성능 저하의 원인 및 개선 방법

사실 JPA의 Dirty Checking 방식으로 업데이트를 진행했기 때문에 성능이 굉장히 좋지 않을 것이라 예상은 했지만, 이 정도까지 좋지 않을 것이라고는 예상하지 못했습니다. 
ItemProcessor에서는 **AutoCompleteKeyword**의 데이터를 조회하고, 이를 영속성 컨텍스트로 관리하기 때문에 엔티티의 상태가 변경되면 Dirty Checking이 발생합니다. 만약 chunk size(=1000)만큼의  상태 변경이 감지됐다면 업데이트 쿼리가 1,000번 발생하게 될 것입니다. 이는 DB I/O가 1,000번 발생하는 셈입니다.

그래서 성능 개선의 첫 단계로 시도했던 방법은 DB I/O를 줄이기 위해 **JpaItemWriter** 대신  **JdbcBatchItemWriter**를 사용하였습니다. 이를 통해 chunk size만큼 bulk insert 혹은 bulk update가 이루어지도록 했습니다.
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

그래서 추가적으로 멀티쓰레드 환경에서 Batch 작업을 병렬적으로 처리하였습니다. 핵심적으로는 1일 1,000만 개의 데이터를 6개로 분할하여 6개의 쓰레드가 각각 작업하도록 하였습니다. 
<img width="700" alt="멀티쓰레드_batch" src="https://github.com/user-attachments/assets/86d76869-6405-440d-832a-3767530462a4" />


이를 구현하기 위해 아래와 같이 Spring Batch에서 제공하는 Partitioner를 활용하였습니다. 이는 각 쓰레드가 작업할 단위를 할당해주는 역할을 합니다.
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

그리고 멀티쓰레드 환경에서 JdbcBatchItemWriter를 적용했을 때의 성능을 측정해보았습니다. 이전 결과보다 조금 더 나은 **4.03시간**이라는 결과가 나왔습니다. 역시나 줄어들긴 하였지만, 쓰레드를 6개나 사용한 것에 비해 실행 시간이 49% 밖에 감소하지 못했다는 점을 고려하면 다른 해결 방법을 시도해야 될 것 같다는 생각이 들었습니다.

<br>
<br>

## 다음으로

그런데 사실 지금까지 시도했던 방법은 잘못된 방법입니다. 문제 해결 과정을 고스란히 보여주기 위해 오류가 있는 부분을 짚고 넘어가지는 않았지만, 앞선 방식들은 굉장한 비효율적인 문제를 내포하고 있고, 어떤 상황에서는 에러를 발생시킬 수 있는 잘못된 코드입니다.

따라서 다음 포스팅에서는 어떤 문제가 있었는지 분석함과 동시에 비효율적인 문제도 함께 개선함으로써 대폭적인 성능 개선을 하게 된 내용을 다루겠습니다.


