# 13주차 Docker 실습 — 이미지와 컨테이너
 
웹서비스설계 (2) 한국어 분반 · 202212270 최준혁
 
제공된 Dockerfile로 nginx 기반 이미지를 만들고, 컨테이너 실행·포트 연결·파일 격리·재시작과 재생성·v1→v2 변경을 확인한 실습입니다.
 
## 파일 구성
 
| 파일 | 설명 |
|---|---|
| `Dockerfile` | `FROM nginx:1.28-alpine` 위에 `index.html`을 `/usr/share/nginx/html/index.html`로 복사 |
| `.dockerignore` | `Dockerfile`, `index.html`만 빌드 컨텍스트에 포함하고 나머지는 제외 |
| `index.html` | 실습 6에서 제목을 v1 → v2로 수정한 페이지 |
| `README.md` | 이 문서 |
 
## 실행 환경
 
- Windows 11 Pro x64, WSL(Ubuntu) 터미널
- Docker Desktop 4.70.0 (Client / Server 29.4.0, linux/amd64)
 
## 실행 방법
 
`Dockerfile`과 `index.html`이 있는 폴더에서 실행합니다.
 
```bash
docker pull nginx:1.28-alpine
 
# v1 (index.html 제목이 "Release v1 is online."인 상태)
docker build -t wsd13ko:v1 .
docker run -d --name wsd13ko-a -p 127.0.0.1:18381:80 wsd13ko:v1
# 브라우저: http://127.0.0.1:18381
 
# v2 (index.html 제목을 "Release v2 is online."으로 수정한 뒤)
docker build -t wsd13ko:v2 .
docker run -d --name wsd13ko-v2 -p 127.0.0.1:18383:80 wsd13ko:v2
# 브라우저: http://127.0.0.1:18383
```
 
| 컨테이너 | 이미지 | 호스트 포트 → 컨테이너 포트 |
|---|---|---|
| wsd13ko-a | wsd13ko:v1 | 127.0.0.1:18381 → 80 |
| wsd13ko-b | wsd13ko:v1 | 127.0.0.1:18382 → 80 |
| wsd13ko-v2 | wsd13ko:v2 | 127.0.0.1:18383 → 80 |
 
## v1 → v2 변경 내용
 
`index.html`의 제목 한 줄만 바꿨습니다.
 
```diff
- <h1>Release v1 is online.</h1>
+ <h1>Release v2 is online.</h1>
```
 
로컬 파일을 고쳐도 이미 실행 중인 `wsd13ko-a`(v1 이미지)는 바뀌지 않았습니다. v2 이미지를 새로 빌드하고 새 컨테이너를 실행했을 때 18383번 포트에서만 v2 문구가 보였습니다.
 
| 이미지 | 이미지 ID |
|---|---|
| wsd13ko:v1 | b3c451016f8d |
| wsd13ko:v2 | e69d406c7bbf |
 
## 정리
 
실습이 끝난 뒤 이 실습에서 만든 컨테이너 3개와 이미지 태그 2개만 정리했습니다.
 
```bash
docker stop wsd13ko-a wsd13ko-b wsd13ko-v2
docker rm wsd13ko-a wsd13ko-b wsd13ko-v2
docker image rm wsd13ko:v1 wsd13ko:v2
docker ps -a --filter name=wsd13ko-   # 결과 없음
docker image ls wsd13ko               # 결과 없음
```
 
기본 이미지 `nginx:1.28-alpine`은 남겨 두었습니다. 실습 과정과 캡처는 보고서 PDF에 있습니다.
 