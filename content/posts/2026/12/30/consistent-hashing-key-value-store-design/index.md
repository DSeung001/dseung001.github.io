---
title: "[대규모 시스템 설계 기초] 안정 해시와 키-값 저장소 설계"
date: 2026-12-30T22:23:00+09:00
categories: [ "System Design" ]
series: [ "large-scale-system-design" ]
tags: [ "안정 해시", "해시 링", "가상 노드", "키-값 저장소", "Consistent Hashing", "Key-Value Store" ]
draft: true
description: "대규모 시스템 설계 기초 5장 안정 해시 설계와 6장 키-값 저장소 설계를 정리해보죠."
keywords: [ "안정 해시", "Consistent Hashing", "해시 링", "가상 노드", "키-값 저장소", "Key-Value Store", "CAP 정리", "대규모 시스템 설계" ]
author: "DSeung001"
lastmod: 2026-12-30T22:26:00+09:00
aliases: [ "/posts/2026/12/28/consistent-hashing-design/", "/posts/2026/12/30/consistent-hashing-design/" ]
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