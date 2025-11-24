# Amazon CloudFront

## 개요
Amazon CloudFront는 짧은 지연 시간과 빠른 전송 속도로 데이터, 동영상, 애플리케이션 및 API를 전 세계 고객에게 안전하게 전송하는 콘텐츠 전송 네트워크(CDN) 서비스입니다.

## 주요 기능

### 1. 글로벌 엣지 네트워크
- 전 세계 400개 이상의 엣지 로케이션
- 50개 이상의 국가
- 13개의 리전별 엣지 캐시
- 자동으로 최적 경로 선택
- 밀리초 단위 지연 시간

### 2. 콘텐츠 배포
- 정적 콘텐츠 (이미지, CSS, JS)
- 동적 콘텐츠 (API 응답)
- 비디오 스트리밍 (라이브/VOD)
- 소프트웨어 다운로드
- 웹 애플리케이션

### 3. 보안 기능
- AWS Shield Standard (DDoS 방어)
- AWS WAF 통합
- HTTPS/TLS 암호화
- 필드 레벨 암호화
- Signed URL/Signed Cookie
- 지리적 제한 (Geo Restriction)

## 아키텍처

```
사용자 (전 세계)
    ->
CloudFront 엣지 로케이션 (가장 가까운 위치)
    ->
리전별 엣지 캐시 (캐시 미스 시)
    ->
오리진 (S3, EC2, ALB, 온프레미스)
```

### 엣지 로케이션 계층
```
    ㄴ Tier 1: 주요 도시 (서울, 도쿄, 뉴욕)
    ㄴ Tier 2: 중간 도시
    ㄴ Regional Edge Cache: 대륙별 중앙 캐시
```

## 배포 (Distribution)

### Web Distribution
```
용도: HTTP/HTTPS 콘텐츠
    ㄴ 웹사이트
    ㄴ API
    ㄴ 정적/동적 콘텐츠
    ㄴ 스트리밍
```

### 배포 설정
```yaml
오리진 설정:
    ㄴ 오리진 도메인: S3 버킷 또는 사용자 정의
    ㄴ 오리진 경로: /production
    ㄴ 오리진 프로토콜: HTTP, HTTPS, Match Viewer
    ㄴ 커스텀 헤더: API 키, 인증 토큰

캐시 동작:
    ㄴ 경로 패턴: /images/*, /api/*
    ㄴ 뷰어 프로토콜: HTTP/HTTPS, Redirect to HTTPS, HTTPS Only
    ㄴ 허용된 HTTP 메서드: GET, HEAD, OPTIONS, PUT, POST, PATCH, DELETE
    ㄴ 캐시 정책: CachingOptimized, CachingDisabled, 사용자 정의
    ㄴ 압축: Gzip, Brotli 자동 압축
```

## 오리진 타입

### S3 버킷
```
CloudFront -> S3 버킷
    ㄴ 정적 웹사이트 호스팅
    ㄴ OAI (Origin Access Identity) 사용
    ㄴ 버킷 정책으로 CloudFront만 허용
```

```json
{
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Principal": {
            "AWS": "arn:aws:iam::cloudfront:user/CloudFront Origin Access Identity ID"
        },
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::my-bucket/*"
    }]
}
```

### 커스텀 오리진
```
CloudFront -> ALB/NLB -> EC2 인스턴스
CloudFront -> API Gateway
CloudFront -> 온프레미스 서버
```

### 오리진 그룹
```
Primary 오리진
    -> 장애 발생 시
Secondary 오리진 (장애 조치)
```

## 캐싱

### TTL (Time To Live)
```
캐시 계층:
    ㄴ Minimum TTL: 0초
    ㄴ Maximum TTL: 31536000초 (1년)
    ㄴ Default TTL: 86400초 (24시간)
```

### 캐시 키
```
캐시 키 구성 요소:
    ㄴ URL 경로
    ㄴ 쿼리 문자열
    ㄴ HTTP 헤더
    ㄴ 쿠키
```

### 캐시 무효화
```bash
# 캐시 무효화 생성
aws cloudfront create-invalidation \
    --distribution-id DISTRIBUTIONID \
    --paths "/*" "/images/*" "/css/styles.css"
```

**무효화 패턴:**
- `/*`: 모든 파일
- `/images/*`: images 폴더 전체
- `/css/style.css`: 특정 파일

### 캐시 정책
```
CachingOptimized:
    ㄴ TTL: 24시간
    ㄴ 쿼리 문자열: 없음
    ㄴ 헤더: 없음
    ㄴ 쿠키: 없음

CachingDisabled:
    ㄴ TTL: 0초
    ㄴ 모든 요청 오리진으로 전달

사용자 정의 정책:
    ㄴ 쿼리 문자열 선택
    ㄴ 헤더 선택 (User-Agent, Accept-Language)
    ㄴ 쿠키 선택
```

## 보안

### HTTPS/TLS
```
SSL/TLS 인증서:
    ㄴ ACM (AWS Certificate Manager) 인증서
    ㄴ 사용자 정의 SSL 인증서
    ㄴ SNI (Server Name Indication)
    ㄴ 전용 IP (추가 비용)
```

```bash
# ACM 인증서 요청
aws acm request-certificate \
    --domain-name example.com \
    --subject-alternative-names www.example.com \
    --validation-method DNS \
    --region us-east-1
```

### Signed URL
```
사용 사례:
    ㄴ 프리미엄 콘텐츠
    ㄴ 제한된 시간 액세스
    ㄴ IP 주소 제한
```

```python
# Python으로 Signed URL 생성
from botocore.signers import CloudFrontSigner
import datetime

def rsa_signer(message):
    from cryptography.hazmat.primitives import hashes
    from cryptography.hazmat.primitives.asymmetric import padding
    return private_key.sign(message, padding.PKCS1v15(), hashes.SHA1())

cloudfront_signer = CloudFrontSigner(key_id, rsa_signer)

url = cloudfront_signer.generate_presigned_url(
    'https://d111111abcdef8.cloudfront.net/private/video.mp4',
    date_less_than=datetime.datetime(2025, 12, 31)
)
```

### Signed Cookie
```
사용 사례:
    ㄴ 여러 파일 액세스
    ㄴ HLS 스트리밍
    ㄴ 현재 URL 변경 불가능한 경우
```

### AWS WAF 통합
```
보호 기능:
    ㄴ SQL 인젝션
    ㄴ XSS (Cross-Site Scripting)
    ㄴ IP 화이트리스트/블랙리스트
    ㄴ Rate 제한
    ㄴ 지리적 차단
```

### 지리적 제한
```
화이트리스트:
    ㄴ 허용 국가: KR, JP, US

블랙리스트:
    ㄴ 차단 국가: CN, RU
```

## Lambda@Edge

### 개요
```
CloudFront 이벤트에서 Lambda 함수 실행:
    ㄴ Viewer Request: CloudFront가 요청 받을 때
    ㄴ Origin Request: CloudFront가 오리진으로 요청 전달 전
    ㄴ Origin Response: CloudFront가 오리진 응답 받을 때
    ㄴ Viewer Response: CloudFront가 응답 전달 전
```

### 사용 사례
```
A/B 테스팅:
    ㄴ 쿠키 기반 라우팅
    ㄴ 버전별 콘텐츠 제공

헤더 조작:
    ㄴ 보안 헤더 추가
    ㄴ CORS 헤더 설정

인증/권한:
    ㄴ JWT 토큰 검증
    ㄴ 사용자 인증

URL 재작성:
    ㄴ SEO 친화적 URL
    ㄴ 레거시 경로 리다이렉트

콘텐츠 개인화:
    ㄴ 디바이스 유형별 콘텐츠
    ㄴ 지역별 콘텐츠
```

```javascript
// Lambda@Edge 예시: 보안 헤더 추가
exports.handler = async (event) => {
    const response = event.Records[0].cf.response;
    const headers = response.headers;
    
    headers['strict-transport-security'] = [{
        key: 'Strict-Transport-Security',
        value: 'max-age=63072000; includeSubdomains; preload'
    }];
    
    headers['x-content-type-options'] = [{
        key: 'X-Content-Type-Options',
        value: 'nosniff'
    }];
    
    return response;
};
```

## CloudFront Functions

### 개요
```
경량 JavaScript 함수:
    ㄴ Viewer Request/Response만 지원
    ㄴ 1ms 미만 실행 시간
    ㄴ Lambda@Edge보다 저렴 (1/6 비용)
    ㄴ 네트워크 액세스 불가
```

### 사용 사례
```
    ㄴ 캐시 키 정규화
    ㄴ URL 리다이렉트/재작성
    ㄴ 요청 헤더 조작
    ㄴ 액세스 권한 부여
```

```javascript
// CloudFront Function 예시: URL 재작성
function handler(event) {
    var request = event.request;
    var uri = request.uri;
    
    // /old-path를 /new-path로 리다이렉트
    if (uri === '/old-path') {
        request.uri = '/new-path';
    }
    
    // 기본 인덱스 파일 추가
    if (uri.endsWith('/')) {
        request.uri += 'index.html';
    }
    
    return request;
}
```

## 성능 최적화

### 압축
```
자동 압축:
    ㄴ Gzip
    ㄴ Brotli
    
압축 대상:
    ㄴ text/html, text/css
    ㄴ application/javascript
    ㄴ application/json
    ㄴ image/svg+xml
```

### HTTP/2 및 HTTP/3
```
    ㄴ HTTP/2: 기본 활성화
    ㄴ HTTP/3 (QUIC): 선택적 활성화
    ㄴ 다중화 (Multiplexing)
    ㄴ 서버 푸시
```

### 연결 재사용
```
Keep-Alive:
    ㄴ 오리진 연결 재사용
    ㄴ TCP 핸드셰이크 감소
    ㄴ TLS 협상 감소
```

## 모니터링

### CloudWatch 지표
```
표준 지표 (무료):
    ㄴ Requests: 요청 수
    ㄴ BytesDownloaded: 다운로드 데이터
    ㄴ BytesUploaded: 업로드 데이터
    ㄴ 4xxErrorRate: 클라이언트 오류율
    ㄴ 5xxErrorRate: 서버 오류율

추가 지표 (유료):
    ㄴ CacheHitRate: 캐시 적중률
    ㄴ OriginLatency: 오리진 지연 시간
    ㄴ 엣지 로케이션별 지표
```

### 실시간 로그
```
로그 스트림 대상:
    ㄴ Kinesis Data Streams
    ㄴ 1분 내 로그 전달
    ㄴ 샘플링 비율 설정 (1-100%)
```

### 표준 로그
```
로그 저장:
    ㄴ S3 버킷
    ㄴ 최대 24시간 지연
    ㄴ 압축 형식
```

```bash
# 로그 활성화
aws cloudfront update-distribution \
    --id DISTRIBUTIONID \
    --distribution-config file://config.json
```

## 비용 최적화

### 가격 클래스
```
All Edge Locations:
    ㄴ 모든 엣지 로케이션 사용
    ㄴ 최상의 성능
    ㄴ 가장 비싼 옵션

Use Only North America and Europe:
    ㄴ 북미 + 유럽만
    ㄴ 중간 비용

Use Only North America, Europe, Asia, Middle East, and Africa:
    ㄴ 남미 제외
    ㄴ 균형잡힌 비용/성능
```

### Reserved Capacity
```
    ㄴ 10TB 이상 월별 사용량
    ㄴ 1년 약정
    ㄴ 최대 30% 할인
```

### 데이터 전송 비용
```
계층별 요금:
    ㄴ 0-10TB: $0.085/GB
    ㄴ 10TB-50TB: $0.080/GB
    ㄴ 50TB-150TB: $0.060/GB
    ㄴ 150TB+: $0.040/GB
```

## 사용 사례

### 정적 웹사이트 가속
```
S3 정적 웹사이트
    ->
CloudFront
    ->
전 세계 사용자 (빠른 로딩)
```

### API 가속
```
API Gateway/ALB
    ->
CloudFront
    ->
전 세계 API 클라이언트 (낮은 지연 시간)
```

### 비디오 스트리밍
```
S3/미디어 서버
    ->
CloudFront (HLS, DASH, CMAF)
    ->
비디오 플레이어
```

### 소프트웨어 다운로드
```
S3 버킷 (설치 파일)
    ->
CloudFront
    ->
사용자 (빠른 다운로드)
```

### 동적 콘텐츠 가속
```
EC2/ECS/Lambda
    ->
CloudFront (캐시 비활성화)
    ->
사용자 (AWS 백본 네트워크 사용)
```

## 일반적인 아키텍처

### SPA (Single Page Application)
```
S3 (React/Vue/Angular 빌드)
    ->
CloudFront
    ㄴ index.html: 캐시 없음
    ㄴ /static/*: 1년 캐시
    ㄴ Lambda@Edge: 라우팅 처리
    ->
사용자
```

### 다중 오리진
```
CloudFront 배포
    ㄴ /api/* -> ALB (동적 콘텐츠)
    ㄴ /images/* -> S3 (정적 이미지)
    ㄴ /videos/* -> MediaStore (스트리밍)
    ㄴ /* -> S3 (웹사이트)
```

### 글로벌 애플리케이션
```
Route 53 (지리적 라우팅)
    ->
CloudFront 배포
    ->
리전별 오리진 (ALB)
        ㄴ us-east-1
        ㄴ eu-west-1
        ㄴ ap-northeast-2
```

### 미디어 워크플로우
```
S3 (원본 비디오)
    ->
MediaConvert (트랜스코딩)
    ->
S3 (HLS/DASH 출력)
    ->
CloudFront (배포)
    ->
사용자 (적응형 스트리밍)
```

## 제한사항

### 배포 제한
- 계정당 배포: 200개 (증가 가능)
- 배포당 오리진: 25개
- 배포당 캐시 동작: 25개
- 배포당 Lambda@Edge 연결: 100개

### 파일 크기
- 최대 파일 크기: 30GB (PUT/POST)
- GET 요청: 크기 제한 없음

### 무효화
- 진행 중인 무효화: 3,000개 경로
- 월별 무료 무효화: 1,000개 경로

## 관련 서비스
- **S3**: 오리진 스토리지
- **Route 53**: DNS 라우팅
- **ACM**: SSL/TLS 인증서
- **Lambda@Edge**: 엣지 컴퓨팅
- **WAF**: 웹 애플리케이션 방화벽
- **Shield**: DDoS 방어
- **CloudWatch**: 모니터링
- **API Gateway**: API 엔드포인트
