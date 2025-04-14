<img width="220" alt="sellect_log" src="https://github.com/user-attachments/assets/e1ff1311-7f70-460f-a055-61b33c06009c" />
<br>
<br>

# 📌 프로젝트 개요
저희 팀은 쿠팡, 11번가, 무신사와 같은 국내 최상위 이커머스 플랫폼의 핵심 요구사항을 분석하여, 대규모 트래픽에서의 안정적인 성능 확보를 목표로 삼았습니다. 이를 위해 체계적인 3단계 고도화 과정을 거쳐 기능을 개발하였습니다.

1. **기획 및 MVP 구축**
- 초기 기획 단계부터 핵심 요구사항에 집중하여 MVP를 신속하게 구현했습니다.
2. **단위/통합 테스트 및 1차 성능 개선**
- 핵심 기능에 대해 단위/통합 테스트를 진행하였습니다.
- 검색 쿼리 튜닝 및 Spring Batch의 성능 개선을 이루었습니다.
- 선착순 쿠폰 발급, 주문/결제 로직에서 동시성 이슈를 방지하기 위한 다양한 전략을 수립하였습니다.
3. **부하 테스트 및 2차 성능 개선**
- 선착순 쿠폰 발급과 주문/결제 로직에 대한 부하 테스트를 진행하였습니다.
- 다양한 동시성 이슈와 병목 현상을 해결하였습니다.
- 사전에 수립한 전략들을 비교/분석하여 최적의 솔루션으로 성능 개선을 이루었습니다.

📅 기간: 2025.02.01 ~ 2025.04.02

🛠 기술 스택: Java, Spring Boot, MySQL, Redis, Kafka

## 상품
* 상품 검색: 키워드로 상품 검색
* 상품 등록: 새로운 상품 추가
* 상품 삭제: 기존 상품 제거
* 상품 상세 조회: 특정 상품 세부 정보 확인
* 상품 목록 조회: 전체 상품 목록 조회
* [[성능개선] 검색어 자동완성 키워드 업데이트 Batch 성능 개선](https://github.com/2025whynot/sellect_server/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EA%B2%80%EC%83%89%EC%96%B4-%EC%9E%90%EB%8F%99%EC%99%84%EC%84%B1-%ED%82%A4%EC%9B%8C%EB%93%9C-%EC%97%85%EB%8D%B0%EC%9D%B4%ED%8A%B8-Batch-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0)
* [[성능개선] 상품 검색 쿼리 튜닝](https://github.com/2025whynot/sellect_server/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EC%83%81%ED%92%88-%EA%B2%80%EC%83%89-%EC%BF%BC%EB%A6%AC-%ED%8A%9C%EB%8B%9D)

## 주문
>
* 주문 생성: 선택한 상품으로 주문 생성
* 주문 조회: 과거 주문 내역 확인

## 결제
* 카카오 페이: 카카오 페이 API를 통한 결제 처리
* [[WHY] 결제가 마지막이어야 하는 이유](https://github.com/2025whynot/sellect_server/wiki/%5BWHY%5D-%EA%B2%B0%EC%A0%9C%EA%B0%80-%EB%A7%88%EC%A7%80%EB%A7%89%EC%9D%B4%EC%96%B4%EC%95%BC-%ED%95%98%EB%8A%94-%EC%9D%B4%EC%9C%A0)
* [[성능개선] 결제 시스템 장애 해결기 ‐ 1. 서비스 간 강결합 구조와 동기 처리 방식 개선](https://github.com/2025whynot/sellect_server/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EA%B2%B0%EC%A0%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%9E%A5%EC%95%A0-%ED%95%B4%EA%B2%B0%EA%B8%B0-%E2%80%90--1.-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B0%84-%EA%B0%95%EA%B2%B0%ED%95%A9-%EA%B5%AC%EC%A1%B0%EC%99%80-%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-%EB%B0%A9%EC%8B%9D-%EA%B0%9C%EC%84%A0) <br>
* [[트러블슈팅] 결제 시스템 장애 해결기 ‐ 2. DB 데드락 해결: 다양한 기법 분석 및 최적화](https://github.com/2025whynot/sellect_server/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85%5D-%EA%B2%B0%EC%A0%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%9E%A5%EC%95%A0-%ED%95%B4%EA%B2%B0%EA%B8%B0-%E2%80%90-2.-DB-%EB%8D%B0%EB%93%9C%EB%9D%BD-%ED%95%B4%EA%B2%B0:-%EB%8B%A4%EC%96%91%ED%95%9C-%EA%B8%B0%EB%B2%95-%EB%B6%84%EC%84%9D-%EB%B0%8F-%EC%B5%9C%EC%A0%81%ED%99%94) <br>
* [[성능개선] 결제 시스템 장애 해결기 - 3. 분산 락의 한계와 Redis 기반 재고 관리를 통한 성능 개선](https://github.com/2025whynot/sellect_server/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EA%B2%B0%EC%A0%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%9E%A5%EC%95%A0-%ED%95%B4%EA%B2%B0%EA%B8%B0-%E2%80%90-3.-%EB%B6%84%EC%82%B0-%EB%9D%BD%EC%9D%98-%ED%95%9C%EA%B3%84%EC%99%80-Redis-%EA%B8%B0%EB%B0%98-%EC%9E%AC%EA%B3%A0-%EA%B4%80%EB%A6%AC%EB%A5%BC-%ED%86%B5%ED%95%9C-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0) <br>

## 쿠폰
>
* 선착순 쿠폰 발급: 제한 수량의 쿠폰 선착순 배포
* 쿠폰 사용: 결제 시 쿠폰 적용으로 할인
* 쿠폰 조회: 사용 가능한 쿠폰 목록 확인
* [[성능개선] 선착순 쿠폰 성능 개선](https://github.com/2025whynot/sellect_server/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EC%84%A0%EC%B0%A9%EC%88%9C-%EC%BF%A0%ED%8F%B0-%EC%84%B1%EB%8A%A5-%EA%B0%9C%EC%84%A0) <br>
* [[트러블슈팅] 선착순 쿠폰 다운로드 중 연결 유실](https://github.com/2025whynot/sellect_server/wiki/%5B%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85%5D-%EC%84%A0%EC%B0%A9%EC%88%9C-%EC%BF%A0%ED%8F%B0-%EB%8B%A4%EC%9A%B4%EB%A1%9C%EB%93%9C-%EC%A4%91-%EC%97%B0%EA%B2%B0-%EC%9C%A0%EC%8B%A4) <br>
* [[WHY] Tomcat과 TCP Backlog](https://github.com/2025whynot/sellect_server/wiki/%5BWHY%5D-Tomcat%EA%B3%BC-TCP-Backlog) <br>

