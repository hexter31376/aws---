# Amazon Aurora

## 개요
Amazon Aurora는 클라우드를 위해 구축된 MySQL 및 PostgreSQL 호환 관계형 데이터베이스로, 상용 데이터베이스의 성능과 가용성에 오픈 소스 데이터베이스의 간편성과 비용 효율성을 결합한 서비스입니다.

## 주요 특징

### 고성능
```
MySQL 대비 최대 5배 빠른 성능
PostgreSQL 대비 최대 3배 빠른 성능
```

**성능 최적화:**
- SSD 기반 스토리지
- 분산 스토리지 아키텍처
- 로그 구조화 스토리지
- 백그라운드 스토리지 자동 복구

### 고가용성 및 내구성
```
3개 가용 영역에 6개 데이터 복사본
  AZ-A: 복사본 1, 2
  AZ-B: 복사본 3, 4
  AZ-C: 복사본 5, 6

쓰기: 6개 중 4개 확인
읽기: 6개 중 3개 확인
```

**내구성:**
- 99.999999999% (11 9's)
- 자동 백그라운드 복구
- 10GB 청크 단위 복제

### 자동 스토리지 확장
```
10GB → 128TB (자동 확장)
  - 10GB씩 증가
  - 다운타임 없음
  - 사용한 만큼만 과금
```

## Aurora 아키텍처

### 분리된 컴퓨팅 및 스토리지
```
컴퓨팅 계층 (DB 인스턴스)
    ㄴ Primary Instance (읽기/쓰기)
    ㄴ Read Replicas (읽기 전용)
        ->
스토리지 계층 (공유 분산 스토리지)
    ㄴ 3개 AZ
    ㄴ 6개 복사본
```

### 클러스터 구조
```yaml
Aurora 클러스터:
    클러스터 엔드포인트: (쓰기)
        - Primary Instance
  
Reader 엔드포인트: (읽기, 로드밸런싱)
    - Read Replica 1
    - Read Replica 2
    - Read Replica 3 (최대 15개)
  
    커스텀 엔드포인트:
        - 특정 인스턴스 그룹
```

## Aurora 버전

### Aurora MySQL
```
호환 버전:
    - MySQL 5.7
    - MySQL 8.0

특징:
    - MySQL 5배 성능
    - Binary log 복제
    - InnoDB 엔진만 지원
```

### Aurora PostgreSQL
```
호환 버전:
    - PostgreSQL 11, 12, 13, 14, 15, 16

특징:
    - PostgreSQL 3배 성능
    - 논리적 복제
    - 확장 기능 지원
```

## 엔드포인트

### 클러스터 엔드포인트 (Cluster Endpoint)
```
mydb-cluster.cluster-xxxxx.region.rds.amazonaws.com
```
- Primary 인스턴스 연결
- 읽기 및 쓰기 작업
- 장애 조치 시 자동 업데이트

### Reader 엔드포인트 (Reader Endpoint)
```
mydb-cluster.cluster-ro-xxxxx.region.rds.amazonaws.com
```
- Read Replica로 로드 밸런싱
- 읽기 전용 작업
- 연결 수 분산

### 인스턴스 엔드포인트
```
mydb-instance-1.xxxxx.region.rds.amazonaws.com
```
- 특정 인스턴스 직접 연결
- 진단 및 조정

### 커스텀 엔드포인트
```yaml
# 특정 용도별 그룹
Analytics Endpoint:
    - large-replica-1 (db.r5.4xlarge)
    - large-replica-2 (db.r5.4xlarge)

Report Endpoint:
    - medium-replica-1 (db.r5.xlarge)
    - medium-replica-2 (db.r5.xlarge)
```

## 고급 기능

### Aurora Serverless v2
```
자동 스케일링:
    최소: 0.5 ACU (Aurora Capacity Units)
    최대: 128 ACU
    증분: 0.5 ACU

특징:
    - 초 단위 확장
    - 사용한 만큼만 과금
    - 프로비저닝 불필요
    - v1보다 빠른 확장
```

**사용 사례:**
- 간헐적인 워크로드
- 개발/테스트 환경
- 예측 불가능한 트래픽
- 새로운 애플리케이션

**v1 vs v2:**
| 특성 | Serverless v1 | Serverless v2 |
|------|---------------|---------------|
| 확장 시간 | 분 단위 | 초 단위 |
| 최소 용량 | 1 ACU | 0.5 ACU |
| Read Replica | 미지원 | 지원 |
| Multi-AZ | 미지원 | 지원 |
| Global Database | 미지원 | 지원 |

### Aurora Global Database
```
Primary Region (us-east-1)
    ㄴ Primary Cluster
        ㄴ Primary Instance
        ㄴ Read Replicas
       
        -> (< 1초 복제 지연)
       
Secondary Region (eu-west-1)
    ㄴ Secondary Cluster (읽기 전용)
        ㄴ Read Replicas
```

**특징:**
- 최대 5개 보조 리전
- 1초 미만 복제 지연 (일반적으로)
- 리전 장애 시 1분 이내 승격 (RPO < 1초)
- 글로벌 읽기 확장

**사용 사례:**
- 글로벌 애플리케이션
- 재해 복구
- 지역별 읽기 성능 향상

### Aurora Parallel Query
```
일반 쿼리:
  DB 인스턴스 → 스토리지 (전체 데이터 전송)
  
Parallel Query:
  DB 인스턴스
    ㄴ 스토리지 노드 1 (필터링)
    ㄴ 스토리지 노드 2 (필터링)
    ㄴ 스토리지 노드 3 (필터링)
    결과만 DB 인스턴스로 전송
```

**장점:**
- 쿼리 성능 향상 (최대 100배)
- 네트워크 트래픽 감소
- 버퍼 풀 압박 감소

**적합한 쿼리:**
- 큰 테이블 전체 스캔
- 집계 함수 (SUM, COUNT, AVG)
- 많은 행 반환

### Aurora Machine Learning
```sql
-- Amazon SageMaker 통합
SELECT customer_id, 
        aws_sagemaker_invoke_endpoint(
            'customer-churn-model',
            customer_data
        ) as churn_prediction
FROM customers;

-- Amazon Comprehend 통합
SELECT review_id,
        aws_comprehend_detect_sentiment(
            review_text,
            'en'
        ) as sentiment
FROM reviews;
```

**지원 서비스:**
- Amazon SageMaker (ML 모델)
- Amazon Comprehend (자연어 처리)

### Backtrack
```
Time Travel 기능:
  현재 <-> 과거 (최대 72시간)
  
특징:
  - 초 단위로 되돌리기
  - 새 클러스터 생성 불필요
  - 몇 초 내 복구
  - Aurora MySQL만 지원
```

```bash
# Backtrack 실행
aws rds backtrack-db-cluster \
    --db-cluster-identifier mydb-cluster \
    --backtrack-to 2024-11-24T12:00:00Z
```

### Database Cloning
```
Production DB
    -> (Copy-on-Write)
Cloned DB (빠르고 저렴)
```

**특징:**
- 빠른 복제 (몇 분)
- 초기 스토리지 비용 없음
- Copy-on-Write 프로토콜
- 변경된 데이터만 저장

**사용 사례:**
- 테스트 환경
- 개발 환경
- 프로덕션 데이터 분석
- 실험적 변경 테스트

```bash
# 클론 생성
aws rds restore-db-cluster-to-point-in-time \
    --source-db-cluster-identifier prod-cluster \
    --db-cluster-identifier test-cluster \
    --restore-type copy-on-write \
    --use-latest-restorable-time
```

## 백업 및 복구

### 자동 백업
```yaml
연속 백업:
    - 증분 백업 (5분마다)
    - S3에 저장
    - 보관 기간: 1-35일
    - PITR (특정 시점 복구)
```

### Backtrack (Aurora MySQL)
- 백업 및 복원보다 빠름
- 클러스터 내에서 시점 이동
- 추가 스토리지 비용

### 스냅샷
```bash
# 수동 스냅샷
aws rds create-db-cluster-snapshot \
    --db-cluster-identifier mydb-cluster \
    --db-cluster-snapshot-identifier mydb-snapshot

# 교차 리전 복사
aws rds copy-db-cluster-snapshot \
    --source-db-cluster-snapshot-identifier arn:... \
    --target-db-cluster-snapshot-identifier mydb-snapshot-dr \
    --source-region us-east-1
```

## 보안

### 네트워크 격리
```
VPC
    ㄴ Private Subnet (DB Subnet Group)
        ㄴ Aurora Cluster
            ㄴ Security Group
            ㄴ 퍼블릭 액세스 비활성화
```

### 암호화

#### 저장 데이터 암호화
```bash
# 암호화 활성화 (클러스터 생성 시)
aws rds create-db-cluster \
    --db-cluster-identifier mydb-cluster \
    --storage-encrypted \
    --kms-key-id arn:aws:kms:region:account:key/key-id
```

- 스토리지, 백업, 스냅샷, 로그 암호화
- Read Replica 자동 암호화
- 기존 클러스터는 스냅샷 → 복원

#### 전송 중 암호화
- SSL/TLS 연결
- 인증서 검증

### IAM 데이터베이스 인증
```python
import boto3
import pymysql

# IAM 토큰 생성
client = boto3.client('rds')
token = client.generate_db_auth_token(
    DBHostname='mydb.cluster-xxxxx.region.rds.amazonaws.com',
    Port=3306,
    DBUsername='iamuser'
)

# 연결
connection = pymysql.connect(
    host='mydb.cluster-xxxxx.region.rds.amazonaws.com',
    user='iamuser',
    password=token,
    ssl={'ca': '/path/to/rds-ca-bundle.pem'}
)
```

### Database Activity Streams
```
실시간 감사:
    - 모든 데이터베이스 활동 기록
    - Kinesis Data Streams로 전송
    - 변조 방지
    - 규정 준수
```

## 모니터링

### CloudWatch 메트릭
```yaml
Aurora 특화 메트릭:
    - AuroraReplicaLag: Replica 지연 시간 (ms)
    - BufferCacheHitRatio: 버퍼 캐시 히트율
    - EngineUptime: 가동 시간
    - AuroraBinlogReplicaLag: Binlog 복제 지연
  
스토리지:
    - VolumeBytesUsed: 사용된 스토리지
    - VolumeReadIOPs / VolumeWriteIOPs: IOPS
```

### Performance Insights
```
데이터베이스 부하 분석:
    - DB Load Chart
    - Top SQL
    - Top Wait Events
    - Top Hosts/Users
    - 7일 무료 (최대 2년 보관)
```

### Enhanced Monitoring
- 1초 단위 OS 메트릭
- RDS 에이전트 수집
- CloudWatch Logs 전송

## 마이그레이션

### RDS에서 Aurora로
```bash
# 1. RDS 스냅샷 생성
aws rds create-db-snapshot \
    --db-instance-identifier mydb \
    --db-snapshot-identifier mydb-snapshot

# 2. Aurora로 마이그레이션
aws rds restore-db-cluster-from-snapshot \
    --db-cluster-identifier mydb-aurora \
    --snapshot-identifier mydb-snapshot \
    --engine aurora-mysql
```

**다운타임:**
- 스냅샷 기반: 데이터 크기에 따라 다름
- Read Replica 승격: 몇 분

### MySQL/PostgreSQL에서 Aurora로
```
방법 1: AWS DMS (Database Migration Service)
    - 최소 다운타임
    - 지속적인 복제
  
방법 2: 네이티브 도구
    - mysqldump / pg_dump
    - 바이너리 로그 복제
  
방법 3: S3를 통한 마이그레이션
    - Percona XtraBackup (MySQL)
    - 빠른 대용량 마이그레이션
```

## 성능 최적화

### 읽기 확장
```
Application
  ㄴ 쓰기 -> Cluster Endpoint (Primary)
  ㄴ 읽기 -> Reader Endpoint (Read Replicas)
                ㄴ Replica 1
                ㄴ Replica 2
                ㄴ Replica 3
```

### Connection Pooling
```python
# SQL Alchemy with pooling
from sqlalchemy import create_engine
from sqlalchemy.pool import QueuePool

engine = create_engine(
    'mysql+pymysql://user:pass@aurora-endpoint/db',
    poolclass=QueuePool,
    pool_size=20,
    max_overflow=0,
    pool_pre_ping=True
)
```

### RDS Proxy
```
Application (1000 connections)
    ->
RDS Proxy (Connection Pooling)
    ->
Aurora (실제 연결 수 감소)
```

**장점:**
- 연결 관리 및 풀링
- IAM 인증 지원
- 장애 조치 시간 단축 (66%)
- Secrets Manager 통합

### 쿼리 캐시
```
Aurora MySQL:
    - Query Cache (레거시)
    - Result Set Cache (최신)
  
Aurora PostgreSQL:
    - shared_buffers 최적화
    - 애플리케이션 레벨 캐싱
```

## 비용 최적화

### 비용 구성요소
```
1. 인스턴스 시간
    - 온디맨드 또는 예약 인스턴스
   
2. 스토리지
    - GB-month (10GB 최소)
    - 사용한 만큼만
   
3. I/O 요청
    - 100만 요청당 $0.20
   
4. 백업 스토리지
    - DB 크기만큼 무료
    - 초과분 요금
   
5. 데이터 전송
    - 리전 간, 인터넷 나가는 트래픽
```

### 절감 전략

#### Reserved Instances
```
1년 약정: 최대 45% 할인
3년 약정: 최대 66% 할인
```

#### Aurora Serverless v2
```
간헐적 워크로드:
    - 사용 시간만 과금
    - 자동 확장/축소
    - 유휴 시간 비용 절감
```

#### I/O 최적화
```
1. Parallel Query 활성화
    - 스토리지 레벨 필터링
   
2. 쿼리 최적화
    - 인덱스 활용
    - 불필요한 스캔 제거
   
3. Connection Pooling
    - 연결 오버헤드 감소
```

## 베스트 프랙티스

### 고가용성
1. **Multi-AZ 자동**: 3개 AZ에 6개 복사본
2. **Read Replica**: 최소 2개 (다른 AZ)
3. **Global Database**: 다중 리전 배포
4. **RDS Proxy**: 연결 관리 및 장애 조치

### 성능
1. **Reader Endpoint**: 읽기 부하 분산
2. **적절한 인스턴스**: 워크로드에 맞는 크기
3. **Parallel Query**: 분석 쿼리 최적화
4. **Connection Pooling**: 연결 재사용
5. **Performance Insights**: 쿼리 최적화

### 보안
1. **Private Subnet**: 퍼블릭 액세스 비활성화
2. **암호화**: KMS로 저장 데이터 암호화
3. **IAM 인증**: 가능한 경우 사용
4. **Secrets Manager**: 자격 증명 로테이션
5. **Database Activity Streams**: 감사 로그

### 비용
1. **Reserved Instances**: 프로덕션 워크로드
2. **Serverless v2**: 개발/테스트 환경
3. **백업 보관**: 필요한 기간만
4. **인스턴스 크기**: 정기적인 검토
5. **I/O 모니터링**: 최적화 기회 식별

## 일반적인 아키텍처

### 고가용성 애플리케이션
```
ALB
 ->
Application Servers (Multi-AZ)
    ㄴ 쓰기 -> Aurora Cluster Endpoint
            ㄴ Primary Instance
    ㄴ 읽기 -> Aurora Reader Endpoint
            ㄴ Read Replica 1 (AZ-A)
            ㄴ Read Replica 2 (AZ-B)
            ㄴ Read Replica 3 (AZ-C)
```

### 글로벌 애플리케이션
```
Primary Region (us-east-1)
    ㄴ Aurora Global Database (Primary)
        ㄴ Primary Instance
        ㄴ Read Replicas
       
Secondary Region (ap-northeast-2)
    ㄴ Aurora Global Database (Secondary)
        ㄴ Read Replicas (로컬 읽기)
```

### 마이크로서비스
```
API Gateway
 ->
Lambda Functions
    ㄴ RDS Proxy -> Aurora Cluster
    ㄴ ElastiCache (캐싱)
```

### 분석 워크로드
```
OLTP (Aurora Primary)
    ㄴ 쓰기 작업
    ㄴ 실시간 읽기
 
OLAP (Aurora Parallel Query)
    ㄴ 대규모 분석 쿼리
        ㄴ 스토리지 레벨 필터링
        ㄴ 집계 함수 최적화
```

## Aurora vs RDS

| 특성 | Aurora | RDS (MySQL/PostgreSQL) |
|------|--------|------------------------|
| 성능 | 5배 빠름 (MySQL 기준) | 표준 |
| 스토리지 | 자동 확장 (128TB) | 수동 (64TB) |
| 복제본 | 최대 15개 | 최대 5개 |
| 복제 지연 | 10ms 이하 | 다양함 |
| 장애 조치 | 30초 미만 | 1-2분 |
| 백업 성능 | 성능 영향 없음 | 약간 영향 |
| 비용 | 약간 높음 | 표준 |
| 고유 기능 | Global DB, Serverless, Cloning | - |

## 제한사항

- **최대 DB 크기**: 128 TB
- **Read Replica**: 클러스터당 15개
- **Global Database**: 5개 보조 리전
- **Backtrack**: 72시간
- **파라미터 그룹**: 계정당 50개
- **엔진**: MySQL, PostgreSQL만

## 문제 해결

### 복제 지연
```bash
# Replica Lag 확인
aws cloudwatch get-metric-statistics \
    --namespace AWS/RDS \
    --metric-name AuroraReplicaLag \
    --dimensions Name=DBClusterIdentifier,Value=mydb-cluster \
    --start-time 2024-11-24T00:00:00Z \
    --end-time 2024-11-24T23:59:59Z \
    --period 300 \
    --statistics Average
```

**해결 방법:**
- 큰 트랜잭션 분할
- Replica 인스턴스 크기 증가
- 읽기 분산

### 연결 고갈
```
문제: "Too many connections"

해결:
    1. RDS Proxy 사용
    2. Connection Pooling
    3. max_connections 파라미터 증가
    4. 애플리케이션 연결 관리 개선
```

### 성능 저하
```
1. Performance Insights 확인
    - Top SQL 분석
    - Wait Events 확인
   
2. CloudWatch 메트릭
    - CPU, Memory 사용률
    - BufferCacheHitRatio
   
3. Slow Query Log 활성화
    - 느린 쿼리 식별
    - 인덱스 최적화
```

## 관련 서비스
- **RDS**: 표준 관계형 데이터베이스
- **RDS Proxy**: 연결 관리 및 풀링
- **DMS**: 데이터베이스 마이그레이션
- **Secrets Manager**: 자격 증명 관리
- **ElastiCache**: 인메모리 캐싱
- **Lambda**: 서버리스 통합
- **CloudWatch**: 모니터링 및 알람
- **Kinesis**: Database Activity Streams
