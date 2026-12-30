# 김성인 · Java / Spring Boot 백엔드 개발자

[포트폴리오 · 프로젝트 체험](https://flionme.cloud/)

### Coupong · 선착순 쿠폰 발급

3인 스터디에서 쿠폰 발급 개발을 주도했습니다. Redis Lua와 MariaDB로 초과·중복 발급을 막았습니다. 팀 활동 후 로컬 비교 실험에서 재고 100개에 1,000건을 요청했을 때 **DB 차감 시도는 1,000회에서 100회로 90% 감소**했습니다. 재고가 충분할 때는 DB 단독 처리가 더 빨랐습니다.

[동시성 실험과 Outbox 잠금 분석](https://flionme.cloud/documents/coupong.html) · [독립 실행 예제](https://github.com/flionme/coupong-showcase) · [서비스 체험](https://coupong.flionme.cloud/)

### MeshX · 회원 등록 이후의 서비스 간 동기화

회원 인증과 Kafka 기반 동기화를 구현했습니다. 매장·배송 서비스에 반영되지 않은 이벤트를 재처리하고, Jenkins와 Kubernetes로 Blue/Green 배포 파이프라인을 직접 구성했습니다.

[결과 이벤트 처리](https://github.com/flionme/be17-fin-MeshX-HypeLink-BE/blob/cedb0a91765b1916c1d22b60ad6aa31cacd227cc/api-auth/src/main/java/com/example/apiauth/adapter/in/kafka/SyncStatusEventConsumer.java#L43-L78) · [재시도 스케줄러](https://github.com/flionme/be17-fin-MeshX-HypeLink-BE/blob/cedb0a91765b1916c1d22b60ad6aa31cacd227cc/api-auth/src/main/java/com/example/apiauth/adapter/out/scheduler/SyncRetryScheduler.java#L32-L77) · [기술문서](https://flionme.cloud/documents/meshx.html)

### DaBom · 실시간 1:1 메시지

WebSocket·STOMP 기반 1:1 채팅과 JWT 인증 연동을 구현했습니다. 대화 내역은 참여자만 조회하도록 했고, 이미지 저장은 로컬과 AWS S3 구현으로 분리했습니다.

[참여자 검사](https://github.com/flionme/DaBom/blob/a4c9213ce8c7b78d2951c20ca937a37a3b184752/src/main/java/com/dabom/chat/serivce/ChatService.java#L94-L104) · [메시지 저장](https://github.com/flionme/DaBom/blob/a4c9213ce8c7b78d2951c20ca937a37a3b184752/src/main/java/com/dabom/chat/serivce/ChatService.java#L131-L147) · [기술문서](https://flionme.cloud/documents/dabom.html)
