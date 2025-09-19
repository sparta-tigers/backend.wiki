<br>

### ✅  **스키마 변경 = 마이그레이션 파일 추가** 
> - 각자 로컬에서 `ddl-auto=update` 대신 `ddl-auto=validate` 로 설정을 바꿔두었습니다.
> - 스키마 변경은 **SQL 파일**을 `src/main/resources/db/migration/` 폴더에 추가합니다.
> - 기존 DB가 있는 팀원들은 **baseline 옵션으로 V1이 자동 스킵**, 새로운 DB는 V1부터 실행됩니다.
<br>


## 🔧 사용 방법

### 1. 마이그레이션 파일 생성
> **⚠️ 반드시 이전 버전보다 숫자가 커야 합니다.**

<img width="765" height="443" alt="스크린샷 2025-09-19 오후 2 18 34" src="https://github.com/user-attachments/assets/45c5d96e-9e4e-486d-ab97-b0436cfb7c5f" />

* 파일명

  ```
  V<버전번호>__<설명>.sql
  ```
  ```
  V2__teams_symbol_url.sql
  ```
<br>

---
<br>


### 2. 파일 위치

```
src/main/resources/db/migration/
```
<br>


---
<br>


### 3. 내용 작성 (DDL 구문만 작성)

```sql
-- teams 테이블에 symbol_url 컬럼 추가 예시
ALTER TABLE teams ADD COLUMN symbol_url VARCHAR(2048);
UPDATE teams SET symbol_url = path WHERE path IS NOT NULL;
ALTER TABLE teams DROP COLUMN path;
```
<br>


---
<br>


### 4. 실행 흐름

* 애플리케이션 실행 시 Flyway가 자동으로 마이그레이션 실행
* 기존 DB → **V2부터 적용**
* 신규 DB → **V1부터 순차 실행**
<br>


---



