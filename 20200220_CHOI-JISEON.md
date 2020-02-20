# Chapter2
- 2-2 AWS CLI
    - Python으로 만들어진 아마존 웹 서비스의 API를 직접 호출할수 있도록 도와주는 명령어


1. CLI설치후 버전확인을 위해 aws --version 명령어를 실행시켰지만 **command not found**

~~~
brew install awscli 로 해결
~~~

2. 설치 경로 확인
~~~
$ which aws
 - /usr/local/bin/aws
~~~

3. 버전 확인
~~~
$ aws --version
aws-cli/2.0.0 Python/3.8.1 Darwin/19.3.0 botocore/2.0.0dev4
~~~

4. 파일경로 재설정
~~~
$ brew link awscli
~~~


