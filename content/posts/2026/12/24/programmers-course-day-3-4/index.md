---
title: "[프로그래머스 단기 심화] 3~4일차"
date: 2026-12-24T11:32:00+09:00
categories: [ "Programmers" ]
series: [ "programmers-short-term-advanced" ]
tags: [ "백엔드", "과정 로그" ]
draft: true
description: "프로그래머스 백엔드 단기심화 3~4일차 정리기"
keywords: [ "프로그래머스", "백엔드 단기심화", "프로그래머스 단기 심화" ]
author: "DSeung001"
lastmod: 2026-12-24T12:19:00+09:00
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

```mermaid
flowchart LR
  memberId["회원 ID 4"] --> findById["walletRepository.findById(4)"]
  findById --> wallet["CASH_WALLET PK=4"]
  secondWallet["같은 회원 지갑 추가"] -->|"PK 중복"| reject["생성 실패"]
```

이 패키지를 만들면서 흥미로운 부분은 <u>`@ManyToOne` 제약조건이었습니다.</u><br/>

> 도메인 상 회원과 지갑이 1:1이도록 PK를 걸었지만 제약조건이 `@OneToOne`이 아닌 이유는 JPA의 **지연 로딩 문제**를 피하기 위함으로 정리할 수 있습니다.

양방향 `@OneToOne`에서는 `FK`(`CASH_WALLET.HOLDER_ID`)가 없는 쪽에서는 연관 객체 존재 여부를 알 수 없어 결국 조회를 하게 되고 지연 로딩이 깨집니다.
그래서 DB의 공유 PK로 1:1을 보장하고 JPA 매핑은 `@ManyToOne`으로 둔 것이었죠.<br/>
※ **LAZY Loading**: 연관관계의 값을 사용할 때 데이터를 접근해서 가져옴

또 이 구조의 좋은 점은 확장도 고려해볼 수 있겠네요. 나중에 지갑이 세분화돼서 포인트별, 통화별로 나눠진다면 공유 `PK`만 분리하면 되기 때문에 좋은 구조로 보입니다.

### 연쇄 이벤트
회원 가입 이벤트가 발생하면 `Cash`는 회원 동기화와 지갑 생성을 한 번에 처리하지 않고, 회원 동기화 후 다시 이벤트를 발행해 지갑을 생성합니다.

### Support 분리
Support 개념은 강사님이 지은 이름으로 App 계층에서 공통되는 로직이라고 보시면 됩니다.

## 4일차