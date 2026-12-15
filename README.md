# 김성인 · 백엔드 개발자

**200 OK 다음을 확인하는 개발자**  
[포트폴리오 · 프로젝트 체험](https://flionme.cloud/)　|　Java · Spring Boot

### Coupong · 선착순 쿠폰 발급

3인 스터디에서 쿠폰 발급 기능 개발을 주도했습니다. Redis Lua로 중복 확인과 재고 차감을 한 번에 처리하고, MariaDB 조건부 UPDATE와 유일 제약으로 초과·중복 발급을 막았습니다.

재고 100개에 1,000건을 요청한 비교 실험에서 **초과 발급은 0건**, Redis 적용 전후 DB 재고 차감 시도는 **1,000회에서 100회**로 줄었습니다. 재고가 충분할 때는 DB 단독 처리가 더 빨랐습니다.

[동시성 실험과 Outbox 잠금 분석](https://flionme.cloud/documents/coupong.html) · [독립 실행 예제](https://github.com/flionme/coupong-showcase) · [서비스 체험](https://coupong.flionme.cloud/)

### MeshX · 회원 등록 이후의 서비스 간 동기화

회원 인증과 Kafka 기반 동기화를 맡았습니다. 매장·배송 서비스의 처리 결과를 반영하고, 실패한 이벤트를 5분마다 조회해 최대 10회 재발행하도록 구현했습니다. 회원 등록을 취소하는 보상 단계는 설계까지 진행했습니다.

[결과 이벤트 처리](https://github.com/flionme/be17-fin-MeshX-HypeLink-BE/blob/cedb0a91765b1916c1d22b60ad6aa31cacd227cc/api-auth/src/main/java/com/example/apiauth/adapter/in/kafka/SyncStatusEventConsumer.java#L43-L78) · [재시도 스케줄러](https://github.com/flionme/be17-fin-MeshX-HypeLink-BE/blob/cedb0a91765b1916c1d22b60ad6aa31cacd227cc/api-auth/src/main/java/com/example/apiauth/adapter/out/scheduler/SyncRetryScheduler.java#L32-L77) · [기술문서](https://flionme.cloud/documents/meshx.html)

### DaBom · 실시간 1:1 메시지

WebSocket·STOMP 기반 메시지 기능과 인증 연동을 맡았습니다. 인증된 사용자 정보로 발신자를 식별하고, 대화 내역 조회 시 참여자가 아니면 접근을 차단했습니다.

[참여자 검사](https://github.com/flionme/DaBom/blob/a4c9213ce8c7b78d2951c20ca937a37a3b184752/src/main/java/com/dabom/chat/serivce/ChatService.java#L94-L104) · [메시지 저장](https://github.com/flionme/DaBom/blob/a4c9213ce8c7b78d2951c20ca937a37a3b184752/src/main/java/com/dabom/chat/serivce/ChatService.java#L131-L147) · [기술문서](https://flionme.cloud/documents/dabom.html)
