## EC2 메모리 부족으로 인한 인스턴스 확인 상태 실패

### EC2 우분투의 메모리 부족

- 문제: CodeDeploy를 사용하여 배포 자동화 구축 후 Ubuntu EC2 free tier에서 `out of memory`현상 발생
> 공식 문서: 인스턴스의 시스템 로그에 ‘Out of memory: kill process(메모리 부족: 프로세스 중지)’ 오류가 표시되면 인스턴스의 메모리가 소진된 것입니다. 메모리가 모두 소진되면 메모리가 부족하여 커널이 실행되지 않으며 메모리를 확보하기 위해 다른 프로세스가 종료됩니다.

<img width="600" alt="스크린샷 2022-03-30 오전 11 57 27" src="https://user-images.githubusercontent.com/76833697/160744276-780456da-07c3-46d5-8538-ddb294602ed1.png">

- 메모리 사용량 확인 `$ free`

<img width="678" alt="스크린샷 2022-03-30 오후 12 14 52" src="https://user-images.githubusercontent.com/76833697/160744280-62273508-c21f-497a-b53d-b019b7d6bcf6.png">

- 해결: t2.micro > t2.small로 인스턴스 업그레이드
- 결론: AWS CloudWatch 도입하여 EC2 메모리 실시간 모니터링 적용 예정
