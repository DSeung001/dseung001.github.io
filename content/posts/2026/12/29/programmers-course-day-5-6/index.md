---
title: "[프로그래머스 단기 심화] 5~6일차(DDD 마무리 + 카프카 + 쿠버네티스)"
date: 2026-12-29T17:47:00+09:00
categories: [ "Programmers" ]
series: [ "programmers-short-term-advanced" ]
tags: [ "백엔드", "과정 로그" ]
draft: true
description: "프로그래머스 백엔드 단기심화 5~6일차 DDD 마무리, 카프카 비동기 메시징, 쿠버네티스 정리"
keywords: [ "프로그래머스", "백엔드 단기심화", "프로그래머스 단기 심화", "DDD", "카프카", "비동기 메시징", "쿠버네티스" ]
author: "DSeung001"
lastmod: 2026-12-30T17:40:00+09:00
aliases: [ "/posts/2026/12/29/programmers-course-day-5/" ]
---

## 5일차
오늘로 `DDD`가 종료되고 `카프카` 맛보기를 진행했습니다.<br/>
기술적으로 어려운 부분은 없었으며 이커머스가 가지는 정산 구조를 로직화하는 게 핵심이었습니다.<br/>
어제 수업에서의 [결제와 홀딩 지갑](../../24/programmers-course-day-3-4/#결제-흐름)처럼 말이죠

### 쇼핑몰 도메인

쇼핑몰 도메인을 정리하면 아래와 같습니다.
| 컨텍스트 | 책임 | 주요 모델 |
|---|---|---|
| Member | 회원 원본 | `Member` |
| Post | 글. 상품의 원천 | `Post` |
| Market | 상품, 장바구니, 주문, 수수료 계산 | `Product`, `Cart`, `Order`, `OrderItem`, `MarketPolicy` |
| Cash | 지갑과 돈의 이동 기록 | `Wallet`, `CashLog` |
| Payout | 누구에게 얼마를 언제 줄지 결정 | `PayoutCandidateItem`, `Payout`, `PayoutItem`, `PayoutPolicy` |

수업에서는 위 도메인을 패키지로 구현했죠.<br/>
전체적인 흐름은 아래와 같습니다.
```mermaid
flowchart TB
  joined(["회원 가입"]) --> payoutMember["회원 사본<br/>PayoutMember"]
  payoutMember --> memberListener(["리스너"])

  orderPaid(["주문 결제 완료<br/>상품 A, B, C"]) --> orderListener(["리스너<br/>PayoutEventListener"])
  orderListener -->|"조회"| orderDetail["주문 상품<br/>OrderItem"]
  orderListener -->|"생성"| candidates["정산 항목 후보<br/>PayoutCandidateItem"]

  memberListener -->|"빈 정산서 생성"| payoutGroup
  subgraph payoutGroup ["정산서: Payout"]
    payoutItem["정산 항목<br/>PayoutItem"]
  end
  candidates -->|"14일 지난 후보 수집<br/>addItem()"| payoutItem
```

회원이 가입하면 `Payout` 컨텍스트에 회원 사본인 `PayoutMember`와 빈 정산서가 이벤트 리스너로 생성되죠.<br/>
그리고 주문이 완료되면 `PayoutEventListener`가 주문 상품을 조회해 정산 항목 후보를 쌓습니다.<br/>
원래라면 스프링 배치를 통해 작업 단위를 분리하여 스케줄링으로 작업을 처리하죠. 

14일이 지난 후보만 대금을 받는 사람들을 모아서 정산 후보에서 실질 정산서의 아이템으로 연결하고 처리합니다.<br/>
수업에서는 **리플렉션**으로 후보의 결제일을 조정해서 앱이 시작될 때 배치를 직접 돌리며 테스트를 했죠.

정산 데이터의 구조는 아래와 같습니다.

```mermaid
flowchart BT
  subgraph candidateGroup ["정산 후보: PayoutCandidateItem"]
    c1(["후보 1"])
    c2(["후보 2"])
    c3(["후보 3"])
    c4(["후보 4"])
    c5(["후보 5"])
  end

  subgraph itemGroup ["정산 항목: PayoutItem"]
    i1(["항목 1"])
    i2(["항목 2"])
  end

  c1 --> i1
  c5 --> i2
  i1 & i2 --- payout["정산서<br/>Payout"]
  payout --- member["회원<br/>PayoutMember"]
```

한 회원의 정산서에는 그 회원이 받을 정산 항목이 여러 개 담깁니다.<br/>
그래서 정산할 때 대금을 받는 사람을 기준으로 후보를 모아 각자의 정산서에 넣죠. 수수료는 `Market`이 주문 시점의 비율로 계산하고 후보를 만들 때 이미 수수료와 대금으로 나눠 저장합니다.

대금이 나가는 지갑은 이전에 만들어 둔 홀딩 지갑을 사용하죠.<br/>
그래서 흐름 자체는 홀딩 입금이 끝난 뒤 14일 후 정산 작업을 통해 홀딩 지갑의 금액을 배분합니다.


### 카프카
카프카에 대해서도 이벤트 수신 및 파티셔닝 등을 배우게 되었죠.<br/>
용어가 달라질 뿐 개념은 직관적입니다.

<div class="full-width-table">

| 용어 | 뜻 |
|---|---|
| 브로커 | 레코드를 저장하는 서버 |
| 토픽 | 같은 종류의 레코드를 모아 두는 식별자가 있는 저장 공간 |
| 레코드 | 토픽에 들어가는 메시지 1건을 의미하며 컨슈머가 읽어도 일정 기간 보관 |
| 키 | 레코드가 들어갈 파티션을 정하는 값 |
| 파티션 | 토픽을 나눈 단위로 순서는 파티션 안에서만 보장됨 |
| 오프셋 | 파티션 안에서 레코드의 순번 (0부터) |
| 프로듀서 | 레코드를 넣는 쪽 |
| 컨슈머 | 레코드를 가져가 읽는 쪽 |
| 컨슈머 그룹 | 같은 그룹 ID로 묶인 컨슈머들. 레코드 하나를 그룹 안에서는 한 컨슈머만 받음 |

</div>

수업 중의 주의점으로
- 서로 다른 일을 하는 리스너의 그룹 ID를 같게 두면 별도 오류 없이 한쪽만 이벤트를 받으니 주의가 필요합니다.
- 같은 그룹 안에서는 파티션마다 컨슈머 하나만 동작하므로 동시에 일하는 컨슈머는 최대 파티션 수만큼입니다.