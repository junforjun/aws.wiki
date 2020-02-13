# 2020/02/13 스터디 내용 정리


클라우드 환경으로 온것은 최근의 일

**온프레미스** -> 직접 서버를 설치해서 운영하는것, 캐패시티 조절이 어렵고 시간이 많이걸림, 비용도 비싼편

**클라우드** -> 가상환경에서 설치, 운용을 빠른시간낼 가능, 비용은 비싸지 않음

**렌탈서버** -> 단점, 권한이 적음. 자유자재로 활용하지 못함

**리전**:각 국가에 있는 데이터 센터

**어베일러빌리티 존(가용성 존)**

가용성 존(availability zone)은 아마존의 클라우드 서비스에서 처음 등장한 용어인데, “분리된 지역(데이터센터)에 독립적인 네트워크나 파워, 공조 환경을 구축하고 시스템을 이중화 운영함으로써 장애가 발생할 경우에도 서비스를 끊김 없이 운영할 수 있도록  할 수 있는 서비스

**VPC **
VPC는 Amazon 콘솔에서 생성하면 되는데, VPC의 범위는 , 하나의 VPC는 하나의 Region내에서만 생성이 가능하다. 즉 VPC를 두개 이상의 region에 걸쳐서 사용이 불가능하다.단 하나의 VPC는 여러개의 Amazon Availibility Zone (이하 AZ) 에 걸쳐서 생성될 수 있다. 또한 하나의 VPC가 가질 수 있는 IP 주소의 Range는 2^16 = 65535로 제한된다.


_나머진 대충 아는내용이라 넘김_


2장 IAM USER

https://signin.aws.amazon.com/oauth?response_type=code&client_id=arn%3Aaws%3Aiam%3A%3A015428540659%3Auser%2Fiam&redirect_uri=https%3A%2F%2Fconsole.aws.amazon.com%2Fiam%2Fhome%3Fstate%3DhashArgs%2523%252Fpolicies%252Farn%253Aaws%253Aiam%253A%253A081511090304%253Apolicy%252Fservice-role%252FAWSLambdaBasicExecutionRole-569a25e6-3baa-42cf-8fe8-af2356741522%2524resourceLevelSummary%253Fservice%253DCloudWatch%25252520Logs%2526effect%253DAllow%2526action%253DCreateLogStream%2526section%253Dpolicy_versions%26isauthcode%3Dtrue&forceMobileLayout=0&forceMobileApp=0


**IAM USER란? **

IAM이란 AWS의 리소스에 대한 접근제어와 권한을 가지도록 계정 또는 그룹을 생성하는 서비스
어떤 IAM 계정은 EC2 서비스만 접근할 수 있도록 권한을 부여하고, 다른 IAM 계정은 S3 서비스만 접근할 수 있도록 권한을 나눌 수 있음
그룹, 롤을 부여 가능

**그룹** : IAM USER의 접근제어 및 권한설정를 할수 있음, 개별적으로 적용되는게 아닌 같은 그룹내라면 설정한 적용된 그룹의 접근제어 및 권한이 IAM에 적용됨

**폴리시** : 유저, 그룹, 롤에 할당가능한 AWS엑세스 제한

**롤** : 신뢰가능한 엔티티에 엑세스권한을 부여하는방법

     -> 다른어카운트의 IAM유저

     -> AWS리소스에 액션을 실행할려는경우, EC2인스턴스를 실행하는경우

     -> 기능을 제공하기위해 고객의 어카운트 리소스가 조작이 필요한경우 (??)

     -> SAML을 통해 인증 연동을 사용하는 사내 디렉토리의 사용자 (??)

     https://console.aws.amazon.com/iam/home?region=ap-northeast-1#/roles
     
그룹, 폴리시는 JSON형식으로 정의가 가능하나, 위자드가 존재하여 메뉴를 선택하는것으로도 작성 가능

## 한일

**IAM USER생성**

**폴리시 부여** -> 클라우드워치의 로그 쓰기권한,Lambda실행권한을 부여

**그룹 생성** 

**롤 생성** -> 람다 실행권한, EC2, S3엑세스권한


## 의문: 

롤과 그룹과 폴리쉬의 차이점이란?

너무 큰 권한이 주어지게 되면 안되는가?

실제로 현장에서 직장내 포지션에 따른 권한부여는 잘되어있는편인가? 의논
