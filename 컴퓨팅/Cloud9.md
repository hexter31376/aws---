# AWS Cloud9

## 개요
AWS Cloud9는 브라우저만으로 코드를 작성, 실행 및 디버깅할 수 있는 클라우드 기반 통합 개발 환경(IDE)입니다. 사전 구성된 개발 환경을 제공하며, 어디서나 인터넷을 통해 프로젝트에 액세스할 수 있습니다.

## 주요 기능

### 1. 클라우드 기반 IDE
- 브라우저에서 직접 코드 작성
- 언제 어디서나 접근 가능
- 로컬 설치 불필요
- 팀 협업 지원
- 실시간 코드 공유

### 2. 사전 구성된 환경
- 주요 프로그래밍 언어 지원
- AWS SDK 사전 설치
- AWS CLI 사전 구성
- Docker 지원
- 터미널 액세스

### 3. 협업 기능
- 실시간 코드 편집
- 페어 프로그래밍
- 채팅 기능
- 커서 추적
- 권한 관리 (읽기 전용/읽기-쓰기)

## 아키텍처

```
사용자 (브라우저)
    ->
AWS Cloud9 IDE (웹 인터페이스)
    ->
EC2 인스턴스 또는 SSH 환경
    ㄴ 코드 실행
    ㄴ 터미널 액세스
    ㄴ 디버깅
    ->
AWS 서비스 (Lambda, S3, DynamoDB 등)
```

### 환경 타입
```
EC2 환경:
    ㄴ AWS가 EC2 인스턴스 자동 생성
    ㄴ 자동 일시 중지/시작
    ㄴ 완전 관리형
    ㄴ 비용 절감 (사용하지 않을 때 중지)

SSH 환경:
    ㄴ 기존 서버에 연결
    ㄴ 온프레미스 서버
    ㄴ 다른 클라우드 VM
    ㄴ 사용자가 직접 관리
```

## 환경 구성

### EC2 환경 생성
```yaml
설정 옵션:
    ㄴ 환경 이름: my-dev-environment
    ㄴ 인스턴스 타입: t2.micro, t3.small, m5.large
    ㄴ 플랫폼: Amazon Linux 2, Ubuntu
    ㄴ 비용 절감: 30분 후 자동 중지
    ㄴ 네트워크: VPC, 서브넷 선택
    ㄴ IAM 역할: 자동 생성 또는 기존 역할
```

```bash
# AWS CLI로 Cloud9 환경 생성
aws cloud9 create-environment-ec2 \
    --name my-dev-env \
    --instance-type t3.small \
    --subnet-id subnet-xxxxx \
    --automatic-stop-time-minutes 30 \
    --owner-arn arn:aws:iam::123456789012:user/username
```

### SSH 환경 연결
```yaml
요구사항:
    ㄴ SSH 서버 실행 중
    ㄴ Python 2.7 또는 3.x
    ㄴ Node.js 0.6.16 이상
    ㄴ 공개 키 인증
    ㄴ 포트 22 열림
```

```bash
# SSH 환경 설정
# 1. Cloud9 설치 스크립트 다운로드
wget https://aws-cloud9-installer.s3.amazonaws.com/linux/installer.sh

# 2. 스크립트 실행
bash installer.sh

# 3. Cloud9 콘솔에서 SSH 환경 생성
```

## IDE 기능

### 코드 편집기
```
기능:
    ㄴ 구문 강조 (40개 이상 언어)
    ㄴ 코드 자동 완성
    ㄴ 코드 포맷팅
    ㄴ 리팩토링 도구
    ㄴ 다중 커서
    ㄴ 코드 폴딩
    ㄴ 검색 및 바꾸기 (정규식 지원)
```

### 터미널
```
기능:
    ㄴ 완전한 Bash 셸
    ㄴ 여러 터미널 탭
    ㄴ 분할 화면
    ㄴ sudo 권한
    ㄴ 패키지 설치 (yum, apt)
```

```bash
# 터미널에서 사용 가능한 도구들
aws --version          # AWS CLI
python3 --version      # Python
node --version         # Node.js
docker --version       # Docker
git --version          # Git
sam --version          # AWS SAM CLI
```

### 디버거
```
지원 언어:
    ㄴ Node.js
    ㄴ Python
    ㄴ PHP
    ㄴ Ruby
    ㄴ Go
    ㄴ C/C++

기능:
    ㄴ 중단점 설정
    ㄴ 단계별 실행
    ㄴ 변수 검사
    ㄴ 호출 스택 추적
    ㄴ 조건부 중단점
```

### 파일 트리
```
기능:
    ㄴ 파일/폴더 탐색
    ㄴ 드래그 앤 드롭
    ㄴ 파일 업로드/다운로드
    ㄴ 압축 파일 추출
    ㄴ 컨텍스트 메뉴
```

## 지원 언어

### 사전 설치된 런타임
```
    ㄴ Node.js (v16, v18)
    ㄴ Python (2.7, 3.7, 3.9)
    ㄴ PHP (7.4, 8.0)
    ㄴ Ruby (2.7, 3.0)
    ㄴ Go (1.18+)
    ㄴ Java (OpenJDK 11, 17)
    ㄴ .NET Core (3.1, 6.0)
    ㄴ C/C++ (GCC)
```

### 추가 설치 가능
```bash
# Python 패키지
pip install boto3 flask django

# Node.js 패키지
npm install express aws-sdk

# Ruby Gem
gem install rails

# Go 모듈
go get github.com/aws/aws-sdk-go-v2
```

## AWS 통합

### AWS SDK 사전 설치
```
지원 SDK:
    ㄴ JavaScript (Node.js)
    ㄴ Python (Boto3)
    ㄴ Java
    ㄴ .NET
    ㄴ PHP
    ㄴ Ruby
    ㄴ Go
```

```python
# Python에서 AWS 서비스 사용
import boto3

# S3 클라이언트
s3 = boto3.client('s3')
response = s3.list_buckets()

# DynamoDB 리소스
dynamodb = boto3.resource('dynamodb')
table = dynamodb.Table('MyTable')
```

### AWS CLI 사전 구성
```bash
# IAM 자격 증명 자동 관리
aws s3 ls
aws lambda list-functions
aws ec2 describe-instances

# 환경의 IAM 역할 자동 사용
```

### Lambda 개발
```
기능:
    ㄴ 로컬에서 Lambda 함수 작성
    ㄴ 로컬 테스트
    ㄴ 원클릭 배포
    ㄴ SAM (Serverless Application Model) 지원
    ㄴ Lambda 함수 직접 편집
```

```bash
# SAM 프로젝트 초기화
sam init

# 로컬 빌드
sam build

# 로컬 테스트
sam local invoke

# 배포
sam deploy --guided
```

### AWS 서비스 통합
```
직접 액세스:
    ㄴ S3 버킷
    ㄴ Lambda 함수
    ㄴ EC2 인스턴스
    ㄴ DynamoDB 테이블
    ㄴ API Gateway
    ㄴ CloudFormation 스택
```

## 협업 기능

### 환경 공유
```
멤버 초대:
    ㄴ IAM 사용자
    ㄴ 권한 수준 설정
        - 읽기-쓰기 (Read-Write)
        - 읽기 전용 (Read-Only)
```

```bash
# CLI로 멤버 초대
aws cloud9 create-environment-membership \
    --environment-id ENVIRONMENT_ID \
    --user-arn arn:aws:iam::123456789012:user/colleague \
    --permissions read-write
```

### 실시간 협업
```
기능:
    ㄴ 동시 편집
    ㄴ 커서 위치 추적 (색상별 사용자)
    ㄴ 활성 파일 표시
    ㄴ 채팅 창
    ㄴ 터미널 공유
```

### 페어 프로그래밍
```
시나리오:
    ㄴ 코드 리뷰
    ㄴ 디버깅 협업
    ㄴ 멘토링
    ㄴ 교육 세션
```

## 보안

### IAM 통합
```
권한 관리:
    ㄴ 환경 생성 권한
    ㄴ 환경 액세스 권한
    ㄴ AWS 서비스 액세스 권한
    ㄴ 멤버 관리 권한
```

```json
{
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Action": [
            "cloud9:CreateEnvironmentEC2",
            "cloud9:DescribeEnvironments",
            "cloud9:DescribeEnvironmentMemberships"
        ],
        "Resource": "*"
    }]
}
```

### VPC 구성
```
네트워크 보안:
    ㄴ Private 서브넷 배치
    ㄴ Security Group 설정
    ㄴ VPN/Direct Connect 연결
    ㄴ VPC 엔드포인트 사용
```

### 데이터 보호
```
    ㄴ 저장 데이터: EBS 암호화
    ㄴ 전송 데이터: TLS 1.2
    ㄴ 자동 백업: EBS 스냅샷
```

## 비용 관리

### EC2 환경 비용
```
비용 구성:
    ㄴ EC2 인스턴스 (시간당)
        - t2.micro: $0.0116/시간
        - t3.small: $0.0208/시간
        - m5.large: $0.096/시간
    ㄴ EBS 볼륨 (월별)
        - 8GB 기본: $0.80/월
    ㄴ 데이터 전송
```

### 자동 일시 중지
```
비용 절감:
    ㄴ 기본 설정: 30분 비활성 후 중지
    ㄴ 사용자 정의: 5분 ~ 240분
    ㄴ 중지 상태: EC2 비용 없음 (EBS만 청구)
```

```bash
# 자동 중지 시간 변경
aws cloud9 update-environment \
    --environment-id ENVIRONMENT_ID \
    --automatic-stop-time-minutes 60
```

### SSH 환경 비용
```
    ㄴ Cloud9 IDE: 무료
    ㄴ 서버 비용: 사용자 부담 (EC2, 온프레미스 등)
```

## 사용 사례

### 서버리스 개발
```
Lambda 함수 개발:
    ㄴ Cloud9에서 코드 작성
    ㄴ 로컬 테스트 (SAM Local)
    ㄴ AWS Lambda로 배포
    ㄴ CloudWatch Logs 확인
```

### 웹 애플리케이션 개발
```
Node.js/Python/Ruby 앱:
    ㄴ Express, Flask, Rails
    ㄴ 로컬 서버 실행 (포트 8080, 8081, 8082)
    ㄴ 프리뷰 기능으로 즉시 테스트
    ㄴ Elastic Beanstalk 배포
```

### 교육 및 학습
```
교육 환경:
    ㄴ 표준화된 개발 환경
    ㄴ 학생별 환경 제공
    ㄴ 강사가 실시간 지원
    ㄴ 비용 효율적 (사용 시간만 과금)
```

### 원격 개발
```
장점:
    ㄴ 로컬 머신 성능 무관
    ㄴ 어디서나 접근
    ㄴ 팀 일관성
    ㄴ 온보딩 간소화
```

### 컨테이너 개발
```
Docker 워크플로우:
    ㄴ Dockerfile 작성
    ㄴ docker build
    ㄴ docker run (로컬 테스트)
    ㄴ ECR로 푸시
    ㄴ ECS/EKS 배포
```

## 일반적인 아키텍처

### 서버리스 풀스택
```
Cloud9 IDE
    ㄴ 프론트엔드 (React/Vue)
    ㄴ 백엔드 (Lambda 함수)
    ㄴ API Gateway 구성
    ㄴ DynamoDB 데이터 모델
    ->
CloudFormation/SAM으로 배포
    ->
프로덕션 환경
```

### 마이크로서비스 개발
```
Cloud9 IDE
    ㄴ 서비스 A (Node.js)
    ㄴ 서비스 B (Python)
    ㄴ 서비스 C (Go)
    ㄴ Docker Compose 로컬 테스트
    ->
ECR에 이미지 푸시
    ->
ECS/EKS 배포
```

### CI/CD 통합
```
Cloud9 IDE (개발)
    ->
Git 커밋/푸시
    ->
CodeCommit/GitHub
    ->
CodePipeline
    ㄴ CodeBuild (빌드)
    ㄴ CodeDeploy (배포)
    ->
프로덕션 환경
```

### 교육 플랫폼
```
강사 계정
    ㄴ 템플릿 환경 생성
    ㄴ 샘플 코드 준비
    ->
학생 계정
    ㄴ 환경 복제
    ㄴ 실습 진행
    ㄴ 강사와 실시간 협업
```

## 모범 사례

### 환경 관리
```
    ㄴ 프로젝트별 별도 환경
    ㄴ 자동 중지 시간 적절히 설정
    ㄴ 불필요한 환경 삭제
    ㄴ 정기적인 백업 (Git)
```

### 보안
```
    ㄴ IAM 최소 권한 원칙
    ㄴ Private 서브넷 사용
    ㄴ Security Group 제한
    ㄴ 민감 정보는 Secrets Manager
    ㄴ MFA 활성화
```

### 성능
```
    ㄴ 적절한 인스턴스 타입 선택
    ㄴ EBS 볼륨 크기 조정
    ㄴ 불필요한 프로세스 종료
    ㄴ 캐시 정리 (npm, pip)
```

### 협업
```
    ㄴ 명확한 권한 설정
    ㄴ 코딩 컨벤션 합의
    ㄴ 버전 관리 (Git)
    ㄴ 정기적인 커밋
```

## 제한사항

### 환경 제한
- 계정당 환경: 100개 (증가 가능)
- 환경당 멤버: 8명
- 동시 활성 환경: 10개

### 리소스 제한
- 최대 EBS 볼륨: 100GB
- 파일 크기: 제한 없음 (EBS 용량 내)
- 터미널 세션: 제한 없음

### 네트워크
- 인바운드 포트: 22 (SSH)
- 아웃바운드: 모든 포트 허용
- 프리뷰 포트: 8080, 8081, 8082

## 관련 서비스
- **EC2**: 환경 호스팅
- **IAM**: 권한 관리
- **VPC**: 네트워크 구성
- **Lambda**: 서버리스 개발
- **CodeCommit**: Git 리포지토리
- **CodePipeline**: CI/CD
- **CloudFormation**: 인프라 배포
- **SAM**: 서버리스 프레임워크
