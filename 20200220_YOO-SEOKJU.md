

  chapter2 AWS이용

   2-1 AWS이용준비

   ・Role Policy 차이점

    Role은 Policy로 구성 Policy는 서비스 별로 할 수 있는 작업을 정의한 규칙
https://brunch.co.kr/@alden/50

   2-2 AWS CLI 

    ・CLI인스톨과설정

      Linux(CentOS7)로 테스트 함

   2-3 AWS SDK

    ・SDK인스톨및설정   

   2-4 VPC네트워크작성

   2-5 가상서버(EC2)이용

   2-6 ELB이용

테스트서버 EC2 CentOS7 

2장 내용 테스트에서 특별한 에러는 발생되지 않음

2장 자체부분이 두대이상 연동이 없기에 두대이상 구축 그리고 AWS서버만 아니라 온프레미스(실기(VM))서버를 따로 구축해서 네트워크 부분적인 연동 테스트 필요 

최종적인 구성은 인프라 관리 쪽으로 생각 해보면 AWS 서버를 감시 서버로 구축 
온프레미스,다른EC2 서버들을 감시 하는쪽으로 테스트중 
