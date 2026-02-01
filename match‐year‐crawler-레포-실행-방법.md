
특정 년도의 전체 경기 일정을 크롤링하는 배치용 레포입니다 <br>
저는 메인 레포에서 사용하는 MySQL 컨테이너(DB)를 그대로 공유해서 실행했습니다

---

:one: **.env 작성**
- 메인 레포에서 사용하는 MySQL 컨테이너의 계정을 그대로 사용합니다
- 같은 도커 네트워크 안에서 mysql 컨테이너를 사용한다는 전제입니다
> [예시]
> DATABASE_LOCAL_URL=mysql<br>
> DATABASE_LOCAL_PORT=3306<br>
> DATABASE_LOCAL_USERNAME=root<br>
> DATABASE_LOCAL_PASSWORD=비밀번호<br>
> DATABASE_LOCAL_SCHEMA=sparta-tigers<br>
<br>

:two: **jar 재생성**
- 이미지 빌드 전에 반드시 jar 다시 생성
- `./gradlew clean bootJar`
<br>

:three: **도커 이미지 생성**
- Dockerfile이 있는 디렉토리에서 실행
- Playwright 기반 이미지 사용 중입니다
- `docker build -t match-crawler:local .`
<br>

:four: **docker-compose 로 컨테이너 실행**
- 메인 레포의 MySQL 컨테이너와 같은 네트워크를 사용하도록 설정했습니다
- `cd docker`
- `docker compose up -d`
이제 matche 테이블을 확인해보면 크롤링 완료된 것을 확인할 수 있습니다~!
<br>

---

### :star2:유의사항
- docker-compose.yml 에서 아래 옵션으로 크롤링 대상 연도를 지정합니다
- 해당 값 변경 시 원하는 연도의 경기 일정 크롤링 가능
> `command:`
> `  - --year=2026`
<br>

- 크롤러 레포의 모든 JPA 설정은 반드시 아래와 같이 유지해야 합니다 (create / update 사용 금지)
- 메인 레포의 Flyway 마이그레이션과 스키마가 달라질 수 있습니다
> ddl-auto: validate