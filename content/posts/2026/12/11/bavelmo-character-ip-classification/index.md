---
title: "[Bavelmo] 캐릭터 명을 통해 IP 분류하기"
date: 2026-12-11T23:37:00+09:00
categories: [ "Project", "Bavelmo" ]
series: [ "bavelmo" ]
tags: [ "Agent", "자동화" ]
draft: true
description: "Bavelmo에서 Agent를 통해 캐릭터명으로 된 부분 분류하기"
keywords: [ "Bavelmo", "Agent", "자동화" ]
author: "DSeung001"
lastmod: 2026-12-13T21:38:00+09:00
---

## 배경
**현재 사이트는 최대한의 자동화를 추구합니다.**<br/>

현재 이 서비스는 **95%** 까지는 자동 매칭이 되지만 분류를 위해 **5%** 는 직접 관리자로 동작을 해야 합니다.<br/>
지금은 상품 데이터가 수집되고 나서 하루 2~3분 정도 제품의 중복을 합치는 데 쓰고 있죠.

> 이 사이트의 메인 컨셉은 같은 상품을 여러 쇼핑몰에서 **얼마**로 팔고 있는지 한눈에 보여 주기

위 컨셉을 지키기는 걸로 관리자의 기능을 구성했습니다.<br/>
그게 바로 **관리자의 중복 후보** 기능입니다. 버튼 몇 번만 누르면 돼서 일주일에 한두 번만 봐도 가능합니다.<br/>
현재 수집 대상으로 새로 추가되는 상품 수가 대략 500개에서 1,000개 사이로 수집됩니다.<br/>

그 데이터에서 중복 후보가 20~50개 정도 발생하는데 조작을 10번 내외로 해결 가능하죠.<br/>
**아래 화면**에서 기준 굿즈에 대해서 합칠 대상을 체크하고 모두 합치기 버튼으로 **굿즈 병합**을 요청할 수 있습니다.
![바벨모 관리자 중복 후보 화면. 중복 의심 굿즈가 그룹으로 묶여 있고 선택한 상품을 기준에 합치는 버튼이 있다](./image/bavelmo-admin-duplicate-candidates.webp)

사이트는 현재 여러 가지 조건을 텍스트 기반으로 필터링하고 관계를 매핑합니다.<br/>
이는 [저번에 쓴 글](/posts/2026/11/07/bavelmo-goods-finder/#작품과-캐릭터-찾기)에서도 일부 다루고 있죠.

지금은 캐릭터 명을 다루는 알고리즘에 개선이 있어 다음 사항들이 추가되었습니다.<br/>
사이트 운영에서 이 부분의 조건이 너무 낮았다고 판단이 섰기 때문이죠.
- 캐릭터 명으로 구분되는 값은 앞의 시작이 이름으로 시작되거나 공백, 특수문자, 또는 글자 종류가 바뀌는 경우
- 뒤에도 같은 조건을 넣지만 조사(의, 가, 는, 를, 에, 와)는 허용하고 (이, 은)의 경우 이름으로 될 여지가 있어 보류
- 너무 짧은 글자는 오탐의 경우가 많아 4글자 이상만 캐릭터명으로 지정

## 문제점

텍스트 기반으로 캐릭터를 매칭하면 동명 캐릭터의 존재로 약 **1%** 가 다른 작품으로 포함되게 됩니다.<br/>
특정 IP가 아닌 상품이 그 IP에 포함되면 눈에 너무 잘 띄더군요.


이렇게 되는 경우는 <u>"아리", "미나"</u>처럼 상품명 중간에 끼는 부분에서도 발생했습니다.<br/>
또 다른 IP이더라도 캐릭터들끼리 동명이인 경우나 상품명에 요소로 포함되는 경우가 발생했습니다.

예를 들어 드래곤볼로 IP를 필터링하면 <u>**거대화의 잔쿠고 / 손오공**이 드래곤볼 IP에 잘못 포함되는 걸 볼 수 있습니다.</u>
![바벨모 굿즈 파인더에서 드래곤볼로 검색한 상품 140개 목록](./image/bavelmo-goods-finder-dragon-ball.webp)

※ 손오공은 글자수 4글자 제한 전에 추가된 값입니다.

## 개선
위 문제를 해결하기 위해 **Agent** 를 추가해 보는 게 이 글의 목적입니다.
```mermaid
flowchart LR
  A[서버] --> B[스케줄링] --> C[수집] --> D[필터링]
  D ==>|캐릭터로 걸린 상품| E[Agent가 캐릭터 매칭]
  D -->|이름 직접 일치| F[IP만 연결]
  D -->|나머지| G[미분류]

  class E agent
  classDef agent fill:#2563eb,stroke:#1e40af,color:#ffffff,stroke-width:2px
```
파란 노드에 해당하는 기능을 이번에 추가할 겁니다.
> 이 단계에서 캐릭터명으로 필터링이 걸린 상품의 IP 오분류율을 줄이는 게 목표입니다.

이 단계는 수집과 필터링 다음에 위치하게 할 거고 곧바로 구현할 거지만<br/>
이를 구현하기 전에 정해야 될 사항이 있습니다.

<u>LLM 모델, 한 요청에 넣을 상품 수, 응답을 기다리는 시간과 실패했을 때 다시 보내는 횟수와 간격 등에 대한 수치</u>를 정하고 그 값에 대한 타당한 근거를 도출하고 이를 기반으로 구현해야하죠.

## 실험 설정

이 실험을 통해 측정합니다, 자세히 말하면 아래 항목들이죠.
- **정확도**: 직접 눈으로 분리한 정답 데이터셋 156개와 얼마나 유사하게 측정하는지
- **보내는 데이터 형식**: 이미지를 CPU로 전처리 후 보낼지, 텍스트 값으로 해결 가능한지
- **토큰과 비용**: 토큰 대비 비용 최적화가 가능한 수단인지
- **설정**: 해당 작업에 적절한 모델과 시간 설정인지
- **배치 처리**: 배치 처리할 때 적절한 데이터 양은 어느 정도인지?

위 사항들을 기준으로 삼고 실험에서는 현재 다음 환경으로 분기를 했죠.

| 항목 | 설정 |
| --- | --- |
| **Gemini 모델** | <ul><li>기본 모델로 <code>gemini-3.8-flash</code></li><li>더 가볍고 저렴한 <code>gemini-3.5-flash-lite</code></li></ul> 위 두 모델로 비교, 사고 수준은 두 모델 모두 기본값으로 진행|
| **배치 처리량** | <ul><li>10, 20, 50, 100건까지 늘려 진행</li><li>누락과 TTL 시간을 넘기는지 체크</li></ul> |
| **데이터 전달 방식** | <ul><li>이미지를 전처리 후 같이 보내는 방식</li><li>상품 주소 방식</li><li>상품명만 전달하는 방식</li></ul> |

**이미지 전처리**는 서버가 쇼핑몰 사진을 내려받아 긴 변 512px JPEG로 줄인 뒤 요청에 직접 넣는 방식입니다.<br/>
CPU에서 동작하므로 부담이 늘지만, [저번 글](/posts/2026/12/08/bavelmo-lightsail-load-test/#현재-지표)에서 현재 CPU가 넉넉한 걸 본 뒤 부담을 더 줘도 된다고 판단해서 추가했습니다.

원본(1000×1000, 118KB)과 512px로 전처리한 사진(512×512, 28KB)은 아래서 확인 가능합니다.

<div class="content-image-row">

![카드파이트 뱅가드 오오쿠라 메구미 아크릴 스탠드 원본 사진. 1000×1000 크기로 오른쪽 위에 저작권 표기가, 받침대에 뱅가드 Divinez 로고가 있다](./image/bavelmo-photo-vanguard-original.webp)
![같은 아크릴 스탠드 사진을 긴 변 512px로 줄인 모습. 저작권 표기와 받침대 로고를 여전히 읽을 수 있다](./image/bavelmo-photo-vanguard-512.webp)

</div>

전처리로 용량은 4분의 1 수준이지만 로고나 텍스트 정보는 읽을 수 있습니다.<br/>
이 상품은 상품명에 들어간 캐릭터명 때문에 주술회전으로 오분류되어 있었습니다.<br/>
텍스트만 보면 오탐이 발생하지만 사진의 뱅가드 로고와 저작권 표기를 보면 다른 작품임을 알 수 있죠.

**정답 데이터셋**을 미리 뽑은 뒤 일일이 보고 구분하는 방식을 채택했습니다.<br/>
다음 이미지처럼 아닌 경우를 체크해서 진행했습니다.

이번에 데이터셋은 다음과 같은 과정을 통해 도출했습니다.
{{< sized-image src="./image/bavelmo-hardset-original-and-huggy.webp" alt="IP 소속 정답 검토 화면. 오리지널 프라모델과 Huggy Good Smile Bubbles를 다른 작품으로 표시하고, 허기의 본고로 붕괴: 스타레일을 적었다" width="860" >}}

일일이 정답임을 골랐으며 156개 데이터에 대하여 대략 30분 정도 걸렸습니다.<br/>

이번에는 수작업으로 원본 링크를 통해 IP를 검사하려 했지만 이에 대해 더 대량으로 데이터를 처리하게 된다면 화면 녹화를 통한 스킬화를 해서 도구로 만들어야겠더군요.
{{< sized-image src="./image/bavelmo-hardset-clear-card-and-doctor-stone.webp" alt="IP 소속 정답 검토 화면. 점프페스타 클리어 카드와 닥터 스톤 콜라보 굿즈를 다른 작품으로 표시했고, 클리어 카드는 사진이 있어야 판단 가능에 체크되어 있다" width="860" >}}

**검토 화면**에는 Claude가 미리 예상한 답과 근거를 같이 띄워 두었습니다.<br/>
이를 통해 Claude의 예상과 제가 눈으로 확인한 결정 값들을 비교하며 **오차의 수치화**가 가능했습니다.

156건을 통해 비교하면 Claude의 예상은 9건이 틀려 정답률이 **94.2%** 였습니다.<br/>
틀린 9건은 직접 본 결과, 이미 있는 IP에 다른 IP 상품이 포함된 경우였습니다.<br/>
참고로 확신도 high, low 개념을 검토에 사용했는데 이는 Claude 자체가 붙인 신뢰도 구분 값입니다.

low는 Claude도 그 답이 특정 IP 같지만 신뢰도 낮은 경우이며 high는 신뢰도가 높은 경우죠.<br/>
<u>high로 답한 143건 중 3건(2.1%), low로 답한 13건 중 6건(46%)</u>이 틀린 걸로 확인되었습니다.

## 실험 결과
이제 위 실험 설정으로 조건을 검사한 결과입니다.<br/>
※ 표에는 없지만 상품 `URL`을 전달하는 것도 해봤지만 유의미한 정확도 차이 없이 토큰만 발생해서 제외했습니다.


<div class="result-table-wrap">
<table class="result-table">
<thead>
<tr>
<th class="start" scope="col">모델</th>
<th class="start" scope="col">입력</th>
<th class="num" scope="col">배치</th>
<th class="num" scope="col">정답률</th>
<th class="num" scope="col">오연결<span class="unit">최대 37개</span></th>
<th class="num" scope="col">소속<span class="unit">재현율</span></th>
<th class="num" scope="col">사진 필요<span class="unit">정답률</span></th>
<th class="num" scope="col">미응답</th>
<th class="num" scope="col">상품당<span class="unit">입력 토큰</span></th>
<th class="num" scope="col">API 중앙값<span class="unit">초</span></th>
<th class="num" scope="col">API 최대<span class="unit">초</span></th>
</tr>
</thead>
<tbody>
<tr class="lite">
<th class="model" rowspan="8" scope="rowgroup">gemini-3.5-<br>flash-lite</th>
<th class="input" rowspan="4" scope="rowgroup">텍스트</th>
<td class="num">10</td>
<td class="num">94.2~94.8%</td>
<td class="num">7~9</td>
<td class="num">99.2~100%</td>
<td class="num">14~16/20</td>
<td class="num">0</td>
<td class="num">88</td>
<td class="num">1.3</td>
<td class="num">2.0</td>
</tr>
<tr class="lite">
<td class="num">20</td>
<td class="num">91.6~92.9%</td>
<td class="num">9~10</td>
<td class="num">97.5~98.3%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">78</td>
<td class="num">1.5~1.6</td>
<td class="num">1.7</td>
</tr>
<tr class="lite">
<td class="num">50</td>
<td class="num">93.5~94.2%</td>
<td class="num">8</td>
<td class="num">98.3~99.2%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">73</td>
<td class="num">1.9~2.2</td>
<td class="num">2.5</td>
</tr>
<tr class="lite">
<td class="num">100</td>
<td class="num">91.0~92.3%</td>
<td class="num">10</td>
<td class="num">96.6~98.3%</td>
<td class="num">14/20</td>
<td class="num">0</td>
<td class="num">70</td>
<td class="num">3.2~3.5</td>
<td class="num">3.9</td>
</tr>
<tr class="lite band-start">
<th class="input" rowspan="4" scope="rowgroup">사진</th>
<td class="num">10</td>
<td class="num">94.2%</td>
<td class="num">7</td>
<td class="num">98.3%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">346</td>
<td class="num">2.5~2.8</td>
<td class="num">7.0</td>
</tr>
<tr class="lite">
<td class="num">20</td>
<td class="num">94.8%</td>
<td class="num">8</td>
<td class="num">100%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">336</td>
<td class="num">3.0~3.3</td>
<td class="num">4.7</td>
</tr>
<tr class="lite">
<td class="num">50</td>
<td class="num">92.9~94.2%</td>
<td class="num">8</td>
<td class="num">97.5~99.2%</td>
<td class="num">16/20</td>
<td class="num">0</td>
<td class="num">331</td>
<td class="num">5.2</td>
<td class="num">7.2</td>
</tr>
<tr class="lite">
<td class="num">100</td>
<td class="num">94.2%</td>
<td class="num">8</td>
<td class="num">99.2%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">328</td>
<td class="num">7.3~7.9</td>
<td class="num">8.3</td>
</tr>
<tr class="flash band-start">
<th class="model" rowspan="8" scope="rowgroup">gemini-3.8-<br>flash</th>
<th class="input" rowspan="4" scope="rowgroup">텍스트</th>
<td class="num">10</td>
<td class="num">96.8%</td>
<td class="num">4</td>
<td class="num">99.2%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">88</td>
<td class="num">26.1</td>
<td class="num">50.8</td>
</tr>
<tr class="flash">
<td class="num">20</td>
<td class="num">96.8%</td>
<td class="num">5</td>
<td class="num">100%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">78</td>
<td class="num">36.1</td>
<td class="num">57.4</td>
</tr>
<tr class="flash">
<td class="num">50</td>
<td class="num">95.5%</td>
<td class="num">7</td>
<td class="num">100%</td>
<td class="num">18/20</td>
<td class="num">0</td>
<td class="num">73</td>
<td class="num">14.2</td>
<td class="num">31.9</td>
</tr>
<tr class="flash">
<td class="num">100</td>
<td class="num">96.8%</td>
<td class="num">5</td>
<td class="num">100%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">70</td>
<td class="num">40.3</td>
<td class="num">47.7</td>
</tr>
<tr class="flash band-start">
<th class="input" rowspan="4" scope="rowgroup">사진</th>
<td class="num">10</td>
<td class="num">98.1%</td>
<td class="num">3</td>
<td class="num">100%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">346</td>
<td class="num">32.4</td>
<td class="num">103.8</td>
</tr>
<tr class="flash">
<td class="num">20</td>
<td class="num">97.4%</td>
<td class="num">4</td>
<td class="num">100%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">336</td>
<td class="num">19.6</td>
<td class="num">67.8</td>
</tr>
<tr class="flash">
<td class="num">50</td>
<td class="num">96.8%</td>
<td class="num">5</td>
<td class="num">100%</td>
<td class="num">18/20</td>
<td class="num">0</td>
<td class="num">331</td>
<td class="num">15.6</td>
<td class="num">23.4</td>
</tr>
<tr class="flash">
<td class="num">100</td>
<td class="num">96.8%</td>
<td class="num">5</td>
<td class="num">100%</td>
<td class="num">18/20</td>
<td class="num">0</td>
<td class="num">328</td>
<td class="num">36.5</td>
<td class="num">41.6</td>
</tr>
</tbody>
</table>
</div>


## 개선
