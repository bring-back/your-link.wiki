**[개발 항목]**
1. 하이브리드 앱(ios/android)
2. Google chrome plugin
3. Server
    1) API Server → **Spring boot + reactor lib**
        - 링크 저장 CRUD
        - Push 알림 스케줄러
        - 사용자 링크 조회 여부 확인(read/unread)
    2) 크롤링(해시태그, 태그 정보로 추천) → **Docker container**
        - 이후 내부 해시태그 정보로 추천
        - 좋아요/싫어요
        - 공유 기능 등 
    3) **Kafka 서버**
4. 데이터 → **hbase + redis**
    1. 링크(URL, 추천 해시태그 값)
        - 해시태그 여러개 같이 저장
        - 타이틀
        - summary
        - 이미지 URL 
    2. 사용자 정보 → **MongoDB**
        - 아이디
        - 사용자 개별 세팅 값들(알림 시간 등)
    3. 사용자가 저장한 링크 **→ Cassandra** 
        - 사용자가 저장한 해시태그
        - read/unread 여부

**[과제]**
1. 서버 : Spring boot + Reactor lib 활용
    1) 서버 api 개발, 크롤링 기능 개발
    2) MongoDB(NoSQL), Redis(메모리 캐싱), Cassandra(Ring 구조, Cluster, hHA, Load balancing), hbase(hadoop 프레임워크에서 사용)
    3) zookeeper - 설정 파일 관리
    4) Kafka