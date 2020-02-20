## Chapter2
- 2-2 AWS CLI
    - Python으로 만들어진 아마존 웹 서비스의 API를 직접 호출할수 있도록 도와주는 명령어


**1. CLI설치후 버전확인을 위해 aws --version 명령어를 실행시켰지만 command not found**

~~~
brew install awscli 로 해결
~~~

**2. 설치 경로 확인**
~~~
$ which aws
 - /usr/local/bin/aws
~~~

**3. 버전 확인**
~~~
$ aws --version
aws-cli/2.0.0 Python/3.8.1 Darwin/19.3.0 botocore/2.0.0dev4
~~~

**4. 파일경로 재설정**
~~~
$ brew link awscli
~~~

**5. 인증관련 설정**
    - AWS계정의 액세스키, 시크릿키 발급
~~~
AWS설정 - 내 보안 자격 증명 - 액세스 관리 - 사용자 에서 생성
~~~
- 액세스키 생성후 시크릿키를 확인할수 있는 방법???

- 인증관련 값들 저장
    - vi ~/.aws/credentials
~~~
aws_access_key_id = AKIAUFDXNVC4J6EN5xxx
aws_secret_access_key = yu/Q8LN0YZZiUzDG7VYH9F5v7PZn7wXK5XdNyxxx
~~~

- 인증관련 이외의 값들 저장
    - vi ~/.aws/config
~~~
[default]
region = ap-northeast-1
output = text
~~~

- configure명령어 대신에 위의 파일을 직접수정도 가능

**6. 다중계정 설정**
- 다수의 계정설정이 가능
~~~
$ aws configure --profile test-user
AWS Access Key ID [None]: aaa
AWS Secret Access Key [None]: ssssss
Default region name [None]: us-west-2
Default output format [None]: json
~~~

- 설정파일 출력
~~~
$ cat ~/.aws/credentials 
[default]
aws_access_key_id = AKIAUFDXNVC4J6EN53LD
aws_secret_access_key = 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
[test-user]
aws_access_key_id = aaa
aws_secret_access_key = sssss

$ cat ~/.aws/config 
[default]
region = ap-northeast-1
output = text
[profile test-user]
region = us-west-2
output = json
~~~

**7. CLI사용**
- AWS CLI는 AWS상의 모든 API사용이 가능

- aws 서비스명 리소스동작 코멘드
~~~
$ aws ec2 describe-security-groups
$ aws s3 ls
~~~

- 옵션지정후 출력
    - --profile, --region, --output, --filters, --query
~~~
$ aws ec2 describe-security-groups --region us-west-2 --output json
$ aws ec2 describe-security-groups --filters "Name=kim"
$ aws ec2 describe-security-groups --query 'Reservations[].Instances[].InstanceId'
~~~

- filters와query의 차이점
    - filters는 더블퀘테이션, query는 싱글퀘테이션
    - filters는 단순 조건문이 필요할때 사용
    - query는 연산자에 의한 복잡한 조건검색시 사용(복수테이블 조인등...)
