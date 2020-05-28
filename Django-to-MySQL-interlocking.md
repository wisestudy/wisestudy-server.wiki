> "슬기로운 공부생활" 서버 개발을 위한 Django에 MySQL 연동 가이드 입니다.
>

## Table of Contents
- [연동 구성요소](#구성요소)

---

### Django to MySQL interlocking 구성요소
- Base: CentOS 7
- Apps:
  - Django 2.1
  - MySQL 5.7.30
  - PyMySQL 0.9.3

### 사용 가이드

**가상환경 만들기**
1. python virtualenv install
   - pip install virtualenv 
2. home/wisestudy로 경로 이동
   - cd ../home/wisestudy
3. python 가상환경 생성
   - virtualenv {가상환경이름}
4. 가상환경 들어가기
   - source {가상환경이름}/bin/activate
   - 가상환경에 진입했으면 ({가상환경이름}) [root@wisestudy-local wisestudy]# 이렇게 뜨면 진입 성공

   - 가상환경에서 빠져 나오려면 deactivate 명령어 입력

**Django , PyMySQL 설치**
1. Django 2.1 install
   - pip install django==2.1
1. PyMySQL 0.9.3 install
   - pip install pymysql==0.9.3
2. Django, PyMySQL 설치 확인
   - pip freeze > check.txt ; cat check.txt
   - 현재 가상환경에 설치된 파일들중 Django와 PyMySQL 설치 확인


**Django와 MySQL연동**



[Go Home](/wisestudy/wisestudy-server/wiki)

