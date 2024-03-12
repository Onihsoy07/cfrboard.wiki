프로퍼티 암호화 후 컴파일 후 아래와 같은 에러가 발생했다.

``` text
 Description:
 
 Failed to bind properties under 'spring.datasource.password' to java.lang.String:
 
     Reason: org.springframework.boot.context.properties.bind.BindException: Failed to bind properties under 'spring.datasource.password' to java.lang.String
 
 Action:
 
 Update your application's configuration
```

복호화가 문제로 생긴 에러라고 생각했다.
찾아보니 jasypt 알고리즘에 따라 iv 생성기를 변경해 줘야 했었다.
jasypt 3.0에서 기본 알고리즘이 PBEWithMD5ANdDES -> PBEWITHHMACSHA512ANDAES_256로 바뀌었으나 복호화 시 알고리즘 이슈 등의 문제가 있다고 하여 알고리즘만 기존으로 변경해서 문제가 생긴 것이었다.

iv 생성기를 RandomIvGenerator -> NoIvGenerator로 변경을 하여 해결했다.