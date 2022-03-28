1. DataIntegrityViolationException

해당 에러는 CI 를 진행하면서 jpa.hibernate.ddl-auto : update 로 수정하면서 발생했다.
테스트 코드를 통합 테스트로 진행하면서 테스트중 생성된 데이터들을
확실하게 지워주지 않아 발생했다.

@AfterEach로 테스트마다 다 데이터들을 삭제해주자 해당 에러는 나오지 않았다.
@Transactional 을 통해 해결된 줄 알았으나, 테스트 후 후처리를 확실히 해야함을 알 수 있었다.

2.

3.

4.
