Chapter1 정리.

* Amazon Web Service. Amazon이 제공하는 클라우드 서비스

* 클라우드 컴퓨팅은 일반적으로 아래와 같이 분류
   - IaaS(Infrastructure as a Service)
   - PaaS(Platform as a Service)
   - SaaS(Software as a Service)

* 물리서버(온프레미스)와의 차이점
   - 물리서버는 초기 구입 비용이 많이 들지만, AWS는 초기 구입 비용은 안들고 종량제로 사용한만큼 비용발생.
   - 서버 조달하는데 있어서 AWS는 콘솔에서 호출하는 것만으로 되기 때문에 조달기간이 다름.
   - 서버를 추가하는데 있어서 물리서버는 시간과 비용이 크게 발생.
     -> 서버 구축할 때 피크 때 필요한 리소스에 맞춰 준비를 해야함. 

* 이 책으로 공부하면서 주로 쓰일 AWS 서비스들의 대략적인 개념정리
   - EC2 (Amazon Elastic Compute Cloud): 가상서버. 기동을 하기 위한 머신 이미지는 AMI(Amazon Machine Image). 
기동된 가상서버는 인스턴스라고 부름.
   - Auto Scaling: CPU와 메모리이용률 등 정해진 조건에 따라서 EC2인스턴스를 자동적으로 증감시키는 기능.
   - ELB (Elastic Load Balancing): 부하분산장치. ALB(Application Load Balancer)가 발표되면서 기존의 ELB는 CLB(Classic Load Balancer)가 됨. 
ALB는 기본적으로 CLB의 기능을 거의 지원하기 때문에 특별한 이유 없음 ALB 사용하면 됨.
   - S3 (Amazon Simple Storage Service): 온라인 스토리지 서비스. S3의 조작은 HTTP/HTTPS에 의한 API액세스로만 조작
   - Amazon Glacier: 데이터 장기 보존용으로 설계된 아카이브 스토리지 서비스.
   - EBS (Elastic Block Store): EC2의 인스턴스에서 이용하는 스토리지. 스냅샷 작성가능.
   - EFS (Amazon Elastic File System): 스케일 가능한 파일스토리지. 
EBS와 다르게 복수의 EC2인스턴스에서 마운트 가능.
   - RDS (Amazon Relational Database Service): 데이터베이스를 제공하는 PaaS. 
MySQL, Oracle, SQLServer, PostgreSQL, MariaDB가 사용가능.
   - Amazon ElastiCache: 인메모리캐쉬 시스템의 PaaS. Memcached와 Redis가 서포트됨.
   - VPC (Amazon Virtual Private Cloud): AWS네트웤 내에 논리적으로 분리된 네트워크를 작성하는 서비스.
   - AWS Direct Connect: VPC에 접속하는 전용선접속서비스. 자사와 데이터센터 등의 물리서버에서 전용선으로 AWS에 직접 연결하는게 가능. 온프레미스와 클라우드를 같이 쓰는 하이브리드 클라우드 구축하는데 많이 쓰임.
   - AWS CloudFront: CDN(Contents Delivery Service) 서비스.
   - Amazon Route 53: DNS 서비스.
   - SQS (Amazon Simple Queue Service): 멧세지 큐 서비스.
   - SNS (Amazon Simple Notification Service): 푸쉬 멧세징 서비스.
   - SES (Amazon Simple Email Service): 메일 서비스.
   - IAM (Identity and Access Management): 계정관리서비스.
   - AWS CloudTrain: AWS의 API호출을 기록하는 로깅 서비스.
   - Amazon CloutWatch: AWS의 리소스와 어플리케이션의 모니터링 서비스.
   - AWS Elastic Beantalk: 웹어플리케이션서버의 PaaS. 직접 서버구축 안해도 되는 서비스.
   - AWS CloudFormation: AWS의 환경구축을 자동화해주는 툴. JSON형식의 정해진 템플렛을 작성하면 맞춰서 환경구축 해줌.
