# Amazon VPC (Virtual Private Cloud)

## 개요
Amazon VPC는 AWS 클라우드에서 논리적으로 격리된 가상 네트워크를 프로비저닝할 수 있게 해주는 서비스입니다. IP 주소 범위, 서브넷, 라우팅 테이블, 네트워크 게이트웨이를 완전히 제어할 수 있습니다.

## 핵심 개념

### VPC
- AWS 계정 전용 가상 네트워크
- 리전 수준 리소스
- CIDR 블록으로 IP 주소 범위 정의
- 여러 가용 영역에 걸쳐 확장

### CIDR 블록
```
10.0.0.0/16 = 65,536개 IP 주소
    ㄴ 10.0.0.0 ~ 10.0.255.255
    ㄴ /16: 네트워크 프리픽스 (처음 16비트 고정)
    ㄴ RFC 1918 사설 IP 범위 권장
        - 10.0.0.0/8
        - 172.16.0.0/12
        - 192.168.0.0/16
```

### 서브넷 (Subnet)
- VPC 내의 IP 주소 범위
- 단일 가용 영역에 존재
- **Public Subnet**: 인터넷 게이트웨이로 라우팅
- **Private Subnet**: 외부 인터넷 직접 액세스 불가

```
VPC: 10.0.0.0/16
    ㄴ Public Subnet A: 10.0.1.0/24 (AZ-A)
    ㄴ Public Subnet B: 10.0.2.0/24 (AZ-B)
    ㄴ Private Subnet A: 10.0.11.0/24 (AZ-A)
    ㄴ Private Subnet B: 10.0.12.0/24 (AZ-B)
```

## 주요 구성요소

### 1. 인터넷 게이트웨이 (Internet Gateway, IGW)
- VPC와 인터넷 간 통신 허용
- 고가용성, 확장 가능
- VPC당 하나만 연결 가능
- Public 서브넷 리소스의 인터넷 액세스 제공

```bash
# IGW 생성 및 VPC 연결
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway \
  --internet-gateway-id igw-xxxxx \
  --vpc-id vpc-xxxxx
```

### 2. NAT Gateway
- Private 서브넷의 인터넷 아웃바운드 연결
- Public 서브넷에 배치
- Elastic IP 필요
- 가용 영역별로 중복 구성 권장

```
Private Instance -> NAT Gateway (Public Subnet) -> IGW -> Internet
```

### 3. NAT Instance
- EC2 인스턴스로 NAT 기능 구현
- 비용 절감 가능하지만 관리 필요
- NAT Gateway 사용 권장

### 4. 라우팅 테이블 (Route Table)
```
목적지         대상
10.0.0.0/16   local (VPC 내부)
0.0.0.0/0     igw-xxxxx (인터넷)
```

- 네트워크 트래픽 방향 결정
- 서브넷과 연결
- 메인 라우팅 테이블: VPC 기본 테이블

### 5. 보안 그룹 (Security Group)
- **인스턴스 수준** 방화벽
- **상태 저장형** (Stateful): 응답 트래픽 자동 허용
- 허용 규칙만 지정 (거부 규칙 없음)
- 기본적으로 모든 아웃바운드 허용, 인바운드 차단

```yaml
인바운드 규칙:
  - Type: SSH, Protocol: TCP, Port: 22, Source: 203.0.113.0/24
  - Type: HTTP, Protocol: TCP, Port: 80, Source: 0.0.0.0/0
  - Type: HTTPS, Protocol: TCP, Port: 443, Source: 0.0.0.0/0

아웃바운드 규칙:
  - Type: All traffic, Protocol: All, Port: All, Destination: 0.0.0.0/0
```

### 6. 네트워크 ACL (NACL)
- **서브넷 수준** 방화벽
- **상태 비저장형** (Stateless): 응답 트래픽도 명시적 규칙 필요
- 허용 및 거부 규칙 모두 지정 가능
- 규칙 번호 순서로 평가 (낮은 번호 우선)

```yaml
인바운드 규칙:
  100  HTTP   TCP  80    0.0.0.0/0  ALLOW
  200  HTTPS  TCP  443   0.0.0.0/0  ALLOW
  300  SSH    TCP  22    10.0.0.0/16 ALLOW
  *    ALL    ALL  ALL   0.0.0.0/0  DENY

아웃바운드 규칙:
  100  ALL    ALL  ALL   0.0.0.0/0  ALLOW
```

### 보안 그룹 vs NACL

| 특성 | 보안 그룹 | NACL |
|------|-----------|------|
| 작동 수준 | 인스턴스 | 서브넷 |
| 상태 | Stateful | Stateless |
| 규칙 타입 | 허용만 | 허용 & 거부 |
| 규칙 평가 | 모든 규칙 | 번호 순서 |
| 적용 | 명시적 연결 | 서브넷 자동 적용 |

## 고급 네트워킹

### VPC 피어링 (VPC Peering)
```
VPC A (10.0.0.0/16) <-> VPC B (172.16.0.0/16)
```

- 두 VPC 간 프라이빗 연결
- 동일/다른 리전, 동일/다른 계정 가능
- **전이적 피어링 불가**: A-B, B-C 연결 시 A-C 직접 통신 불가
- CIDR 블록 중복 불가

### Transit Gateway
```
        Transit Gateway
       /    |    |    \
    VPC1  VPC2  VPC3  VPN/DX
```

- 중앙 허브로 VPC, VPN, Direct Connect 연결
- 수천 개의 VPC 연결 가능
- 전이적 라우팅 지원
- 리전 간 피어링 가능

### VPC 엔드포인트 (VPC Endpoint)
- AWS 서비스에 프라이빗하게 연결
- 인터넷 게이트웨이, NAT 없이 접근
- 트래픽이 인터넷에 노출되지 않음

#### Interface Endpoint (PrivateLink)
- ENI로 구현
- 대부분의 AWS 서비스 지원
- 시간당 요금 + 데이터 처리 요금

#### Gateway Endpoint
- 라우팅 테이블 항목으로 구현
- S3, DynamoDB만 지원
- 추가 요금 없음

```bash
# S3 Gateway Endpoint 생성
aws ec2 create-vpc-endpoint \
  --vpc-id vpc-xxxxx \
  --service-name com.amazonaws.us-east-1.s3 \
  --route-table-ids rtb-xxxxx
```

### VPN 연결

#### Site-to-Site VPN
```
온프레미스 데이터센터 <-> Virtual Private Gateway <-> VPC
```

- IPsec VPN 터널
- 최대 1.25 Gbps 처리량
- 고가용성: 2개 터널 (다중 AZ)

#### Client VPN
- 개별 사용자의 VPC 연결
- OpenVPN 기반
- Active Directory 통합 가능

### AWS Direct Connect
```
온프레미스 <-> Direct Connect Location <-> AWS
```

- 전용 네트워크 연결
- 1Gbps, 10Gbps, 100Gbps
- 일관된 네트워크 성능
- 낮은 지연 시간
- 데이터 전송 비용 절감

## IP 주소 지정

### 프라이빗 IP
- VPC CIDR 범위 내에서 할당
- 인스턴스 생명주기 동안 유지
- 서브넷 CIDR 블록 내에서 자동 할당

### 퍼블릭 IP
- 인터넷에서 접근 가능한 IP
- 인스턴스 중지/시작 시 변경됨
- Auto-assign Public IP 설정 가능

### Elastic IP (EIP)
- 고정 퍼블릭 IPv4 주소
- 계정에 할당되며 재사용 가능
- 다른 인스턴스로 즉시 재매핑 가능
- 사용하지 않으면 요금 부과

```bash
# EIP 할당 및 연결
aws ec2 allocate-address --domain vpc
aws ec2 associate-address \
  --instance-id i-xxxxx \
  --allocation-id eipalloc-xxxxx
```

### IPv6
- 모든 IPv6 주소는 퍼블릭
- VPC에 IPv6 CIDR 블록 추가 가능
- 듀얼 스택 (IPv4 + IPv6) 지원

## 네트워크 최적화

### Enhanced Networking
- **Single Root I/O Virtualization (SR-IOV)**
- 높은 PPS (Packet Per Second)
- 낮은 지연 시간
- 낮은 지터
- 대부분의 최신 인스턴스 타입에서 지원

### Placement Groups

#### Cluster
- 단일 AZ 내 인스턴스 밀집 배치
- 낮은 네트워크 지연 시간
- 높은 네트워크 처리량 (10Gbps+)

#### Spread
- 서로 다른 하드웨어에 인스턴스 분산
- AZ당 최대 7개 인스턴스
- 장애 격리

#### Partition
- 논리적 파티션으로 인스턴스 그룹화
- HDFS, HBase, Cassandra 등에 적합
- AZ당 최대 7개 파티션

### Elastic Network Interface (ENI)
- VPC의 가상 네트워크 카드
- 여러 ENI를 인스턴스에 연결 가능
- 프라이빗 IP, EIP, MAC 주소 포함
- 보안 그룹 연결

## 모니터링 및 로깅

### VPC Flow Logs
```
2 123456789010 eni-xxxxx 172.31.16.21 172.31.16.23 20641 22 6 20 4249 1418530010 1418530070 ACCEPT OK
```

- IP 트래픽 정보 캡처
- VPC, 서브넷, ENI 수준에서 활성화
- CloudWatch Logs 또는 S3에 저장
- 보안 분석, 문제 해결에 활용

### CloudWatch 메트릭
- VPN 터널 상태
- NAT Gateway 연결 수
- Transit Gateway 처리량

### Traffic Mirroring
- ENI의 네트워크 트래픽 복사
- 보안 분석, 모니터링
- IDS/IPS에 전송

## 보안

### 네트워크 세분화
```
VPC
    ㄴ DMZ Subnet (Public)
        ㄴ Load Balancer, Bastion Host
    ㄴ Application Subnet (Private)
        ㄴ App Servers
    ㄴ Database Subnet (Private)
        ㄴ RDS, ElastiCache
```

### Bastion Host (점프 박스)
- Public 서브넷에 배치
- Private 리소스 SSH 접근 게이트웨이
- 강화된 보안 설정
- Systems Manager Session Manager 사용 권장

### Network Firewall
- 관리형 네트워크 방화벽
- 침입 방지 시스템 (IPS)
- 도메인 필터링
- Stateful 규칙 지원

### AWS WAF 통합
- 웹 애플리케이션 방화벽
- ALB, CloudFront, API Gateway 앞단
- SQL 인젝션, XSS 방어

## 고가용성 아키텍처

### 다중 AZ 배포
```yaml
리전: us-east-1
    ㄴ AZ-A (us-east-1a)
        ㄴ Public Subnet: 10.0.1.0/24
            ㄴ NAT Gateway A
            ㄴ Load Balancer
        ㄴ Private Subnet: 10.0.11.0/24
            ㄴ App Servers (Auto Scaling)
    ㄴ AZ-B (us-east-1b)
        ㄴ Public Subnet: 10.0.2.0/24
            ㄴ NAT Gateway B
            ㄴ Load Balancer
        ㄴ Private Subnet: 10.0.12.0/24
            ㄴ App Servers (Auto Scaling)
```

### Load Balancer 통합
- **ALB**: HTTP/HTTPS 트래픽
- **NLB**: TCP/UDP 트래픽, 고성능
- **GLB**: 타사 어플라이언스 앞단
- 여러 AZ에 자동 분산

## 비용 최적화

### VPC 관련 비용
- **NAT Gateway**: 시간당 요금 + 데이터 처리 요금
- **VPC 엔드포인트**: Interface Endpoint만 요금 (Gateway는 무료)
- **VPN 연결**: 시간당 요금
- **데이터 전송**: 리전 간, 인터넷으로 나가는 트래픽
- **Elastic IP**: 사용하지 않으면 요금

### 절감 전략
1. **NAT Gateway 최적화**: 가용 영역당 하나만 사용 (비HA)
2. **Gateway Endpoint 사용**: S3/DynamoDB는 무료
3. **리전 내 데이터 전송**: AZ 간 트래픽 최소화
4. **EIP 관리**: 미사용 EIP 해제
5. **VPC Peering vs Transit Gateway**: 소규모는 피어링

## 베스트 프랙티스

### 설계
1. **적절한 CIDR 크기**: 미래 확장 고려 (/16 권장)
2. **다중 AZ 활용**: 고가용성 확보
3. **Public/Private 서브넷 분리**: 보안 계층화
4. **서브넷별 CIDR 계획**: 충분한 IP 주소 확보

### 보안
1. **최소 권한 원칙**: 보안 그룹, NACL 규칙
2. **VPC Flow Logs 활성화**: 네트워크 감사
3. **프라이빗 서브넷 활용**: 데이터베이스, 앱 서버
4. **VPC 엔드포인트 사용**: AWS 서비스 프라이빗 액세스
5. **Network ACL 추가 방어**: 계층적 보안

### 운영
1. **태그 전략**: 리소스 관리 및 비용 추적
2. **명명 규칙**: 일관된 이름 체계
3. **문서화**: 네트워크 다이어그램 유지
4. **CloudWatch 알람**: 이상 트래픽 감지
5. **정기적인 검토**: 미사용 리소스 정리

## 제한사항

- **VPC per Region**: 5개 (증가 가능)
- **Subnets per VPC**: 200개
- **Security Groups per VPC**: 2,500개
- **Rules per Security Group**: 60개 (인바운드/아웃바운드 각각)
- **VPC Peering Connections**: 125개
- **Route Table Entries**: 50개 (증가 가능)

## 일반적인 아키텍처 패턴

### 3-Tier 아키텍처
```
Internet
   ->
Internet Gateway
   ->
Public Subnet (Web Tier)
    ㄴ ALB
    ㄴ NAT Gateway
   ->
Private Subnet (App Tier)
    ㄴ EC2 Instances (Auto Scaling)
   ->
Private Subnet (DB Tier)
    ㄴ RDS Multi-AZ
```

### Hybrid Cloud
```
온프레미스
   ->
Direct Connect / VPN
   ->
Virtual Private Gateway
   ->
VPC (Transit Gateway)
    ㄴ Production VPC
    ㄴ Development VPC
    ㄴ Shared Services VPC
```

## 관련 서비스
- **EC2**: 가상 서버
- **ELB**: 로드 밸런싱
- **Route 53**: DNS 서비스
- **CloudFront**: CDN
- **Direct Connect**: 전용 네트워크 연결
- **Transit Gateway**: 중앙 네트워크 허브
- **Network Firewall**: 관리형 방화벽
- **PrivateLink**: 서비스 프라이빗 연결
