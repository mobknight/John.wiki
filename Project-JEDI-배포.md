# Project JEDI
- John's Event Dashboard Interface

## Frontend
- https://github.com/mobknight/JEDI_Front
- Vue.js
- nginx

## Backend
- https://github.com/mobknight/JEDI_API
- Django Rest Framework
- gunicorn
- Dockerize!

# 배포 대상
## 어플리케이션 및 미들웨어
- Backend root에서 `docker build --tag jedi_api:1.0 .` 후 빌드된 도커 이미지
- Frontend root에서 `npm run build` 후 생성된 dist/
- nginx 공식 도커 이미지 (nginx:latest)
## 기타 파일
- docker-compose.yml
- DB 파일 (db.sqlite3)
- nginx.conf
- 