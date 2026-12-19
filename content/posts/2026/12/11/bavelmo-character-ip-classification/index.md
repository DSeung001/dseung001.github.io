---
title: "[Bavelmo] 캐릭터 명을 통해 IP 분류하기"
date: 2026-12-11T23:37:00+09:00
categories: [ "Project", "Bavelmo" ]
series: [ "bavelmo" ]
tags: [ "Agent", "자동화", "캐릭터", "IP 분류" ]
draft: false
description: "Bavelmo에서 Agent를 통해 캐릭터명으로 된 부분 분류하기"
keywords: [ "Bavelmo", "Agent", "자동화" ]
author: "DSeung001"
lastmod: 2026-12-13T23:07:00+09:00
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

## 개선 방향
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

**아래에 보기 어려운 차트는 넘겨도 됩니다.**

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
</tr>
<tr class="lite">
<td class="num">20</td>
<td class="num">91.6~92.9%</td>
<td class="num">9~10</td>
<td class="num">97.5~98.3%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">78</td>
</tr>
<tr class="lite">
<td class="num">50</td>
<td class="num">93.5~94.2%</td>
<td class="num">8</td>
<td class="num">98.3~99.2%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">73</td>
</tr>
<tr class="lite">
<td class="num">100</td>
<td class="num">91.0~92.3%</td>
<td class="num">10</td>
<td class="num">96.6~98.3%</td>
<td class="num">14/20</td>
<td class="num">0</td>
<td class="num">70</td>
</tr>
<tr class="lite band-start">
<th class="input" rowspan="4" scope="rowgroup">사진 + 텍스트</th>
<td class="num">10</td>
<td class="num">94.2%</td>
<td class="num">7</td>
<td class="num">98.3%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">346</td>
</tr>
<tr class="lite">
<td class="num">20</td>
<td class="num">94.8%</td>
<td class="num">8</td>
<td class="num">100%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">336</td>
</tr>
<tr class="lite">
<td class="num">50</td>
<td class="num">92.9~94.2%</td>
<td class="num">8</td>
<td class="num">97.5~99.2%</td>
<td class="num">16/20</td>
<td class="num">0</td>
<td class="num">331</td>
</tr>
<tr class="lite">
<td class="num">100</td>
<td class="num">94.2%</td>
<td class="num">8</td>
<td class="num">99.2%</td>
<td class="num">15/20</td>
<td class="num">0</td>
<td class="num">328</td>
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
</tr>
<tr class="flash">
<td class="num">20</td>
<td class="num">96.8%</td>
<td class="num">5</td>
<td class="num">100%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">78</td>
</tr>
<tr class="flash">
<td class="num">50</td>
<td class="num">95.5%</td>
<td class="num">7</td>
<td class="num">100%</td>
<td class="num">18/20</td>
<td class="num">0</td>
<td class="num">73</td>
</tr>
<tr class="flash">
<td class="num">100</td>
<td class="num">96.8%</td>
<td class="num">5</td>
<td class="num">100%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">70</td>
</tr>
<tr class="flash band-start">
<th class="input" rowspan="4" scope="rowgroup">사진 + 텍스트</th>
<td class="num">10</td>
<td class="num">98.1%</td>
<td class="num">3</td>
<td class="num">100%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">346</td>
</tr>
<tr class="flash">
<td class="num">20</td>
<td class="num">97.4%</td>
<td class="num">4</td>
<td class="num">100%</td>
<td class="num">19/20</td>
<td class="num">0</td>
<td class="num">336</td>
</tr>
<tr class="flash">
<td class="num">50</td>
<td class="num">96.8%</td>
<td class="num">5</td>
<td class="num">100%</td>
<td class="num">18/20</td>
<td class="num">0</td>
<td class="num">331</td>
</tr>
<tr class="flash">
<td class="num">100</td>
<td class="num">96.8%</td>
<td class="num">5</td>
<td class="num">100%</td>
<td class="num">18/20</td>
<td class="num">0</td>
<td class="num">328</td>
</tr>
</tbody>
</table>
</div>

**위 실험을 하며 알게된 점**
1. Lite는 실험(160요청) 동안 한도(429)에 한 번도 걸리지 않았고 무료 API로 운영하려면 Lite가 현실적
2. Flash가 Lite보다 오연결이 일관되게 적지만 데이터 표본이 적어 그런 경향을 보이는 정도로 정리
3. Flash는 키당 하루 약 35요청에서 한도에 걸리고(재개까지 약 24시간), 응답이 최대 약 100초로 느림
4. 사진은 정확도를 높일 것으로 예상했지만 이번 데이터군에서는 뚜렷한 차이가 없고 입력 토큰은 약 4배로 늠
5. 배치 50까지 늘려도 응답 누락이 없었고, 요청 수는 배치 10의 1/4로 줄었다.
6. 어떤 설정이든 오연결이 발생할 수 있으므로 선택이 필요


위 사항들로 정리해봤을 때, 오연결의 경우 **사용자 신고** 기능으로 알 수 있게 로직을 열어두고
![바벨모 굿즈 상세 화면. 코토부키야 네로 피규어와 제조사, 스케일, 크기 사양이 있고, 오른쪽에 굿즈 정보가 이상해요 버튼이 있다](./image/bavelmo-goods-info-report-button.webp)

분류는 자동으로 탐지되게 할겁니다.
> **즉 사진으로 판단 + Flash 모델로 배치는 10개로 하는 가장 정확한 플랜으로 진행**

## 개선점
수집이 끝난 뒤 상품을 3가지 갈래로 구분했었습니다.<br/>
이제는 **Agent**로 분류하는 로직을 다음 테이블처럼 추가했습니다.<br/>
※ 캐릭터 매칭 말고도 미분류에 대한 매칭도 Agent로 개선

| 구분 | 기존 | 지금 |
| --- | --- | --- |
| **이름 직접 일치**<br>상품명에 IP + 캐릭터명인 경우 | 바로 연결 | 동일 |
| **캐릭터로 걸린 굿즈**<br>캐릭터명만 맞는 경우 | <ul><li>확인 없이 그 IP에 바로 연결</li></ul> | <ul><li>기본은 Flash로 동작하며 사진을 낮추고 10개 배치 단위로 Agent에 전달</li></ul> |
| **미분류 굿즈**<br>이름도 IP도 없는 경우 | <ul><li>텍스트 규칙 분류로 안 걸리면 미분류 처리</li></ul> | <ul><li>기본은 Flash-Lite로 한 번에 100개 배치 처리</li><li>필요시 현재 IP 기준으로 캐릭터를 제안</li></ul> |

**Agent** 로직을 상세히 보면 다음과 같습니다.


### 상품에 캐릭터 기반 IP 매핑
IP나 카테고리가 빈 굿즈는 `goods/fill-classification.ts`에서 규칙으로 먼저 거릅니다.
```mermaid
flowchart TD
  A[빈 굿즈] --> B[규칙 분류]
  B -->|카테고리 낱말| C[카테고리 저장]
  B -->|IP 이름과 별칭| D[IP 바로 연결]
  B ==>|캐릭터명만| E[Gemini 소속 판정]
  B -->|맞지 않음| F[미분류 유지]
  E ==>|소속| G[IP 연결]
  E -->|아님| H[연결 안 함]
  E -->|호출 실패| I[다음에 다시]
  E -->|키 없음| I

  class E agent
  classDef agent fill:#2563eb,stroke:#1e40af,color:#ffffff,stroke-width:2px
```
파란 노드에서 이번에 추가한 작업이 실행됩니다.<br/>
Flash로 10개씩, 상품명과 긴 변 512px으로 축소된 사진이 LLM에 전달<br/>
키가 없거나 호출이 실패하면 연결하지 않고 다음 실행에서 다시 묻습니다.

프롬프트는 일부 변형해서 짧게 보여주면 다음과 같습니다.

```text
상품명과 상품 사진으로 작품(IP) 소속을 판정한다.
상품명에는 후보 IP 이름은 없고, 그 IP의 캐릭터와 같은 이름만 들어 있다.
같은 이름은 다른 작품의 캐릭터(드래곤볼이 아닌 서유기의 손오공), 실존 인물, 일반 명사일 수 있다.
사진이 있으면 캐릭터 디자인, 작품 로고, 포장도 함께 본다.
시리즈명, 제조사, 브랜드, 다른 캐릭터, 사진으로 그 IP가 분명하면 belongs를 true로 한다.
다른 작품이거나 단서가 모자라면 false로 한다.
항목마다 index, 상품명, IP 이름과 별칭, 맞은 캐릭터명을 보내고, 사진이 있으면 뒤에 붙인다.
답은 항목 번호 index와 belongs만 JSON으로 받는다.
```

배치 처리 결과마다 분류를 저장해서 중간에 끊겨도 받은 결과는 남습니다.

### 미분류 IP 추출
IP가 없는 굿즈는 `goods/ip-extraction.ts`에서 작품과 캐릭터를 뽑아 검토로 넘깁니다.
```mermaid
flowchart TD
  A[IP가 없는 굿즈 매칭 이벤트] --> B[Gemini 텍스트 판정]
  B -->|등록된 작품명| C[IP 연결 제안]
  B -->|없는 작품명| D[새 IP 제안]
  B -->|처음 보는 캐릭터| E[캐릭터 추가 제안]
  C --> F[관리자 승인]
  D --> F
  E --> F

  class B agent
  classDef agent fill:#2563eb,stroke:#1e40af,color:#ffffff,stroke-width:2px
```
여기는 Flash-Lite로 100개씩, 이름과 별칭만 LLM에 전달합니다.<br/>
해당 로직에서 대량으로 처리한 이유는 신규 IP 추출과 미분류 굿즈에 기존 IP 매칭, 신규 캐릭터 추가는 관리자단에서 한 번 더 점검할 사항으로 두기 때문입니다.

이 기능의 프롬프트도 짧게 보여주면 다음과 같습니다.

```text
굿즈 이름과 별칭으로 작품(IP)과 캐릭터를 정리한다.
이름만으로 작품이 확실할 때만 ipNames를 채우고, 아니면 비우고 추측하지 않는다.
작품명은 공식 한국어 이름 하나로 쓴다. 없으면 국내에서 많이 쓰는 표기를 쓰고, 부제나 넘버링으로 나누지 않는다.
제조사, 브랜드, 넨도로이드 같은 상품 라인은 작품이 아니다.
콜라보는 나온 작품을 모두 넣고, 오리지널이나 작가 일러스트처럼 작품이 안 보이면 비운다.
캐릭터는 이름에 실제로 나온 것만 공식 한국어 이름으로 넣는다. 별칭은 그 이름에 나온 다른 표기만 둔다.
일반 명사, 버전명, 공백과 기호를 뺀 4글자 미만은 넣지 않는다.
항목마다 name과 aliases를 보내고, 답은 index와 ipNames, 캐릭터의 index, ipName, name, aliases만 JSON으로 받는다.
```
이것도 마찬가지로 배치로 실패 지점 전까지 저장합니다.

## 결과
이제 캐릭터 매핑은 **Agent**의 체크 후 진행되는 걸 확인 가능해졌습니다.<br/>
| **관리자 페이지** 데이터 분류가 **Agent**로 인해 개선된 결과입니다

**1. 캐릭터 분류 자동화**<br/>
캐릭터 분류를 텍스트 기반의 조건 분류기를 거친 후 최종 판단은 **Agent**가 하도록 해서 오탐 발생률이 감소되게 하였고 이 이력을 관리자단으로 볼 수 있게 했습니다.
![제미나이 분류 1192 화면. 확인한 IP 9개 중 마블 5개, DC 2개, 보컬로이드 2개와 상품별 판단 표가 있고, 스파이더맨과 메이코, 슈퍼맨 상품이 연결됨으로 표시되어 있다](./image/bavelmo-gemini-ip-classification.webp)

**2. 미분류 굿즈로 신규 IP 도출**<br/>
미분류 굿즈 IP를 추출해 검토 대기에 올리도록 하여 누락 IP 및 신규 IP 추가를 원활하게 했습니다.

{{< sized-image src="./image/bavelmo-new-ip-review.webp" alt="바벨모 신규 IP 검토 화면. 검토 대기 76건 목록에 코지마 프로덕션, 프라노사우루스, 이세계 여행수첩이 있고, 비슷한 IP가 있으면 기존 IP를 쓰라는 안내가 있다" width="860" >}}

**3. 미분류 굿즈에 기존 IP 매칭**<br/>
미분류에서 추출된 항목들 중 IP 매칭이 가능해진 것들은 연결되도록 메뉴를 분리했죠.

{{< sized-image src="./image/bavelmo-existing-ip-link-review.webp" alt="바벨모 기존 IP 연결 검토 화면. 검토 대기 30건 중 보컬로이드, 원피스, 붕괴 스타레일, 건담에 굿즈를 연결하는 제안이 있다" width="860" >}}

**4. 미분류 굿즈로 신규 캐릭터 도출**<br/>
마지막으로 미분류에서 캐릭터명을 도출 가능한 경우, 이렇게 IP에 신규 캐릭터명도 추가되도록 했죠.

{{< sized-image src="./image/bavelmo-character-add-review.webp" alt="바벨모 캐릭터 추가 검토 화면. 검토 대기 12건에 풀사리노는 원피스, 네오 퀸 세레니티는 세일러문, 징 고마는 드래곤볼처럼 캐릭터와 작품이 한 줄에 있다" width="860" >}}


<u>최종적으로 관리자의 수고는 덜고, 오탐을 줄이는 개선이었습니다.</u>