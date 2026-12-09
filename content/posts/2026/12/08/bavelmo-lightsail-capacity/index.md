---
title: "[Bavelmo] AWS Lightsail에서 얼마나 요청을 버티려나"
date: 2026-12-08T18:48:00+09:00
categories: [ "Project", "Bavelmo" ]
series: [ "bavelmo" ]
tags: [ "AWS Lightsail", "부하 테스트", "요청 처리량" ]
draft: true
description: "Bavelmo를 AWS Lightsail로 배포해서 운영해보니 문득 현재 사양으로는 얼만큼의 사용자를 받을 수 있을 지 궁금해졌습니다."
keywords: [ "AWS Lightsail", "Lightsail", "Bavelmo", "부하 테스트", "요청 처리량" ]
author: "DSeung001"
lastmod: 2026-12-08T18:51:00+09:00
---

## 현재 배포 사양: Lightsail

현재는 Lightsail를 이용해 최소 사양으로 배포중인데, 이 사양은 다음과 같다
표 나오고

비슷한 가격으로 할 수 있는 클라우드 서버 단장점 정리
특히 하드웨어적 성능까지 비교하고 싶음 

## 서버 사양 재현
현재 서버로 얼마나 요청을 받을 수 있는 지 로컬 테스트
+ 서버에서 에러 발생한 경우 참고 

서버의 사양을 체크해야할 떄 봐야하는 요소 정리 
- 데이터 전송량 체크 
- 최대 동시 처리량 시뮬 
- 내 서버는 어느정도 동시성을 버틴다고 볼 수 있나 계산식 찾아보기 

## 앞으로 방향
목표 트래픽양 -> 아걸 하려면 최소 서버 사양을 어느정도로 봐야하는가
이제 수입 창출을 해야하는데 어느정도로 생각해야하지?