# Heroku 배포 이슈
> Heroku 배포간 발생한 이슈에 대해 기술합니다.

### 파일명 이슈
- Heroku에 deploy 후 프로젝트 빌드 과정에서 사용되는 requirements 파일명으로 인한 에러
```
[AS-IS]
requirement.txt
---
[TO-BE]
requirements.txt
```

### Procfile 내용 이슈
- **Procfile**: heroku에서 파이썬 애플리케이션 실행시 사용되는 파일, gunicorn 설정
- 해당 파일에서 프로젝트명 설정시 서버 세팅에 대한 폴더명을 기술해야함
```
[AS-IS]
web: gunicorn wisestudy-server.wsgi --log-file -
---
[TO-BE]
web: gunicorn config.wsgi --log-file -
```
- {PROJECT_NAME}.wsgi 부분에 서버가 실행되기 위한 설정들이 있는 폴더를 기술하여야 함
- 즉, settings.py가 있는 폴더명을 기술