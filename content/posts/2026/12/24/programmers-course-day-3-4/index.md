---
title: "[프로그래머스 단기 심화] 3~4일차"
date: 2026-12-24T11:32:00+09:00
categories: [ "Programmers" ]
series: [ "programmers-short-term-advanced" ]
tags: [ "백엔드", "과정 로그" ]
draft: true
description: "프로그래머스 백엔드 단기심화 3~4일차 정리. Cash 지갑과 원장, Market 컨텍스트의 장바구니와 주문 스냅샷 설계를 정리한다."
keywords: [ "프로그래머스", "백엔드 단기심화", "프로그래머스 단기 심화", "Market", "장바구니", "주문 스냅샷" ]
author: "DSeung001"
lastmod: 2026-12-24T18:24:00+09:00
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
`Cash` 패키지는 `Member`의 식별자와 동일한 식별자를 `PK`로 합니다.<br/>
이렇게 식별자를 맞춘 이유는 회원의 ID로 쉽게 지갑을 찾을 수 있고 회원에 지갑이 2개 생기는 것 또한 `PK 제약조건`으로 막을 수 있기 때문입니다.

다만 `save()`는 ID가 채워진 엔티티를 `UPDATE`로 처리해서 덮어씌우는 문제는 아래 연쇄 이벤트에서 다룹니다.

```mermaid
flowchart LR
  memberId["회원 ID 4"] --> findById["walletRepository.findById(4)"]
  findById --> wallet["CASH_WALLET PK=4"]
  secondWallet["같은 ID로 지갑 저장"] -->|"INSERT"| reject["PK 중복으로 실패"]
  secondWallet -->|"save는 update"| overwrite["기존 지갑 덮어씀"]
```

이 패키지를 만들면서 흥미로운 부분은 <u>`@ManyToOne` 매핑이었습니다.</u><br/>

> 도메인 상 회원과 지갑이 1:1이도록 PK를 걸었지만 매핑이 `@OneToOne`이 아닌 이유는 JPA의 **지연 로딩 문제**를 피하기 위함으로 정리할 수 있습니다.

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

이제 **신규 회원일 때만** 이벤트를 발행한다는 점입니다. 이전처럼 활동점수로 회원 정보가 수정될 때마다 지갑 생성 이벤트가 나가면 문제가 생기기 때문이죠.

```java
boolean isNew = !cashMemberRepository.existsById(member.getId());
// ... CashMember 저장
if (isNew) {
    eventPublisher.publish(new CashMemberCreatedEvent(new CashMemberDto(_member)));
}
```

`save`이니 업데이트문이므로 괜찮지 않을까 생각했지만 반복되는 이벤트 중에 신규 객체가 이전 값이랑 동기화되지 않고 차이가 발생할 경우 그 데이터를 덮어씌우는 문제가 발생할 수 있죠.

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

지금은 포스트와 상품 등록이 카트로 이어지고 카트에서 주문으로 이어지는 구조가 패키지와 DB 관계를 분리하면서 할 수 있는 지에 중점을 두고 진행했습니다

> **MSA + DDD**라는 컨샙에 맞춰 진행