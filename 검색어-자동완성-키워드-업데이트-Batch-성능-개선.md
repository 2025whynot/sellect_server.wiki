## 들어가며

프로젝트에서 구현했던 검색어 자동완성 기능은 사용자가 자주 검색하는 인기 검색어 Top 10을 제안해주는 것이었습니다. 이를 위해 저희는 사용자가 검색 API를 호출할 때마다 검색 로그를 RDB에 적재하였습니다. 검색 로그에는 다음과 같은 내용이 포함되었습니다.
- 검색 키워드
- 검색 필터 적용 여부 (카테고리, 브랜드, 가격 범위 등)
- 검색 결과 개수
- 유저 식별자

이를 기반으로 매일 인기 검색어 정보를 업데이트하는 Spring Batch를 개발함으로써 검색어 자동완성 기능을 구현할 수 있었습니다. 단순히 표현하자면 아래 그림처럼 SearchLog의 데이터를 AutoCompleteKeyword 테이블에 반영하는 것입니다.

<img width="700" alt="검색어_자동완성_키워드" src="https://github.com/user-attachments/assets/c742dba8-6f3a-4c56-b2b0-ef2486d763ef" />


그러나 이커머스 서비스의 경우 하루 1,000만 건 이상의 검색 로그가 발생할 수 있습니다. 그래서 저희는 매일 1,000만 건의 검색 로그가 발생한다는 가정 하에 Spring Batch의 성능 테스트를 진행하였습니다. 이번 포스팅에서는 그 과정에서 발견한 문제점과 해결 방안을 중심으로 Spring Batch의 성능을 개선한 사례를 소개하겠습니다.
(RDB에 하루 1,000만 건의 검색 로그를 적재하게 될 경우에 발생하는 문제는 어떻게 할 것인가?)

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

## 성능 측정 결과


