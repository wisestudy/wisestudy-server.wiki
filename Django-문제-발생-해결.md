>"슬기로운 공부생활" 서버 개발을 작업하다가 문제 생긴 점 정리해보았습니다

## 1. DB migration이 갱신 되지 않는 현상

- models.py에서 category 테이블의 name2 컬럼을 추가하지 않고서 postman으로 POST 메서드로 name2:알고리즘 이라고 요청하였을때 응답이 404 에러발생하여 models.py를 갱신해도 계속 같은 에러 발생

### 해결 방법
- migration을 삭제하고 다시 생성한다.
 https://yuda.dev/216 참고
- 1번을 수행하고도 안될시 데이터베이스 삭제
db.sqlite3 삭제

---

## 2. api 응답시 한글 깨짐 현상

- postman으로 GET, POST 메서드로 전송하였을시 응답이 왔을때 한글이 깨지는 현상 발생

### 해결 방법
- views.py의 함수 리턴 해주는 return JsonReponse에 json_dumps_params 파라미터 추가하여 해결
: return JsonResponse(serializer.data, safe=False,  json_dumps_params={'ensure_ascii': False})
- 참고: https://stackoverflow.com/questions/34798703/creating-utf-8-jsonresponse-in-django

---

## 3. SQLITE3 -> MYSQL로 변경

- django에서 sqlite3 데이터베이스 접근이 안되어서 데이터베이스가 갱신이 잘 되었는지, 초기화가 잘 되었는지 확인하기위해서 db.sqlite을 확인하려는데 못읽어옴

### 해결 방법
- 기본 내장으로 되어있는 sqlite3를 MySql로 변경 (참고: https://myjamong.tistory.com/102)
- 도커파일 저장한 경로로 가서 docer-compose-mysql.yml 참고하여 django에서 settings.py의 DATABASE 설정변경

---

## 4. api 응답시 category_id 확인 불가

- postman으로 category 테이블의 데이터를 추가하고 요청시 api 응답결과에 category_id가 나오지 않고 추가한 데이터만 나오는 문제

### 해결 방법
- models.py 에서 장고는 기본키로 모델_id로 기본키를 추가해줘서 category_id 필드를 안만들었는데 category_id 필드를 추가
- serializers.py에서 category.id 필드 추가

### 추가 문제 발생
- mysql에서 각 테이블의 기본키인 id 필드들을 값이 자동 증가로 설정해놨는데 category_id의 값이 자동 증가하지않는 문제

    ### 해결 방법
    - models.py에 category_id의 데이터타입을 IntegerField ->AutoField로 변경

---

## 5. 문제5. 도커 활용 미숙 정리
- docker quick terminal을 켜서 도커를 킴
- docker login
- 도커가 위치한 경로로 이동( ~/ Documents/wisestudy-server/docker)
-  mysql 이미지 다운 docker-compose -f docker-compose-mysql.yml up -d
- 도커 상태 확인 docker ps -a
- 도커를 끄고 싶으면 docker-compose -f docker-compose-mysql.yml down 이렇게 하면 이미지 삭제 후 초기화
- 도커를 중지하고 싶으면 docker-compose -f docker-compose-mysql.yml stop 하고 docker ps -a로 상태 확인하면 STATUS에 Exited 되면 중지 된거
- 도커 다시 실행 하고싶으면 docker-compose -f docker-compose-mysql.yml start
#### 도커에 있는 mysql을 웹 상에서 mysql 확인하는 방법
1. cmd에서 C:\Users\qudan>docker-machine ls
2.  192.168.99.100 의 ip 주소 확인
3. 웹 상에서 192.168.99.100:8088 들어가면 mysql 확인 가능

---

## 6. IDE을 VS CODE ->  PyCharm으로 변경

### 이유 : VS CODE는 에러를 잘 못잡아줘서 불편함을 느낌

### PyCharm 셋팅
- pycharm 시작시 venv 셋팅(참고 https://uiandwe.tistory.com/1215)
- 모델별로 앱 관리 (참고 https://velog.io/@ddusi/django-2)
- runserver, migration, makemigrations를 쉽게 run 하기 위해 run 파일을 각각 생성 (edited) 

