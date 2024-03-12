### 증상 : AWS RDS의 생성 및 수정 시간이 현재 한국 시간과 9시간 차이가 발생

로컬 MySQL의 TimeZone은 정상이었으나 AWS RDS의 TimeZone은 기본 값이 UTC이기 때문에 시간 차이가 났습니다.

AWS RDS 및 SpringBoot의 TimeZone을 Asia/Seoul로 변경하였습니다.

해결 코드 : https://github.com/Onihsoy07/cfrboard/commit/95e182fdadaecc86c54fba150e0d25d59d357326
 