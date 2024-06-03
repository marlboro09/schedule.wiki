### 피드백
- Servcie레이어를 하나의 패키지로 모아두셨는데 JwtService는 따로 빠져있습니다. 패키지 룰에 맞게 위치시켜 주세요. JWT는 도메인 패키지로 묶이고 타 서비스들은 서비스 패키지 입니다. 하나로 통일시켜주세요

![service](https://github.com/marlboro09/schedule/blob/main/src/main/resources/image/JwtService%20%EC%9D%B4%EB%8F%99.png)

JwtService 파일을 service패키지로 이동해서 해결함