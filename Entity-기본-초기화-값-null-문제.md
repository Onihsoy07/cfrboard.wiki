### 증상 : @DynamicInsert에 @ColumnDefault를 Column 초기화를 해주었으나 null 저장 발생

@DynamicInsert에서 Insert 쿼리를 날릴 떄 value 값이 없으면 자동으로 그 Column은 제외하고 쿼리가 만들어지기 때문에 null 값으로 초기화 됩니다.

@PrePersist는 EntityManager의 persist가 호출되면 @PrePersist를 먼저 실행합니다.(Entity 영속화 직전 수행)

그래서 @PrePersist를 사용하여 Column을 초기화하였습니다.

해결 코드 : https://github.com/Onihsoy07/cfrboard/commit/62f18ca6476099368f2683f651720a2f53ed3190