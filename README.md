# Week13 Docker 실습 (wsd13ko)

웹서비스설계 13주차 한국어 분반 Docker 실습입니다.
nginx:1.28-alpine 이미지 위에 `index.html` 한 개를 복사해 정적 웹페이지를 서비스합니다.

## 파일 구성
- `Dockerfile`: nginx:1.28-alpine을 베이스로 `index.html`을 `/usr/share/nginx/html/`에 복사
- `.dockerignore`: 빌드 컨텍스트에서 제외할 파일 목록
- `index.html`: 실습용 웹페이지 (v1 → v2 문구 수정)

## 실행 방법
Docker Desktop(Linux 컨테이너)을 켜고, 이 폴더에서 PowerShell을 엽니다.

### v1 빌드와 실행 (컨테이너 A)
```powershell
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
```
브라우저에서 http://127.0.0.1:18381 접속 → `Release v1 is online.`

### 같은 이미지로 컨테이너 B 실행
```powershell
docker run -d --name wsd13ko-b -p 127.0.0.1:18382:80 wsd13ko:v1
```
http://127.0.0.1:18382 접속

### v2 빌드와 실행
```powershell
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
```
http://127.0.0.1:18383 접속 → `Release v2 is online.`

### 정리
```powershell
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
```

## 포트
| 컨테이너 | 호스트 포트 | 컨테이너 포트 |
|---|---|---|
| A (v1) | 18381 | 80 |
| B (v1) | 18382 | 80 |
| v2 | 18383 | 80 |

## v1 → v2 변경 내용
- `index.html`의 `<h1>` 문구만 수정했습니다.
  - v1: `Release v1 is online.`
  - v2: `Release v2 is online.`
- 변경 확인: 커밋 `v1: initial` → `v2: update heading` (커밋 이력 참고)
- 로컬 파일만 수정해서는 실행 중인 컨테이너 A가 바뀌지 않았고, `docker build`로 새 이미지(v2)를 만들고 `docker run`으로 새 컨테이너를 실행해야 v2가 표시되었습니다.
