# Amazon EKS (Elastic Kubernetes Service)

## 개요
Amazon EKS는 AWS에서 Kubernetes를 쉽게 실행할 수 있게 해주는 완전관리형 Kubernetes 서비스입니다. Kubernetes 컨트롤 플레인의 설치, 운영 및 유지 관리를 자동화하여, 확장 가능하고 고가용성을 가진 Kubernetes 클러스터를 제공합니다.

## 핵심 개념

### Kubernetes 기본 요소
```
클러스터 (Cluster)
    ㄴ 컨트롤 플레인 (AWS 관리)
        ㄴ API Server
        ㄴ etcd (상태 저장소)
        ㄴ Scheduler
        ㄴ Controller Manager
    ㄴ 데이터 플레인 (사용자 관리)
        ㄴ 워커 노드 (EC2 또는 Fargate)
        ㄴ Pod (컨테이너 그룹)
```

### EKS 클러스터
- 관리형 Kubernetes 컨트롤 플레인
- 다중 가용 영역에 자동 복제
- 자동 업그레이드 및 패치
- 99.95% SLA

### 노드 그룹
- EC2 인스턴스 집합
- Auto Scaling Group으로 관리
- 관리형 또는 자체 관리형

### Fargate 프로필
- 서버리스 컴퓨팅
- Pod별 격리
- 노드 관리 불필요

## 아키텍처

```
              EKS 컨트롤 플레인 (AWS 관리)
                      ->
    -------------------------------
    ->                ->                ->
  AZ-A              AZ-B              AZ-C
    ->                ->                ->
Worker Nodes      Worker Nodes      Worker Nodes
    ㄴ Pods           ㄴ Pods          ㄴ Pods
```

## 노드 타입

### 관리형 노드 그룹 (Managed Node Groups)
```bash
# 노드 그룹 생성
eksctl create nodegroup \
  --cluster my-cluster \
  --name my-nodegroup \
  --node-type t3.medium \
  --nodes 3 \
  --nodes-min 1 \
  --nodes-max 5
```

**특징:**
- AWS가 라이프사이클 관리
- 자동 업데이트
- Auto Scaling 지원
- EC2 Spot 인스턴스 지원

**장점:**
- 간편한 관리
- 자동 업그레이드
- CloudFormation 통합

### 자체 관리형 노드 (Self-Managed Nodes)
```bash
# Auto Scaling Group으로 직접 관리
# 더 많은 커스터마이징 가능
```

**특징:**
- 완전한 제어
- 커스텀 AMI 사용
- 고급 네트워킹 구성

### Fargate
```yaml
# Fargate 프로필
apiVersion: v1
kind: Namespace
metadata:
  name: fargate-namespace
---
# 이 네임스페이스의 모든 Pod는 Fargate에서 실행
```

**특징:**
- 서버리스
- Pod별 격리
- 자동 스케일링
- vCPU/메모리만 지정

**제한사항:**
- DaemonSet 미지원
- 특권 컨테이너 미지원
- HostPath 볼륨 미지원

## 네트워킹

### VPC CNI Plugin
```
AWS VPC 네이티브 네트워킹
    ㄴ 각 Pod에 VPC IP 주소 할당
    ㄴ Security Group for Pods
    ㄴ 높은 성능
    ㄴ 서브넷 IP 고갈 주의
```

### 네트워크 구성
```yaml
VPC: 10.0.0.0/16
    ㄴ Public Subnets
        ㄴ 10.0.1.0/24 (AZ-A) - Load Balancer
        ㄴ 10.0.2.0/24 (AZ-B) - Load Balancer
    ㄴ Private Subnets
        ㄴ 10.0.11.0/24 (AZ-A) - Worker Nodes
        ㄴ 10.0.12.0/24 (AZ-B) - Worker Nodes
```

### 서비스 타입

#### ClusterIP (기본)
```yaml
apiVersion: v1
kind: Service
metadata:
  name: my-service
spec:
  type: ClusterIP
  selector:
    app: my-app
  ports:
  - port: 80
    targetPort: 8080
```
- 클러스터 내부에서만 접근
- 가장 기본적인 서비스

#### NodePort
```yaml
spec:
  type: NodePort
  ports:
  - port: 80
    targetPort: 8080
    nodePort: 30000  # 30000-32767
```
- 각 노드의 특정 포트로 노출
- 외부 접근 가능 (비권장)

#### LoadBalancer
```yaml
spec:
  type: LoadBalancer
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-type: "nlb"
  ports:
  - port: 80
    targetPort: 8080
```
- AWS Load Balancer 자동 생성
- Classic LB (기본) 또는 NLB

### AWS Load Balancer Controller
```bash
# 설치
helm repo add eks https://aws.github.io/eks-charts
helm install aws-load-balancer-controller \
  eks/aws-load-balancer-controller \
  -n kube-system
```

#### Ingress (ALB)
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: my-ingress
  annotations:
    kubernetes.io/ingress.class: alb
    alb.ingress.kubernetes.io/scheme: internet-facing
    alb.ingress.kubernetes.io/target-type: ip
spec:
  rules:
  - host: example.com
    http:
      paths:
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-service
            port:
              number: 80
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

**특징:**
- Application Load Balancer 프로비저닝
- 경로 기반 라우팅
- 호스트 기반 라우팅
- SSL/TLS 종료

## 스토리지

### EBS CSI Driver
```bash
# EBS CSI Driver 설치
kubectl apply -k "github.com/kubernetes-sigs/aws-ebs-csi-driver/deploy/kubernetes/overlays/stable/?ref=release-1.25"
```

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: ebs-claim
spec:
  accessModes:
  - ReadWriteOnce
  storageClassName: gp3
  resources:
    requests:
      storage: 10Gi
```

**특징:**
- 블록 스토리지
- 단일 Pod 연결 (ReadWriteOnce)
- 높은 성능

### EFS CSI Driver
```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: efs-claim
spec:
  accessModes:
  - ReadWriteMany
  storageClassName: efs-sc
  resources:
    requests:
      storage: 5Gi
```

**특징:**
- 공유 파일 시스템
- 다중 Pod 접근 (ReadWriteMany)
- 자동 확장

### FSx for Lustre
- 고성능 파일 시스템
- HPC, ML 워크로드
- S3와 통합

## 보안

### IAM Roles for Service Accounts (IRSA)
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: my-service-account
  annotations:
    eks.amazonaws.com/role-arn: arn:aws:iam::123456789012:role/my-role
---
apiVersion: v1
kind: Pod
metadata:
  name: my-pod
spec:
  serviceAccountName: my-service-account
  containers:
  - name: app
    image: my-app:latest
```

**동작 방식:**
```
Pod -> Service Account -> OIDC Provider -> IAM Role -> AWS 서비스
```

**장점:**
- Pod 단위 세밀한 권한 제어
- 노드 IAM 역할 불필요
- 최소 권한 원칙

### Pod Security Standards
```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: restricted-namespace
  labels:
    pod-security.kubernetes.io/enforce: restricted
    pod-security.kubernetes.io/audit: restricted
    pod-security.kubernetes.io/warn: restricted
```

**레벨:**
- **Privileged**: 제한 없음
- **Baseline**: 최소 제한
- **Restricted**: 강력한 제한 (프로덕션 권장)

### Security Groups for Pods
```yaml
apiVersion: vpcresources.k8s.aws/v1beta1
kind: SecurityGroupPolicy
metadata:
  name: my-sg-policy
spec:
  podSelector:
    matchLabels:
      app: database
  securityGroups:
    groupIds:
    - sg-12345678
```

- Pod 레벨 Security Group
- 세밀한 네트워크 제어
- 규정 준수

### Secrets Management

#### AWS Secrets Manager
```yaml
apiVersion: v1
kind: SecretProviderClass
metadata:
  name: aws-secrets
spec:
  provider: aws
  parameters:
    objects: |
      - objectName: "db-password"
        objectType: "secretsmanager"
```

#### External Secrets Operator
```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: example
spec:
  secretStoreRef:
    name: aws-secretsmanager
  target:
    name: db-credentials
  data:
  - secretKey: password
    remoteRef:
      key: prod/db/password
```

### 네트워크 정책
```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow
spec:
  podSelector:
    matchLabels:
      app: api
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

## 오토 스케일링

### Horizontal Pod Autoscaler (HPA)
```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: my-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 50
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Vertical Pod Autoscaler (VPA)
```yaml
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: my-app-vpa
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: my-app
  updatePolicy:
    updateMode: "Auto"
```

### Cluster Autoscaler
```bash
# Cluster Autoscaler 배포
kubectl apply -f \
  https://raw.githubusercontent.com/kubernetes/autoscaler/master/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-autodiscover.yaml
```

**동작:**
- Pod가 스케줄 불가 시 노드 추가
- 노드 사용률 낮으면 노드 제거
- Auto Scaling Group 연동

### Karpenter (권장)
```bash
# Karpenter 설치
helm upgrade --install karpenter oci://public.ecr.aws/karpenter/karpenter \
  --version v0.32.0 \
  --namespace karpenter \
  --create-namespace
```

```yaml
apiVersion: karpenter.sh/v1alpha5
kind: Provisioner
metadata:
  name: default
spec:
  requirements:
  - key: karpenter.sh/capacity-type
    operator: In
    values: ["spot", "on-demand"]
  - key: node.kubernetes.io/instance-type
    operator: In
    values: ["t3.medium", "t3.large", "t3.xlarge"]
  limits:
    resources:
      cpu: 1000
      memory: 1000Gi
  providerRef:
    name: default
```

**장점:**
- 빠른 스케일링 (초 단위)
- 비용 최적화
- 다양한 인스턴스 타입 자동 선택
- Spot 인스턴스 통합

## 모니터링 및 로깅

### CloudWatch Container Insights
```bash
# Container Insights 활성화
aws eks update-cluster-config \
  --name my-cluster \
  --logging '{"clusterLogging":[{"types":["api","audit","authenticator","controllerManager","scheduler"],"enabled":true}]}'
```

**메트릭:**
- 클러스터 수준: CPU, 메모리, 네트워크
- 노드 수준: 리소스 사용률
- Pod/컨테이너 수준: 성능 메트릭
- 서비스 수준: 요청 수, 지연 시간

### Fluent Bit
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: fluent-bit-config
  namespace: logging
data:
  fluent-bit.conf: |
    [OUTPUT]
        Name cloudwatch_logs
        Match *
        region us-east-1
        log_group_name /aws/eks/cluster
        auto_create_group true
```

### Prometheus & Grafana
```bash
# Prometheus 설치
helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace
```

**기능:**
- 메트릭 수집 및 저장
- 알림 규칙
- 대시보드 시각화

### AWS Distro for OpenTelemetry (ADOT)
```yaml
apiVersion: opentelemetry.io/v1alpha1
kind: OpenTelemetryCollector
metadata:
  name: adot-collector
spec:
  mode: deployment
  config: |
    receivers:
      otlp:
        protocols:
          grpc:
          http:
    exporters:
      awsxray:
      awsemf:
    service:
      pipelines:
        traces:
          receivers: [otlp]
          exporters: [awsxray]
        metrics:
          receivers: [otlp]
          exporters: [awsemf]
```

## CI/CD

### GitOps with Flux/ArgoCD

#### ArgoCD
```bash
# ArgoCD 설치
kubectl create namespace argocd
kubectl apply -n argocd -f \
  https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/org/repo
    targetRevision: HEAD
    path: k8s/manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: production
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### AWS CodePipeline
```
GitHub -> CodeBuild -> ECR -> Update K8s Manifests -> EKS
```

### Helm Charts
```bash
# Helm으로 애플리케이션 배포
helm install my-app ./my-chart \
  --namespace production \
  --values production-values.yaml
```

## 비용 최적화

### Spot 인스턴스
```yaml
apiVersion: eksctl.io/v1alpha5
kind: ClusterConfig
metadata:
  name: my-cluster
nodeGroups:
- name: spot-group
  instancesDistribution:
    instanceTypes: ["t3.medium", "t3.large"]
    onDemandBaseCapacity: 0
    onDemandPercentageAboveBaseCapacity: 0
    spotInstancePools: 4
```

**전략:**
- 온디맨드 + Spot 혼합
- 다양한 인스턴스 타입 풀
- 상태 비저장 워크로드에 적합

### Compute Savings Plans
- 최대 72% 할인
- 1년 또는 3년 약정
- EC2 및 Fargate 모두 적용

### Right Sizing
```bash
# VPA 권장 사항 확인
kubectl describe vpa my-app-vpa
```

### 비용 모니터링
```bash
# kubecost 설치
kubectl create namespace kubecost
helm install kubecost kubecost/cost-analyzer \
  --namespace kubecost
```

## 업그레이드

### 컨트롤 플레인 업그레이드
```bash
# EKS 버전 업그레이드
aws eks update-cluster-version \
  --name my-cluster \
  --kubernetes-version 1.28
```

### 노드 그룹 업그레이드
```bash
# 관리형 노드 그룹 업데이트
eksctl upgrade nodegroup \
  --name my-nodegroup \
  --cluster my-cluster \
  --kubernetes-version 1.28
```

**업그레이드 순서:**
1. 컨트롤 플레인
2. 노드 그룹
3. Add-ons (VPC CNI, CoreDNS, kube-proxy)
4. 워크로드 테스트

## 베스트 프랙티스

### 보안
1. **IRSA 사용**: Pod별 IAM 역할
2. **Private 엔드포인트**: API 서버 비공개
3. **Network Policy**: Pod 간 통신 제어
4. **Pod Security Standards**: Restricted 모드
5. **Secrets 암호화**: Secrets Manager/KMS
6. **이미지 스캔**: ECR 스캔 활성화
7. **RBAC**: 역할 기반 액세스 제어

### 고가용성
1. **다중 AZ**: 최소 3개 AZ
2. **PodDisruptionBudget**: 최소 가용 Pod 수 보장
3. **Topology Spread**: Pod를 여러 노드/AZ에 분산
4. **Health Checks**: Liveness/Readiness Probe

### 성능
1. **Right Sizing**: 적절한 리소스 요청/제한
2. **HPA/VPA**: 자동 스케일링
3. **Local SSD**: I/O 집약적 워크로드
4. **CNI Prefix Delegation**: IP 고갈 방지

### 비용
1. **Spot 인스턴스**: 적절한 워크로드에 활용
2. **Karpenter**: 지능형 노드 프로비저닝
3. **Fargate**: 간헐적 워크로드
4. **리소스 쿼터**: 네임스페이스별 제한

### 운영
1. **GitOps**: 인프라를 코드로 관리
2. **모니터링**: Prometheus, CloudWatch
3. **로깅**: 중앙화된 로그 수집
4. **백업**: Velero로 리소스 백업
5. **정기 업그레이드**: 지원되는 Kubernetes 버전 유지

## 일반적인 아키텍처

### 마이크로서비스
```
ALB Ingress
    ->
-------------------
   EKS Cluster
-------------------
 Frontend Service
 Auth Service
 API Service
 Payment Service
-------------------
    ->
RDS, ElastiCache, DynamoDB
```

### 배치 처리
```
EventBridge -> Lambda -> Kubernetes Job (EKS)
                           ->
                       S3, DynamoDB
```

### ML 워크로드
```
SageMaker / EKS Kubeflow
    ->
GPU 인스턴스 (p3, g4dn)
    ->
S3 (데이터), ECR (모델)
```

## 문제 해결

### Pod가 시작되지 않음
```bash
# Pod 상태 확인
kubectl describe pod <pod-name>

# 로그 확인
kubectl logs <pod-name>

# 이벤트 확인
kubectl get events --sort-by='.lastTimestamp'
```

**일반적인 원인:**
- 이미지 풀 실패 (ECR 권한)
- 리소스 부족
- PVC 바인딩 실패
- ConfigMap/Secret 없음

### 네트워크 연결 문제
```bash
# DNS 테스트
kubectl run -it --rm debug --image=busybox --restart=Never -- nslookup kubernetes.default

# Security Group 확인
# VPC CNI 로그 확인
kubectl logs -n kube-system -l k8s-app=aws-node
```

## 제한사항

- **클러스터당 노드**: 최대 5,000개
- **클러스터당 Pod**: 노드 타입에 따라 다름
- **Fargate Pod 크기**: 최대 4 vCPU, 30 GB
- **Load Balancer**: 클러스터당 수백 개

## 관련 서비스
- **ECR**: 컨테이너 레지스트리
- **ECS**: 대안 컨테이너 오케스트레이션
- **Fargate**: 서버리스 컴퓨팅
- **App Mesh**: 서비스 메시
- **CloudWatch**: 모니터링
- **X-Ray**: 분산 추적
- **CodePipeline**: CI/CD
- **Systems Manager**: 노드 관리
