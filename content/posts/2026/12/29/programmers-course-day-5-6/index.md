---
title: "[프로그래머스 단기 심화] 5~6일차(DDD 마무리 + 카프카 + 쿠버네티스)"
date: 2026-12-29T17:47:00+09:00
categories: [ "Programmers" ]
series: [ "programmers-short-term-advanced" ]
tags: [ "백엔드", "과정 로그" ]
draft: true
description: "프로그래머스 백엔드 단기심화 5~6일차 정산 후보와 홀딩 지갑 배분, 카프카 파티션과 컨슈머 그룹, 쿠버네티스 Pod와 Service 흐름을 정리"
keywords: [ "프로그래머스", "백엔드 단기심화", "프로그래머스 단기 심화", "DDD", "카프카", "비동기 메시징", "쿠버네티스", "정산", "홀딩 지갑" ]
author: "DSeung001"
lastmod: 2026-12-30T19:06:00+09:00
aliases: [ "/posts/2026/12/29/programmers-course-day-5/" ]
---

## 5일차
오늘로 `DDD`가 종료되고 `카프카` 맛보기를 진행했습니다.<br/>
기술적으로 어려운 부분은 없었으며 이커머스가 가지는 정산 구조를 로직화하는 게 핵심이었습니다.<br/>
이전 수업의 [결제 흐름](../../24/programmers-course-day-3-4/#결제-흐름)과 [홀딩 지갑](../../24/programmers-course-day-3-4/#홀딩-지갑)처럼 말이죠.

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
  joined(["회원 가입"]) --> memberListener(["리스너"])
  memberListener -->|"회원 사본"| payoutMember["회원 사본<br/>PayoutMember"]
  memberListener -->|"빈 정산서 생성"| payoutGroup

  orderPaid(["주문 결제 완료<br/>상품 A, B, C"]) --> orderListener(["리스너<br/>PayoutEventListener"])
  orderListener -->|"조회"| orderDetail["주문 상품<br/>OrderItem"]
  orderListener -->|"생성"| candidates["정산 항목 후보<br/>PayoutCandidateItem"]

  subgraph payoutGroup ["정산서: Payout"]
    payoutItem["정산 항목<br/>PayoutItem"]
  end
  candidates -->|"결제일로부터 14일 지난 후보 수집<br/>addItem()"| payoutItem
```

회원이 가입하면 이벤트 리스너가 `Payout` 컨텍스트에 회원 사본인 `PayoutMember`와 빈 정산서를 생성하죠.<br/>
그리고 주문 결제가 완료되면 `PayoutEventListener`가 주문 상품을 조회해 정산 항목 후보를 쌓습니다.<br/>
결제일로부터 14일이 지난 후보만 모아, 대금을 받는 판매자별로 정산서 항목에 연결하고 처리합니다.<br/>

이 수집 작업은 스프링 배치로 스케줄링하는 구조입니다.<br/>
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
그래서 정산할 때 대금을 받는 판매자를 기준으로 후보를 모아 각자의 정산서에 넣죠. 결제일로부터 14일이 지나지 않은 후보는 정산 항목으로 옮기지 않습니다.<br/>

수수료 비율은 `Market`이 주문 시점에 남기고 후보를 만들 때 그 비율로 수수료와 대금을 나눠 저장합니다.

대금이 나가는 지갑은 이전에 만들어 둔 홀딩 지갑을 사용하죠.<br/>
그래서 흐름 자체는 홀딩 입금이 끝난 뒤, 결제일로부터 14일 후 정산 작업을 통해 홀딩 지갑의 금액을 판매자에게 배분합니다.


### 카프카
카프카에 대해서도 이벤트 수신 및 파티셔닝 등을 배우게 되었죠.<br/>
이번 글에서는 수업에서 다룬 용어와 컨슈머 그룹 주의점을 정리합니다.<br/>
용어가 달라질 뿐 개념은 직관적입니다.

<div class="full-width-table">

| 용어 | 뜻 |
|---|---|
| 브로커 | 레코드를 저장하는 서버 |
| 토픽 | 같은 종류의 레코드를 모아 두는 식별자가 있는 저장 공간 |
| 레코드 | 토픽의 파티션에 들어가는 메시지 1건을 의미하며 컨슈머가 읽어도 일정 기간 보관 |
| 키 | 키가 있으면 같은 키 레코드를 같은 파티션으로 보낼 때 쓰는 값 |
| 파티션 | 토픽을 나눈 단위로 순서는 파티션 안에서만 보장됨 |
| 오프셋 | 파티션 안에서 레코드의 순번 (0부터) |
| 프로듀서 | 레코드를 넣는 쪽 |
| 컨슈머 | 레코드를 가져가 읽는 쪽 |
| 컨슈머 그룹 | 같은 그룹 ID로 묶인 컨슈머들. 레코드 하나를 그룹 안에서는 한 컨슈머만 받음 |

</div>

수업 중의 주의점으로
- 서로 다른 일을 하는 리스너의 그룹 ID를 같게 두면 오류 없이 같은 컨슈머 그룹으로 묶여 파티션을 나눠 받습니다. 파티션이 하나이면 한쪽만 이벤트를 받으니 주의가 필요합니다.
- 같은 그룹 안에서는 파티션마다 컨슈머 하나만 동작하므로 동시에 일하는 컨슈머는 최대 파티션 수만큼입니다.

## 6일차 쿠버네티스
6일차는 쿠버네티스의 흐름을 보았습니다.<br/>
쿠버네티스는 단순한 서버의 수평 확장을 넘어 <u>**무중단 배포, 장애 복구, MSA 확장**</u>을 관리하는 데 비용이 커질 때 도입하기 좋은 솔루션입니다. 그래서 무조건 적용이 아닌 필요한 이유가 확실할 때 적용해야 하죠.

제가 수강 중인 **단기 부트캠프**는 이런 상황을 가정해 두고 **쇼핑몰** 플랫폼을 개발하며 **학습**이 목표입니다.

수업의 흐름은 작은 개념부터 큰 개념으로 나아갔죠.

### **Pod**: 
>Pod: 컨테이너를 담는 최소 실행 단위

`Deployment`는 `ReplicaSet`을 통해 원하는 `Pod` 개수를 유지해 가용성을 담당합니다.<br/>
`replicas` 옵션을 바꾸면 같은 방식으로 `Pod`를 늘리거나 줄여 스케일링이 가능하며 이미지를 바꾸면 새 `ReplicaSet`으로 점진 교체하고, 실패하면 이전 상태로 롤백이 가능해서 유연하게 관리하기 좋죠.

   ```mermaid
   flowchart TB
     deploy["Deployment<br/>원하는 상태 선언"] --> rs["ReplicaSet<br/>Pod 개수 유지"]
     rs --> pod1["Pod"]
     rs --> pod2["Pod"]
     rs --> pod3["Pod"]
   ```

`Service`는 애플리케이션의 진입점인 가상 IP를 통해 여러 `Pod`로 트래픽을 분산합니다.

   ```mermaid
   flowchart LR
     client["요청"] --> svc["Service<br/>가상 IP"]
     svc --> pod1["Pod"]
     svc --> pod2["Pod"]
     svc --> pod3["Pod"]
   ```

서비스의 타입은 접근 범위에 따라 `ClusterIP`, `NodePort`, `LoadBalancer`를 설정할 수 있습니다.

<div class="full-width-table">

| 타입 | 접근 | 노출 방식 | 용도 |
|---|---|---|---|
| `ClusterIP` | 클러스터 내부만 | 클러스터 안 고정 IP | DB, 백엔드 |
| `NodePort` | 내부와 외부 | 모든 노드의 `30000–32767` 포트 | 개발과 테스트 |
| `LoadBalancer` | 내부와 외부 | 외부 로드밸런서와 공인 IP | 프로덕션 |

</div>

### **YAML**: 명령어가 아닌 명세서를 통한 스택 정의

쿠버네티스 환경에서 일일이 명령어를 통해 만드는 게 아닌 `YAML` 파일을 통해 공유 가능하고 유지보수가 용이하게 관리하는 방법으로 여기에는 이미지, 포트, 리소스, request/limit, 라벨 등이 포함됩니다. 또 `kubectl delete -f`로 해당 `YAML`을 지정해 지우면 관련 리소스가 삭제되니 주의가 필요하죠.

### **멀티 컨테이너 Pod**: 로그 Pod 결합

보통은 컨테이너와 `Pod`를 1대1로 대응하게 구성하지만 다음 패턴이 필요할 때 멀티 컨테이너로 구성할 수 있습니다.
- **Sidecar**: 메인 컨테이너를 보조하며, 수업에서는 로그를 읽는 컨테이너를 같은 Pod에 같이 띄움
- **Ambassador**: 외부 서비스와의 통신을 메인 앱에서 분리해 대신 맡김
- **Adapter**: 메인 앱의 출력을 다른 형식으로 변환함

### **ConfigMap / Secret**

- `ConfigMap`: DB 주소, 포트, 환경 변수처럼 공개돼도 되는 설정을 코드와 분리할 때 사용하며 환경 변수로 넣거나 `/etc/config`에 파일로 `Pod`에 넣을 수 있습니다. 환경 변수로 넣은 값을 바꾸려면 Pod를 다시 만들어야 하고, 파일로 마운트한 값은 기본적으로 시간이 지나면 갱신됩니다.<br/>
- `Secret`: 비밀번호, API 키처럼 민감한 값을 담습니다. 저장은 Base64 인코딩이며 암호화와는 별개입니다. 저장 시 암호화는 클러스터에서 따로 설정합니다. `ConfigMap`처럼 환경 변수 또는 파일 마운트로 주입이 가능하죠.

### **PV / PVC**

`Pod`는 종료 시 데이터가 사라지므로 별도의 디스크로 데이터를 유지합니다. 도커의 볼륨 같은 개념이죠.<br/>
- **PV**: 클러스터의 실제 데이터 저장소
- **PVC**: `PV`에서 저장 공간 할당받아 실제 `Pod`와 연결 (스토리지 정보와 Pod를 분리하기 위함)
- **Bound**: 요청에 맞는 PV가 연결됨

```mermaid
flowchart LR
  pod["Pod"] -->|"마운트"| pvc["PVC<br/>저장 공간 요청"]
  pvc -->|"Bound"| pv["PV<br/>실제 디스크"]
```

### 최종 형태

최종적으로 이 형태로 시스템 구조를 만들어 봤습니다.

```mermaid
flowchart LR
  user["외부 사용자"] --> feSvc
  subgraph ns ["Namespace: demo-app"]
    direction LR
    subgraph frontend ["Frontend Layer"]
      direction TB
      feSvc["frontend-service<br/>LoadBalancer :80"]
      feDeploy["Frontend Deployment<br/>replicas: 2"]
      fePod1["Pod 1"]
      fePod2["Pod 2"]
      feDeploy --> fePod1
      feDeploy --> fePod2
      feSvc --> fePod1
      feSvc --> fePod2
    end
    subgraph backend ["Backend Layer"]
      direction TB
      beSvc["backend-service<br/>ClusterIP :8080"]
      beDeploy["Backend Deployment<br/>replicas: 2"]
      bePod1["Pod 1"]
      bePod2["Pod 2"]
      beDeploy --> bePod1
      beDeploy --> bePod2
      beSvc --> bePod1
      beSvc --> bePod2
    end
    fePod1 --> beSvc
    fePod2 --> beSvc
  end
```

이제 사이드 프로젝트하며 배운 걸 정리하는 시간을 거치겠군요.
