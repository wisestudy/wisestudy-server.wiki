> "슬기로운 공부생활" 서버 개발을 위한 Docker 설치 및 실행 가이드 입니다.
>
> 사전조건: `git clone`이 되어 있어야 합니다.

## Table of Contents
- [Docker 구성요소](#Docker-구성요소)

---

### Docker 구성요소
- Base: CentOS 7
- Apps:
  - Python 3.6
  - Nginx 1.17
  - MySQL 5.7.30

### 사용 가이드

**Docker image 다운로드 방법**

1. Docker Hub 회원 가입
    - [Docker Hub site](https://hub.docker.com)
2. docker login
    - `docker login`
    - Docker hub에 가입한 계정/비밀번호 입력
3. docker-compose-pull-image.yml이 위치한 디렉터리로 이동
    - `cd {WORKSPACE}/docker`
4. docker-compose 실행
    - `docker-compose -f docker-compose-pull-image.yml up -d`
5. docker 컨테이너 실행 상태 확인
    - `docker ps -a` 또는 Docker 프로그램으로 확인

**Dockerfile build 후 사용 방법**

1. Docker 디렉터리로 이동
    - `cd {WORKSPACE}/docker`
2. dockerfile 빌드
    - `docker build -t wisestudy .`
3. docker-compose 실행
    - `docker-compose up -d`
4. docker 컨테이너 실행 상태 확인
    - `docker ps -a` 또는 Docker 프로그램으로 확인