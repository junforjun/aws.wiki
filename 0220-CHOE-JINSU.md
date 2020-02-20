2월 3주차 공부내용

VPC의 개념과 구축과정

 AWS VPC(Virtual Private Cloud)란?
  
  -사용자가 정의한 가상 네트워크 
 
  -확장이 편리한 인프라 / 고객의 데이터센터에서 운영하는 기존네트워크와 흡사
 
  -서브넷은 VPC의 IP주소범위
 
  -라우팅테이블 -> 네트워크 트래픽을 전달할 위치를 결정하는데 사용되는 라우팅이라는 규칙집합 포함
 
  -인터넷 게이트웨이는 수평확장되고  가용성이 높은 중복 VPC구성요소로, VPC의 인스턴스와 인터넷간 통신이 가능하게해줌
 
  -네트워크 트래픽에 가용성 위험이나 대역폭 제약조건이 없음
 
  -가질수있는 IP주소의 범위는 2^16 = 65535로 제한 
 
  -VPC는 보통 Public subnet / Private subnet으로 구성


Create VPC -> Create Subnet -> Create internet Gateway -> Create Route Table


 Public subnet

  -Internet Gateway, ELB, Public IP / Elastic IP를 가진 인스턴스를 내부에 보유
   Nat Instance를 통해 Private subnet내에 있는 Instances가 인터넷이 가능하게됨 

 Private subnet

  -기본적으로 외부와 차단 / 인스턴스들은 Private IP만 보유 
    inbound,outbound가 불가능하고 오직 다른 서브넷과 연결만가능


Interner Gateway

 -인터넷 라우팅 가능 트래픽에 대한 VPC 라우팅 테이블에 대상을 제공하고
  Public IPv4 주소가 할당된 인스턴스에 대해 Nat를 수행하는 목적이 있음

 -수평확장되고 가용성이 높은 중복 VPC의 구성요소

 -VPC의 인스턴스와 인터넷간에 통신이 가능하게 해주는 역할

 -네트워크 트래픽에 가용성 위험이나 대역폭 제약조건이 없음


Route Table

 -IP address에 routing 경로를 정의하여 Subnet에서 밖으로 나가는 outbound traffic에 대한
  Routing경로를 설정



한것

VPC 생성　-> 서비스에서 VPC 검색 또는 타이핑 

 -이름지정 / VPC대역대를 입력 -> 입력후 Create클릭

서브넷 생성 (퍼블릭, 프라이빗) -> 서비스에서 VPC -> Subnet 이동후 Creat subnet 클릭

 -Public / Private 이름지정후 가용영역 배치 / IPv4 CIDR block에는 할당된 네트워크 주소 입력
 
 -가용영역 -> 할당될 영역을 지정

인터넷 게이트웨이 생성 -> 서비스에서 Internet Gateways -> Create Internet Gateway 클릭

 -Name Tag에 이름지정

 -활성화를 위해 Actions 탭 -> Attach to VPC를 클릭

 -생성한 VPC에 적용
 
라우트 테이블 생성 -> 서비스에서 -> Route Table -> Create Route Table 클릭

 -이름과 VPC 설정후 라우트 테이블을 적용할 서브넷을 설정해줌

 