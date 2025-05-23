<br>

## 들어가며

기존의 주문/결제 시스템에서는 **도메인 간 강결합 문제**와 **재고 관리에 대한 동시성 이슈**가 있었습니다. 그래서 저희는 강결합 문제를 해결하기 위해 Spring의 `ApplicationEvent`를 활용해 내부 이벤트 큐를 활용하였고, 동시성 이슈를 해결하기 위해서 애플리케이션 락, DB 락, Redis 분산 락, Redis Lua Script 등 다양한 시도를 해보았습니다.

특히, DB 락을 도입하는 과정에서는 데드락이 발생하기도 하였습니다. 그래서 데드락을 해결하는 여러 방법을 시도해보았고, 각각에 대한 성능 지표도 비교했었습니다. 결과적으로 여러 시행착오 끝에 Redis를 활용해 재고를 관리하였고, Redis의 Lua Script를 통해 성능과 동시성을 모두 향상시켰습니다.

하지만 저희는 내부 이벤트 큐를 사용하면서 다음과 같은 한계점을 인식하게 되었습니다.

- 장애 시 **데이터 유실** 위험이 높음
- **장애 복구**에 취약함
- **확장성**에 제약이 있음
- 이벤트 처리에 대한 **모니터링**이 어려움

그 뿐만 아니라 내부 이벤트 큐는 애플리케이션 자원을 공유하기 때문에 성능상 오버헤드도 발생하게 됩니다. 그래서 저희는 이벤트 브로커로서 **Kafka**를 도입하기로 하였습니다.
<br>
<br>
따라서 이번 포스팅에서는 주문/결제 시스템에 Kafka를 어떻게 도입했는지 자세히 살펴보겠습니다.

<br>
<br>

## Kafka로의 전환

<img width=700 src="https://github.com/user-attachments/assets/714105fc-2905-4262-b016-194432939861" />

<br>
<br>

Kafka를 도입하면 여러 방면으로 좋은 점이야 많겠지만, 중요한 점은 아래 두 가지 요구사항을 반드시 만족해야 한다는 것이었습니다.

1. 주문 도메인과 결제 도메인 사이의 **느슨한 결합(Loose Coupling)**
2. 주문 완료 처리 과정에서 발생하는 **동시성 이슈(재고 관리) 제어**

특히, 위와 같은 요구사항은 **결제 준비** API와 **결제 승인** API에서 나타났습니다. 따라서 이 두 가지 로직에서 어떻게 Kafka를 적용했는지를 중심으로 살펴보겠습니다.

<br>

### 1. 결제 준비

우선 결제 준비 API가 호출이 되면(유저가 주문서에서 "결제하기" 버튼을 누를 때) 기존 결제 준비 로직이 어떠한 흐름으로 진행되었는지 이해해야 합니다. 그 과정은 다음과 같습니다.

1. 주문 조회 (orders 테이블 조회)
2. 주문 검증 (요청 유저가 주문 소유자인지 확인)
3. 쿠폰 적용 (쿠폰 사용여부 검증 포함)
4. pid(결제 식별자) 생성 
5. 카카오페이 API 서버로 결제 준비 요청 (tid 생성, 결제 QR 페이지 URL 생성)
6. 카카오페이 API 응답 내용을 payment 테이블에 저장 
7. 결제 URL 반환

<img width=600 src="https://github.com/user-attachments/assets/821129d5-c459-4d8c-b615-5c0deba845d6" />

<br>
<br>

이 과정에서 1\~3은 **OrderService**에서 실행되는 것이고, 4\~7은 **PaymentService**에서 실행되는 것입니다. 그래서 기존 로직은 아래 코드처럼 OrderService가 PaymentService를 의존하고 있는 구조였습니다. 

```java
@Service
@RequiredArgsConstructor
public class OrderService {

	// ...
	
    private final PaymentService paymentService;

    @Transactional
    public PayReadyResponse prepareOrder(...) { // 주문 준비
        
        // ... (주문 조회, 주문 검증, 쿠폰 적용 등) ...
        
	    return paymentService.preparePayment(...); // 결제 준비
    }
}

@Service
@RequiredArgsConstructor
public class PaymentService {

	// ...

    @Transactional
    public PayReadyResponse preparePayment(...) { // 결제 준비
        
        // ... (pid 생성, 카카오페이 API 결제 준비 요청 등) ...
        
        return payReadyResponse;
    }
}
```

현재는 요구사항이 복잡하지 않아서 큰 문제가 없을 수도 있겠지만, 이러한 구조는 OrderService가 PaymentService의 관심사에 대해서도 알고 있어야 하기 때문에 결제 도메인에서의 변경 사항이 주문 도메인으로 전파될 수 있다는 잠재적인 문제가 있습니다. 그래서 [<서비스 간 강결합 구조와 동기 처리 방식 개선>](https://github.com/2025whynot/sellect_server/wiki/%5B%EC%84%B1%EB%8A%A5%EA%B0%9C%EC%84%A0%5D-%EA%B2%B0%EC%A0%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%9E%A5%EC%95%A0-%ED%95%B4%EA%B2%B0%EA%B8%B0-%E2%80%90--1.-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B0%84-%EA%B0%95%EA%B2%B0%ED%95%A9-%EA%B5%AC%EC%A1%B0%EC%99%80-%EB%8F%99%EA%B8%B0-%EC%B2%98%EB%A6%AC-%EB%B0%A9%EC%8B%9D-%EA%B0%9C%EC%84%A0)에서는 이 문제를 `ApplicationEvent`를 통해서 해결했었습니다. 

Kakfa를 활용할 때도 이 해결 방식과 크게 다르지 않습니다. 애플리케이션 내부에서 관리하던 이벤트를 외부 시스템으로 옮길 뿐입니다. 그래서 결제 준비 API 호출 시에 OrderService는 주문 준비 로직만 실행하고, 그 이후로는 "**주문 준비(order-ready)**"를 했다는 이벤트(혹은 메시지)만 발행하면 됩니다. 그리고 해당 이벤트를 구독하고 있는 컨슈머(**pay-ready-group**)가 이를 받아서 처리하는데, 이 때는 결제 준비에 대한 로직이 실행될 것입니다. 이 과정을 아래 코드처럼 나타낼 수 있습니다.

```java
@Service
@RequiredArgsConstructor
public class OrderService {

	// ...

    @Transactional
    public void prepareOrder(...) {
        
        // ... (주문 조회, 주문 검증, 쿠폰 적용 등) ...
        
		kafkaProducer.produce("order-ready", orderReadyMessage); // 주문 준비 이벤트 발행
    }
}

@Component  
@RequiredArgsConstructor  
public class KafkaPaymentListener {  

	// ...

	// 주문 준비 이벤트 구독 -> 결제 준비 로직 실행
    @KafkaListener(topics = "order-ready", groupId = "pay-ready-group")  
    public void handleOrderReadyMessage(OrderReadyMessage message) {  
        paymentService.preparePayment(...);  
    }
}
```

그런데 한 가지 고려해야 할 부분이 있습니다. 기존에는 결제 준비 API를 호출하면 주문 준비와 결제 준비가 동기적으로 실행되었기 때문에 클라이언트는 **결제 페이지 URL**을 바로 반환받을 수 있었습니다. 하지만 Kafka를 통해 주문 준비(prepareOrder)와 결제 준비(preparePayment)가 **비동기** 이벤트로 분리되는 경우에는 클라이언트에게 응답을 어떻게 주어야 할지 고려해야 합니다.

일단 이것을 한 번 생각해보겠습니다. OrderService에서 이벤트를 발행하고 PaymentService의 결과를 기다려야 할까요? 이는 상황에 따라 다를 수 있습니다. 반드시 그 결과가 필요한 경우에는 비동기로 이벤트를 발행했음에도 그 결과를 기다려야 할 것입니다. 

그러나 현재 상황에서는 OrderService가 PaymentService의 결과가 필요한 경우가 아니기 때문에 저희는 **order-ready** 토픽에 이벤트를 발행한 후 API 응답을 바로 반환하는 방식을 선택했습니다. 물론 API 응답에는 결제 페이지 URL이 없는 상태이고, API를 성공적으로 호출했다는 내용뿐일 것입니다. 

그러면 **order-ready** 토픽에 있는 이벤트(메시지)를 처리하는 PaymentService가 카카오페이로부터 받은 결제 페이지 URL을 어딘가에 저장해야 합니다. 그래서 이것을 애플리케이션 내부에서 저장하고 있기보다는 안정성을 위해 Redis에 저장하기로 했습니다. 그리고 클라이언트에서는 결제를 하기 위해 결제 URL을 조회해야 합니다. 이 때, 카카오페이로부터 아직 응답이 도착하지 않아서 결제 URL이 존재하지 않을 수도 있습니다. 그럴 경우에는 클라이언트에서 재시도를 하는 로직이 필요할 것입니다.

따라서 최종적으로 수정된 결제 준비 API 흐름은 아래 그림처럼 나타낼 수 있습니다.

<img width="800" alt="결제준비" src="https://github.com/user-attachments/assets/9e6d393b-4f89-4eb6-a244-3a17e47b8a61" />

<br>
<br>

### 2. 결제 승인

다음으로 결제 승인 API에 Kafka를 어떻게 적용했는지 알아보겠습니다. 결제 승인 API가 호출(유저가 QR 결제를 진행할 때)이 되면 다음과 같은 흐름의 로직이 실행됩니다.

1. 결제 조회 (payment 테이블 조회)
2. 결제 검증 (요청 유저가 결제 소유자인지 확인)
3. 주문 조회 (orders 테이블 조회)
4. 주문 검증 (요청 유저가 주문 소유자인지 확인)
5. 주문에 포함된 주문 항목 조회 (order_item 테이블 조회)
6. 주문 항목별로 재고 수량 조회 (inventory 테이블 조회)
7. 재고 수량 체크
8. 재고 수량 차감
9. 주문 완료 처리 (주문 상태: pending -> completed)
10. 결제 승인 처리 (결제 상태: ready -> approved)
11. 카카오페이 API 서버로 결제 승인 요청
12. 카카오페이 API 서버 응답 확인
13. 클라이언트로 API 성공/실패 응답 반환

결제 준비 API보다 훨씬 많은 과정이 포함되어 있습니다. 이 과정에서 1,2, 10\~12는 **PaymentService**에서 실행되는 것이고, 나머지 3\~9는 **OrderService**에서 실행되는 것입니다. 그래서 결제 승인 API의 기존 로직도 아래와 같이 OrderService가 PaymentService를 강하게 의존하는 구조였습니다.

```java
@Service
@RequiredArgsConstructor
public class OrderService {

	// ...
	
    private final PaymentService paymentService;

    @Transactional
    public PayApproveResponse completeOrder(...) { // 주문 완료

		paymentService.validatePayment(...) // 결제 검증
		
        // ... (주문 조회, 주문 검증, 주문 항목 조회, 재고 수량 차감 등) ...
        
	    return paymentService.approvePayment(...); // 결제 승인
    }
}

@Service
@RequiredArgsConstructor
public class PaymentService {

	// ...

    @Transactional
    public PayApproveResponse approvePayment(...) { // 결제 승인
        
        // ... (결제 승인 처리, 카카오페이 API로 결제 승인 요청 등) ...
        
        return payApproveResponse;
    }
}
```

이것 역시 강결합 구조를 느슨하게 만들기 위해 Kafka를 활용하였습니다. 하지만 결제 준비 API와는 다르게 주의해야 할 점이 있습니다. 결제 승인 API에서는 주문 완료 로직이 포함되어 있고, 해당 로직의 재고를 차감하는 부분에서 동시성 이슈가 발생할 수 있습니다. 초반에 언급했었던 "Kafka 도입 시에 반드시 만족해야 할 두 번째 요구사항"에 해당하는 것입니다.

기존에는 동시성을 제어하기 위해 `OrderService.completeOrder()` 내부에서 DB 락이나 Redis 분산 락, Lua Script 등을 활용하고 있었습니다. 그러나 DB 락과 분산 락의 경우에는 성능상 한계가 있고, Lua Script는 유지보수성이 떨어진다는 점을 고려해 기존 방법과는 다르게 **이벤트 큐에만 의존해서 동시성을 제어**하는 방향을 선택했습니다.

방법은 간단합니다. 단순하게 `OrderService.completeOrder()`를 실행하는 **컨슈머 인스턴스를 하나만** 두면 됩니다. 그래서 아래와 같이 코드를 수정할 수 있습니다.

```java
@Service
@RequiredArgsConstructor
public class PaymentService {

	// ...

    @Transactional
    public void initPaymentApproval(...) {
        
        // ... (결제 검증) ...
        
		kafkaProducer.produce("payment-approval-init", paymentApprovalInitMessage); // 결제 승인 시작 이벤트 발행
    }

	@Transactional
	public void approvePayment(...) {
		// ... (결제 승인 처리, 카카오페이 API 서버로 결제 승인 요청 등)
	}
}

@Service
@RequiredArgsConstructor
public class OrderService {

	// ...

    @Transactional
    public void completeOrder(...) {
        
        // ... (주문 조회, 주문 검증, 주문 항목 조회, 재고 수량 차감 등) ...
        
		kafkaProducer.produce("order-complete", orderCompleteMessage); // 주문 완료 이벤트 발행
    }
}

@Component  
@RequiredArgsConstructor  
public class KafkaOrderListener {  

	// ...

	// 결제 승인 시작 이벤트 구독 -> 주문 완료 로직 실행 (컨슈머 인스턴스)
    @KafkaListener(topics = "payment-approval-init", groupId = "order-complete-group")  
    public void handlePaymentApprovalInitMessage(PaymentApprovalInitMessage message) {  
        orderService.completeOrder(...); // -> 동시성 이슈 발생 가능 (임계 구역)
    }
}



@Component  
@RequiredArgsConstructor  
public class KafkaPaymentListener {  
  
    // ...

	// 주문 완료 이벤트 구독 -> 결제 승인 로직 실행
    @KafkaListener(topics = "order-complete", groupId = "pay-approve-group")  
    public void handleOrderCompleteMessage(OrderCompleteMessage message) {  
        paymentService.approvePayment(...);
    }
}
```

위에서 논의한 바와 같이 `OrderService.completeOrder()`를 실행하는 컨슈머 인스턴스는 반드시 하나이어야만 동시성 이슈를 제어할 수 있습니다. 이러한 방법은 쉽게 말해 요청으로 들어오는 주문을 **순차적으로 처리**하는 방식입니다. 그래서 동시성 이슈를 원천적으로 차단할 수 있습니다.

그런데 한 가지 우려되는 부분은 이렇게 하나의 컨슈머로 주문을 하나씩 처리하면 지연 현상이 발생할 수 있다는 것입니다. 이에 따라 대기하고 있는 이벤트(혹은 메시지)들은 **동시성 충돌이 발생하지 않는 주문임에도 불구하고 대기해야 하는 상황이 발생**하게 됩니다. 그래서 컨슈머 인스턴스를 하나로 유지해야 한다면 주문 완료 로직을 최대한 빠르게 수행하는 것이 관건입니다.

저희는 이를 위해 동시성 이슈의 근본 원인인 재고 자체를 Redis에서 관리하는 방법을 선택했습니다. 이것은 RDB에서 상대적으로 느린 **쓰기 작업을 최소화함으로써 트랜잭션의 길이를 줄이는** 조치였습니다. 그래서 Redis에서는 각 상품별 재고 수량을 미리 초기화한 후, 주문 완료 로직이 실행되면 주문 상품의 요청 수량만큼 재고 수량을 차감하도록 하였습니다. 다만 원본 테이블에도 업데이트된 재고 수량을 반영해야 하므로 "stock-history"라는 이벤트를 발행해서 비동기적으로 RDB에 업데이트하는 로직을 추가하였습니다.

이를 아래와 같은 코드로 나타낼 수 있습니다. 참고로 하나의 주문에는 여러 주문 상품이 포함되기 때문에 Redis 내부적으로도 트랜잭션 처리가 필요합니다. 이를 `MULTI/EXEC` 명령어를 통해 구현하였습니다. 

```java
@Transactional
public void completeOrder(final Long orderId) {
    Orders order = findOrderNotCompleted(orderId));
  
    decrementStockQuantity(orderId);  // 재고 수량 감소
    
    saveOrderCompletedStatus(order); // 주문 완료 처리
}

private void decrementStockQuantity(final Long orderId) {  
  
    List<OrderItem> orderItems = findOrderItems(orderId); // 주문 항목 조회
    Map<String, Integer> requestQuantities = getRequestQuantities(orderItems);
  
    // 재고 수량 감소 (Redis 트랜잭션 처리)  
    redisTransactionUtil.transaction(operations -> {  
        requestQuantities.forEach((stockKey, requestQuantity) -> {  
            operations.opsForValue().decrement(stockKey, requestQuantity);  
        });
    });
  
    // 재고 히스토리 이벤트 발행
    kafkaProducer.produce("stock-history", stockHistoryMessage);
}
```
<br>

따라서 여기까지의 내용을 아래 그림과 같이 정리할 수 있습니다. 그리고 현재 그림 상에 나타나 있지는 않지만 클라이언트에서는 결제 승인 API 호출 후에 결제 상태를 체크하는 과정이 진행됩니다.

<img width="800" alt="결제승인_v1" src="https://github.com/user-attachments/assets/397e4012-ad64-454a-9e3a-a61c5af28001" />

<br>
<br>

그러면 이제 Kafka로 전환이 완전히 이루어졌을까요? 아직은 아닙니다. Kafka를 도입한 후 여러 시스템 간에 네트워크로 통신하면서 발생하는 잠재적인 문제점을 보완해야 합니다(각 도메인이 마이크로서비스로 통신하는 구조를 가정).

<br>
<br>

## 보상 트랜잭션 적용

기존에는 결제 승인 API가 호출될 때 OrderService를 기점으로 DB 트랜잭션이 하나로 유지되었습니다. 다시 말해 외부 API 호출을 제외하고는 모든 작업을 DB 내부에서 한 번에 처리할 수 있었다는 뜻입니다. 하지만 Kafka를 도입하면서 이러한 작업이 비동기 이벤트를 매개로 분리되고, 하나의 트랜잭션이 여러 트랜잭션으로 나뉘게 되었습니다. 그리고 그 트랜잭션들은 서로 네트워크로 통신을 하게 되었습니다. 그렇기 때문에 현재 수정된 구조는 네트워크 장애가 발생하거나 후속 이벤트를 처리하는 과정에서 예외가 발생하는 경우에 이전까지 작업한 모든 트랜잭션들에 대해서 롤백을 할 수 없는 구조입니다.

그래서 이를 극복하기 위해 이른바 **Saga 패턴**이라는 것을 적용해볼 수 있습니다. Saga 패턴에 대한 내용은 [<Pattern:Saga>](https://microservices.io/patterns/data/saga.html)에서 자세히 소개하고 있습니다. 요약하자면 개별 트랜잭션을 순차적으로 실행하다가 문제가 발생하면 현재 트랜잭션뿐만 아니라 이전 트랜잭션들의 작업 내용에 대해서도 롤백하는 "**보상 트랜잭션**"을 수행하도록 하는 것입니다.

<img width=600 src="https://www.c-sharpcorner.com/article/microservices-architecture-pattern-saga/Images/1.%20Flow.PNG" />

>[이미지 출처] https://www.c-sharpcorner.com/article/microservices-architecture-pattern-saga 
<br>
<br>

그러면 저희 요구사항에도 이것을 한 번 적용해보겠습니다. 우선 트랜잭션 간에 문제가 생길 수 있는 부분을 단순하게 체크해보면 다음과 같습니다.

1. "payment-approval-init(결제 승인 시작)" 메시지 전송 시 일시적인 네트워크 장애 발생
2. OrderService에서 "payment-approval-init(결제 승인 시작)" 메시지 처리 중 예기치 못한 예외 발생
3. "order-complete(주문 완료)" 메시지 전송 시 일시적인 네트워크 장애 발생
4. PaymentService에서 "order-complete(주문 완료)" 메시지 처리 중 예기치 못한 예외 발생

여기서 1번의 경우 아직까지 중요한 작업들이 실행되지 않는 상태이기 때문에 단순히 클라이언트에게 실패했다는 응답을 주고 잠시 후 재시도하도록 하면 될 것입니다. 하지만 나머지의 경우에는 보상 트랜잭션이 필요합니다. 예를 들어, 2번의 경우 주문 완료에 대한 로직이 실행되는데, Redis에서 재고 차감이 모두 완료되고 DB에 주문 완료 상태를 저장하는 도중 에러가 발생한다면 DB에서의 롤백은 보장되지만 Redis에서의 재고 차감 롤백은 보장되지 않습니다. 따라서 Redis에서 재고 차감을 롤백해주는 별도의 보상 트랜잭션이 필요합니다.

그래서 각각의 경우에 따라 보상 트랜잭션을 수행하는 Kafka 토픽을 생성하고,해당 메시지를 처리하는 로직을 별도로 추가하였습니다. 이 때 시스템 상에서 처리하지 못한 메시지를 저장하는 곳을 보통 **DLQ(Dead Letter Queue)** 라고 부르고, 그러한 토픽을 **DLT(Dead Letter Topic)** 라고 부릅니다. 그래서 처리 실패한 메시지들을 담아두는 토픽을 "{원본 토픽명}-dlt"와 같은 이름으로 생성하였습니다.

이에 따라 결제 승인 API 처리 흐름을 다음과 같이 보완하였습니다.

<img width="800" alt="결제승인_v2" src="https://github.com/user-attachments/assets/e31a195e-2dfb-49eb-b271-10e800294c14" />

<br>
<br>

## 다음으로

지금까지 Kafka를 도입한 과정에 대해 자세히 소개드렸습니다.

기존 주문/결제 시스템에서 내부 이벤트 큐를 사용함으로써 발생할 수 있는 문제점으로 인해 저희는 이벤트를 외부에서 관리할 수 있는 Kafka를 도입하고자 했습니다. 이 과정에서 느슨한 결합과 동시성 제어라는 두 가지 요구사항은 반드시 만족해야 했기 때문에 이를 어떻게 Kafka로 해결할 수 있는지 살펴보았습니다. 또한, Kafka를 도입하면서 발생할 수 있는 잠재적인 문제점을 보완하기 위해 보상 트랜잭션을 적용하였습니다.

하지만 아직 몇 가지 고려해야 할 사항들이 남아 있습니다. 클라이언트의 오류 혹은 악의적인 사용자에 의해 Kafka 메시지들이 중복 발행된다면 어떻게 해야 될까요? 그리고 컨슈머에서 메시지 처리 과정 중 서버 장애가 발생해서 서버를 재가동하는 경우 메시지를 어떻게 처리해야 될까요? 프로듀서가 발행한 메시지가 브로커로 전송되는 과정에서 유실된다면 어떻게 해야 될까요? 

이와 같이 Kafka를 사용하면 메시지 유실이나 중복 처리에 대한 문제를 반드시 고려해야 합니다. 따라서 다음 포스팅에서는 이것을 어떻게 해결했는지에 대해 소개하고, Kafka 도입이 안정성과 성능 측면에서 어떤 결과를 보여줬는지 소개하는 시간을 갖겠습니다.
