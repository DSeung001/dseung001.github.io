---
title: "[대규모 시스템 설계 기초] 안정 해시와 키-값 저장소 설계"
date: 2026-12-31T00:00:00+09:00
categories: [ "System Design" ]
series: [ "large-scale-system-design" ]
tags: [ "안정 해시", "해시 링", "가상 노드", "키-값 저장소", "Consistent Hashing", "Key-Value Store" ]
draft: true
description: "대규모 시스템 설계 기초 5장 안정 해시 설계와 6장 키-값 저장소 설계를 정리해보죠."
keywords: [ "안정 해시", "Consistent Hashing", "해시 링", "가상 노드", "키-값 저장소", "Key-Value Store", "CAP 정리", "대규모 시스템 설계" ]
author: "DSeung001"
lastmod: 2026-12-31T00:00:00+09:00
aliases: [ "/posts/2026/12/28/consistent-hashing-design/", "/posts/2026/12/30/consistent-hashing-design/", "/posts/2026/12/30/consistent-hashing-key-value-store-design/" ]
---

## 해시 키 재배치 문제
서버가 4대 있고 여기에 들어오는 요청을 **해시 % 4로 구하는 경우** 하나의 서버에 장애가 발생하고 나서 재분배할 때 3으로 나머지 연산을 다시 하게 됩니다.

그러면 서버에 있는 대부분의 키들이 재배치되게 되는 **대규모 캐시 미스**가 발생합니다.<br/>
※ 캐시 미스: 요청한 키가 해당 서버의 캐시에 없는 상태

아래가 그 예시로 서버 1대가 빠지면 `% 4` 대신 `% 3`으로 다시 계산하면서 대규모 이동이 발생하게 되죠.

<div class="full-width-table">

| 키 | 해시 값 | hash % 4 | hash % 3 | 이동 여부 |
| --- | --- | --- | --- | --- |
| key0 | 18358617 | 1 | 0 | 이동 |
| key1 | 26143584 | 0 | 0 | 유지 |
| key2 | 18131146 | 2 | 1 | 이동 |
| key3 | 35863496 | 0 | 2 | 이동 |
| key4 | 34085809 | 1 | 1 | 유지 |
| key5 | 27581703 | 3 | 0 | 이동 |
| key6 | 38164978 | 2 | 1 | 이동 |
| key7 | 22530351 | 3 | 0 | 이동 |

</div>

## 안정 해시
이를 보완한 게 안정 해시로 해시 공간을 일렬로 쭉 나열한 뒤 맨 앞과 끝을 연결해 링으로 만듭니다.<br/>
해시 공간은 해시 함수가 만들 수 있는 모든 값의 범위이고 해시 링의 원 위에 좌표로 존재하게 되죠.

여기서 서버와 키를 같은 해시 함수로 링에 배치합니다.<br/>
어떤 키가 저장되는 서버는, 그 키 위치에서 시계 방향으로 링을 따라가며 처음 만나는 서버입니다.

<figure class="hash-ring">
<div class="hash-ring__body">
<ul class="hash-ring__legend-list">
  <li><span class="hash-ring__swatch hash-ring__swatch--server"></span>서버</li>
  <li><span class="hash-ring__swatch hash-ring__swatch--key"></span>키</li>
</ul>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 410" role="img" aria-labelledby="hash-ring-title hash-ring-desc">
  <title id="hash-ring-title">해시 링에서 키와 서버를 시계 방향으로 배치한 그림</title>
  <desc id="hash-ring-desc">원 위에 키는 원, 서버는 네모로 표시했다. key0, 서버 0, key1, 서버 1, key2, 서버 2, key3, 서버 3이 시계 방향으로 놓여 있다. key0에서 시계 방향으로 처음 만나는 서버는 서버 0이다.</desc>
  <circle class="hash-ring__disk" cx="230" cy="210" r="140"/>
  <circle class="hash-ring__track" cx="230" cy="210" r="140"/>
  <path class="hash-ring__arrow" d="M240.5 60.4 A150 150 0 0 1 281.3 69" marker-end="url(#hash-ring-arrow)"/>
  <defs>
    <marker id="hash-ring-arrow" markerWidth="5" markerHeight="5" refX="4.2" refY="2.5" orient="auto">
      <path d="M0.4 0.5 L4.6 2.5 L0.4 4.5 Z" class="hash-ring__arrow-head"/>
    </marker>
  </defs>
  <text class="hash-ring__hint" x="230" y="24" text-anchor="middle" font-size="13">시계 방향</text>
  <circle class="hash-ring__key" cx="283.6" cy="80.7" r="6"/>
  <text class="hash-ring__key-label" x="298.1" y="49.5" text-anchor="start" font-size="14">key0</text>
  <rect class="hash-ring__server" x="350.3" y="147.4" width="18" height="18" rx="3"/>
  <text class="hash-ring__server-label" x="394.5" y="146.9" text-anchor="start" font-size="14">서버 0</text>
  <circle class="hash-ring__key" cx="359.3" cy="263.6" r="6"/>
  <text class="hash-ring__key-label" x="394.5" y="283.1" text-anchor="start" font-size="14">key1</text>
  <rect class="hash-ring__server" x="274.6" y="330.3" width="18" height="18" rx="3"/>
  <text class="hash-ring__server-label" x="298.1" y="392.5" text-anchor="middle" font-size="14">서버 1</text>
  <circle class="hash-ring__key" cx="176.4" cy="339.3" r="6"/>
  <text class="hash-ring__key-label" x="161.9" y="392.5" text-anchor="middle" font-size="14">key2</text>
  <rect class="hash-ring__server" x="91.7" y="254.6" width="18" height="18" rx="3"/>
  <text class="hash-ring__server-label" x="65.5" y="283.1" text-anchor="end" font-size="14">서버 2</text>
  <circle class="hash-ring__key" cx="100.7" cy="156.4" r="6"/>
  <text class="hash-ring__key-label" x="65.5" y="146.9" text-anchor="end" font-size="14">key3</text>
  <rect class="hash-ring__server" x="167.4" y="71.7" width="18" height="18" rx="3"/>
  <text class="hash-ring__server-label" x="161.9" y="49.5" text-anchor="end" font-size="14">서버 3</text>
</svg>
</div>
<figcaption>key0은 시계 방향 첫 서버인 서버 0에 저장</figcaption>
</figure>

이 방식으로 하면 서버가 **대규모 캐시 미스**가 해결됩니다.<br/>
왜냐하면 이제 빠진 서버가 맡던 키만 시계 방향의 다음 서버가 이어받습니다.

### 추가 문제와 가상 노드
하지만 이렇게 하면 다음 2가지 문제가 발생하죠.
- 서버가 추가되거나 삭제되면 파티션 크기를 균등하게 유지할 수 없음
- 키를 링 위에 균등하게 배분할 수 없음

※ 파티션: 인접한 서버 사이의 해시 공간

이들을 해결할 방법이 **가상 노드**입니다.<br/>
가상 노드는 실제 서버를 가리키는 링 위의 점입니다. 서버 한 대는 하위로 포함되는 가상 노드를 여러 개 두고, 키 위치에서 시계 방향으로 처음 만나는 가상 노드가 가리키는 서버에 저장합니다.

<figure class="hash-ring">
<div class="hash-ring__body">
<ul class="hash-ring__legend-list">
  <li><span class="hash-ring__swatch hash-ring__swatch--server"></span>서버 0의 가상 노드</li>
  <li><span class="hash-ring__swatch hash-ring__swatch--server-b"></span>서버 1의 가상 노드</li>
  <li><span class="hash-ring__swatch hash-ring__swatch--key"></span>키</li>
</ul>
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 460 410" role="img" aria-labelledby="vnode-ring-title vnode-ring-desc">
  <title id="vnode-ring-title">가상 노드를 많이 올린 해시 링에서 k0이 서버 0으로 가는 그림</title>
  <desc id="vnode-ring-desc">서버 0과 서버 1의 가상 노드가 링 위에 여러 개 번갈아 놓여 있다. k0에서 시계 방향으로 처음 만나는 가상 노드는 서버 0의 가상 노드이므로 k0은 서버 0에 저장된다.</desc>
  <circle class="hash-ring__disk" cx="230" cy="210" r="140"/>
  <circle class="hash-ring__track" cx="230" cy="210" r="140"/>
  <path class="hash-ring__arrow" d="M351.4 298.2 A150 150 0 0 1 339.7 312.3" marker-end="url(#vnode-ring-arrow)"/>
  <defs>
    <marker id="vnode-ring-arrow" markerWidth="5" markerHeight="5" refX="4.2" refY="2.5" orient="auto">
      <path d="M0.4 0.5 L4.6 2.5 L0.4 4.5 Z" class="hash-ring__arrow-head"/>
    </marker>
  </defs>
  <rect class="hash-ring__server" x="224" y="64" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server-b" x="277.6" y="74.7" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server" x="323" y="105" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server-b" x="353.3" y="150.4" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server" x="364" y="204" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server-b" x="353.3" y="257.6" width="12" height="12" rx="2"/>
  <circle class="hash-ring__key" cx="346.1" cy="288.3" r="5"/>
  <text class="hash-ring__key-label" x="368" y="286" text-anchor="start" font-size="13">k0</text>
  <rect class="hash-ring__server" x="323" y="303" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server-b" x="277.6" y="333.3" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server" x="224" y="344" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server-b" x="170.4" y="333.3" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server" x="125" y="303" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server-b" x="94.7" y="257.6" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server" x="84" y="204" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server-b" x="94.7" y="150.4" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server" x="125" y="105" width="12" height="12" rx="2"/>
  <rect class="hash-ring__server-b" x="170.4" y="74.7" width="12" height="12" rx="2"/>
</svg>
</div>
<figcaption>k0은 시계 방향 첫 가상 노드를 따라 서버 0에 저장</figcaption>
</figure>

가상 노드 수를 늘릴수록 키 분포가 더 균등해집니다.<br/>
100~200개를 두면 표준 편차가 평균의 5%에서 10% 사이로 줍니다, 물론 별도의 저장 공간이 더 필요하죠.<br/>
※ **표준 편차**: 값들이 평균에서 얼마나 퍼져 있는지를 보는 척도

## 키-값 저장소
키-값 저장소는 고유한 키에 값을 붙여 저장하는 비관계형 저장소입니다.<br/>

대표 사례는 다음과 같죠.

<div class="full-width-table">

| 구분 | 특징 | 대표 사례 | 주 용도 |
| --- | --- | --- | --- |
| 인메모리 캐시형 | 메모리 기반으로 초저지연 응답 제공하지만 휘발성이거나 선택적 영속화 지원 | Redis, Memcached | API 캐시, 세션 저장소, 랭킹/카운터, 분산 락 |
| 분산 영속성형 | 안정 해시와 복제로 수평 확장 및 고가용성 지원하지만 CAP 트레이드오프(CP/AP) | Amazon DynamoDB, Apache Cassandra, Riak 계열 | 대규모 트래픽 원장/상태 저장, 멀티 리전 복제 |
| 임베디드, 로컬형 | 별도 서버 없이 앱 프로세스 내부에 있으며 LSM-tree/SSTable 등으로 쓰기 최적화 | RocksDB, LevelDB, BoltDB 계열 | 스토리지 엔진 백엔드, 로컬 인덱스/상태 관리 |

</div>

공통점으로 클라이언트는 `put(key, value)`로 값을 넣고 `get(key)`로 값을 읽습니다.<br/>
연산이 단순한 대신, 데이터가 커지면 한 대의 서버로는 담기 어렵죠.

단일 서버일 때는 데이터가 많아질 경우 히트가 적은 데이터를 압축해 디스크로 저장해 두는 방안을 고려해 볼 수 있으나 이 또한 데이터가 계속 늘 경우 메모리와, 디스크로 부족해지는 경우가 옵니다.

### 분산 키-값 저장소
분산을 통해 데이터를 나눠 가져 메모리 문제를 해소하거나 같은 데이터를 복사해 둬 읽기 작업의 속도를 높이는 다중화 방식을 적용할 수 있습니다.

이 분산 환경에서 중요한 건 다음 요소들입니다.
- 데이터가 한 대에 안 들어가서 여러 저장 서버에 나눈다는 점
- 장애를 대비해 같은 데이터를 여러 대에 둔다는 점
- 읽기, 쓰기, 장애, 복제본 불일치를 어떻게 다룰지


분산 키-값 저장소 환경에서도 `CAP 정리`가 적용됩니다.
> CAP 정리: 분산 시스템이 일관성, 가용성, 분할 내성을 동시에 만족할 수 없다는 정리

이는 [이전 글](../../14/scale-up-and-scale-out/#cap)에서 한 번 다뤘죠 여기서 키-값 저장소에 어떻게 적용되는지를 봅니다.

- `C, Consistency(일관성)`: 모든 읽기가 같은 최신 값을 봄
- `A, Availability(가용성)`: 일부 서버에 장애가 나도 나머지 서버가 응답함
- `P, Partition tolerance(분할 내성)`: 서버 사이 네트워크가 끊겨도 시스템이 동작함

분산 시스템에서는 네트워크 분할 문제는 피할 수 없으므로 분할 발생 시 일관성과 가용성 중 하나를 골라야 하죠.
- **일관성**을 우선하면 분할 문제 발생 시 복구를 기다리거나 실패로 응답합니다. 계산이 중요한 은행 잔고로 예시를 들 수 있겠네요.
- **가용성**을 우선하면 서버가 가진 다른 응답을 반환하고 나중에 정합성을 맞춥니다. 장바구니가 이에 가깝습니다.

아래부터 재체크

---

### 데이터 파티션
데이터가 한 저장 서버에 다 들어가지 않으면 여러 서버에 나눠 저장해야 합니다.<br/>
이때 키를 어느 서버에 둘지 정하는 방법이 앞에서 정리한 [안정 해시](#안정-해시)입니다.<br/>
서버마다 맡는 범위를 맞추려면 [가상 노드](#추가-문제와-가상-노드)를 씁니다.

흐름은 아래와 같습니다.

```mermaid
flowchart LR
  keyNode[키] --> hashNode[같은 해시 함수로 계산]
  hashNode --> ringNode[해시 링에 배치]
  ringNode --> serverNode[시계 방향 첫 저장 서버]
```

나머지 연산으로 나누면 서버 수가 바뀔 때 대부분의 키가 재배치됩니다.<br/>
안정 해시를 쓰면 빠진 서버가 맡던 키만 시계 방향의 다음 서버가 이어받습니다.

### 데이터 다중화
한 서버에만 두면 그 서버가 죽는 순간 데이터를 잃거나 읽을 수 없습니다.<br/>
※ 다중화: 같은 데이터를 여러 서버에 복제해 두는 것

그래서 같은 키를 N개의 서버에 복제합니다. 보통 N은 3을 씁니다.<br/>
복제 서버를 고를 때도 안정 해시를 씁니다.

```mermaid
flowchart LR
  keyPos[키 위치] --> v0["서버 0의 가상 노드"]
  v0 --> v0b["서버 0의 다음 가상 노드"]
  v0b --> v1["서버 1의 가상 노드"]
  v1 --> v2["서버 2의 가상 노드"]
  v0 --> s0[서버 0]
  v1 --> s1[서버 1]
  v2 --> s2[서버 2]
```

시계 방향으로 링을 따라가며, 물리 서버가 겹치지 않게 N대를 고릅니다.<br/>
위 그림에서 서버 0의 가상 노드가 두 번 나와도 서버 0은 한 번만 셉니다.<br/>
가능하면 이 복제본을 서로 다른 데이터 센터에 두어, 한 센터가 통째로 내려가도 다른 센터에서 읽을 수 있게 합니다.

### 데이터 일관성과 불일치 해소
복제본이 여러 개면 쓰기와 읽기가 서로 다른 서버를 볼 수 있습니다.<br/>
그래서 몇 대가 응답해야 성공으로 볼지를 정족수로 정합니다.<br/>
※ 정족수: 읽기나 쓰기를 성공으로 치기 위해 필요한 최소 응답 서버 수

<div class="full-width-table">

| 기호 | 의미 |
| --- | --- |
| N | 복제본 수 |
| W | 쓰기 정족수. W대의 서버가 쓰기를 확인해야 성공 |
| R | 읽기 정족수. R대의 서버에서 응답을 받아야 성공 |

</div>

W = 1 또는 R = 1이면 응답은 빨라지지만, 최신 값을 못 볼 가능성이 커집니다.<br/>
보통 N = 3, W = 2, R = 2를 많이 씁니다.

```mermaid
flowchart TB
  writeReq[쓰기] --> s0[서버 0]
  writeReq --> s1[서버 1]
  readReq[읽기] --> s1
  readReq --> s2[서버 2]
```

N = 3, W = 2, R = 2이면 쓰기는 서버 0과 서버 1이 확인하고, 읽기는 서버 1과 서버 2에서 받습니다.<br/>
W + R > N이므로 쓰기와 읽기가 서버 1에서 겹칩니다. 그래서 읽기가 최신 쓰기를 볼 수 있습니다.

일관성 수준은 대략 이렇게 나뉩니다.
- 강한 일관성: 쓰기 이후의 읽기는 항상 최신 값을 봄
- 약한 일관성: 쓰기 이후의 읽기가 최신 값을 보지 못할 수 있음
- 최종 일관성: 쓰기가 끝나면 잠시 값이 달라도, 시간이 지나면 복제본이 같아짐

가용성을 우선하는 키-값 저장소는 최종 일관성을 택하는 경우가 많습니다.

최종 일관성을 택하면 같은 키에 대해 여러 버전이 동시에 남을 수 있습니다.<br/>
이때 버전 번호만으로는 어느 쓰기가 먼저였는지 알기 어렵죠.

그래서 벡터 시계를 씁니다.<br/>
※ 벡터 시계: `[서버, 버전]` 쌍의 목록으로, 데이터가 어떤 서버에서 몇 번 바뀌었는지 기록하는 방법

<div class="full-width-table">

| 버전 | 벡터 시계 | 비교 |
| --- | --- | --- |
| D1 | [S0, 1] | 서버 S0가 처음 씀 |
| D2 | [S0, 2] | D1 이후 S0가 다시 씀. D2가 D1보다 최신 |
| D3 | [S0, 2], [S1, 1] | D2를 바탕으로 S1이 씀 |
| D4 | [S0, 2], [S2, 1] | D2를 바탕으로 S2가 씀. D3와 충돌 |

</div>

벡터 시계를 비교하면 한 버전이 다른 버전의 이전 상태인지, 서로 독립적으로 바뀐 충돌인지를 가릴 수 있습니다.<br/>
D2는 D1의 다음 상태이고, D3와 D4는 서로 다른 서버가 따로 바꾼 충돌입니다.<br/>
충돌이면 클라이언트가 버전을 보고 합치는 식으로 해소하는 방식이 책에 나옵니다.

### 장애 처리
분산 환경에서는 서버가 느려지거나 죽는 일을 전제로 둬야 합니다.

<div class="full-width-table">

| 상황 | 대응 |
| --- | --- |
| 장애 감지 | 가십 프로토콜 |
| 일시 장애 | 느슨한 정족수, 단서 후 임시 위탁 |
| 복제본 차이 | 머클 트리 |
| 센터 장애 | 다른 데이터 센터의 복제본 |

</div>

※ 가십 프로토콜: 각 서버가 주기적으로 다른 서버와 멤버십 목록을 주고받으며, 하트비트가 오래 끊긴 서버를 장애로 보는 방법<br/>
※ 느슨한 정족수: 원래 맡아야 할 서버가 죽어 있으면, 링에서 다음으로 건강한 서버를 임시로 골라 정족수를 채우는 방법<br/>
※ 단서 후 임시 위탁: 임시로 쓰기를 받아 둔 서버가, 원래 서버가 살아나면 그 데이터를 넘겨주는 방법<br/>
※ 머클 트리: 데이터 블록의 해시를 잎으로 두고, 부모는 자식 해시의 해시로 만든 트리. 루트 해시만 비교해도 어느 구간이 다른지 좁힐 수 있음

원래 서버가 일시적으로 죽으면 흐름은 아래와 같습니다.

```mermaid
flowchart LR
  coord[코디네이터] --> s0[서버 0]
  coord --> s2[서버 2]
  coord --> s3["서버 3 임시 저장"]
  s3 -->|"서버 1 복구"| s1[서버 1]
```

N = 3인데 서버 1이 죽어 있으면, 링에서 다음으로 건강한 서버 3이 쓰기를 임시로 받습니다.<br/>
서버 1이 살아나면 서버 3이 그 데이터를 서버 1에 넘겨줍니다.

### 읽기와 쓰기 경로
읽기와 쓰기는 코디네이터가 받아 해당 키의 복제 서버와 통신합니다.<br/>
※ 코디네이터: 클라이언트의 읽기나 쓰기 요청을 받아 해당 키의 복제 서버들과 통신하는 노드. 클러스터의 아무 노드나 이 역할을 할 수 있음

쓰기는 아래 순서로 진행됩니다.

```mermaid
flowchart LR
  clientW[클라이언트] --> coordW[코디네이터]
  coordW --> s0w[서버 0]
  coordW --> s1w[서버 1]
  coordW --> s2w[서버 2]
  s0w --> ackW[W대 확인]
  s1w --> ackW
  s2w --> ackW
  ackW --> clientW
```

각 서버는 Cassandra를 예로 들면 아래 순서로 기록합니다.
1. 커밋 로그에 기록
2. 메모리의 멤테이블에 기록
3. 멤테이블이 가득 차면 디스크의 SSTable로 내림

※ 커밋 로그: 장애 복구를 위해 쓰기를 먼저 남겨 두는 로그<br/>
※ 멤테이블: 메모리에 있는 쓰기 버퍼<br/>
※ SSTable: 디스크에 정렬된 키-값 형태로 저장한 파일

W대의 서버가 쓰기를 확인하면 클라이언트에 성공을 돌려줍니다.

읽기는 아래 순서로 진행됩니다.

```mermaid
flowchart LR
  clientR[클라이언트] --> coordR[코디네이터]
  coordR --> s0r[서버 0]
  coordR --> s1r[서버 1]
  coordR --> s2r[서버 2]
  s0r --> gatherR[R대 응답]
  s1r --> gatherR
  s2r --> gatherR
  gatherR --> clockR[값이 다르면 벡터 시계]
  clockR --> clientR
```

서버 안에서는 먼저 멤테이블을 봅니다.<br/>
없으면 블룸 필터로 해당 키가 있을 법한 SSTable만 골라 디스크에서 읽습니다.<br/>
※ 블룸 필터: 어떤 키가 집합에 없을 가능성을 빠르게 걸러 주는 자료구조. 없다고 하면 확실히 없고, 있다고 하면 실제로는 없을 수도 있음

여러 복제본의 값이 다르면 벡터 시계로 최신 버전을 고르거나 충돌을 클라이언트에 넘깁니다.