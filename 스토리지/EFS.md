# Amazon EFS (Elastic File System)

## 개요
Amazon EFS는 AWS 클라우드 및 온프레미스 리소스와 함께 사용할 수 있는 완전관리형 탄력적 NFS 파일 시스템입니다. 여러 EC2 인스턴스에서 동시에 접근할 수 있는 공유 파일 스토리지를 제공합니다.

## 주요 특징

### 1. 탄력성 (Elasticity)
- 자동으로 용량 확장 및 축소
- 페타바이트 규모까지 확장 가능
- 사용한 만큼만 비용 지불
- 사전 프로비저닝 불필요

### 2. 고가용성 및 내구성
- 여러 가용 영역에 자동 복제
- 99.999999999% (11 9's) 내구성
- 동시 수천 개의 연결 지원

### 3. 공유 액세스
- 여러 EC2 인스턴스에서 동시 접근
- NFS v4.0 및 v4.1 프로토콜 지원
- 온프레미스 서버에서도 접근 가능 (Direct Connect, VPN)

## 스토리지 클래스

### 1. Standard (표준)
- **용도**: 자주 액세스하는 파일
- **성능**: 밀리초 미만의 지연 시간
- **비용**: 높음
- **특징**: 최고의 성능

### 2. Infrequent Access (IA)
- **용도**: 자주 액세스하지 않는 파일
- **성능**: 밀리초 단위 지연 시간
- **비용**: Standard 대비 92% 저렴
- **특징**: 액세스 시 요금 추가

### 3. Archive
- **용도**: 거의 액세스하지 않는 파일 (연간 몇 회)
- **성능**: 밀리초 단위 지연 시간
- **비용**: IA 대비 50% 저렴
- **특징**: 장기 보관에 최적

### 4. One Zone
- **Standard-One Zone**: 단일 가용 영역에만 저장
- **IA-One Zone**: 단일 가용 영역 + 저빈도 액세스
- **비용**: 다중 AZ 대비 47% 저렴
- **용도**: 비중요 데이터, 백업 사본

## 성능 모드

### 1. General Purpose (범용)
- **지연 시간**: 밀리초 미만
- **처리량**: 파일 시스템당 최대 수 GB/s
- **IOPS**: 낮음 ~ 중간
- **사용 사례**: 웹 서버, CMS, 개발 환경

### 2. Max I/O
- **지연 시간**: 수 밀리초
- **처리량**: 파일 시스템당 최대 수십 GB/s
- **IOPS**: 매우 높음 (수십만)
- **사용 사례**: 빅데이터, 미디어 처리, 게놈 분석

## 처리량 모드

### 1. Bursting (버스팅)
- **기본 처리량**: 파일 시스템 크기에 비례
  - 기본: 50 MB/s per TB
  - 버스트: 최대 100 MB/s per TB
- **버스트 크레딧**: 사용하지 않을 때 축적
- **비용**: 스토리지 비용만
- **사용 사례**: 가변적인 워크로드

### 2. Elastic (탄력적)
- **처리량**: 워크로드에 따라 자동 조정
- **최대**: 읽기 3 GB/s, 쓰기 1 GB/s
- **비용**: 사용한 처리량만큼 추가 요금
- **사용 사례**: 예측 불가능한 워크로드

### 3. Provisioned (프로비저닝)
- **처리량**: 미리 지정 (파일 크기와 무관)
- **최대**: 읽기/쓰기 각 10 GB/s
- **비용**: 프로비저닝된 처리량에 대한 요금
- **사용 사례**: 높은 처리량이 지속적으로 필요한 경우

## 주요 기능

### 수명주기 관리
```yaml
자동 티어링:
  - 마지막 액세스 기준으로 파일 이동
  - Standard -> IA: 7, 14, 30, 60, 90일 설정 가능
  - IA -> Standard: 첫 번째 액세스 시 자동
  - Archive: 90, 180, 270, 365일 설정 가능
```

### 암호화
- **저장 데이터 암호화**: AWS KMS
- **전송 중 암호화**: TLS 1.2
- **성능 영향**: 없음
- **키 관리**: AWS 관리형 또는 고객 관리형

### 액세스 포인트
- 애플리케이션별 진입점
- POSIX 사용자/그룹 ID 강제 적용
- 특정 디렉토리를 루트로 설정
- IAM 정책과 통합

### Replication
- 다른 리전으로 파일 시스템 복제
- RTO/RPO 개선
- 재해 복구 지원
- 거의 실시간 복제

## 보안

### 네트워크 보안
```
VPC 내에서만 접근
    ㄴ Security Groups: 포트 2049 (NFS) 제어
    ㄴ Network ACLs: 서브넷 수준 제어
    ㄴ Mount Targets: 각 가용 영역에 생성
```

### 파일 시스템 정책
- IAM과 통합된 리소스 기반 정책
- 읽기 전용 액세스 강제
- 루트 액세스 제한
- 암호화 강제

### POSIX 권한
- 표준 Linux 파일 권한
- 사용자 및 그룹 ID
- chmod, chown 명령 지원

## 마운트 방법

### EC2에서 마운트
```bash
# EFS 유틸리티 설치
sudo yum install -y amazon-efs-utils

# 마운트 (DNS 사용)
sudo mount -t efs fs-12345678:/ /mnt/efs

# /etc/fstab에 추가 (자동 마운트)
fs-12345678:/ /mnt/efs efs defaults,_netdev 0 0

# TLS 암호화 사용
sudo mount -t efs -o tls fs-12345678:/ /mnt/efs
```

### Lambda에서 사용
```python
# Lambda 함수 VPC 설정 후
# EFS 마운트 포인트: /mnt/efs

def lambda_handler(event, context):
    with open('/mnt/efs/data.txt', 'r') as f:
        data = f.read()
    return data
```

### 컨테이너에서 사용
```yaml
# Docker
docker run -v /mnt/efs:/data my-image

# ECS Task Definition
volumes:
  - name: efs-storage
    efsVolumeConfiguration:
      fileSystemId: fs-12345678
      transitEncryption: ENABLED
```

## 성능 최적화

### 병렬 처리
```bash
# 여러 스레드/프로세스로 동시 읽기/쓰기
parallel -j 10 process_file ::: /mnt/efs/files/*
```

### 캐싱
- 클라이언트 측 캐싱 활용
- 로컬 메타데이터 캐시
- 읽기 집약적 워크로드 최적화

### 네트워크 최적화
- EFS 마운트 헬퍼 사용
- 최신 커널 버전 사용
- 적절한 인스턴스 타입 선택

## 모니터링

### CloudWatch 메트릭
- **ClientConnections**: 연결된 클라이언트 수
- **DataReadIOBytes**: 읽기 처리량
- **DataWriteIOBytes**: 쓰기 처리량
- **PercentIOLimit**: I/O 한계 사용률
- **TotalIOBytes**: 총 I/O

### 알람 설정 예시
```bash
aws cloudwatch put-metric-alarm \
  --alarm-name efs-high-io \
  --metric-name PercentIOLimit \
  --namespace AWS/EFS \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold
```

## 비용 최적화

### 비용 구성요소
1. **스토리지 비용**: GB당 월별 요금
2. **처리량 비용**: Provisioned/Elastic 모드
3. **액세스 비용**: IA/Archive 클래스 액세스 시
4. **데이터 전송**: 리전 간 복제

### 절감 전략
```
1. 수명주기 관리 활성화
    ㄴ 30일 이상 미사용 파일 -> IA

2. One Zone 클래스 사용
    ㄴ 비중요 데이터: 47% 절약

3. Archive 클래스 활용
    ㄴ 규정 준수, 장기 보관

4. 처리량 모드 최적화
    ㄴ Bursting vs Provisioned 비교
```

## 사용 사례

### 콘텐츠 관리
- 웹 서버 공유 스토리지
- 미디어 파일 저장
- 워드프레스 등 CMS

### 빅데이터 분석
- Hadoop/Spark 데이터 레이크
- 로그 분석
- ETL 파이프라인

### 머신러닝
- 학습 데이터셋 공유
- 모델 저장소
- Jupyter Notebook 저장

### 컨테이너 스토리지
- ECS/EKS 영구 볼륨
- 마이크로서비스 간 데이터 공유
- StatefulSet 백엔드

### 백업 및 아카이브
- 온프레미스 백업 대상
- 재해 복구 사이트
- 장기 데이터 보관

## 베스트 프랙티스

1. **적절한 성능 모드 선택**: 워크로드 특성 분석
2. **수명주기 관리 활성화**: 비용 최적화
3. **암호화 사용**: 저장 및 전송 중 데이터 보호
4. **액세스 포인트 활용**: 애플리케이션별 격리
5. **VPC 보안 그룹 구성**: 최소 권한 원칙
6. **CloudWatch 모니터링**: 성능 이슈 조기 감지
7. **백업 설정**: AWS Backup으로 자동화
8. **태그 지정**: 리소스 관리 및 비용 추적

## EFS vs EBS vs S3

| 특성 | EFS | EBS | S3 |
|------|-----|-----|-----|
| 스토리지 타입 | 파일 | 블록 | 객체 |
| 액세스 | 다중 인스턴스 | 단일 인스턴스 | HTTP/S |
| 프로토콜 | NFS | POSIX | REST API |
| 확장성 | 자동 | 수동 | 무제한 |
| 성능 | 높음 | 매우 높음 | 보통 |
| 비용 | 중간 | 중간 | 낮음 |
| 사용 사례 | 공유 파일 | 데이터베이스 | 백업, 아카이브 |

## 제한사항

- 최대 처리량: 10 GB/s (Provisioned 모드)
- 최대 연결: 25,000 (General Purpose), 제한 없음 (Max I/O)
- 파일 잠금: NFS 파일 잠금 지원
- Windows: 미지원 (Linux/macOS만)

## 관련 서비스
- **EC2**: 컴퓨팅 인스턴스
- **Lambda**: 서버리스 함수
- **ECS/EKS**: 컨테이너 오케스트레이션
- **AWS Backup**: 백업 자동화
- **DataSync**: 데이터 전송 및 동기화
- **Storage Gateway**: 온프레미스 통합
