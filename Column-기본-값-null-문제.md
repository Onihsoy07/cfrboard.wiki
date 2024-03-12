``` java
// 기존 코드

@Entity
@Getter
@DynamicInsert
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Table(schema = "cfrboard")
public class Member extends Base {

--- 생략 ---

    @Column(nullable = true, unique = false)
    @ColumnDefault("false")
    private Boolean passwordCheck;

--- 생략 ---

}
```

처음에는 @DynamicInsert와 @ColumnDefault를 사용하여 Column의 기본값 설정하려고 하였으나 null 값이 저장되는 현상을 발견했다.

@DynamicInsert는 Insert 쿼리를 날릴 때 value 값이 없으면 자동으로 그 Column은 제외하고 쿼리가 만들어지기 때문에 null 값으로 초기화가 된다. 
@PrePersist는 EntityManager의 persist가 호출되면 @PrePersist를 먼저 실행(Entity 영속화 직전 실행)한다. 
그렇기 때문에 Column의 기본값 설정을 하려면 @PrePersist을 사용하는 것이 좋다.

아래 코드로 수정하여 해결했다.

``` java
// 수정 코드

@Entity
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@Table(schema = "cfrboard")
public class Member extends Base {

--- 생략 ---

    @Column(nullable = true, unique = false)
    private Boolean passwordCheck;

--- 생략 ---

    @PrePersist
    public void prePersist() {
        this.passwordCheck = false;
    }

}
