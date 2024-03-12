  ``` text
 Description:
 
 Failed to bind properties under 'spring.datasource.password' to java.lang.String:
 
     Reason: org.springframework.boot.context.properties.bind.BindException: Failed to bind properties under 'spring.datasource.password' to java.lang.String
 
 Action:
 
 Update your application's configuration
 ```

 jasypt 버전 3.0으로 바뀌면서 기본 알고리즘이 PBEWithMD5AndDES -> PBEWITHHMACSHA512ANDAES_256로 바뀌었으나 복호화 시 알고리즘 이슈 등의 문제로 기존 알고리즘을 사용하기 위해서 iv 생성기를 RandomIvGenerator -> NoIvGenerator로 변경을 하였습니다.