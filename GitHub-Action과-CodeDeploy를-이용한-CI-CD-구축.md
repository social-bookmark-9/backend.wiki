## GitHub Action과 CodeDeploy를 이용한 CI/CD 구축

### 문제 발생
- 프론트엔드와의 통신을 위해 EC2에 jar파일 배포
- 개발 단계이므로 수정사항이 빈번함, 매번 FileZilla를 통해 업로드하는 방식이 비효율적이라고 판단

### 문제 접근
- 배포 자동화의 도입을 고려함
- 우리팀은 CI/CD 모두 처음, 현재 가장 많이 사용하고 있으며 레퍼런스가 가장 많은 Github Action과 CodeDeploy 조합을 고려하게 됨

### 문제 해결
- GitHub Action, S3, CodeDeploy를 이용해 EC2 인스턴스에 jar파일 자동 배포 구축