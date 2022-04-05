## Github Action 에러 핸들링

### 1. DataIntegrityViolationException

- 문제: 해당 에러는 CI 를 진행하면서 jpa.hibernate.ddl-auto : update 로 수정하면서 발생
  - 테스트 코드를 통합 테스트로 진행하면서 테스트중 생성된 데이터들을 확실하게 지워주지 않아 발생
- 해결: @AfterEach로 테스트마다 다 데이터들을 삭제해주자 해당 에러는 나오지 않았다.
- 결론: @Transactional 을 통해 해결된 줄 알았으나, 테스트 후 후처리를 확실히 해야함을 알 수 있었다.

### 2. access-key / accessKey / Could not resolve placeholder 오류 조치

- 문제: 프로젝트 초반에는 application.properties를 활용했으나 CI를 진행하면서 application.yml로 변경하기로 했다.
  - 모든 값을 정확히 바꿔주었기에 에러가 발생하지 않을거라 생각했지만 변경한 뒤 계속 문제가 발생
- 해결: 알고보니 @Value 에서 accessKey로 작성되어 있어 생긴 에러였다. (access-key로 수정)
- 결론: properties로 진행할 경우 카멜케이스를 알아서 바꿔주지만 yml의 경우 이해하지 못하니 항상 주의하자.

### 3. github action / application.properties 주석 문제
- 문제: 샵으로 주석 처리를 진행할 경우 github action의 yml 파일에서 읽어올 때 application.properties의 경우 주석 처리를 이해하지 못하고 에러를 발생시킨다. YAML 문법에 어긋난다고 한다.
- 결론: 앞으로 설정 파일은 .yml 파일로 작성하는 것이 좋을 듯 하다.
