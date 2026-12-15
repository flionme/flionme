# 김성인 · Java / Spring Boot 백엔드 개발자

**200 OK 다음을 확인하는 개발자**

쿠폰 발급 요청이 동시에 들어와도 재고가 맞는지, 회원 등록 이후 다른 서비스에도 정보가 반영되는지, 메시지를 저장한 뒤 올바른 사용자에게 전달하는지 확인합니다.

[포트폴리오와 프로젝트 체험](https://flionme.cloud/)

### Coupong · 쿠폰 발급과 사용
3인 개발 스터디에서 쿠폰 발급 기능 개발을 주도했습니다. Redis Lua로 중복 확인과 재고 차감을 묶고, MariaDB 조건부 UPDATE와 유일 제약으로 초과·중복 발급을 방지했습니다.

[Java 17 실행 예제](https://github.com/flionme/coupong-showcase) · [동시성 실험과 Outbox 잠금 경합 분석](https://flionme.cloud/documents/coupong.html) · [서비스 체험](https://coupong.flionme.cloud/)

### MeshX · 프랜차이즈 본사와 매장의 회원 정보 동기화
회원 인증과 Kafka 기반 동기화 처리를 맡았습니다. 결과 이벤트로 상태를 갱신하고 실패 건을 재시도하도록 구현했습니다. 회원 등록을 취소하는 보상 단계는 설계까지 진행했습니다.

[동기화 결과 처리](https://github.com/flionme/be17-fin-MeshX-HypeLink-BE/blob/MSA/api-auth/src/main/java/com/example/apiauth/adapter/in/kafka/SyncStatusEventConsumer.java) · [재시도 스케줄러](https://github.com/flionme/be17-fin-MeshX-HypeLink-BE/blob/MSA/api-auth/src/main/java/com/example/apiauth/adapter/out/scheduler/SyncRetryScheduler.java) · [기술문서](https://flionme.cloud/documents/meshx.html)

### DaBom · 실시간 1:1 메시지
WebSocket 연결 시 인증한 사용자를 STOMP 발신자로 식별하고, 대화 내역을 조회할 때 참여자 여부를 확인하도록 구현했습니다.

[메시지 서비스](https://github.com/flionme/DaBom/blob/main/src/main/java/com/dabom/chat/serivce/ChatService.java) · [기술문서](https://flionme.cloud/documents/dabom.html)
