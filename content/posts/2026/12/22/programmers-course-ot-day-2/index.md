---
title: "[프로그래머스 단기 심화] OT ~ 2일차(DDD)"
date: 2026-12-22T21:22:00+09:00
categories: [ "Programmers" ]
series: [ "programmers-short-term-advanced" ]
tags: [ "백엔드", "과정 로그" ]
draft: false
description: "프로그래머스 백엔드 단기심화 레츠고"
keywords: [ "프로그래머스", "백엔드 단기심화", "프로그래머스 단기 심화" ]
author: "DSeung001"
lastmod: 2026-12-29T09:09:00+09:00
aliases: [ "/posts/2026/12/22/programmers-course-start/" ]
---

## 배경
인프런에서 만난 멘토님을 통한 이력서 피드백에서 제가 가고 싶은 기업들에서는 서류 전형에서부터<br/>
기술 키워드들로 **필터링될 가능성이 다분히 높다고 하셨습니다.**

요즘은 Agent로도 필터링할 테니 키워드가 주는 영향력이 이전보다 더 강해지겠죠,<br/>
이를 해결하고자 **프로그래머스 10기 백엔드 단기 심화 부트캠프를 수강**했습니다.

## OT
첫날은 오리엔테이션으로 앞으로 진행될 수업 방식에 대해서 설명해 주셨죠.<br/>

```mermaid
flowchart LR
  study1["7일공부"] --> side["사이드프로젝트(쇼핑몰)"] --> study2["2일 공부"] --> final["파이널 프로젝트"]
```

여기서 흥미로운 점은 사이드 프로젝트에서 만난 팀이 파이널 때도 이어진다는 점으로 2달이라는 촉박한 시간에 합리적인 방안이라는 생각이 들었죠.

되도록이면 배울 점이 많은 사람들과 함께 팀을 하고 싶었고 이를 위해선 우선 눈에 띄고 싶었습니다.

이 자기소개 PR은 팀원 매칭을 하기 전에 서로를 알리는 시간으로 한 시간 정도가 주어졌는데요.<br/>
정성스럽게 적은 게 효과가 있었습니다.

> **보이십니까 압도적인 댓글량 30개, 첫 어그로는 성공적으로 잘 끈 거 같습니다.**

![오리엔테이션 화상 회의 격자 화면. 참가자들이 동물 사진, 자기소개 문구, 발표 자료를 올려 두었고 일부 칸은 카메라가 꺼져 있다](./image/ot-participant-grid.webp)


내용도 제 상황을 잘 단축해서 설명 후 목표, 니즈까지 잘 표현한 거 같습니다.

![팀 매칭용 자기소개 글. 상단에 이제는 더 이상 진짜로 못 물러날 곳이 없다 밈이 있고, 저란 사람, 목적, 같이 팀 할 사람 구해요 항목이 이어진다](./image/team-matching-self-intro.webp)

**무한도전**의 사진이 제 심정을 잘 표현하는 것 같습니다.. 아무튼 이렇게 OT가 끝이 났고

## 1일차
수업의 진행은 개념 설명 후 형상관리 도구를 이용한 라이브 코딩이 메인이었습니다.<br/>

`Member`,`Post`,`PostComment`라는 정형화된 게시글 프로젝트로 시작하여 `Entity`, `Repository`, `Service`로 정리하는 모놀리식 전통적인 MVC 구조를 만든 뒤 차근차근 리팩토링하며 **MSA**로 분리할 수 있는 형태로 만들기 위해 **DDD 방법론**을 프로젝트에 점진적으로 적용해 보는 과정을 해 보는 겁니다.

### 이벤트 분리
구현 로직 중에 **활동점수** 개념이 있었습니다.<br/>
글을 쓰거나 댓글을 달면 유저에게 누적되는 점수였죠. 기존처럼 Post가 Member의 점수 증가를 직접 호출하면, Post는 Member의 기능을 알아야 해서 결합도가 높아집니다, 댓글도 마찬가지고요.

```mermaid
flowchart LR
  postWrite["Post: 글 작성"] -->|"직접 호출"| memberScore["Member: 활동 점수 증가"]
```

이 결합도를 낮추기 위해 **Spring 이벤트**를 적용해 분리합니다.

Post는 글이 작성됐다는 이벤트만 발행하고 Member는 그 이벤트를 받아 활동점수를 올립니다.<br/>
댓글 작성도 같은 방식으로 전달됩니다. Post는 발생 사실만 알리고, 점수를 어떻게 올릴지는 Member가 정하므로 비즈니스 로직으로 생기는 결합도가 줄어듭니다.

```mermaid
flowchart LR
  postWrite["Post: 글 작성"] -->|"PostCreatedEvent 발행"| springEvent["Spring 이벤트"]
  springEvent -->|"수신"| listener["MemberEventListener"]
  listener --> memberScore["Member: 활동 점수 증가"]
```

이제 활동점수 정책이 바뀔 경우 Member의 점수 로직만 수정하면 됩니다.

### 폴더 분리
폴더도 기술 계층이 아니라 Bounded Context(업무 단위로 나눈 모델의 경계)를 기준으로 나눴습니다.

`member`와 `post`는 각각 자기 모델만 책임지고 컨텍스트 사이에서 공유되는 값은 `shared`의 DTO와 이벤트로 정의합니다.
주의점으로 MSA 구조에서 `shared`는 모든 프로젝트에 공통되므로 최대한 가볍게 유지하며 추가는 열려 있으나 삭제에는 주의를 요합니다.

만약 `shared`에 많은 부담이 될 경우 `kafka`같은 아키텍쳐로 이벤트 스트리밍을 처리합니다.

`global`에는 예외 처리나 JPA 베이스, 이벤트 발행기처럼 공통 기술 코드를 둡니다.

각 컨텍스트 안의 폴더는 기존 Service 중심 구조에서 **In**, **App**, **Domain**, **Out**으로 분류합니다.
- **In**: 변화의 시작점, 외부의 입력 신호에 따라서 어떠한 일을 시작하는 영역
    - **Controller** : 외부의 입력 신호를 받아서 처리하는 영역
    - **EventListener** : 이벤트를 받아서 처리하는 영역
    - **Scheduler** : 스케줄러를 통해서 주기적으로 실행되는 영역
- **App**: 파사드와 유즈케이스가 존재하는 영역. 흐름과 트랜잭션을 조율합니다.
    - **Facade** : In의 클래스는 유즈케이스에 바로 접근할 수 없고 파사드를 통함
    - **Usecase** : 유스케이스 하나의 흐름을 실행하는 영역. 핵심 규칙은 Domain에 둡니다.
- **Domain**: 순수 비즈니스 규칙과 상태를 담는 영역, 제약 조건과 생성 및 수정 이력을 남기는 Auditing 등이 포함
- **Out**: DB 저장과 조회, 외부 서비스 연동처럼 바깥으로 나가는 연결을 담당하는 영역
    - **Repository** : 데이터를 저장하고 조회하는 영역
    - **ApiClient** : 외부 서비스와 연동하는 영역

```mermaid
flowchart TB
  app[BackApplication]
  app --> bc[boundedContext]
  app --> shared[shared]
  app --> global[global]
  bc --> member[member]
  bc --> post[post]
  member --> memberIn[in]
  member --> memberApp[app]
  member --> memberDomain[domain]
  member --> memberOut[out]
  post --> postApp[app]
  post --> postDomain[domain]
  post --> postOut[out]
```

※ 그래프에서 `post`에 `in`이 없는 이유는 현재 이벤트를 받는 쪽이 `member`의 `MemberEventListener`뿐이기 때문

오늘 수업은 위 **이벤트 분리**와 **폴더 계층화**로, 기술 계층 중심의 모놀리식 MVC에서 업무 경계와 계층을 나눈 **DDD 구조**에 가까워지는 법을 배웠습니다.

아직은 하나의 애플리케이션 안에서 모듈만 나눈 모듈러 모놀리스입니다.<br/>
※ **모듈러 모놀리스**: 한 배포 단위 안에서 모듈 경계만 나눈 구조

포스트 작성 로직 중에 아래 어노테이션을 사용했는데, 영속성과 트랜잭션과 엮인 부분이라 정리합니다.
- `@TransactionalEventListener(phase = AFTER_COMMIT)`: 부모 트랜잭션 커밋 후에 이벤트 리스너를 실행
- `@Transactional(propagation = Propagation.REQUIRES_NEW)`: 새 트랜잭션을 열어 변경 내용을 저장
```java
@TransactionalEventListener(phase = AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW)
```
※ **영속성**: 애플리케이션이 종료되어도 데이터가 사라지지 않도록 DB에 저장 및 관리하는 성질 <br/>
※ **영속성 컨텍스트**: 엔티티를 관리하는 논리적 공간으로 보통 스프링의 @Transactional 범위 안에서 동작하며 변경 사항 감지, 캐싱, 쓰기 지연 등을 담당함


## 2일차

### RsData(응답 객체)
RsData로 응답 타입을 제네릭으로 감싸는 모듈 추가
```java
@AllArgsConstructor
@Getter
public class RsData<T> {
    private final String resultCode;
    private final String msg;
    private final T data;

    public RsData(String resultCode, String msg) {
        this(resultCode, msg, null);
    }
}
```
미들웨어로 응답 타입을 묶는 것보다 커스터마이징이 더 용이하다는 장점이 있으며 통일성을 추구할 때 미들웨어를 고려하게 되지만, 주로 현업에서는 둘을 혼합해서 사용하죠

> **Q**: 중복 가입을 예외 대신 실패 결과 객체로만 반환하면 호출자의 처리와 트랜잭션 종료에 어떤 차이가 생길 수 있나요?

> **A**: 중복 가입 시 결과 객체로만 반환하면 호출자가 결과 코드를 확인해야 성공과 실패를 구분할 수 있고, 예외가 없으면 트랜잭션은 롤백되지 않고 커밋됩니다.

### 양방향 통신
포스트 작성 시 활동 점수를 추가하는 로직은 포스트에서 멤버로 요청을 **단방향**으로 보내도 되었기에 스프링 이벤트로 처리해서 아웃바운드 영역을 나눈 걸 유지했습니다.<br/>
※ 아웃바운드 컨텍스트: DDD를 위해 코드를 나눈 영역 개념

```mermaid
flowchart LR
  postWrite["Post: 글 작성"] -->|"단방향 이벤트"| memberScore["Member: 활동 점수 증가"]
```

하지만 포스트 작성 즉시 **보안 팁 문장**을 받아야 하는데 이게 멤버 영역에 종속되었다면 이를 해결하기 위해서 다른 영역을 **import** 해서 해결할 수 있지만 이는 다른 영역의 메서드를 부르게 되므로 **DDD** 방법론을 어기게 되죠.
- 보안 팁 문구는 멤버에 종속한다는 전제
- 스프링 이벤트의 경우 이벤트 발행 후 처리만 되므로 데이터를 양방향 처리 못함

이를 위해 **HTTP API**로 **양방향 통신**을 할 수 있습니다.

```mermaid
flowchart LR
  postWrite["Post: 글 작성"] -->|"HTTP API 요청"| memberTip["Member: 보안 팁 문장"]
  memberTip -->|"HTTP API 응답"| postWrite
```

이를 위해서 **Member Controller**로 HTTP 요청을 받기 위해 추가합니다.<br/>
이는 외부에서 요청을 받는 것이므로 **In**에 추가하고 외부에 요청을 보내는 **MemberApiClient**의 위치는 전체 로직에서 접근해야 하니 `shared`에 `member.out`으로 넣어줍시다.

이제 Post 작성 시 HTTP 클라이언트를 통해 영역 침해 없이 데이터를 가져올 수 있습니다.

```mermaid
flowchart LR
  postWrite["Post: 글 작성"] --> apiClient["shared.member.out: emberApiClient"]
  apiClient -->|"HTTP 요청"| memberController["member.in: Controller"]
  memberController --> memberTip["Member: 보안 팁 문장"]
  memberTip -->|"HTTP 응답"| postWrite
```

**호출 정리**
- 직접 호출: 결합이 생기는 호출은 안 됨
- 이벤트: 응답이 필요 없는 경우 채용 가능
- API 호출: 컨트롤러를 통해 HTTP 통신

### DB 분리
**MSA**에서는 업무를 도메인 단위로 나눠 동시에 개발하는걸 가정합니다.<br/>
Member 테이블은 Member 로직에도 연동되지만, Post 작업에도 연동되므로 이를 위해서 Post에서 사용될 Member 정보만을 따로 복사해서 POST_MEMBER로 테이블을 가지게 합니다.
> 도메인 별로 DB를 따로 가진다는 전제

이렇게 테이블을 중복으로 두는 이유는 엔티티 간 연관관계를 끊기 위해서입니다.<br/>
Post 엔티티가 Member 엔티티를 `@ManyToOne`, `@OneToMany` 같은 연관관계로 직접 참조하면 두 도메인이 묶여서 패키지를 분리할 수 없었죠.<br/>
그래서 Post 도메인 안에 필요한 회원 정보만 담은 POST_MEMBER를 둬 Post가 참조하게 만들어서 해결합니다.

대신 원본 Member 정보가 바뀌면 POST_MEMBER도 이벤트 등으로 동기화하기에 관리 비용과 잠깐의 데이터 불일치는 감수해야 합니다.

```mermaid
flowchart LR
  memberUpdate["Member: 회원 정보 수정"] --> memberTable[("MEMBER")]
  memberUpdate -->|"MemberModifiedEvent 발행"| listener["Post: 이벤트 수신"]
  listener -->|"필요한 정보만 복사"| postMember[("POST_MEMBER")]
  post["Post: 글 조회 및 작성"] -->|"참조"| postMember
```

여기서는 MSA가 추구하는 바를 위해 DB를 별도 서비스별로 가지는 걸 전제로 두지만 현실적인 비용 측면에서는 하나의 DB로 진행이 주로 되죠.
> 들으면서도 비용 측면이 신경 쓰였는데, MSA의 방법론 중 하나라고만 알아 둬야겠습니다.

TMI로 이번 글도 채팅방에 올려 흐름 공유를 했습니다.

![부트캠프 채팅방에 과정 시작 OT부터 2일차 정리 글 링크를 공유한 메시지. 미리보기 제목은 프로그래머스 단기 심화 과정 시작 OT ~ 2일차이고, 좋아요 16개와 댓글 2개가 달려 있다](./image/bootcamp-blog-share-message.webp)
