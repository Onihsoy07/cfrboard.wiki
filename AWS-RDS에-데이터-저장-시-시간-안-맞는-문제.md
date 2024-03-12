로컬 MySQL와 AWS RDS에서는 now()의 시간의 차이를 발견하였다.

AWS RDS의 TimeZone은 기본 값이 UTC고 한국 시간으로 수정이 필요하다는 글을 확인하였다.
하지만 수정 후에도 시간이 맞지 않아 EC2 리눅스와 Spring 내장 톰캣의 시간 설정이 필요하다는 글을 보고 수정하여 해결하였다.


<br>

### Reference
> https://wookcode.tistory.com/67