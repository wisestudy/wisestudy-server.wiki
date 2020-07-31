>개발, 배포 실행환경 분리

## 1. config 디렉터리에 settings 디렉터리 생성

- base.py(공통), development.py(로컬 서버) , stage.py(테스트 서버), production.py(운영서버) secret.py(SECRET KEY 관리)파일들을 만들어 공통 환경은 base.py를 import하고 각각 환경에 맞추어서 settings파일을 수정
- 로컬 환경에서는 DEBUG=True ,  ALLOWED_HOSTS = []로 설정 값이 비어있으면 localhost의미 , 배포 환경에서는 DEBUG=True ,  ALLOWED_HOSTS = [*]로 설정

## 2. 환경별로 DATABASE 연동

| Environment | DBMS |
| --- | --- |
| development | SQLite3 |
| stage | Heroku-MySQL |
| production | AWS-rds |

## 3. config 디렉터리에 wsgi 디렉터리 생성 후  stage.py와 production.py 파일 생성

- Client <-> Web Server <-> WSGI server <-> Django
- DJANGO_SETTINGS_MODUL 환경 변수를 설정

## 4. manage.py 이슈

- manage.py에서 기본값으로 developmtnet.py로 지정하여서 migrate했을 시, SQLite3로 적용되는 형상 

### 해결방법
- default 값으로 development 환경으로 실행
- 환경변수로 등록한 Profile 값 읽어와서 세팅

## 5. heroku DB 데이터 값 확인 시 확인 불가 이슈

-  heroku  DB에 테스트 하려고 값을 넣었는데 값이 제대로 들어가지 않는 문제 발생
- 원인 : 해로쿠는 디폴트로 PostgreSQL을 쓰는데 DB 설정값을 해로쿠 디폴트 디비로 덮어쓰는 문제

### 해결방법
- DB 업데이트 코드(해로쿠 PostgreSQL DB로 덮어쓰는 코드)지움

## 6. 각 환경별로 PyCharm 터미널에서 실행 방법

- development 환경 :  python manage.py runserver 또는 python manage.py runserver --settings=config.settings.development
- stage 환경:  python manage.py runserver --settings=config.settings.stage
- production 환경:  python manage.py runserver --settings=config.settings.production

