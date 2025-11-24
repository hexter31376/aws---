# Amazon RDS (Relational Database Service)

## 개요
Amazon RDS는 클라우드에서 관계형 데이터베이스를 간편하게 설정, 운영 및 확장할 수 있게 해주는 완전관리형 데이터베이스 서비스입니다. 하드웨어 프로비저닝, 데이터베이스 설정, 패치 및 백업과 같은 시간 소모적인 관리 작업을 자동화합니다.

## 지원 데이터베이스 엔진

### 1. Amazon Aurora
- AWS에서 개발한 MySQL 및 PostgreSQL 호환 엔진
- 최대 5배 빠른 성능 (MySQL 대비)
- 별도 문서 참조 (Aurora.md)

### 2. MySQL
- 버전: 5.7, 8.0
- 오픈 소스 관계형 데이터베이스
- 웹 애플리케이션에 널리 사용

### 3. PostgreSQL
- 버전: 11, 12, 13, 14, 15, 16
- 고급 기능 지원
- JSON, 전체 텍스트 검색

### 4. MariaDB
- 버전: 10.4, 10.5, 10.6, 10.11
- MySQL의 오픈 소스 포크
- 성능 향상 및 추가 기능

### 5. Oracle
- 버전: 12c, 19c, 21c
- BYOL (Bring Your Own License) 또는 License Included
- 엔터프라이즈 기능

### 6. Microsoft SQL Server
- 버전: 2016, 2017, 2019, 2022
- Express, Web, Standard, Enterprise 에디션
- Windows 인증 지원

## 핵심 개념

### DB 인스턴스
- 클라우드의 격리된 데이터베이스 환경
- 여러 데이터베이스 포함 가능
- 컴퓨팅 및 스토리지 리소스

### DB 인스턴스 클래스
```
범용 (General Purpose):
  - db.t3, db.t4g: 버스트 가능한 성능
  - db.m5, db.m6i, db.m6g: 균형잡힌 컴퓨팅/메모리

메모리 최적화 (Memory Optimized):
  - db.r5, db.r6i, db.r6g: 메모리 집약적 워크로드
  - db.x2g, db.x2iedn: 대용량 메모리

버스트 가능 (Burstable):
  - db.t3, db.t4g: 개발/테스트 환경
```

### 스토리지 타입

#### General Purpose SSD (gp3)
- **용도**: 대부분의 워크로드
- **크기**: 20 GiB - 64 TiB
- **IOPS**: 기본 3,000 (최대 16,000)
- **처리량**: 기본 125 MB/s (최대 1,000 MB/s)
- **비용**: gp2보다 20% 저렴

#### General Purpose SSD (gp2)
- **용도**: 범용 워크로드
- **크기**: 20 GiB - 64 TiB
- **IOPS**: 100 - 16,000 (크기에 비례)
- **특징**: 이전 세대

#### Provisioned IOPS SSD (io1)
- **용도**: I/O 집약적 워크로드
- **크기**: 100 GiB - 64 TiB
- **IOPS**: 최대 64,000
- **처리량**: 최대 1,000 MB/s
- **지연 시간**: 일관된 성능

#### Magnetic (표준)
- **용도**: 레거시 (권장하지 않음)
- **특징**: 이전 버전과의 호환성

## 주요 기능

### Multi-AZ 배포
```
Primary DB (AZ-A)
    -> (동기식 복제)
Standby DB (AZ-B)
    -> (자동 장애 조치)
새로운 Primary (AZ-B)
```

**특징:**
- 고가용성 및 데이터 내구성
- 동기식 복제
- 자동 장애 조치 (1-2분)
- 유지 관리 시 다운타임 최소화
- 백업은 Standby에서 수행

**사용 사례:**
- 프로덕션 워크로드
- 재해 복구
- 고가용성 요구사항

### Read Replicas (읽기 전용 복제본)
```
Primary DB
    -> (비동기식 복제)
    ㄴ Read Replica 1 (동일 리전)
    ㄴ Read Replica 2 (동일 리전)
    ㄴ Read Replica 3 (다른 리전)
```

**특징:**
- 읽기 트래픽 오프로드
- 비동기식 복제
- 최대 5개 (Aurora는 15개)
- 교차 리전 복제 가능
- 승격하여 독립 DB로 전환 가능

**사용 사례:**
- 읽기 집약적 워크로드
- 보고서 및 분석
- 지리적 분산

### 자동 백업
```yaml
백업 설정:
  보관 기간: 0-35일 (기본 7일)
  백업 윈도우: 선호 시간대 설정
  백업 위치: 동일 리전 (자동) + 다른 리전 (선택)
  증분 백업: 5분마다 트랜잭션 로그
```

**특징:**
- 자동화된 일일 스냅샷
- 트랜잭션 로그 백업
- 특정 시점 복구 (PITR)
- S3에 저장

**복구:**
```bash
# 특정 시점으로 복구
aws rds restore-db-instance-to-point-in-time \
  --source-db-instance-identifier mydb \
  --target-db-instance-identifier mydb-restored \
  --restore-time 2024-11-24T12:00:00Z
```

### 수동 스냅샷
- 사용자가 생성하는 백업
- 보관 기간 제한 없음
- DB 인스턴스 삭제 후에도 유지
- 다른 리전으로 복사 가능

```bash
# 수동 스냅샷 생성
aws rds create-db-snapshot \
  --db-instance-identifier mydb \
  --db-snapshot-identifier mydb-snapshot-2024
```

## 보안

### 네트워크 격리
```
VPC
    ㄴ Private Subnet
        ㄴ RDS Instance
            ㄴ Security Group (포트 제어)
            ㄴ 퍼블릭 액세스 비활성화
```

**베스트 프랙티스:**
- Private 서브넷에 배치
- 퍼블릭 액세스 비활성화
- Security Group으로 액세스 제한
- VPN/Direct Connect로 온프레미스 연결

### 암호화

#### 저장 데이터 암호화
```bash
# 암호화 활성화 (생성 시에만)
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --storage-encrypted \
  --kms-key-id arn:aws:kms:region:account:key/key-id
```

- AWS KMS 키 사용
- 자동 백업, 스냅샷, 로그 자동 암호화
- Read Replica도 암호화
- 기존 DB는 암호화 불가 (스냅샷 -> 복원)

#### 전송 중 암호화
- SSL/TLS 연결 지원
- 모든 데이터베이스 엔진
- 인증서 검증

```python
# Python MySQL 연결 예시
import pymysql

connection = pymysql.connect(
    host='mydb.xxxx.rds.amazonaws.com',
    user='admin',
    password='password',
    database='mydb',
    ssl={'ca': '/path/to/rds-ca-bundle.pem'}
)
```

### IAM 데이터베이스 인증
```bash
# IAM 인증 토큰 생성
aws rds generate-db-auth-token \
  --hostname mydb.xxxx.rds.amazonaws.com \
  --port 3306 \
  --username iamuser
```

**지원:**
- MySQL
- PostgreSQL
- MariaDB

**장점:**
- 비밀번호 불필요
- 토큰 15분 유효
- IAM으로 중앙 관리

### Secrets Manager 통합
```json
{
  "engine": "mysql",
  "host": "mydb.xxxx.rds.amazonaws.com",
  "username": "admin",
  "password": "auto-generated-password",
  "dbname": "production"
}
```

- 자동 비밀번호 로테이션
- 암호화된 저장
- 애플리케이션 통합

## 모니터링

### CloudWatch 메트릭
```yaml
주요 메트릭:
  CPU:
    - CPUUtilization: CPU 사용률
    - CPUCreditUsage: 버스트 크레딧 사용 (T 인스턴스)
  
  메모리:
    - FreeableMemory: 사용 가능한 메모리
    - SwapUsage: 스왑 사용량
  
  스토리지:
    - FreeStorageSpace: 여유 공간
    - ReadIOPS / WriteIOPS: IOPS
    - ReadLatency / WriteLatency: 지연 시간
  
  연결:
    - DatabaseConnections: 활성 연결 수
    
  복제:
    - ReplicaLag: 복제 지연 시간
```

### Enhanced Monitoring
```
1초 단위 세밀한 메트릭:
  - OS 프로세스 목록
  - CPU 코어별 사용률
  - 메모리 상세 정보
  - 파일 시스템 사용량
```

### Performance Insights
```
데이터베이스 성능 분석:
  - 실행 중인 쿼리
  - 대기 이벤트
  - 상위 SQL 쿼리
  - 부하 분석
  - 7일 무료 (최대 2년 보관 가능)
```

**대시보드:**
- DB Load (데이터베이스 부하)
- Top SQL (상위 SQL)
- Top Wait Events (상위 대기 이벤트)
- Top Hosts (상위 호스트)

### CloudWatch 알람
```bash
# CPU 사용률 알람
aws cloudwatch put-metric-alarm \
  --alarm-name rds-high-cpu \
  --metric-name CPUUtilization \
  --namespace AWS/RDS \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold \
  --dimensions Name=DBInstanceIdentifier,Value=mydb \
  --evaluation-periods 2
```

## 유지 관리

### 자동 소프트웨어 패치
- 마이너 버전 자동 업그레이드 (선택 사항)
- 유지 관리 윈도우 중 적용
- Multi-AZ: Standby 먼저 패치 -> 장애 조치 -> Primary 패치

### 유지 관리 윈도우
```
주간 유지 관리 윈도우:
  - 최소 30분
  - 선호 시간대 설정
  - 시스템 패치, DB 엔진 업그레이드
```

### 메이저 버전 업그레이드
```bash
# 메이저 버전 업그레이드
aws rds modify-db-instance \
  --db-instance-identifier mydb \
  --engine-version 8.0.35 \
  --allow-major-version-upgrade \
  --apply-immediately
```

**주의사항:**
- 다운타임 발생
- 스냅샷 생성 권장
- 테스트 환경에서 먼저 검증
- 호환성 확인

## 스케일링

### 수직 스케일링 (Vertical Scaling)
```
db.t3.medium -> db.m5.large -> db.r5.xlarge
```

**프로세스:**
1. 인스턴스 클래스 변경
2. 재부팅 필요 (Multi-AZ는 짧은 중단)
3. 스토리지 크기 증가 (다운타임 없음)

### 읽기 스케일링 (Read Scaling)
```
Primary DB
    ㄴ Read Replica 1 (읽기)
    ㄴ Read Replica 2 (읽기)
    ㄴ Read Replica 3 (읽기)
```

### 스토리지 Auto Scaling
```yaml
설정:
  최대 스토리지 임계값: 1000 GiB
  자동 스케일링 트리거:
    - 사용 가능한 공간 < 10%
    - 6시간 이상 지속
    - 최근 6시간 동안 스케일링 없음
```

```bash
# Storage Auto Scaling 활성화
aws rds modify-db-instance \
  --db-instance-identifier mydb \
  --max-allocated-storage 1000
```

## 파라미터 그룹

### DB 파라미터 그룹
```bash
# 파라미터 그룹 생성
aws rds create-db-parameter-group \
  --db-parameter-group-name myparamgroup \
  --db-parameter-group-family mysql8.0 \
  --description "Custom MySQL parameters"

# 파라미터 수정
aws rds modify-db-parameter-group \
  --db-parameter-group-name myparamgroup \
  --parameters \
    "ParameterName=max_connections,ParameterValue=500,ApplyMethod=immediate" \
    "ParameterName=slow_query_log,ParameterValue=1,ApplyMethod=immediate"
```

**일반적인 파라미터:**
- `max_connections`: 최대 연결 수
- `innodb_buffer_pool_size`: InnoDB 버퍼 풀 크기
- `slow_query_log`: 느린 쿼리 로그
- `query_cache_size`: 쿼리 캐시 크기

### 옵션 그룹
```
추가 기능 활성화:
  - 타임존 설정
  - 감사 로그
  - 복제 필터
  - 고급 보안 기능
```

## 데이터 마이그레이션

### AWS Database Migration Service (DMS)
```
소스 DB (온프레미스/클라우드)
    ->
DMS Replication Instance
    ->
타겟 RDS
```

**마이그레이션 타입:**
- **Full Load**: 전체 데이터 이전
- **CDC (Change Data Capture)**: 지속적인 복제
- **Full Load + CDC**: 초기 로드 + 지속적인 동기화

### 네이티브 도구
```bash
# MySQL mysqldump
mysqldump -h source.example.com -u user -p database > backup.sql
mysql -h target.rds.amazonaws.com -u user -p database < backup.sql

# PostgreSQL pg_dump
pg_dump -h source.example.com -U user database > backup.sql
psql -h target.rds.amazonaws.com -U user database < backup.sql
```

### AWS Schema Conversion Tool (SCT)
- 이기종 데이터베이스 마이그레이션
- 스키마 자동 변환
- Oracle -> PostgreSQL
- SQL Server -> MySQL

## 비용 최적화

### 비용 구성요소
```
1. DB 인스턴스 시간
2. 스토리지 (GB-month)
3. Provisioned IOPS (io1만)
4. 백업 스토리지
5. 데이터 전송
```

### 절감 전략

#### Reserved Instances
```
약정 기간:
  - 1년: 최대 40% 할인
  - 3년: 최대 60% 할인

결제 옵션:
  - 전체 선결제: 최대 할인
  - 부분 선결제: 중간 할인
  - 선결제 없음: 최소 할인
```

#### 리소스 최적화
```
1. 적절한 인스턴스 클래스 선택
   - Trusted Advisor 권장 사항
   - CloudWatch 메트릭 분석

2. 스토리지 최적화
   - gp3 사용 (gp2 대비 20% 저렴)
   - 미사용 스냅샷 삭제

3. 개발/테스트 환경
   - 필요 시에만 실행
   - Burstable 인스턴스 (T3/T4g)
   - Single-AZ

4. 백업 보관 기간 최적화
   - 필요한 기간만 보관
   - 오래된 스냅샷 삭제
```

## 베스트 프랙티스

### 고가용성
1. **Multi-AZ 활성화**: 프로덕션 워크로드
2. **자동 백업 활성화**: 최소 7일 보관
3. **Read Replica**: 읽기 트래픽 분산
4. **CloudWatch 알람**: 사전 예방적 모니터링

### 보안
1. **Private 서브넷**: 퍼블릭 액세스 비활성화
2. **암호화**: 저장 및 전송 중 데이터
3. **IAM 인증**: 가능한 경우 사용
4. **최소 권한**: Security Group 규칙
5. **Secrets Manager**: 자격 증명 관리
6. **VPC 엔드포인트**: 프라이빗 연결

### 성능
1. **적절한 인스턴스 크기**: 리소스 사용률 모니터링
2. **gp3 스토리지**: 대부분의 워크로드
3. **Provisioned IOPS**: I/O 집약적 워크로드
4. **Read Replica**: 읽기 오프로드
5. **Connection Pooling**: 연결 재사용
6. **인덱스 최적화**: 쿼리 성능 향상

### 비용
1. **Reserved Instances**: 안정적인 워크로드
2. **Storage Auto Scaling**: 과다 프로비저닝 방지
3. **스냅샷 수명주기**: 오래된 백업 삭제
4. **개발 환경 스케줄링**: 비업무 시간 중지
5. **Right Sizing**: 정기적인 검토

### 백업 및 복구
1. **자동 백업 활성화**: 35일 보관
2. **중요 마일스톤**: 수동 스냅샷 생성
3. **교차 리전 복사**: 재해 복구
4. **복구 테스트**: 정기적인 검증
5. **PITR 이해**: 복구 시점 목표

## 일반적인 아키텍처 패턴

### 고가용성 웹 애플리케이션
```
Internet -> ALB
           ->
       EC2 Instances (Multi-AZ)
           ->
       RDS Multi-AZ (Primary + Standby)
```

### 읽기 집약적 워크로드
```
Application Servers
    ->
    ㄴ RDS Primary (쓰기)
    ㄴ Read Replicas (읽기)
        ㄴ Replica 1
        ㄴ Replica 2
        ㄴ Replica 3
```

### 재해 복구
```
Production Region (Primary)
    ㄴ RDS Multi-AZ
       -> (교차 리전 Read Replica)
DR Region (Secondary)
    ㄴ RDS Read Replica
      -> (승격 가능)
      새로운 Primary
```

### 하이브리드 아키텍처
```
온프레미스 DB
    -> (DMS 복제)
RDS (클라우드)
    ->
Read Replicas (분석/보고서)
```

## 제한사항

### 일반 제한
- **DB 인스턴스**: 리전당 40개 (증가 가능)
- **스토리지**: 최대 64 TiB (일반 용도)
- **Read Replicas**: 소스당 5개
- **파라미터 그룹**: 계정당 50개
- **옵션 그룹**: 계정당 20개

### 엔진별 제한
```
MySQL:
  - 데이터베이스: 인스턴스당 수천 개
  - 테이블 크기: 16 TB

PostgreSQL:
  - 데이터베이스: 인스턴스당 수천 개
  - 테이블 크기: 32 TB

SQL Server:
  - 데이터베이스: 100개 (Express/Web)
  - 테이블 크기: 인스턴스에 따라 다름
```

## 문제 해결

### 연결 문제
```bash
# 1. Security Group 확인
aws ec2 describe-security-groups --group-ids sg-xxxxx

# 2. 네트워크 연결 테스트
telnet mydb.xxxx.rds.amazonaws.com 3306

# 3. DNS 확인
nslookup mydb.xxxx.rds.amazonaws.com
```

**일반적인 원인:**
- Security Group 규칙
- 네트워크 ACL
- VPC 라우팅
- DNS 확인 실패

### 성능 문제
```
1. Performance Insights 확인
2. Slow Query Log 분석
3. CPU/메모리 사용률 검토
4. IOPS/처리량 모니터링
5. 연결 수 확인
```

### 스토리지 부족
```bash
# Storage Auto Scaling 확인
aws rds describe-db-instances \
  --db-instance-identifier mydb \
  --query 'DBInstances[0].MaxAllocatedStorage'

# 수동 확장
aws rds modify-db-instance \
  --db-instance-identifier mydb \
  --allocated-storage 500 \
  --apply-immediately
```

## 비교: RDS vs 자체 관리형 DB

| 특성 | RDS | 자체 관리형 (EC2) |
|------|-----|-------------------|
| 관리 | AWS 관리 | 사용자 관리 |
| 백업 | 자동화 | 수동 설정 |
| 고가용성 | Multi-AZ 클릭 | 직접 구성 |
| 패치 | 자동 | 수동 |
| 모니터링 | 통합 도구 | 별도 설정 |
| 비용 | 관리 비용 포함 | 인스턴스만 |
| 유연성 | 제한적 | 완전한 제어 |
| OS 액세스 | 없음 | 전체 액세스 |

## 관련 서비스
- **Aurora**: 클라우드 네이티브 관계형 DB
- **DynamoDB**: NoSQL 데이터베이스
- **Redshift**: 데이터 웨어하우스
- **ElastiCache**: 인메모리 캐싱
- **DMS**: 데이터베이스 마이그레이션
- **Secrets Manager**: 자격 증명 관리
- **CloudWatch**: 모니터링 및 로깅
- **Backup**: 중앙화된 백업 관리
