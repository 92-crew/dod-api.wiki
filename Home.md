## Welcome to the _DO OR DIE_ wiki!

### 인스턴스 정보
#### AWS 인스턴스 public DNS
[http://ec2-18-117-246-33.us-east-2.compute.amazonaws.com](http://ec2-18-117-246-33.us-east-2.compute.amazonaws.com)

#### ssh 접속방법
`ssh -i <Your.pem> ubuntu@<YourPublicServerIP>`
1. defaulte user name : ubuntu

`ssh crew92@<Host or IP>`

2. custom user name : **crew92**

- [AWS 공식 가이드 - ssh 로 인스턴스 접근](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)

#### 인바운드 정책
1. SSH - 0.0.0.0/0:22

### 인스턴스 배포
1. [EC2 에 docker 설치 후 배포](https://megazonedsg.github.io/1-Make-Docker/)
2. **Jenkins 로 서비스 배포** : {Host or IP}:9090