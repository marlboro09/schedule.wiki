Schedule project 피드백 기반으로 리펙토링 진행 사항
---

### 피드백
---

- [X] Servcie레이어를 하나의 패키지로 모아두셨는데 JwtService는 따로 빠져있습니다. 패키지 룰에 맞게 위치시켜 주세요. JWT는 도메인 패키지로 묶이고 타 서비스들은 서비스 패키지 입니다. 하나로 통일시켜주세요<br/><br/>


- [X] service마다 transactional 고민한 것 좋습니다. 다만 너무 많이 사용하게되면 낭비니 필요한 부분에서만 사용해주세요 (지금은 큰 상관 없습니다. 추후 프로젝트가 커지고 여러 서비스레이어가 복잡하게 엮기게 되면 그때 고민하시면 됩니다)<br/><br/>


- [ ] UserDetails에서 가지고 온  user는 영속성 컨텍스트에 존재하지 않습니다. 지금은 버그가 발생하지 않았지만 추후 발생할 여지가 크니 알고 계시면 좋겠습니다. (연관관계 조회 및 생성시 에러가 많이 발생합니다.)<br/><br/>

- [ ] !문법을 잘 사용하십니다. 코드상에서는 전혀 문제가 없지만 가독성 측면으로 봤을때는 휴먼 에러를 아주 많이 발생시키는 요인입니다. 어쩔수없이 !문법을 사용한다고 하면 Boolean notEqualByUser() 와 같이 Boolean 함수를 만들어서 사용해주세요. Entity에 method로 사용해도 되고 Service Layer function으로 만들어도 됩니다.<br/><br/>


- [ ] CommentServcie에서 CommentRepository, ScheduleRepository를 모두 사용하셨습니다. 서비스 레이어는 모든 비즈니스 로직을 가지고 있기때문에 Repository를 바로 사용하는것이 아닌 Servcie를 통해서 사용해주세요 그래야 Entity에 관한 룰이 지켜집니다. 