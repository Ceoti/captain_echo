# AI Service 서버 설정 가이드

**작성일**: 2025-11-10
**프로젝트**: Captain Echo (꼬마선장 에코)
**대상 서버**: Lightsail AI Server (k13d101.p.ssafy.io)

---

## 📋 목차

1. [시스템 아키텍처 개요](#1-시스템-아키텍처-개요)
2. [현재 설정 상태](#2-현재-설정-상태)
3. [AI 서버 환경변수 설정](#3-ai-서버-환경변수-설정)
4. [PostgreSQL 연결 설정](#4-postgresql-연결-설정)
5. [AWS S3 설정 확인](#5-aws-s3-설정-확인)
6. [AI Service 배포](#6-ai-service-배포)
7. [연결 테스트](#7-연결-테스트)
8. [문제 해결](#8-문제-해결)
9. [API 엔드포인트](#9-api-엔드포인트)

---

## 1. 시스템 아키텍처 개요

### 1.1 전체 시스템 구성

```
┌─────────────────────────────────────────────────────────────────┐
│                         사용자 (Browser)                          │
└─────────────────────────────────────────────────────────────────┘
                              ↓ HTTPS
┌─────────────────────────────────────────────────────────────────┐
│                    EC2_Main (배포 서버)                           │
│                    IP: YOUR_EC2_IP                              │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │   Nginx      │  │ Spring Boot  │  │   React      │          │
│  │   (80/443)   │→│   Backend    │  │  Frontend    │          │
│  │              │  │   (8080)     │  │   (5173)     │          │
│  └──────────────┘  └──────────────┘  └──────────────┘          │
│                           ↓                                      │
│  ┌──────────────────────────────────────────────────┐          │
│  │         PostgreSQL (5432)                         │          │
│  │         - Database: captain_echo                  │          │
│  │         - User: doonki / Pass: YOUR_DB_PASSWORD        │          │
│  │         - Tables: day_problem, student, etc.     │          │
│  └──────────────────────────────────────────────────┘          │
│                                                                  │
│  ┌──────────────────────────────────────────────────┐          │
│  │         Redis (6379)                              │          │
│  │         - Password: YOUR_REDIS_PASSWORD                     │          │
│  └──────────────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              ↑
                              │ PostgreSQL 직접 연결 (5432)
                              │ HTTP API 호출 (8080)
                              ↓
┌─────────────────────────────────────────────────────────────────┐
│              Lightsail_AI (AI 전용 서버)                         │
│              Domain: k13d101.p.ssafy.io                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────────────────────────────────────────────┐          │
│  │         FastAPI + CrewAI (8000)                   │          │
│  │         - OpenAI GPT-4o API                       │          │
│  │         - Gemini Image API                        │          │
│  │         - TTS/STT 처리                            │          │
│  │         - 문제 생성 Agent                         │          │
│  └──────────────────────────────────────────────────┘          │
└─────────────────────────────────────────────────────────────────┘
                              ↓ boto3
┌─────────────────────────────────────────────────────────────────┐
│                    AWS S3 (파일 저장소)                          │
│                    Bucket: captain-echo-files                    │
├─────────────────────────────────────────────────────────────────┤
│  - Region: ap-northeast-2 (Seoul)                               │
│  - Public Read Access: Enabled                                  │
│  - CORS: Enabled (GET, HEAD)                                    │
│  - Bucket Policy: Allow s3:GetObject for *                      │
│                                                                  │
│  Directory Structure:                                            │
│  /problems/images/  ← Gemini 생성 이미지 (PNG)                 │
│  /problems/sound/   ← TTS 음성 파일 (MP3)                      │
│  /test/             ← 연결 테스트 파일                          │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 데이터 플로우

#### 문제 생성 플로우
```
1. Backend API 호출
   POST http://k13d101.p.ssafy.io:8000/api/problems/generate
   Body: {
     "studentId": 1,
     "problemText": "가방",
     "adventureType": "WORD_READING"
   }

2. AI Service (FastAPI)
   ├─ OpenAI TTS API 호출
   │  └─ "가방" → MP3 바이너리 생성
   │
   ├─ Gemini Image API 호출
   │  └─ "가방" 이미지 프롬프트 → PNG 바이너리 생성
   │
   ├─ S3 업로드 (boto3)
   │  ├─ problems/sound/20251110_abc123.mp3
   │  └─ problems/images/20251110_abc123.png
   │
   └─ PostgreSQL INSERT (psycopg2 or SQLAlchemy)
      INSERT INTO day_problem (
        student_id,
        problem_text,
        image_url,  ← S3 Public URL
        sound_url,  ← S3 Public URL
        ...
      ) VALUES (...);

3. Response 반환
   {
     "problemId": 123,
     "imageUrl": "https://captain-echo-files.s3.ap-northeast-2.amazonaws.com/problems/images/20251110_abc123.png",
     "soundUrl": "https://captain-echo-files.s3.ap-northeast-2.amazonaws.com/problems/sound/20251110_abc123.mp3"
   }

4. Frontend 표시
   <img src={imageUrl} />
   <audio src={soundUrl} />
```

### 1.3 네트워크 연결

```
AI Server → PostgreSQL
  Protocol: TCP
  Source: k13d101.p.ssafy.io
  Destination: YOUR_EC2_IP:5432
  Firewall: EC2 Security Group 5432 포트 오픈 필요

AI Server → S3
  Protocol: HTTPS
  Endpoint: s3.ap-northeast-2.amazonaws.com
  Auth: AWS Access Key (IAM User)

Backend → AI Service
  Protocol: HTTP
  Endpoint: http://k13d101.p.ssafy.io:8000
  Auth: None (내부 API)
```

---

## 2. 현재 설정 상태

### 2.1 로컬에서 완료된 작업

#### ✅ AWS S3 설정
- **버킷 이름**: `captain-echo-files`
- **리전**: `ap-northeast-2`
- **Public Access**: 활성화 (읽기 전용)
- **CORS**: 설정 완료
- **Bucket Policy**: Public Read 허용
- **IAM User**: `captain-echo-s3-uploader`
  - Access Key ID: `YOUR_AWS_ACCESS_KEY_ID`
  - Secret Access Key: `YOUR_AWS_SECRET_ACCESS_KEY`
  - Policy: `AmazonS3FullAccess`

#### ✅ 로컬 이미지 마이그레이션
- **완료**: 49개 이미지 (40.86 MB)
- **경로**: `s3://captain-echo-files/problems/images/`
- **성공률**: 100% (실패 0개)
- **샘플 URL**:
  ```
  https://captain-echo-files.s3.ap-northeast-2.amazonaws.com/problems/images/가방_20251109152928099924.png
  ```

#### ✅ Python 라이브러리
- `requirements.txt`에 PostgreSQL 라이브러리 포함:
  - `asyncpg==0.30.0`
  - `psycopg2-binary==2.9.11`
  - `SQLAlchemy==2.0.44`
  - `boto3>=1.35.0` (S3 SDK)

#### ✅ 환경변수 파일 준비
- `ai-service/.env` 파일 작성 완료
- OpenAI, Gemini, AWS S3, PostgreSQL 설정 포함

### 2.2 AI 서버에서 필요한 작업

#### ⏳ 환경변수 파일 업로드
- `.env` 파일을 AI 서버로 복사 필요
- PostgreSQL 연결 정보 확인 필요

#### ⏳ PostgreSQL 연결 테스트
- EC2_Main PostgreSQL 접근 가능 여부 확인
- Security Group 설정 필요

#### ⏳ AI Service 배포
- Docker 이미지 빌드
- 서비스 시작 및 Health Check

---

## 3. AI 서버 환경변수 설정

### 3.1 .env 파일 생성

**위치**: `/home/ubuntu/ai-service/.env` (또는 `/home/ssafy/ai-service/.env`)

**내용**: 아래 전체 내용을 복사해서 붙여넣기

```bash
# ==============================================
# Captain Echo AI Service 환경변수
# ==============================================

# OpenAI API 설정 (GMS 플랫폼)
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
OPENAI_MODEL=gpt-4o
OPENAI_MODEL2=gpt-5
OPENAI_BASE_URL=https://gms.ssafy.io/gmsapi/api.openai.com/v1

# Embedding 설정
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_BASE_URL=https://gms.ssafy.io/gmsapi/api.openai.com/v1/embeddings

# Gemini API (이미지 생성용)
GEMINI_API_KEY=YOUR_GEMINI_API_KEY

# AWS S3 설정 (파일 업로드용)
AWS_ACCESS_KEY_ID=YOUR_AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY=YOUR_AWS_SECRET_ACCESS_KEY
AWS_REGION=ap-northeast-2
S3_BUCKET_NAME=captain-echo-files

# 데이터베이스 설정
DB_HOST=YOUR_EC2_IP
DB_PORT=5432
DB_NAME=captain_echo
DB_USER=doonki
DB_PASSWORD=YOUR_DB_PASSWORD

# DATABASE_URL (배포 환경 - EC2_Main 서버 PostgreSQL)
DATABASE_URL=postgresql://doonki:YOUR_DB_PASSWORD@YOUR_EC2_IP:5432/captain_echo

# DATABASE_URL (Docker 환경용 - 컨테이너 이름 사용)
# DATABASE_URL=postgresql://doonki:YOUR_DB_PASSWORD@postgres:5432/captain_echo

# DATABASE_URL (로컬 개발 환경용 - localhost 사용)
# DATABASE_URL=postgresql://doonki:YOUR_DB_PASSWORD@localhost:5432/captain_echo

# FastAPI 설정
API_PORT=8000
DEBUG=True

# EC2_Main Backend 연동
BACKEND_URL=http://YOUR_EC2_IP:8080

# Loki 로깅 (선택사항)
LOKI_URL=http://localhost:3100

# CrewAI 설정
CREW_VERBOSE=True
CREW_MEMORY=True
```

### 3.2 .env 파일 생성 명령어

**방법 1: 직접 편집**
```bash
cd ~/ai-service
nano .env
# 위 내용 복사 → Ctrl+Shift+V 붙여넣기
# Ctrl+O (저장), Enter, Ctrl+X (종료)
```

**방법 2: cat으로 생성**
```bash
cd ~/ai-service
cat > .env << 'EOF'
# ==============================================
# Captain Echo AI Service 환경변수
# ==============================================

# OpenAI API 설정 (GMS 플랫폼)
OPENAI_API_KEY=YOUR_OPENAI_API_KEY
OPENAI_MODEL=gpt-4o
OPENAI_MODEL2=gpt-5
OPENAI_BASE_URL=https://gms.ssafy.io/gmsapi/api.openai.com/v1

# Embedding 설정
EMBEDDING_MODEL=text-embedding-3-small
EMBEDDING_BASE_URL=https://gms.ssafy.io/gmsapi/api.openai.com/v1/embeddings

# Gemini API (이미지 생성용)
GEMINI_API_KEY=YOUR_GEMINI_API_KEY

# AWS S3 설정 (파일 업로드용)
AWS_ACCESS_KEY_ID=YOUR_AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY=YOUR_AWS_SECRET_ACCESS_KEY
AWS_REGION=ap-northeast-2
S3_BUCKET_NAME=captain-echo-files

# 데이터베이스 설정
DB_HOST=YOUR_EC2_IP
DB_PORT=5432
DB_NAME=captain_echo
DB_USER=doonki
DB_PASSWORD=YOUR_DB_PASSWORD

# DATABASE_URL (배포 환경 - EC2_Main 서버 PostgreSQL)
DATABASE_URL=postgresql://doonki:YOUR_DB_PASSWORD@YOUR_EC2_IP:5432/captain_echo

# FastAPI 설정
API_PORT=8000
DEBUG=True

# EC2_Main Backend 연동
BACKEND_URL=http://YOUR_EC2_IP:8080

# CrewAI 설정
CREW_VERBOSE=True
CREW_MEMORY=True
EOF
```

### 3.3 환경변수 확인

```bash
# .env 파일 존재 확인
ls -la ~/ai-service/.env

# 내용 확인 (민감 정보 주의)
cat ~/ai-service/.env | grep -v "KEY\|PASSWORD"

# DATABASE_URL 확인
cat ~/ai-service/.env | grep DATABASE_URL
# 출력: DATABASE_URL=postgresql://doonki:YOUR_DB_PASSWORD@YOUR_EC2_IP:5432/captain_echo
```

---

## 4. PostgreSQL 연결 설정

### 4.1 연결 정보

| 항목 | 값 |
|-----|---|
| **호스트** | YOUR_EC2_IP |
| **포트** | 5432 |
| **데이터베이스** | captain_echo |
| **사용자** | doonki |
| **비밀번호** | YOUR_DB_PASSWORD |
| **연결 문자열** | `postgresql://doonki:YOUR_DB_PASSWORD@YOUR_EC2_IP:5432/captain_echo` |

### 4.2 EC2_Main Security Group 설정 필수

**⚠️ AI 서버에서 PostgreSQL 접근하려면 EC2_Main Security Group 설정 필요**

**AWS Console 작업 (EC2_Main 서버 담당자가 진행):**

1. EC2 Dashboard → Instances → EC2_Main 선택
2. Security 탭 → Security Group 클릭
3. Inbound rules → Edit inbound rules
4. Add rule:
   - **Type**: PostgreSQL
   - **Port**: 5432
   - **Source**:
     - `k13d101.p.ssafy.io`의 Public IP (보안 - 권장)
     - 또는 `0.0.0.0/0` (간편 - 덜 안전)
5. Save rules

**설정 확인:**
```bash
# EC2_Main에서 Security Group 확인
aws ec2 describe-security-groups \
  --group-ids <security-group-id> \
  --query 'SecurityGroups[0].IpPermissions[?ToPort==`5432`]'
```

### 4.3 PostgreSQL 연결 테스트

#### psql 명령어로 테스트
```bash
# psql 설치 (없는 경우)
sudo apt-get update
sudo apt-get install -y postgresql-client

# 연결 테스트
psql -h YOUR_EC2_IP -U doonki -d captain_echo -p 5432
# 비밀번호 입력: YOUR_DB_PASSWORD

# 성공하면 postgres 프롬프트 나옴:
# captain_echo=>
```

#### 연결 성공 시 테스트 쿼리
```sql
-- PostgreSQL 버전 확인
SELECT version();

-- 데이터베이스 확인
\l

-- 테이블 목록 확인
\dt

-- day_problem 테이블 구조 확인
\d day_problem

-- 테이블 데이터 확인
SELECT COUNT(*) FROM day_problem;

-- 종료
\q
```

#### Python으로 연결 테스트
```bash
python3 << 'PYEOF'
import psycopg2
from psycopg2 import sql

try:
    # 연결 생성
    conn = psycopg2.connect(
        host='YOUR_EC2_IP',
        port=5432,
        database='captain_echo',
        user='doonki',
        password='YOUR_DB_PASSWORD'
    )
    print('✅ PostgreSQL 연결 성공!')

    # 커서 생성
    cursor = conn.cursor()

    # 버전 확인
    cursor.execute('SELECT version();')
    version = cursor.fetchone()[0]
    print(f'PostgreSQL 버전: {version[:50]}...')

    # 테이블 확인
    cursor.execute("""
        SELECT table_name
        FROM information_schema.tables
        WHERE table_schema = 'public'
        ORDER BY table_name;
    """)
    tables = cursor.fetchall()
    print(f'\n테이블 수: {len(tables)}')
    print('테이블 목록:')
    for table in tables[:10]:  # 처음 10개만 표시
        print(f'  - {table[0]}')

    # day_problem 테이블 데이터 확인
    cursor.execute('SELECT COUNT(*) FROM day_problem;')
    count = cursor.fetchone()[0]
    print(f'\nday_problem 테이블 레코드 수: {count}')

    # 연결 종료
    cursor.close()
    conn.close()
    print('\n✅ 테스트 완료!')

except psycopg2.Error as e:
    print(f'❌ PostgreSQL 오류: {e}')
except Exception as e:
    print(f'❌ 연결 실패: {e}')
PYEOF
```

### 4.4 연결 실패 시 문제 해결

#### 문제 1: Connection refused
```bash
# EC2_Main PostgreSQL 컨테이너 상태 확인 (EC2_Main에서 실행)
ssh ubuntu@YOUR_EC2_IP
docker ps | grep postgres
docker logs postgres --tail 50

# PostgreSQL 실행 여부
sudo systemctl status postgresql  # 또는 docker ps
```

#### 문제 2: Connection timed out
```bash
# Security Group 확인
# → AWS Console에서 5432 포트 오픈 확인

# 방화벽 확인 (EC2_Main)
ssh ubuntu@YOUR_EC2_IP
sudo iptables -L -n | grep 5432
sudo ufw status
```

#### 문제 3: Authentication failed
```bash
# 비밀번호 확인
# → YOUR_DB_PASSWORD

# EC2_Main에서 직접 접속 테스트
ssh ubuntu@YOUR_EC2_IP
docker exec -it postgres psql -U doonki -d captain_echo
```

#### 문제 4: Database does not exist
```bash
# 데이터베이스 존재 확인 (EC2_Main)
ssh ubuntu@YOUR_EC2_IP
docker exec -it postgres psql -U doonki -d postgres -c "\l"

# captain_echo 데이터베이스가 없으면 생성
docker exec -it postgres psql -U doonki -d postgres -c "CREATE DATABASE captain_echo;"
```

---

## 5. AWS S3 설정 확인

### 5.1 S3 버킷 정보

| 항목 | 값 |
|-----|---|
| **버킷 이름** | captain-echo-files |
| **리전** | ap-northeast-2 (Seoul) |
| **Public Access** | 활성화 (읽기 전용) |
| **IAM User** | captain-echo-s3-uploader |
| **Access Key ID** | YOUR_AWS_ACCESS_KEY_ID |
| **Secret Access Key** | YOUR_AWS_SECRET_ACCESS_KEY |

### 5.2 S3 연결 테스트

#### boto3로 연결 테스트
```bash
# boto3 설치 확인
python3 -c "import boto3; print(f'boto3 version: {boto3.__version__}')"

# S3 연결 테스트
python3 << 'PYEOF'
import boto3
from botocore.exceptions import ClientError
import os
from dotenv import load_dotenv

# .env 로드
load_dotenv('/home/ubuntu/ai-service/.env')  # 경로 수정 필요 시

AWS_ACCESS_KEY_ID = os.getenv('AWS_ACCESS_KEY_ID')
AWS_SECRET_ACCESS_KEY = os.getenv('AWS_SECRET_ACCESS_KEY')
AWS_REGION = os.getenv('AWS_REGION', 'ap-northeast-2')
S3_BUCKET_NAME = os.getenv('S3_BUCKET_NAME', 'captain-echo-files')

print('='*70)
print('[TEST] S3 Connection Test')
print('='*70)

# AWS 자격증명 확인
if not AWS_ACCESS_KEY_ID or not AWS_SECRET_ACCESS_KEY:
    print('[ERROR] AWS credentials not found!')
    print('        Please check .env file')
    exit(1)

print(f'\n[OK] AWS Configuration:')
print(f'     - Access Key ID: {AWS_ACCESS_KEY_ID[:10]}... (masked)')
print(f'     - Region: {AWS_REGION}')
print(f'     - Bucket: {S3_BUCKET_NAME}')

# S3 클라이언트 생성
try:
    s3_client = boto3.client(
        's3',
        aws_access_key_id=AWS_ACCESS_KEY_ID,
        aws_secret_access_key=AWS_SECRET_ACCESS_KEY,
        region_name=AWS_REGION
    )
    print('\n[OK] S3 client created successfully!')
except Exception as e:
    print(f'\n[ERROR] Failed to create S3 client: {e}')
    exit(1)

# 버킷 존재 확인
print(f'\n[CHECK] Verifying bucket "{S3_BUCKET_NAME}"...')
try:
    s3_client.head_bucket(Bucket=S3_BUCKET_NAME)
    print(f'[OK] Bucket "{S3_BUCKET_NAME}" exists!')
except ClientError as e:
    error_code = e.response['Error']['Code']
    if error_code == '404':
        print(f'[ERROR] Bucket "{S3_BUCKET_NAME}" not found!')
        exit(1)
    elif error_code == '403':
        print(f'[ERROR] Access denied to bucket "{S3_BUCKET_NAME}"!')
        exit(1)
    else:
        print(f'[ERROR] Unexpected error: [{error_code}] {e.response["Error"]["Message"]}')
        exit(1)

# 테스트 파일 업로드
print(f'\n[UPLOAD] Testing file upload...')
test_content = b'Captain Echo AI Server Test File'
test_key = 'test/ai_server_connection_test.txt'

try:
    s3_client.put_object(
        Bucket=S3_BUCKET_NAME,
        Key=test_key,
        Body=test_content,
        ContentType='text/plain'
    )

    test_url = f'https://{S3_BUCKET_NAME}.s3.{AWS_REGION}.amazonaws.com/{test_key}'
    print(f'[OK] Test file uploaded successfully!')
    print(f'     URL: {test_url}')

except ClientError as e:
    error_code = e.response['Error']['Code']
    print(f'[ERROR] Upload failed: [{error_code}] {e.response["Error"]["Message"]}')
    exit(1)

# 업로드된 파일 삭제
print(f'\n[DELETE] Cleaning up test file...')
try:
    s3_client.delete_object(
        Bucket=S3_BUCKET_NAME,
        Key=test_key
    )
    print(f'[OK] Test file deleted successfully!')
except Exception as e:
    print(f'[WARN] Delete failed (can be ignored): {e}')

print('\n' + '='*70)
print('[SUCCESS] S3 Connection Test Passed!')
print('='*70)
PYEOF
```

#### 기존 파일 목록 확인
```bash
# 업로드된 이미지 목록 확인
python3 << 'PYEOF'
import boto3
import os
from dotenv import load_dotenv

load_dotenv('/home/ubuntu/ai-service/.env')

s3_client = boto3.client(
    's3',
    aws_access_key_id=os.getenv('AWS_ACCESS_KEY_ID'),
    aws_secret_access_key=os.getenv('AWS_SECRET_ACCESS_KEY'),
    region_name=os.getenv('AWS_REGION', 'ap-northeast-2')
)

bucket_name = os.getenv('S3_BUCKET_NAME', 'captain-echo-files')

# problems/images/ 디렉토리 파일 목록
print('='*70)
print('S3 Bucket Files: problems/images/')
print('='*70)

response = s3_client.list_objects_v2(
    Bucket=bucket_name,
    Prefix='problems/images/',
    MaxKeys=10
)

if 'Contents' in response:
    print(f'\nTotal files: {response["KeyCount"]}')
    print('\nFirst 10 files:')
    for obj in response['Contents']:
        size_mb = obj['Size'] / (1024 * 1024)
        print(f'  - {obj["Key"]}: {size_mb:.2f} MB')
else:
    print('\n[WARN] No files found in problems/images/')

print('='*70)
PYEOF
```

### 5.3 S3 Public URL 테스트

```bash
# 샘플 이미지 URL 브라우저에서 접근 가능 여부 확인
curl -I "https://captain-echo-files.s3.ap-northeast-2.amazonaws.com/problems/images/가방_20251109152928099924.png"

# 기대 출력: HTTP/1.1 200 OK
# Content-Type: image/png
```

---

## 6. AI Service 배포

### 6.1 프로젝트 구조 확인

```bash
cd ~/ai-service
tree -L 2 -I '__pycache__|*.pyc'

# 기대 출력:
# ai-service/
# ├── .env                          ← 환경변수 파일
# ├── requirements.txt              ← Python 패키지
# ├── Dockerfile                    ← Docker 이미지 빌드
# ├── docker-compose.yml            ← Docker Compose 설정
# ├── app/
# │   ├── main.py                   ← FastAPI 앱
# │   ├── src/
# │   │   ├── api/                  ← API 라우터
# │   │   ├── service/              ← 비즈니스 로직
# │   │   └── utils/                ← 유틸리티 (s3.py, settings.py)
# │   └── ...
# └── ...
```

### 6.2 Docker 이미지 빌드

#### requirements.txt 확인
```bash
# 필수 패키지 확인
cd ~/ai-service
cat requirements.txt | grep -E "fastapi|uvicorn|psycopg2|boto3|openai|google-generativeai"

# 기대 출력:
# fastapi>=0.115.0
# uvicorn>=0.31.0
# psycopg2-binary==2.9.11
# boto3>=1.35.0
# openai>=1.40.0
# google-generativeai>=0.8.0
```

#### Docker 이미지 빌드
```bash
cd ~/ai-service

# Docker 이미지 빌드
docker build -t captain-echo-ai:latest .

# 빌드 성공 확인
docker images | grep captain-echo-ai
```

### 6.3 Docker Compose로 실행

#### docker-compose.yml 확인
```bash
cat ~/ai-service/docker-compose.yml
```

#### 서비스 시작
```bash
cd ~/ai-service

# 기존 컨테이너 중지 (있는 경우)
docker compose down

# 서비스 시작 (백그라운드)
docker compose up -d

# 로그 확인
docker compose logs -f

# 컨테이너 상태 확인
docker compose ps
```

#### 예상 출력
```
NAME                COMMAND                  SERVICE             STATUS              PORTS
ai-service          "uvicorn app.main:ap…"   ai-service          Up 10 seconds       0.0.0.0:8000->8000/tcp
```

### 6.4 서비스 Health Check

```bash
# FastAPI 기본 엔드포인트 확인
curl http://localhost:8000

# Health 엔드포인트 (구현된 경우)
curl http://localhost:8000/health

# API 문서 접근
curl http://localhost:8000/docs
# 브라우저: http://k13d101.p.ssafy.io:8000/docs
```

---

## 7. 연결 테스트

### 7.1 전체 통합 테스트

#### 테스트 스크립트 실행
```bash
cd ~/ai-service

# 통합 테스트 스크립트 생성
cat > test_integration.sh << 'TESTEOF'
#!/bin/bash

echo "======================================================================="
echo "Captain Echo AI Service Integration Test"
echo "======================================================================="

# 1. PostgreSQL 연결 테스트
echo -e "\n[1/4] PostgreSQL Connection Test..."
python3 << 'PYEOF'
import psycopg2
try:
    conn = psycopg2.connect('postgresql://doonki:YOUR_DB_PASSWORD@YOUR_EC2_IP:5432/captain_echo')
    print('  [OK] PostgreSQL connected')
    conn.close()
except Exception as e:
    print(f'  [FAIL] PostgreSQL error: {e}')
    exit(1)
PYEOF

# 2. S3 연결 테스트
echo -e "\n[2/4] S3 Connection Test..."
python3 << 'PYEOF'
import boto3
import os
from dotenv import load_dotenv
load_dotenv()
try:
    s3 = boto3.client('s3',
        aws_access_key_id=os.getenv('AWS_ACCESS_KEY_ID'),
        aws_secret_access_key=os.getenv('AWS_SECRET_ACCESS_KEY'),
        region_name=os.getenv('AWS_REGION'))
    s3.head_bucket(Bucket=os.getenv('S3_BUCKET_NAME'))
    print('  [OK] S3 connected')
except Exception as e:
    print(f'  [FAIL] S3 error: {e}')
    exit(1)
PYEOF

# 3. FastAPI 서비스 확인
echo -e "\n[3/4] FastAPI Service Test..."
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8000)
if [ "$HTTP_CODE" -eq 200 ]; then
    echo "  [OK] FastAPI service running (HTTP $HTTP_CODE)"
else
    echo "  [FAIL] FastAPI service error (HTTP $HTTP_CODE)"
    exit 1
fi

# 4. OpenAI API 테스트 (선택사항)
echo -e "\n[4/4] OpenAI API Test..."
python3 << 'PYEOF'
import os
from dotenv import load_dotenv
load_dotenv()
api_key = os.getenv('OPENAI_API_KEY')
if api_key and api_key != 'your-gms-api-key-here':
    print('  [OK] OpenAI API Key configured')
else:
    print('  [SKIP] OpenAI API Key not configured')
PYEOF

echo -e "\n======================================================================="
echo "Integration Test Completed!"
echo "======================================================================="
TESTEOF

# 실행 권한 부여
chmod +x test_integration.sh

# 테스트 실행
./test_integration.sh
```

### 7.2 API 엔드포인트 테스트

#### 문제 생성 API 테스트 (예시)
```bash
# POST /api/problems/generate
curl -X POST http://localhost:8000/api/problems/generate \
  -H "Content-Type: application/json" \
  -d '{
    "studentId": 1,
    "problemText": "가방",
    "adventureType": "WORD_READING"
  }' | jq

# 기대 응답:
# {
#   "problemId": 123,
#   "problemText": "가방",
#   "imageUrl": "https://captain-echo-files.s3.ap-northeast-2.amazonaws.com/problems/images/20251110_abc123.png",
#   "soundUrl": "https://captain-echo-files.s3.ap-northeast-2.amazonaws.com/problems/sound/20251110_abc123.mp3"
# }
```

### 7.3 로그 모니터링

```bash
# 실시간 로그 확인
docker compose logs -f ai-service

# 최근 100줄 로그
docker compose logs --tail 100 ai-service

# 에러 로그만 확인
docker compose logs ai-service | grep -i error
```

---

## 8. 문제 해결

### 8.1 일반적인 문제

#### 문제: "ModuleNotFoundError: No module named 'XXX'"
```bash
# 패키지 재설치
docker compose down
docker compose build --no-cache
docker compose up -d
```

#### 문제: "Connection to database failed"
```bash
# 1. Security Group 확인 (AWS Console)
# 2. PostgreSQL 컨테이너 상태 확인 (EC2_Main)
ssh ubuntu@YOUR_EC2_IP
docker ps | grep postgres

# 3. 네트워크 연결 테스트
telnet YOUR_EC2_IP 5432
# 또는
nc -zv YOUR_EC2_IP 5432
```

#### 문제: "S3 Upload failed: AccessDenied"
```bash
# AWS Credentials 확인
cat ~/ai-service/.env | grep AWS_ACCESS_KEY_ID

# IAM 권한 확인 (AWS Console)
# → AmazonS3FullAccess 정책 있는지 확인
```

#### 문제: "Port 8000 already in use"
```bash
# 포트 사용 중인 프로세스 확인
sudo lsof -i :8000

# 프로세스 종료
sudo kill -9 <PID>

# 또는 다른 포트 사용
# .env 파일에서 API_PORT=8001로 변경
```

### 8.2 디버깅 도구

#### 컨테이너 내부 접속
```bash
# 컨테이너 쉘 접속
docker compose exec ai-service bash

# Python 인터프리터 실행
docker compose exec ai-service python3

# 환경변수 확인
docker compose exec ai-service env | grep DATABASE_URL
```

#### 수동 Python 스크립트 실행
```bash
# S3 업로드 함수 테스트
docker compose exec ai-service python3 << 'PYEOF'
from app.src.utils.s3 import upload_to_s3
import base64

# 샘플 데이터
test_data = b'Test image content'
test_base64 = base64.b64encode(test_data).decode()

# S3 업로드
url = upload_to_s3(test_base64, 'test/', 'txt')
print(f'Uploaded: {url}')
PYEOF
```

### 8.3 로그 분석

```bash
# 에러 패턴 분석
docker compose logs ai-service | grep -E "(ERROR|CRITICAL|Exception|Traceback)"

# 특정 시간대 로그
docker compose logs --since 10m ai-service

# 로그 파일로 저장
docker compose logs ai-service > ai-service.log
```

---

## 9. API 엔드포인트

### 9.1 FastAPI 문서

- **Swagger UI**: http://k13d101.p.ssafy.io:8000/docs
- **ReDoc**: http://k13d101.p.ssafy.io:8000/redoc
- **OpenAPI JSON**: http://k13d101.p.ssafy.io:8000/openapi.json

### 9.2 예상 엔드포인트 (구현 상태 확인 필요)

#### Health Check
```
GET /health
GET /
```

#### 문제 생성
```
POST /api/problems/generate
Body: {
  "studentId": int,
  "problemText": string,
  "adventureType": "WORD_READING" | "PHONEME_SEGMENTATION" | ...
}
```

#### TTS 생성
```
POST /api/tts/generate
Body: {
  "text": string,
  "studentId": int
}
```

#### 이미지 생성
```
POST /api/images/generate
Body: {
  "prompt": string,
  "problemText": string
}
```

---

## 10. 체크리스트

### 10.1 배포 전 체크리스트

- [ ] `.env` 파일 생성 및 확인
- [ ] AWS S3 연결 테스트 통과
- [ ] PostgreSQL 연결 테스트 통과
- [ ] `requirements.txt` 패키지 설치 완료
- [ ] Docker 이미지 빌드 성공
- [ ] Docker Compose 서비스 시작 성공
- [ ] Health Check 엔드포인트 응답 확인
- [ ] EC2_Main Security Group 5432 포트 오픈

### 10.2 배포 후 체크리스트

- [ ] FastAPI 서비스 정상 실행 (http://k13d101.p.ssafy.io:8000)
- [ ] Swagger UI 접근 가능
- [ ] PostgreSQL 연결 성공
- [ ] S3 업로드 테스트 성공
- [ ] 문제 생성 API 테스트 성공
- [ ] 로그 모니터링 정상
- [ ] Backend (YOUR_EC2_IP:8080)에서 AI Service 호출 가능

---

## 11. 참고 자료

### 11.1 파일 경로

```
AI Server (k13d101.p.ssafy.io)
├── /home/ubuntu/ai-service/
│   ├── .env                          ← 환경변수 (이 가이드 참고)
│   ├── requirements.txt              ← Python 패키지
│   ├── Dockerfile                    ← Docker 이미지
│   ├── docker-compose.yml            ← Docker Compose
│   ├── app/
│   │   ├── main.py                   ← FastAPI 앱
│   │   └── src/
│   │       ├── utils/
│   │       │   ├── s3.py            ← S3 업로드 함수
│   │       │   └── settings.py      ← 환경변수 로드
│   │       ├── api/
│   │       │   ├── tts_api.py       ← TTS 생성
│   │       │   └── gemini_api.py    ← 이미지 생성
│   │       └── service/
│   │           └── question_service.py  ← 문제 생성 로직
│   └── test_integration.sh           ← 통합 테스트 스크립트
```

### 11.2 주요 URL

- **AI Service**: http://k13d101.p.ssafy.io:8000
- **Backend**: http://YOUR_EC2_IP:8080
- **Frontend**: http://YOUR_EC2_IP
- **Swagger UI**: http://k13d101.p.ssafy.io:8000/docs
- **S3 Bucket**: https://captain-echo-files.s3.ap-northeast-2.amazonaws.com

### 11.3 연락처

- **프로젝트 코드**: S13P31D101
- **서버 관리자**: (담당자 정보 추가)
- **AI 담당**: (담당자 정보 추가)

---

**마지막 업데이트**: 2025-11-10
**작성자**: Claude AI Assistant
**버전**: 1.0
