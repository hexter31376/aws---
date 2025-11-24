# Amazon ECS (Elastic Container Service)

## 개요
Amazon ECS는 완전관리형 컨테이너 오케스트레이션 서비스로, Docker 컨테이너를 쉽게 실행, 중지 및 관리할 수 있습니다. 고도로 확장 가능하고 빠른 컨테이너 관리 서비스로, 프로덕션 워크로드를 실행하는 데 최적화되어 있습니다.

## 핵심 개념

### 클러스터 (Cluster)
- 컨테이너 인스턴스의 논리적 그룹
- 리전 내에서 여러 가용 영역에 걸쳐 존재
- 태스크와 서비스가 실행되는 환경

### 태스크 정의 (Task Definition)
```json
{
  "family": "web-app",
  "containerDefinitions": [{
    "name": "nginx",
    "image": "nginx:latest",
    "memory": 512,
    "cpu": 256,
    "portMappings": [{
      "containerPort": 80,
      "protocol": "tcp"
    }],
    "environment": [{
      "name": "ENV",
      "value": "production"
    }]
  }],
  "requiresCompatibilities": ["FARGATE"],
  "networkMode": "awsvpc",
  "cpu": "256",
  "memory": "512"
}
```

- 컨테이너를 실행하는 방법 정의
- 버전 관리 지원
- 여러 컨테이너 정의 가능

### 태스크 (Task)
- 태스크 정의의 인스턴스화
- 클러스터 내에서 실행되는 컨테이너 그룹
- 일회성 또는 장기 실행

### 서비스 (Service)
- 지정된 수의 태스크를 유지
- 로드 밸런서 통합
- Auto Scaling 지원
- 배포 전략 구성

## 시작 유형 (Launch Types)

### Fargate
```
완전 관리형 서버리스 컨테이너
    ㄴ 서버 관리 불필요
    ㄴ vCPU 및 메모리만 지정
    ㄴ 초 단위 과금
    ㄴ 빠른 시작
```

**장점:**
- 인프라 관리 불필요
- 자동 확장
- 보안 격리
- 운영 오버헤드 최소화

**사용 사례:**
- 마이크로서비스
- 배치 작업
- 웹 애플리케이션

### EC2
```
EC2 인스턴스 기반 컨테이너
    ㄴ 인스턴스 관리 필요
    ㄴ GPU, 인스턴스 스토어 지원
    ㄴ ECS Agent 필요
    ㄴ 비용 최적화 가능
```

**장점:**
- 세밀한 제어
- 더 많은 인스턴스 타입 선택
- Spot 인스턴스, Savings Plans
- 로컬 스토리지 활용

**사용 사례:**
- 고성능 컴퓨팅
- GPU 워크로드
- 비용 민감한 워크로드

### 비교

| 특성 | Fargate | EC2 |
|------|---------|-----|
| 관리 | AWS 관리 | 사용자 관리 |
| 확장성 | 자동 | 수동 (ASG) |
| 가격 | vCPU/메모리 기반 | 인스턴스 기반 |
| 시작 시간 | 빠름 (~1분) | 보통 (~2-3분) |
| 커스터마이징 | 제한적 | 완전한 제어 |
| GPU | 미지원 | 지원 |

## 네트워크 모드

### awsvpc (권장)
```
각 태스크에 ENI 할당
    ㄴ 고유한 Private IP
    ㄴ Security Group 연결
    ㄴ Fargate 필수
    ㄴ 네트워크 격리
```

### bridge
- 기본 Docker 브리지 네트워크
- EC2 시작 유형만
- 동적 포트 매핑

### host
- 호스트 네트워크 사용
- 포트 충돌 가능
- 높은 성능

### none
- 네트워크 비활성화
- 완전 격리

## 서비스 배포 전략

### Rolling Update (롤링 업데이트)
```
기존 태스크 순차적 교체
  Task 1 (old) -> Task 1 (new)
  Task 2 (old) -> Task 2 (new)
  Task 3 (old) -> Task 3 (new)
```

**파라미터:**
- **minimumHealthyPercent**: 최소 실행 비율 (기본 100%)
- **maximumPercent**: 최대 실행 비율 (기본 200%)

### Blue/Green 배포 (CodeDeploy 통합)
```
Blue (현재)     Green (새 버전)
    ->               ->
  ALB Target Group
    ->
트래픽 전환 (All-at-once / Linear / Canary)
```

**전략:**
- **Canary**: 10% -> 대기 -> 나머지 90%
- **Linear**: 10%씩 순차적 증가
- **All-at-once**: 한 번에 전환

### 외부 배포
- 사용자 정의 배포 로직
- 타사 도구 통합

## 스케일링

### Service Auto Scaling
```yaml
스케일링 정책:
  - Target Tracking: CPU 50% 유지
  - Step Scaling: 단계별 조정
  - Scheduled Scaling: 시간 기반
```

#### Target Tracking (권장)
```json
{
  "targetValue": 50.0,
  "predefinedMetricSpecification": {
    "predefinedMetricType": "ECSServiceAverageCPUUtilization"
  },
  "scaleOutCooldown": 60,
  "scaleInCooldown": 60
}
```

- **ECSServiceAverageCPUUtilization**: CPU 사용률
- **ECSServiceAverageMemoryUtilization**: 메모리 사용률
- **ALBRequestCountPerTarget**: 대상당 요청 수

### Cluster Auto Scaling (EC2 시작 유형)
- Capacity Provider 사용
- EC2 인스턴스 자동 추가/제거
- Managed Scaling

```json
{
  "capacityProviders": ["FARGATE", "FARGATE_SPOT", "my-capacity-provider"],
  "defaultCapacityProviderStrategy": [{
    "capacityProvider": "FARGATE",
    "weight": 1,
    "base": 2
  }, {
    "capacityProvider": "FARGATE_SPOT",
    "weight": 4
  }]
}
```

## 로드 밸런싱

### Application Load Balancer (ALB)
```
Internet -> ALB -> Target Group -> ECS Tasks
```

- HTTP/HTTPS 트래픽
- 경로 기반 라우팅
- 호스트 기반 라우팅
- 동적 포트 매핑

```json
{
  "loadBalancers": [{
    "targetGroupArn": "arn:aws:elasticloadbalancing:...",
    "containerName": "nginx",
    "containerPort": 80
  }]
}
```

### Network Load Balancer (NLB)
- TCP/UDP 트래픽
- 초당 수백만 요청
- 고정 IP 주소
- 낮은 지연 시간

### Classic Load Balancer
- 레거시 (권장하지 않음)
- ALB 또는 NLB 사용 권장

## 스토리지

### EFS 통합
```json
{
  "volumes": [{
    "name": "efs-storage",
    "efsVolumeConfiguration": {
      "fileSystemId": "fs-12345678",
      "transitEncryption": "ENABLED",
      "authorizationConfig": {
        "accessPointId": "fsap-12345678",
        "iam": "ENABLED"
      }
    }
  }],
  "containerDefinitions": [{
    "name": "app",
    "mountPoints": [{
      "sourceVolume": "efs-storage",
      "containerPath": "/mnt/efs"
    }]
  }]
}
```

- 여러 태스크 간 데이터 공유
- 영구 스토리지
- Fargate 및 EC2 지원

### Docker 볼륨
- 호스트 볼륨 마운트
- EC2 시작 유형만 지원
- 인스턴스 스토어, EBS

### Bind Mounts
- 호스트 경로를 컨테이너에 마운트
- EC2 시작 유형

## 보안

### IAM 역할

#### Task Role
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "s3:GetObject",
      "dynamodb:Query"
    ],
    "Resource": "*"
  }]
}
```
- 컨테이너 애플리케이션이 사용
- AWS 서비스 접근 권한

#### Task Execution Role
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": [
      "ecr:GetAuthorizationToken",
      "ecr:BatchCheckLayerAvailability",
      "ecr:GetDownloadUrlForLayer",
      "ecr:BatchGetImage",
      "logs:CreateLogStream",
      "logs:PutLogEvents"
    ],
    "Resource": "*"
  }]
}
```
- ECS 에이전트가 사용
- 이미지 풀, 로그 전송

### Secrets Management
```json
{
  "secrets": [{
    "name": "DB_PASSWORD",
    "valueFrom": "arn:aws:secretsmanager:region:account:secret:db-password"
  }],
  "environment": [{
    "name": "DB_PASSWORD",
    "valueFrom": "arn:aws:ssm:region:account:parameter/db/password"
  }]
}
```

- **Secrets Manager**: 자동 로테이션
- **Systems Manager Parameter Store**: 간단한 키-값

### Security Groups
- awsvpc 네트워크 모드에서 태스크별 적용
- 인바운드/아웃바운드 트래픽 제어

### 컨테이너 이미지 보안
- ECR 이미지 스캔
- 서명된 이미지만 배포
- 최소 권한 실행 (non-root)

## 로깅 및 모니터링

### CloudWatch Logs
```json
{
  "logConfiguration": {
    "logDriver": "awslogs",
    "options": {
      "awslogs-group": "/ecs/my-app",
      "awslogs-region": "us-east-1",
      "awslogs-stream-prefix": "ecs"
    }
  }
}
```

### 지원 로그 드라이버
- **awslogs**: CloudWatch Logs (권장)
- **splunk**: Splunk
- **awsfirelens**: FireLens (Fluent Bit/Fluentd)
- **json-file**: JSON 파일
- **syslog**: Syslog

### Container Insights
```bash
# Container Insights 활성화
aws ecs put-account-setting \
  --name "containerInsights" \
  --value "enabled"
```

- 컨테이너 수준 메트릭
- CPU, 메모리, 네트워크, 디스크
- 성능 모니터링 대시보드

### CloudWatch 메트릭
- **CPUUtilization**: CPU 사용률
- **MemoryUtilization**: 메모리 사용률
- **DesiredTaskCount**: 원하는 태스크 수
- **RunningTaskCount**: 실행 중인 태스크 수

## ECS CLI 및 자동화

### ECS CLI
```bash
# 클러스터 생성
ecs-cli up --cluster my-cluster --region us-east-1

# 서비스 배포
ecs-cli compose service up \
  --cluster my-cluster \
  --create-log-groups

# 서비스 스케일링
ecs-cli compose service scale 3 \
  --cluster my-cluster
```

### AWS Copilot
```bash
# 초기화
copilot init

# 환경 생성
copilot env init --name production

# 서비스 배포
copilot svc deploy --name api --env production
```

- 간소화된 ECS 배포
- 베스트 프랙티스 자동 적용
- CI/CD 파이프라인 생성

## 통합 서비스

### Amazon ECR
```
Code -> Build -> Push to ECR -> ECS Pull & Run
```
- 프라이빗 컨테이너 레지스트리
- 이미지 스캔
- 수명주기 정책

### AWS App Mesh
```
ECS Service A <-> App Mesh <-> ECS Service B
                    ->
              관측성, 트래픽 제어
```
- 서비스 메시
- mTLS 암호화
- 트래픽 라우팅
- 모니터링 및 추적

### AWS X-Ray
- 분산 추적
- 서비스 맵
- 성능 병목 지점 식별

### CodePipeline
```
CodeCommit -> CodeBuild -> CodeDeploy -> ECS
```
- CI/CD 파이프라인
- 자동 배포
- Blue/Green 배포

## 비용 최적화

### Fargate Spot
```json
{
  "capacityProviderStrategy": [{
    "capacityProvider": "FARGATE_SPOT",
    "weight": 4
  }, {
    "capacityProvider": "FARGATE",
    "weight": 1,
    "base": 1
  }]
}
```
- 최대 70% 할인
- 내결함성 워크로드에 적합
- 2분 중단 알림

### EC2 Spot 인스턴스
- 최대 90% 할인
- Capacity Provider로 관리
- 배치 작업, 상태 비저장 앱

### Savings Plans & Reserved Instances
- Fargate: Compute Savings Plans (최대 50% 할인)
- EC2: EC2 Savings Plans, Reserved Instances

### 리소스 최적화
```
1. 적절한 CPU/메모리 크기
2. Auto Scaling 활용
3. 미사용 리소스 정리
4. CloudWatch Logs 보관 기간 설정
```

## 베스트 프랙티스

### 설계
1. **Fargate 우선**: 관리 오버헤드 최소화
2. **마이크로서비스 아키텍처**: 서비스 분리
3. **12-Factor App**: 클라우드 네이티브 원칙
4. **상태 비저장**: 스토리지는 외부로

### 보안
1. **최소 권한 IAM**: Task Role 세분화
2. **Secrets Manager**: 민감 정보 관리
3. **프라이빗 서브넷**: 인터넷 노출 최소화
4. **이미지 스캔**: 취약점 자동 검사
5. **VPC 엔드포인트**: ECR, S3 프라이빗 액세스

### 성능
1. **적절한 리소스 할당**: CPU/메모리 최적화
2. **Target Tracking**: 자동 스케일링
3. **헬스 체크 구성**: 적절한 임계값
4. **CloudWatch Insights**: 성능 모니터링

### 가용성
1. **다중 AZ 배포**: 최소 2개 AZ
2. **헬스 체크**: 애플리케이션 상태 확인
3. **Circuit Breaker**: 배포 실패 자동 롤백
4. **Blue/Green 배포**: 무중단 배포

### 비용
1. **Fargate Spot**: 적절한 워크로드에 활용
2. **Right Sizing**: 리소스 사용률 모니터링
3. **수명주기 정책**: 오래된 이미지 삭제
4. **로그 보관**: CloudWatch Logs 만료 설정

## 일반적인 아키텍처 패턴

### 마이크로서비스
```
ALB
    ㄴ /api/users -> User Service (ECS)
    ㄴ /api/orders -> Order Service (ECS)
    ㄴ /api/products -> Product Service (ECS)
         ->
    RDS, DynamoDB, ElastiCache
```

### 배치 처리
```
EventBridge Schedule
    ->
ECS Task (Fargate)
    ->
S3 -> 처리 -> DynamoDB
```

### CI/CD 파이프라인
```
GitHub -> CodePipeline
           ->
       CodeBuild (도커 빌드)
           ->
       ECR (이미지 저장)
           ->
       CodeDeploy (Blue/Green)
           ->
       ECS Service
```

### 서비스 메시
```
       App Mesh
         ->
Frontend (ECS) <-> Backend (ECS) <-> Database Service (ECS)
                        ->
                   RDS Proxy -> RDS
```

## 문제 해결

### 태스크 시작 실패
```bash
# 태스크 이벤트 확인
aws ecs describe-tasks \
  --cluster my-cluster \
  --tasks task-id

# 일반적인 원인:
# - 충분한 CPU/메모리 없음
# - ECR 이미지 풀 권한 없음
# - ENI 할당 실패
# - 서브넷 IP 고갈
```

### 컨테이너 헬스 체크 실패
- 애플리케이션 시작 시간 확인
- 헬스 체크 경로 및 포트 확인
- 보안 그룹 규칙 검토

### 네트워크 연결 문제
- Security Group 규칙
- NACL 규칙
- 라우팅 테이블
- VPC 엔드포인트 구성

## 제한사항

- **Fargate 태스크 크기**: 최대 4 vCPU, 30 GB 메모리
- **태스크당 컨테이너**: 최대 10개
- **서비스당 로드 밸런서**: 5개
- **클러스터당 서비스**: 2,000개
- **계정당 클러스터**: 10,000개

## 관련 서비스
- **ECR**: 컨테이너 레지스트리
- **EKS**: Kubernetes 오케스트레이션
- **Fargate**: 서버리스 컨테이너
- **App Mesh**: 서비스 메시
- **CloudWatch**: 모니터링 및 로깅
- **X-Ray**: 분산 추적
- **Copilot**: 간소화된 배포
- **CodePipeline**: CI/CD
