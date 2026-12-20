---
title: "[대규모 시스템 설계 기초] 처리율 제한 장치의 설계"
date: 2026-12-20T17:17:00+09:00
categories: [ "System Design" ]
series: [ "large-scale-system-design" ]
tags: [ "처리율 제한", "Rate Limiter" ]
draft: true
description: "대규모 시스템 설계 기초에서 처리율 제한 장치의 설계에 사용되는 알고리즘에 대해 이해하기"
keywords: [ "처리율 제한 장치", "처리율 제한", "Rate Limiter", "대규모 시스템 설계" ]
author: "DSeung001"
lastmod: 2026-12-20T17:17:00+09:00
---

## 처리율 제한 장치
`Client`나 `Servive`가 보내는 트래픽량을 제어해 서버가 정한 임계치를 넘긴 요청을 막거나 제한하는 장치입니다.<br/>
이를 구현하기 위한 알고리즘들을 분석하며 상황에 알맞는 제한 장치를 구성하는 게 해당 챕터의 **목적**입니다.

