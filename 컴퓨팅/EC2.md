# Amazon EC2 (Elastic Compute Cloud)

## 개요
Amazon EC2는 AWS 클라우드에서 확장 가능한 컴퓨팅 용량을 제공하는 서비스입니다. 가상 서버(인스턴스)를 빠르게 시작하고 종료할 수 있으며, 사용한 만큼만 비용을 지불합니다.

## 주요 특징

### 1. 인스턴스 타입
- **범용 (General Purpose)**: T3, T4g, M5, M6i - 균형잡힌 컴퓨팅, 메모리, 네트워킹
- **컴퓨팅 최적화 (Compute Optimized)**: C5, C6i - 높은 성능 프로세서
- **메모리 최적화 (Memory Optimized)**: R5, R6i, X2 - 대용량 메모리
- **스토리지 최적화 (Storage Optimized)**: I3, D2 - 높은 디스크 I/O
- **가속화된 컴퓨팅 (Accelerated Computing)**: P4, G5 - GPU 인스턴스

### 2. 요금 모델
- **온디맨드 (On-Demand)**: 시간당 또는 초당 요금, 약정 없음
- **예약 인스턴스 (Reserved Instances)**: 1년 또는 3년 약정, 최대 75% 할인
- **스팟 인스턴스 (Spot Instances)**: 미사용 용량 활용, 최대 90% 할인
- **Savings Plans**: 유연한 요금 모델, 최대 72% 할인

### 3. 주요 기능
- **Auto Scaling**: 수요에 따라 자동으로 인스턴스 수 조정
- **Elastic Load Balancing**: 여러 인스턴스에 트래픽 분산
- **Security Groups**: 인스턴스 수준의 방화벽
- **Elastic IP**: 고정 IPv4 주소
- **Placement Groups**: 인스턴스 배치 전략 제어

## 사용 사례

### 웹 애플리케이션 호스팅
- 확장 가능한 웹 서버 운영
- Auto Scaling으로 트래픽 변동 대응

### 빅데이터 처리
- 대규모 데이터 분석 작업
- 컴퓨팅 최적화 인스턴스 활용

### 개발 및 테스트 환경
- 필요할 때만 인스턴스 실행
- 비용 효율적인 개발 환경 구축

### 엔터프라이즈 애플리케이션
- SAP, Oracle 등 엔터프라이즈 소프트웨어 실행
- 고성능 컴퓨팅 요구사항 충족

## 인스턴스 생명주기

```
Launch -> Running -> Stop -> Stopped -> Start -> Running
            ->                                      ->
        Terminate <--------------------------  Terminate
```

- **Running**: 인스턴스 실행 중 (과금)
- **Stopped**: 인스턴스 중지 (EBS 스토리지만 과금)
- **Terminated**: 인스턴스 영구 삭제

## 보안

### 접근 제어
- **Key Pairs**: SSH 접근을 위한 공개/개인 키
- **Security Groups**: 인바운드/아웃바운드 트래픽 규칙
- **IAM Roles**: 인스턴스에 AWS 권한 부여

### 네트워크 보안
- VPC 내에서 인스턴스 격리
- Private/Public 서브넷 활용
- Network ACLs로 추가 보안 계층

## 모니터링

### CloudWatch 메트릭
- CPU 사용률
- 네트워크 사용량
- 디스크 I/O
- 상태 확인

### 로그 관리
- CloudWatch Logs로 애플리케이션 로그 수집
- 실시간 모니터링 및 알림 설정

## 베스트 프랙티스

1. **적절한 인스턴스 타입 선택**: 워크로드에 맞는 타입 선택
2. **예약 인스턴스 활용**: 안정적인 워크로드는 예약 인스턴스로 비용 절감
3. **Auto Scaling 구성**: 자동 확장으로 가용성 향상
4. **정기적인 백업**: AMI 및 EBS 스냅샷 생성
5. **보안 강화**: Security Groups 최소 권한 원칙 적용
6. **태그 사용**: 리소스 관리 및 비용 추적을 위한 태그 활용

## 관련 서비스
- **EBS**: 영구 블록 스토리지
- **EFS**: 공유 파일 시스템
- **ELB**: 로드 밸런싱
- **VPC**: 네트워크 격리
- **CloudWatch**: 모니터링 및 로깅
