# Amazon Route 53

## 개요
Amazon Route 53은 가용성과 확장성이 뛰어난 DNS (Domain Name System) 웹 서비스입니다. 도메인 등록, DNS 라우팅, 상태 확인 기능을 제공하여 최종 사용자를 인터넷 애플리케이션으로 안정적으로 라우팅합니다.

## 주요 기능

### 1. 도메인 등록 (Domain Registration)
- 도메인 이름 직접 등록 및 관리
- 200개 이상의 TLD(Top-Level Domain) 지원
  - .com, .net, .org
  - .co.kr, .jp, .uk (국가별)
  - .tech, .io, .dev (특수 목적)
- 자동 갱신 설정
- WHOIS 개인정보 보호

```bash
# AWS CLI로 도메인 가용성 확인
aws route53domains check-domain-availability \
  --domain-name example.com
```

### 2. DNS 라우팅
- **권한 있는 DNS 서비스**
- 전 세계 분산된 DNS 서버
- 100% 가용성 SLA
- 초당 수백만 개의 쿼리 처리
- 자동 확장

### 3. 상태 확인 (Health Checks)
- 엔드포인트 상태 모니터링
- 애플리케이션 가용성 추적
- CloudWatch 알람 통합
- 자동 장애 조치

## DNS 레코드 타입

### A 레코드
```
example.com  ->  192.0.2.1 (IPv4 주소)
```
- 도메인을 IPv4 주소로 매핑
- 가장 기본적인 레코드 타입

### AAAA 레코드
```
example.com  ->  2001:0db8::1 (IPv6 주소)
```
- 도메인을 IPv6 주소로 매핑

### CNAME 레코드
```
www.example.com  ->  example.com
blog.example.com ->  example.com
```
- 도메인을 다른 도메인으로 매핑
- Zone Apex(루트 도메인)에서는 사용 불가
- 추가 DNS 조회 필요

### Alias 레코드 (Route 53 특화)
```
example.com  ->  ELB/CloudFront/S3/API Gateway
```
- AWS 리소스에 직접 매핑
- Zone Apex에서 사용 가능
- 무료 (쿼리 요금 없음)
- 자동 IP 업데이트
- TTL 설정 불가 (AWS가 관리)

### MX 레코드
```
example.com  10  mail.example.com
```
- 이메일 서버 지정
- 우선순위 번호 포함

### TXT 레코드
```
example.com  "v=spf1 include:_spf.google.com ~all"
```
- 텍스트 정보 저장
- SPF, DKIM, 도메인 소유권 검증

### NS 레코드
```
example.com  ns-123.awsdns-12.com
```
- 네임 서버 지정
- 서브도메인 위임

### SOA 레코드
- Zone의 권한 정보
- Route 53이 자동 생성 및 관리

### SRV 레코드
```
_service._proto.example.com  10 60 5060 sipserver.example.com
```
- 특정 서비스 위치 지정
- VoIP, 인스턴트 메시징 등

### CAA 레코드
```
example.com  0 issue "letsencrypt.org"
```
- SSL/TLS 인증서 발급 권한 제어

## 라우팅 정책 (Routing Policies)

### 1. Simple Routing (단순 라우팅)
```
example.com -> 192.0.2.1
```
- 단일 리소스로 트래픽 라우팅
- 여러 IP 주소 지정 시 랜덤 선택
- 상태 확인 불가

### 2. Weighted Routing (가중치 기반 라우팅)
```
example.com
    ㄴ 70% -> Server A (192.0.2.1)
    ㄴ 20% -> Server B (192.0.2.2)
    ㄴ 10% -> Server C (192.0.2.3)
```
- 트래픽을 비율로 분산
- A/B 테스팅
- 블루-그린 배포
- 점진적 트래픽 이동

### 3. Latency-based Routing (지연 시간 기반)
```
사용자 위치에서 가장 낮은 지연 시간의 리전으로 라우팅

한국 사용자    -> ap-northeast-2
미국 사용자    -> us-east-1
유럽 사용자    -> eu-west-1
```
- 최적의 사용자 경험
- 자동으로 최저 지연 시간 리전 선택
- 리전별 리소스 필요

### 4. Failover Routing (장애 조치)
```
Primary (활성)
   -> (헬스 체크 실패 시)
Secondary (대기)
```
- 액티브-패시브 장애 조치
- 주 리소스 장애 시 자동 전환
- 재해 복구

### 5. Geolocation Routing (지리적 위치)
```
한국에서 접속     -> 한국 서버 (한국어 콘텐츠)
미국에서 접속     -> 미국 서버 (영어 콘텐츠)
기타 국가         -> 기본 서버
```
- 사용자 지리적 위치 기반 라우팅
- 국가, 대륙, 특정 주(미국) 단위
- 콘텐츠 현지화
- 라이선스 제한 준수

### 6. Geoproximity Routing (지리 근접)
```
바이어스 값으로 트래픽 영역 조정
  +50: 트래픽 더 끌어당김
  -50: 트래픽 밀어냄
```
- 리소스 위치와 바이어스 기반
- Traffic Flow 사용 필요
- 세밀한 트래픽 제어

### 7. Multi-Value Answer Routing (다중 값 응답)
```
example.com
    ㄴ 192.0.2.1 (healthy)
    ㄴ 192.0.2.2 (healthy)
    ㄴ 192.0.2.3 (unhealthy) <- 응답에서 제외
    ㄴ 192.0.2.4 (healthy)
```
- 여러 정상 리소스 반환 (최대 8개)
- 각 레코드에 상태 확인 연결
- 클라이언트 측 부하 분산

## 상태 확인 (Health Checks)

### 엔드포인트 상태 확인
```yaml
Type: HTTPS
Endpoint: www.example.com
Port: 443
Path: /health
Interval: 30초
Failure Threshold: 3
```

### 확인 타입
1. **엔드포인트 모니터링**
   - HTTP, HTTPS, TCP
   - 특정 문자열 매칭
   - 응답 시간 측정

2. **계산된 상태 확인**
   - 여러 상태 확인 결과 조합
   - AND, OR 로직
   - 복잡한 상태 모니터링

3. **CloudWatch 알람 기반**
   - CloudWatch 알람 상태 사용
   - 커스텀 메트릭 활용

### 모니터링 위치
- 전 세계 15개 이상 위치에서 확인
- 리전별 선택 가능
- 다수가 정상이어야 healthy

```bash
# 상태 확인 생성
aws route53 create-health-check \
  --caller-reference $(date +%s) \
  --health-check-config \
    IPAddress=192.0.2.1,Port=80,Type=HTTP,\
    ResourcePath=/health,RequestInterval=30,\
    FailureThreshold=3
```

## 트래픽 흐름 (Traffic Flow)

### 비주얼 에디터
- 드래그 앤 드롭으로 정책 생성
- 복잡한 라우팅 정책 시각화
- 버전 관리

### 트래픽 정책
```
예시: 글로벌 트래픽 관리
    ㄴ Geolocation (국가별 분기)
        ㄴ 한국 -> Weighted (서울 리전 로드밸런싱)
            ㄴ 80% -> Primary ELB
            ㄴ 20% -> Canary ELB
        ㄴ 미국 -> Failover
            ㄴ Primary: us-east-1 ELB
            ㄴ Secondary: us-west-2 ELB
        ㄴ Default -> Latency (최저 지연 시간)
```

## 프라이빗 호스팅 영역

### Private Hosted Zone
```
VPC 내부 전용 DNS
    ㄴ internal.example.com
    ㄴ db.internal.example.com  -> RDS 엔드포인트
    ㄴ cache.internal.example.com -> ElastiCache
    ㄴ api.internal.example.com -> Internal ALB
```

- VPC 내부에서만 확인 가능
- 여러 VPC와 연결 가능
- 하이브리드 클라우드 DNS

```bash
# Private Hosted Zone 생성
aws route53 create-hosted-zone \
  --name internal.example.com \
  --vpc VPCRegion=us-east-1,VPCId=vpc-xxxxx \
  --caller-reference $(date +%s) \
  --hosted-zone-config PrivateZone=true
```

## DNSSEC

### 보안 강화
- DNS 스푸핑 방지
- 데이터 무결성 보장
- 도메인 등록 시 DNSSEC 활성화
- KMS 키로 서명

```bash
# DNSSEC 활성화
aws route53 enable-hosted-zone-dnssec \
  --hosted-zone-id Z1234567890ABC
```

## 고급 기능

### Query Logging
- 모든 DNS 쿼리 로그
- CloudWatch Logs로 전송
- 보안 분석, 문제 해결
- 쿼리 패턴 분석

```json
{
  "version": "1.100000",
  "account_id": "123456789012",
  "region": "us-east-1",
  "vpc_id": "vpc-12345678",
  "query_timestamp": "2023-11-24T12:34:56Z",
  "query_name": "www.example.com.",
  "query_type": "A",
  "query_class": "IN",
  "rcode": "NOERROR",
  "answers": [
    {
      "Rdata": "192.0.2.1",
      "Type": "A",
      "Class": "IN"
    }
  ]
}
```

### Resolver
- VPC와 온프레미스 간 DNS 확인
- **Inbound Endpoint**: 온프레미스 → VPC
- **Outbound Endpoint**: VPC → 온프레미스
- 조건부 전달 규칙

```
온프레미스
   ↓ (Inbound Endpoint)
VPC DNS Resolver
   ↓ (Outbound Endpoint)
온프레미스 DNS 서버
```

### Traffic Mirror
- 실제 트래픽 미러링
- 프로덕션 환경 테스트
- A/B 테스트

### Domain Transfer Lock
- 도메인 무단 이전 방지
- 자동 갱신 설정
- Transfer Lock 활성화

## 통합 서비스

### CloudFront 통합
```
Route 53 (DNS) → CloudFront (CDN) → Origin (S3/ALB)
```
- Alias 레코드로 연결
- 쿼리 요금 무료
- 자동 IPv6 지원

### ELB 통합
```
example.com (Alias) → Application Load Balancer
```
- Zone Apex 지원
- 동적 IP 자동 추적
- 무료 쿼리

### S3 정적 웹사이트
```
www.example.com → S3 Website Endpoint
```
- 정적 웹사이트 호스팅
- 리디렉션 규칙

### API Gateway
```
api.example.com → API Gateway Custom Domain
```
- RESTful API 엔드포인트
- 커스텀 도메인 연결

## 모니터링 및 알림

### CloudWatch 메트릭
- **HealthCheckStatus**: 상태 확인 결과 (0 또는 1)
- **HealthCheckPercentageHealthy**: 정상 상태 비율
- **ConnectionTime**: 연결 시간
- **SSLHandshakeTime**: SSL 핸드셰이크 시간
- **TimeToFirstByte**: TTFB

### CloudWatch 알람
```bash
# 상태 확인 실패 알람
aws cloudwatch put-metric-alarm \
  --alarm-name route53-health-check-failed \
  --metric-name HealthCheckStatus \
  --namespace AWS/Route53 \
  --statistic Minimum \
  --period 60 \
  --threshold 1 \
  --comparison-operator LessThanThreshold \
  --evaluation-periods 2
```

### SNS 통합
- 상태 확인 실패 시 알림
- 이메일, SMS, Lambda 트리거

## 비용 구조

### 호스팅 영역
- 월 $0.50 per 호스팅 영역
- 처음 25개는 무료 (12개월 프리티어)

### 쿼리
- **Standard Query**: 100만 쿼리당 $0.40
- **Latency-based**: 100만 쿼리당 $0.60
- **Geo DNS**: 100만 쿼리당 $0.70
- **Alias 쿼리**: AWS 리소스는 무료

### 상태 확인
- **AWS 엔드포인트**: 월 $0.50
- **비AWS 엔드포인트**: 월 $0.75
- **CloudWatch 알람**: 월 $2.00

### 트래픽 정책
- 레코드당 월 $50

### 도메인 등록
- TLD에 따라 다름 (.com: $12/년)

## 베스트 프랙티스

### 설계
1. **Alias 레코드 사용**: AWS 리소스는 Alias로
2. **적절한 TTL 설정**: 균형 잡힌 TTL (300-3600초)
3. **다중 AZ 설계**: 여러 가용 영역에 리소스 배치
4. **상태 확인 구성**: 모든 엔드포인트에 상태 확인

### 보안
1. **DNSSEC 활성화**: DNS 스푸핑 방지
2. **Transfer Lock**: 도메인 이전 잠금
3. **IAM 정책**: 최소 권한 원칙
4. **Query Logging**: 의심스러운 활동 모니터링
5. **Private Hosted Zone**: 내부 리소스는 프라이빗

### 성능
1. **Latency-based Routing**: 글로벌 사용자
2. **CloudFront 통합**: 정적 콘텐츠 캐싱
3. **Geolocation**: 지역별 최적화
4. **Multi-Value Answer**: 클라이언트 측 부하 분산

### 가용성
1. **Failover Routing**: 자동 장애 조치
2. **다중 리전 배포**: 리전 장애 대비
3. **상태 확인 임계값**: 적절한 설정
4. **계산된 상태 확인**: 복잡한 조건

## 일반적인 아키텍처 패턴

### 글로벌 애플리케이션
```
Route 53 (Latency-based)
  ├── us-east-1 (미국 동부)
  │   └── ALB → ECS
  ├── eu-west-1 (유럽)
  │   └── ALB → ECS
  └── ap-northeast-2 (한국)
      └── ALB → ECS
```

### 블루-그린 배포
```
Route 53 (Weighted)
  ├── Blue Environment (100% → 0%)
  └── Green Environment (0% → 100%)
```

### 재해 복구
```
Route 53 (Failover)
  ├── Primary: Production Region
  │   └── Health Check (healthy)
  └── Secondary: DR Region
      └── Health Check (standby)
```

### 마이크로서비스
```
Route 53 (Private Hosted Zone)
  ├── auth.internal → Auth Service
  ├── user.internal → User Service
  ├── order.internal → Order Service
  └── payment.internal → Payment Service
```

## 문제 해결

### DNS 전파 확인
```bash
# Linux/Mac
dig example.com
nslookup example.com

# Windows
nslookup example.com

# 특정 네임서버 쿼리
dig @8.8.8.8 example.com
```

### 상태 확인 문제
- 방화벽/보안 그룹 확인
- Route 53 헬스 체커 IP 허용
- 엔드포인트 응답 시간 확인

### 레코드 업데이트 반영
- TTL 만료 대기
- DNS 캐시 플러시
- 여러 DNS 서버로 확인

## 제한사항

- **호스팅 영역**: 계정당 500개
- **레코드 세트**: 호스팅 영역당 10,000개
- **트래픽 정책**: 50개
- **상태 확인**: 200개 (증가 가능)
- **VPC 연결**: Private Hosted Zone당 300개

## 관련 서비스
- **CloudFront**: CDN 및 엣지 캐싱
- **ELB**: 로드 밸런서
- **API Gateway**: RESTful API
- **S3**: 정적 웹사이트 호스팅
- **CloudWatch**: 모니터링 및 알람
- **ACM**: SSL/TLS 인증서
- **VPC**: 프라이빗 DNS
- **Direct Connect**: 하이브리드 DNS
