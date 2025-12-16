# 온프레미스 LLM 서비스

Docker Compose를 활용한 Ollama와 OpenWebUI 기반 온프레미스 언어 모델 서비스입니다.

## 구성 요소

- **Ollama**: 언어 모델 서버 (포트: 11434)
- **OpenWebUI**: 웹 기반 사용자 인터페이스 (포트: 3000)

## 사전 요구사항

- Docker 및 Docker Compose 설치
- 최소 8GB RAM (모델에 따라 더 필요할 수 있음)
- GPU 지원 (선택사항, CPU만으로도 동작 가능)

## 설치 및 실행

### 1. 환경 변수 설정

```bash
cp .env.example .env
```

필요에 따라 `.env` 파일을 수정하세요.

### 2. 서비스 시작

```bash
docker-compose up -d
```

### 3. 서비스 접속

- **OpenWebUI**: http://localhost:3000
- **Ollama API**: http://localhost:11434

### 4. 서비스 중지

```bash
docker-compose down
```

## 모델 설치

Ollama에 모델을 설치하려면:

```bash
# 컨테이너 내부에서 실행
docker exec -it ollama ollama pull llama2

# 또는 호스트에서 직접 API 호출
curl http://localhost:11434/api/pull -d '{"name": "llama2"}'
```

설치된 모델은 `./models` 디렉토리에 저장됩니다.

## 볼륨 구조

- `./models`: Ollama 모델 저장소
- `./data/openwebui`: OpenWebUI 데이터 저장소 (대화 기록, 설정 등)

## 환경 변수

`.env` 파일에서 다음 환경 변수를 설정할 수 있습니다:

- `OLLAMA_HOST`: Ollama 서버 주소 (기본값: `0.0.0.0`)
- `OLLAMA_PORT`: Ollama 서버 포트 (기본값: `11434`)
- `OPENWEBUI_PORT`: OpenWebUI 포트 (기본값: `3000`)
- `OPENWEBUI_OLLAMA_BASE_URL`: Ollama API 엔드포인트 (기본값: `http://ollama:11434`)
- `WEBUI_SECRET_KEY`: OpenWebUI 보안 키 (선택사항)

## GPU 지원

GPU를 사용하려면 `docker-compose.yml` 파일에서 GPU 관련 주석을 해제하세요:

```yaml
deploy:
  resources:
    reservations:
      devices:
        - driver: nvidia
          count: all
          capabilities: [gpu]
```

또한 NVIDIA Container Toolkit이 설치되어 있어야 합니다.

## 문제 해결

### 포트 충돌

다른 서비스가 이미 포트를 사용 중인 경우, `.env` 파일에서 포트를 변경하세요.

### 모델 다운로드 실패

네트워크 연결을 확인하고, 필요시 프록시 설정을 구성하세요.

### 권한 문제

볼륨 디렉토리에 대한 권한이 없는 경우:

```bash
sudo chown -R $USER:$USER models data
```

## 향후 확장 계획

- vLLM 서비스 추가
- FastAPI 백엔드 추가
- Kubernetes 배포 매니페스트
- 로그 수집 시스템 (Loki, Promtail)
- 모델 변환 스크립트 (GGUF 변환)

## 라이선스

이 프로젝트는 교육 목적으로 구성되었습니다.

