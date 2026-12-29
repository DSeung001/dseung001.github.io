---
title: "[프로그래머스 단기 심화] 3~4일차(DDD)"
date: 2026-12-24T11:32:00+09:00
categories: [ "Programmers" ]
series: [ "programmers-short-term-advanced" ]
tags: [ "백엔드", "과정 로그" ]
draft: false
description: "프로그래머스 백엔드 단기심화 3~4일차 결제 시스템 구성 정리"
keywords: [ "프로그래머스", "백엔드 단기심화", "프로그래머스 단기 심화", "Market", "장바구니", "주문 스냅샷", "토스페이먼츠", "주문 결제", "정산"]
author: "DSeung001"
lastmod: 2026-12-29T09:09:00+09:00
---

## 3일차

수업은 아래처럼 수강생들이 강사님의 진도를 따라 진행하고, 확인은 PR로 하는 방식이었습니다.
![CASH_WALLET 테이블 조회 결과와 연쇄 이벤트 질문. 지갑 6건 중 4번과 5번만 잔액이 있고, syncMember가 호출될 때마다 지갑 생성 이벤트가 발생하면 활동점수 수정 시 어떤 문제가 생기는지 묻고 답한다](./image/cash-wallet-table-and-sync-question.webp)

### 이벤트 복기
이번 수업에서는 Cash(지갑) 패키지를 추가하며 1~2일차의 이벤트 분리, 폴더 분리, DB 복제 등의 리팩토링을 다시 적용해 보는 시간이었습니다.

```mermaid
flowchart LR
    join["Member: 회원 가입"] -->|"MemberJoinedEvent 발행"| springEvent["Spring 이벤트"]
    springEvent -->|"수신"| postListener["PostEventListener"]
    springEvent -->|"수신"| cashListener["CashEventListener (신규)"]
```

위처럼 멤버는 동일하게 `MemberJoinedEvent` 이벤트를 발생하면 이를 스프링 이벤트로 받아 리스너들이 이를 동작하게 합니다. 이러면 좋은 점이 `Member` 패키지에 추가 로직 없이 수신부를 추가할 수 있는 확장성 있는 구조가 완성되죠.

이를 통해 또 언급 가능한 개념으로는 SOLID의 개방 폐쇄 원칙을 따르는 구조기도 하네요.

### Cash 식별자 효율화
`Wallet`은 `Member`의 식별자와 동일한 식별자를 `PK`로 합니다.<br/>
이렇게 식별자를 맞춘 이유는 회원의 ID로 쉽게 지갑을 찾을 수 있고 회원에 지갑이 2개 생기는 것 또한 `PK 제약조건`으로 막을 수 있기 때문입니다.

다만 ID가 채워진 엔티티를 `save()`하면 `INSERT`가 아니라 `UPDATE`로 처리됩니다.<br/>
그래서 같은 회원으로 지갑을 다시 저장하면 PK 중복으로 실패하지 않고 기존 지갑을 덮어쓸 수 있습니다. 이 문제는 아래 연쇄 이벤트에서 이어서 다룹니다.

```mermaid
flowchart LR
  memberId["회원 ID 4"] --> findById["walletRepository.findById(4)"]
  findById --> wallet["CASH_WALLET PK=4"]
  secondWallet["같은 ID로 지갑 저장"] -->|"INSERT"| reject["PK 중복으로 실패"]
  secondWallet -->|"save는 update"| overwrite["기존 지갑 덮어씀"]
```

이 패키지를 만들면서 흥미로운 부분은 <u>`@ManyToOne` 매핑이었습니다.</u><br/>

> 도메인상 회원과 지갑이 1:1이도록 PK를 걸었지만 매핑이 `@OneToOne`이 아닌 이유는 JPA의 **지연 로딩 문제**를 피하기 위함으로 정리할 수 있습니다.

양방향 `@OneToOne`에서는 `FK`(`CASH_WALLET.HOLDER_ID`)가 없는 쪽에서는 연관 객체 존재 여부를 알 수 없어 결국 조회를 하게 되고 지연 로딩이 깨집니다.<br/>
그래서 DB의 공유 PK로 1:1을 보장하고 JPA 매핑은 `@ManyToOne`으로 둔 것이었죠.<br/>
※ **LAZY Loading**: 연관관계의 값을 사용할 때 데이터를 접근해서 가져옴

또 이 구조의 좋은 점은 확장도 고려해 볼 수 있겠네요. 나중에 지갑이 세분화돼서 포인트별, 통화별로 나눠진다면 공유 `PK`만 분리하면 되기 때문에 좋은 구조로 보입니다.

### 연쇄 이벤트
회원 가입 이벤트가 발생하면 `Cash`는 회원 동기화와 지갑 생성을 한 번에 처리하지 않고 회원 동기화한 뒤 체크한 뒤에 이벤트를 발행해 지갑을 생성합니다.

```mermaid
flowchart LR
  joined["MemberJoinedEvent"] --> sync["Cash: syncMember()"]
  modified["MemberModifiedEvent"] --> sync
  sync -->|"신규 회원일 때만 <br/>CashMemberCreatedEvent 발행"| wallet["Cash: createWallet()"]
```

이제 **신규 회원일 때만** 이벤트를 발행합니다.<br/>
이전과 같이 활동점수로 회원 정보가 수정될 때도 `syncMember()`는 호출되지만, 이미 있는 회원이면 지갑 생성 이벤트를 내지 않습니다.

```java
boolean isNew = !cashMemberRepository.existsById(member.getId());
// ... CashMember 저장
if (isNew) {
    eventPublisher.publish(new CashMemberCreatedEvent(new CashMemberDto(_member)));
}
```

수정 때마다 지갑 생성 이벤트가 나가면 `createWallet()`이 다시 호출됩니다.<br/>
앞에서 본 것처럼 `Wallet`은 이미 있으므로 `save()`가 기존 지갑을 `UPDATE`로 덮어쓸 수 있습니다.<br/>
그래서 신규 회원일 때만 `CashMemberCreatedEvent`를 발행해 지갑이 다시 만들어지지 않게 막습니다.

### Support 분리
`UseCase`가 늘어나면서 `App` 계층에 `Support` 층을 추가했습니다.

다시금 체크를 하면
- **Facade**: 모듈의 단일 진입점으로 트랜잭션 경계(`@Transactional`, 조회는 `readOnly`)를 잡고 로직은 위임
- **UseCase**: 회원 동기화, 지갑 생성처럼 하나의 비즈니스 흐름을 실행
- **Support**: `UseCase`로 넣기엔 흐름이 적지만 조회처럼 자주 쓰는 기능을 모아 Facade에 호출되게 함

```mermaid
flowchart LR
  inLayer["In: EventListener, DataInit"] --> facade["CashFacade"]
  facade --> syncUseCase["CashSyncMemberUseCase"]
  facade --> walletUseCase["CashCreateWalletUseCase"]
  facade --> support["CashSupport"]
  syncUseCase --> outLayer["Out: Repository"]
  walletUseCase --> outLayer
  support --> outLayer
```

이제 Facade는 단일 진입점으로서 역할하며 실제 로직은 UseCase와 Support에 맡겨 최대한 간결하게 유지합니다.

### 입출금과 CashLog
지갑의 잔액 같은 값은 직접 수정하지 않고 `credit`(입금)과 `debit`(출금) 메서드로만 조정하며 바뀔 때마다 `CashLog`를 남깁니다.

아래처럼 `오버로딩`으로 사용성을 늘린 게 흥미로워 가져와 봅니다.
```java
public void credit(long amount, CashLog.EventType eventType, String relTypeCode, int relId) {
    balance += amount;
    addCashLog(amount, eventType, relTypeCode, relId);
}
public void credit(long amount, CashLog.EventType eventType, BaseEntity rel) {
    credit(amount, eventType, rel.getModelTypeCode(), rel.getId());
}
public void credit(long amount, CashLog.EventType eventType) {
    credit(amount, eventType, holder);
}
```

로그는 지갑에 종속되므로 `Wallet`에서 영속성 전이를 설정했습니다.

```java
@OneToMany(mappedBy = "wallet", cascade = {PERSIST, REMOVE}, orphanRemoval = true)
private List<CashLog> cashLogs = new ArrayList<>();
```

- **PERSIST**: 부모를 저장할 때 자식도 함께 저장
- **REMOVE**: 부모를 삭제할 때 자식도 함께 삭제
- **orphanRemoval**: 부모 컬렉션에서 빠진 자식을 고아 데이터로 봐 제거

`credit`으로 `cashLogs`에 로그를 추가하기만 하면 로그의 `save()` 작업 없이도 변경 감지와 PERSIST 전이로 잔액 `UPDATE`와 로그 `INSERT`를 묶을 수 있죠.

### 쇼핑몰 도메인 붙이기
해당 단기 심화과정은 쇼핑몰이 주제입니다.<br/>
그래서 `Market` 컨텍스트를 새로 만들어 상품, 장바구니, 주문으로 이어지는 쇼핑몰의 메인 기능들을 붙였죠.

```mermaid
flowchart TB
  subgraph eventFlow ["이벤트: 회원과 장바구니 준비"]
    join["MemberJoinedEvent"] --> sync["MarketMember 동기화"]
    sync -->|"신규만"| cart["Cart 생성"]
  end

  subgraph initFlow ["MarketDataInit: 쇼핑몰 흐름 재현"]
    postApi["Post API 조회<br/>(PostApiClient.getItems)"] -->|"makeBaseProducts"| product["Product 생성"]
    product -->|"makeBaseCartItems<br/>cart.addItem()"| cartItem["CartItem<br/>(Product 참조)"]
    cartItem -->|"makeBaseOrders<br/>createOrder()"| orderItem["OrderItem<br/>(현재 가격 정산비율 복제)"]
  end

  cart -->|"장바구니 조회"| cartItem
```

회원 복제와 장바구니 자동 생성은 앞에서 본 Cash의 연쇄 이벤트와 같은 패턴입니다.

### Post를 상품으로 가져오기
`Market`에서 팔 상품은 `Post`의 글을 바탕으로 합니다. (상품이 글인 서비스)<br/>
`Market`이 `Post` 엔티티나 리포지토리에 직접 접근하면 그건 컨텍스트 경계를 무너뜨리므로 [2일차 글](../../22/programmers-course-ot-day-2/#양방향-통신)에서 다룬 방식처럼 `PostApiClient`로 `/api/v1/post/posts`를 호출해 글 목록을 받아 오도록 합니다.

```mermaid
flowchart LR
  marketInit["MarketDataInit"] --> apiClient["PostApiClient"]
  apiClient -->|"HTTP GET"| postApi["/api/v1/post/posts"]
  postApi -->|"PostDto 목록"| product["Product 생성"]
```

현재 상태의 응답 값이 필요한 작업이므로 `HTTP` 요청으로 처리했죠.

### 장바구니는 참조, 주문은 복제
장바구니와 주문의 읽기 전략은 다르게 적용합니다.<br/>
아직 결제 전인 장바구니는 상품 가격이 바뀌면 적용돼야 하지만 주문은 주문 시점의 값을 그대로 복제해야 하죠.

```java
// 장바구니에 상품 추가
// 장바구니는 Product만 참조
public void addItem(Product product) {
    CartItem cartItem = new CartItem(this, product);
    this.getItems().add(cartItem);
    this.itemsCount++;
}
```

`CartItem`에는 상품명이나 가격이 없고 `Product`만 있습니다.<br/>
그래서 장바구니를 조회할 때 상품의 현재 가격을 따라갑니다.

```java
// 주문에 상품 추가
// 주문에 상품 값 복제
public void addItem(Product product) {
    OrderItem orderItem = new OrderItem(
            this,
            product,
            product.getName(),
            product.getPrice(),
            product.getSalePrice()
    );

    items.add(orderItem);

    price += product.getPrice();
    salePrice += product.getSalePrice();
}
```

`OrderItem`은 생성 시점에 `productName`, `price`, `salePrice`를 복사합니다.<br/>
이러면 정산 비율도 주문 당시 값으로 남게 되죠.

```java
// 실제 정산 금액
private double payoutRate = MarketPolicy.PRODUCT_PAYOUT_RATE;
```

이는 나중에 상품 가격이나 수수료 정책이 바뀌어도 주문 당시의 금액과 정산 비율이 남아야 하는 특징 때문입니다.

### 스프링에서 걸린 지점
`Post` 조회 API를 붙이는 과정에서 `open-in-view: false` 옵션이 중요해졌는데요.<br/>
※ **OSIV**(Open Session In View): 영속성 컨텍스트를 HTTP 응답이 끝날 때까지 열어 두는 설정

이 프로젝트는 `OSIV`가 꺼져 있어서 트랜잭션이 끝나면 영속성 컨텍스트도 함께 닫힙니다.<br/>
컨트롤러에서 `new PostDto(post)`를 만들 때 `post.getAuthor()`처럼 지연 로딩 필드를 읽으므로 트랜잭션을 어디에 거느냐에 따라 결과가 갈리게 되는 부분을 주의해야 합니다.

| 구분 | Facade에만 `@Transactional` | Controller에도 `@Transactional` |
| --- | --- | --- |
| 트랜잭션 범위 | 조회가 끝나는 시점까지 | 조회부터 DTO 변환까지 |
| Facade 반환 후 | 영속성 컨텍스트가 닫힘 | 컨트롤러 트랜잭션이 유지됨 |
| `post.getAuthor()` | `LazyInitializationException` | 지연 로딩으로 조회 가능 |

```java
@GetMapping
@Transactional(readOnly = true)
public List<PostDto> getItems() {
    return postFacade
            .findByOrderByIdDesc()
            .stream()
            .map(PostDto::new)
            .toList();
}
```

그래서 지연 로딩 필드가 있는 경우 컨트롤러에서 `@Transactional(readOnly = true)`를 통해 DTO 변환까지 트랜잭션이 확장하게 했죠. 또 `Facade`의 `@Transactional`은 기본 전파 속성(`REQUIRED`)이라, 컨트롤러에서 연 트랜잭션에 합쳐지게 되므로 추가 체크 포인트도 발생하지 않습니다.

## 4일차
이 단기 과정은 세미 프로젝트 전 7일 수업을 받습니다.<br/>
내일까지는 **MSA와 비동기 메시징**을 다루고 수요일에 **쿠버네티스 기반 CI/CD**, 목요일에 **검색 마이크로서비스 구현**을 다루는데 재밌겠군요.

금일 수업의 전체 흐름은 이랬습니다.

```mermaid
flowchart LR
  marketCash["Market과 Cash 결제 이벤트 연동"] --> toss["토스페이먼츠 승인 API"]
  toss --> refactor["설정, DTO, 타입 코드 리팩토링"]
  refactor --> payout["Payout 정산 컨텍스트 신설"]
```

메인이 된 파트는 `Market`과 `Cash`에 결제에 대한 체크를 마친 뒤 외부 API를 부르는 구조였고 중반부는 `DDD`에 적합하게 의존성 방향 정리와 설정 값들은 `yml` 파일을 바라보게 하는 설정 그리고 후반부는 내일 있을 배치 처리에서 다룰 정산 작업의 골조를 넣는 작업을 했습니다.

### 결제 흐름
아래 흐름대로 결제가 구현되었습니다.<br/>
결제 로직에서 대부분의 개념들은 **이전 수업의 복기라 다른 점**을 위주로 정리하겠습니다.

![결제 시퀀스 다이어그램. 사용자가 결제 버튼을 누르면 CodePen 프론트가 토스 결제창을 띄우고, 성공 URL로 이동한 뒤 Market이 주문 상태와 잔액을 확인한다. 토스 승인 후 Cash가 결제 금액을 충전하고 홀딩 지갑으로 옮기며, 처리 결과를 프론트에 표시한다](./image/order-payment-sequence-diagram.webp)

- 컨텍스트를 이벤트로 연결하므로 리스너들은 단계마다 별도의 트랜잭션으로 따로 커밋됩니다.
- 결제는 한 트랜잭션 단위로 묶이지 않았기 때문에 실패 시 **보상 처리**가 중요한 구조입니다.
- 현재는 실패 시 `cancelRequestPayment()` 함수로 `requestPaymentDate`를 `null`로 되돌려 다시 결제할 수 있게 합니다. 이미 충전된 PG 금액은 구매자 지갑에 남습니다.

### 준영속 주문과 지연 로딩
토스페이먼츠 승인 API를 붙이다가 [3일차에 정리한 OSIV 문제](#스프링에서-걸린-지점)가 다시 발생했습니다. <br/>
`OSIV`가 꺼져 있으면 조회 트랜잭션이 끝나는 순간 주문은 준영속이 됩니다.<br/>

`Controller`가 주문을 조회한 뒤 취소 여부나 결제 진행 여부, 잔액 등의 검사 로직을 돌리는데 이 조회가 `Facade` 영역에서 트랜잭션이 종료돼 컨트롤러에서 참조하던 주문의 값이 준영속 상태가 되었죠.<br/>
※ **준영속**: 영속성 컨텍스트에서 분리된 상태로 객체는 있지만 지연 로딩과 변경 감지는 동작하지 않음

문제였던 로직은 결제 요청 이벤트를 만들 때 `order.toDto()`로 주문을 `DTO`로 변환하는 과정에서 `buyer.getNickname()`을 읽는 부분이었습니다. 준영속 상태에서 닉네임을 읽으면 `LazyInitializationException`이 발생합니다. 닉네임 조회가 통과된다 해도 변경 감지가 없어 `requestPaymentDate`는 DB에 저장되지 않는 문제는 동일하죠.

그래서 Facade 안에서 ID로 주문을 다시 조회해 영속 상태로 만든 뒤 `requestPayment()`를 호출하도록 바꿨습니다.

```java
@Transactional
public void requestPayment(Order order, long pgPaymentAmount) {
    // 주문데이터 재참조
    marketSupport.findOrderById(order.getId()).get().requestPayment(pgPaymentAmount);
}
```

3일차에는 컨트롤러에 `@Transactional(readOnly = true)`를 걸어 DTO 변환까지 트랜잭션을 늘렸습니다.<br/>
이번에는 결제 요청이 쓰기 작업이고, 컨트롤러는 그 앞에서 토스 승인 API를 호출합니다. 조회 트랜잭션을 컨트롤러까지 연장하기보다 결제 요청 트랜잭션 안에서 주문을 다시 조회하는 쪽을 택했습니다.

### 홀딩 지갑
토스페이먼츠 승인 이후에는 판매자에게 바로 지급하지 않고 홀딩 지갑에서 임시 보관을 처리합니다.<br/>

즉 지갑에 이미 남아 있는 잔액과 토스 결제 금액을 합쳐서 주문 금액을 냅니다. PG로 들어온 돈도 일단 구매자의 지갑을 거치는 구조이죠.<br/>
그래서 예치금 결제와 PG 결제와 둘을 섞은 결제를 같은 흐름으로 다룰 수 있습니다.<br/>

사용자가 결제를 진행하면 성공 시 다음 순서대로 `CashLog`가 쌓이게 됩니다.

| 순서 | 지갑 | 동작 | `CashLog.EventType` |
|---|---|---|---|
| 1 | 구매자 | `credit(pgPaymentAmount)` | `충전__PG결제_토스페이먼츠` |
| 2 | 구매자 | `debit(salePrice)` | `사용__주문결제` |
| 3 | 홀딩 | `credit(salePrice)` | `임시보관__주문결제` |

결제된 주문 금액을 홀딩 지갑에 보관해 둔 뒤, 다음 정산 작업을 통해 판매자에게 지급합니다.<br/>
이런 형태가 가지는 장점은 다음과 같죠.
- 결제 때 쌓인 `CashLog`가 적합한지 정산 작업에서 검증한 뒤 결과를 반영하거나 원인을 추적하기 용이합니다.
- 정산 전까지 홀딩 지갑에 돈을 보관함으로써 문제 상황 발생 시 지급 전에 대응할 수 있습니다.
- 정산 시점에 판매자 수수료를 적용하기 용이합니다.

### 정산
4일차에는 정산의 틀을 추가했습니다.<br/>
사용자마다 개인 지갑처럼 개인 정산서를 추가해서 배치 처리를 돌릴 때 이 사용자에게 정산서가 있다는 걸 전제로 작업할 수 있는 구조입니다.

```mermaid
flowchart LR
  joined["MemberJoinedEvent"] --> sync["Payout: syncMember()"]
  modified["MemberModifiedEvent"] --> sync
  sync -->|"신규 회원일 때만 <br/>PayoutMemberCreatedEvent 발행"| payout["Payout: createPayout()"]
```

스프링 배치 처리 완료 후 다시 정산서를 만들어서 1개임을 유지하는 구조로 될 것 같군요.<br/>
아직 작업을 하지 않았지만 배치 작업 시 정산서에 연결된 아이템들을 비교해서 정산서에 최종 금액을 검증하고 예치금 부분과 캐시로그로 이차 검증하는 구조가 되지 않을까 봅니다.

추가적으로 홀딩 지갑이 어느 정도 트래픽을 버틸까 궁금했는데
![홀딩 지갑 트래픽과 락 질문. 모든 결제 대금을 홀딩 지갑 하나에 넣으면 트래픽을 견디는지, 사용자별 홀딩 지갑으로 나누면 어떤 문제가 생기는지 묻고, 단일 홀딩 지갑과 짧은 락, 스케일아웃으로 답한다](./image/holding-wallet-traffic-and-lock-question.webp)

동접자 200~500 정도는 홀딩 테이블로도 가능할 거 같다는 생각이 들었습니다.<br/>
근거는 [저번에 다룬 블로그](../../14/scale-up-and-scale-out/#비교군)와 위 강사님의 의견으로 이게 참 애매한 게 컴퓨팅 파워가 다르다는 점인데<br/>
대부분의 서비스에서는 디스크에 접근하는 홀딩 지갑에 락을 거는 정도로도 충분할거 같고 피크를 대비한 대기열 추가가 괜찮은 설계로 보입니다.
