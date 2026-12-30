# Docker Desktop Kubernetes 기초 실습 — 블로그 초안용 흐름 요약

Docker Desktop Kubernetes 기초 실습 노트(`kubectl/2.md`~`15.md`) 전체를, 블로그 초안 전에 볼 흐름 요약으로 정리했다. 실습 로그의 오타·재시도는 빼고, 개념이 쌓이는 순서만 남겼다.

---

## 한 줄 요약

클러스터를 확인한 뒤 **Pod → Deployment → Service → 설정/비밀/스토리지** 순으로 올리고, 마지막에 **프론트+백엔드 앱**으로 지금까지 배운 것을 한 번에 묶는다.

---

## 전체 흐름

```text
클러스터 확인
    → Pod (실행 단위)
    → YAML (선언적 배포)
    → 멀티 컨테이너 Pod
    → Deployment (복제·복구)
    → 스케일링
    → 롤링 업데이트 / 롤백
    → Service (ClusterIP → NodePort → LoadBalancer)
    → ConfigMap / Secret
    → PV / PVC
    → demo-app 종합 배포
```

---

## 장별 요약

### 2. 클러스터 확인

Docker Desktop Kubernetes가 살아 있는지 본다. 노드 `docker-desktop`이 Ready이고, `default` / `kube-system` 네임스페이스와 CoreDNS, kube-proxy 같은 시스템 리소스가 떠 있다. 이후 실습의 출발점이다.

### 3. Poda

`kubectl run`으로 nginx Pod를 띄우고, `get` / `describe` / `exec` / `logs` / `delete`로 생명주기를 다룬다.

핵심: **Pod는 컨테이너를 담는 최소 실행 단위**. Deployment는 개수와 생명주기를, Service는 접근 경로를 묶는다.

### 4. YAML로 Pod 배포

명령어 대신 `nginx-pod.yaml`로 명세를 적고 `apply`한다. 이미지, 포트, 리소스 request/limit, 라벨이 들어간다. YAML을 고치면 갱신되고, YAML을 지우면 관련 리소스도 사라진다.

### 5. 멀티 컨테이너 Pod

한 Pod에 `main-app`(nginx)과 `log-sidecar`를 같이 둔다. 메인 앱이 localhost로 응답하고, 사이드카가 그 로그를 읽는다.

패턴: 사이드카(보조), 앰버서더(외부 통신 대리), 어댑터(출력 변환).

### 6. Deployment

Pod를 직접 관리하지 않고 **ReplicaSet을 통해** 원하는 개수를 유지한다. Pod를 지우면 새 Pod가 생긴다.

쓰는 이유: 자동 복구, 스케일링, 롤링 업데이트, 롤백.

### 7. 스케일링

트래픽에 맞춰 서버를 늘리거나 줄인다. 수평(Pod 수)과 수직(CPU/메모리)이 있다.

`kubectl scale`로 5개 → 2개로 바꾸고, YAML의 `replicas`로도 맞춘다. Pod를 지워도 선언한 개수로 복구된다. HPA 자동 스케일링 개념도 언급된다.

### 8. 롤링 업데이트

이미지를 `1.25` → `1.26`으로 바꾸면 새 ReplicaSet이 생기고 점진적으로 교체된다. `maxSurge` / `maxUnavailable`로 업데이트 중 Pod 수를 조절한다.

`rollout history`, `undo`로 이전 리비전으로 돌아간다. 없는 이미지 `nginx:9.99`를 넣으면 `ErrImagePull`이 나고, 롤백으로 복구한다.

실습 문제: 정산 앱은 Pod를 1개만 띄우려면 `maxSurge: 0`, `maxUnavailable: 1`이 필요하다. 대신 무중단을 포기한다. Pod를 1개만 둬도 **중복 정산**은 남을 수 있고, 그건 Kafka나 애플리케이션 멱등성으로 막아야 한다.

### 9. Service (ClusterIP)

Pod IP는 재시작되면 바뀐다. Service는 **고정 이름/IP**, 로드밸런싱, 이름 기반 접근(CoreDNS)을 준다.

`nginx-service`는 ClusterIP이고, 임시 curl Pod로 `nginx-service`에 접속한다. selector를 잘못 쓰면 Endpoints가 비고 연결이 실패한다.

### 10. NodePort

ClusterIP는 클러스터 안에서만 열린다. NodePort는 모든 노드에 `30000–32767` 포트를 열어 외부에서 들어오게 한다. 개발/테스트용이다.

### 11. LoadBalancer

클라우드에서는 외부 로드밸런서와 공인 IP를 붙인다. Docker Desktop에서는 `localhost`로 매핑된다.

실습: `curl http://localhost`로 nginx 페이지가 나온다.

| 타입 | 접근 | 용도 |
| --- | --- | --- |
| ClusterIP | 내부만 | DB, 백엔드 |
| NodePort | 내부+외부, 노드 포트 | 개발/테스트 |
| LoadBalancer | 내부+외부, 80/443 | 프로덕션 |

### 12. ConfigMap

DB 주소, 포트, 환경 변수처럼 **공개돼도 되는 설정**을 코드와 분리한다. 환경변수로 넣거나 `/etc/config`에 파일로 마운트한다.

Pod는 대부분의 필드를 제자리에서 못 바꾸므로, 마운트 방식을 바꾸려면 Pod를 지우고 다시 만들어야 한다.

### 13. Secret

비밀번호, API 키처럼 **민감한 값**을 담는다. 저장은 Base64이고, 암호화와는 다르다. ConfigMap과 같이 환경변수 또는 파일 마운트로 주입한다.

타입: Opaque, dockerconfigjson, tls, service-account-token.

### 14. PV / PVC

Pod가 죽어도 데이터가 남게 하려면 영구 디스크가 필요하다.

- **PV**: 클러스터의 실제 창고
- **PVC**: “이 정도 용량 주세요” 요청서
- **Bound**: 요청에 맞는 PV가 연결됨

Pod에 PV를 직접 붙일 수도 있지만, 그러면 앱이 특정 디스크 주소에 묶인다. PVC를 두는 이유는 저장 공간을 하나 더 두려고가 아니라, **Pod가 실제 디스크 주소를 몰라도 되게** 하기 위해서다.

실습: 파일에 `Hello K8s`를 쓰고 Pod를 지운 뒤 다시 띄워도 내용이 남아 있다.

### 15. demo-app 종합

앞에서 배운 조각을 `demo-app` 네임스페이스에 한 번에 올린다.

- `namespace.yaml`: 앱 전용 공간
- `backend-deployment.yaml`: 백엔드 Deployment + ClusterIP Service
- `frontend-deployment.yaml`: 프론트 Deployment + LoadBalancer Service

결과: 프론트/백엔드 Pod가 각 2개씩 Running. 프론트는 `localhost`로 외부 공개, 백엔드는 내부 `8080`.

프론트 Pod에서 `curl backend-service:8080` → `Hello from Backend!`

---

## 블로그로 쓸 때 목차 초안

1. Docker Desktop으로 클러스터 확인
2. Pod는 무엇인가
3. YAML로 선언적으로 배포하기
4. 한 Pod에 컨테이너를 여러 개 두는 이유
5. Deployment와 ReplicaSet
6. 스케일 인/아웃
7. 롤링 업데이트와 롤백, 그리고 정산 앱 함정
8. Service가 필요한 이유 (ClusterIP)
9. 외부 공개: NodePort와 LoadBalancer
10. ConfigMap과 Secret으로 설정 분리
11. PV/PVC로 데이터 유지
12. 프론트+백엔드 demo-app으로 마무리
