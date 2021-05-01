## Welcome to the dod-api wiki!

### 인스턴스 정보
#### AWS 인스턴스 public DNS
[ec2-3-13-48-228.us-east-2.compute.amazonaws.com](ec2-3-13-48-228.us-east-2.compute.amazonaws.com)

#### ssh 접속방법
`ssh -i <Your.pem> ec2-user@<YourPublicServerIP>`
- defaulte user name : ec2-user
- [AWS 공식 가이드 - ssh 로 인스턴스 접근](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/AccessingInstancesLinux.html)

#### 인바운드 정책
1. SSH - 0.0.0.0/0:22
2. SSH - 현아맥북 로컬:22

### 인스턴스 배포
[EC2 에 docker 설치 후 배포](https://megazonedsg.github.io/1-Make-Docker/)