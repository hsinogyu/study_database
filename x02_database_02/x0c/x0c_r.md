# 프로시저, 함수, 트리거

## 학습 목표

- 저장 프로시저, 저장 함수, 트리거가 각각 무엇이고 어떻게 다른지 설명할 수 있음
- 간단한 프로시저, 함수, 트리거를 만들고 호출·삭제할 수 있음 (`DELIMITER`가 필요한 이유 포함)
- 이 기능들이 예전에 많이 쓰였던 이유와, 요즘 비즈니스 로직을 DB에 두지 않는 이유를 설명할 수 있음
- 애플리케이션과 데이터베이스의 역할을 어떻게 나누는지 설명할 수 있음

> **이 글의 깊이** 요즘 실무에서는 잘 쓰지 않는 기능이라, 깊게 파기보다는 "이런 게 있고, 이래서 잘 안 쓴다" 정도를 목표로 함

---

## 1. 프로시저, 함수, 트리거 소개

### 데이터베이스 안의 작은 프로그램들

| 이름 | 정의 | 실행 방법 |
|---|---|---|
| 저장 프로시저 (Stored Procedure) | 이름을 붙여서 DB에 저장해둔 SQL 작업 묶음 | `CALL 프로시저명(...)`으로 직접 호출 |
| 저장 함수 (Stored Function) | 특정 계산을 해서 **반드시 값 하나를 반환**하는 프로그램 | SELECT 같은 SQL 문 안에서 내장 함수처럼 사용 |
| 트리거 (Trigger) | 특정 테이블에 특정 이벤트(INSERT, UPDATE, DELETE)가 일어나면 자동으로 실행되는 프로그램 | 직접 호출하지 않음. 이벤트가 생기면 DB가 알아서 실행 |

- 셋 다 DB 서버 안에 저장되고, DB 서버에서 실행된다는 공통점이 있음

### 왜 만들어졌을까

| 이유 | 설명 |
|---|---|
| 성능 | 애플리케이션이 SQL을 여러 번 나눠 보내는 대신 `CALL` 한 번으로 처리해서 네트워크 왕복을 줄임. 예전에는 애플리케이션 서버와 네트워크 성능이 지금보다 훨씬 떨어져서 이 장점이 컸음 |
| 코드 재사용과 중앙화 | 여러 애플리케이션이 같은 로직을 쓸 때 DB에 한 번만 만들어두고 다 같이 호출함. 로직을 바꿀 때도 한 곳만 고치면 됨 |
| 보안 | 사용자에게 테이블 직접 접근 권한 대신 프로시저 실행 권한만 줘서, 정해진 방식으로만 데이터를 다루게 할 수 있음 |

---

## 2. 저장 프로시저

### 실습 준비

```sql
drop table if exists logs;

create table logs (
    id int auto_increment primary key,
    description varchar(255),
    created_at datetime default current_timestamp
);
```

### DELIMITER가 필요한 이유

- 프로시저 본문에는 여러 SQL이 들어가고, 각각 세미콜론(`;`)으로 끝남
- 그런데 클라이언트는 세미콜론을 만나면 거기서 문장이 끝난 줄 알고 바로 서버로 보내버림 → 프로시저가 중간에 잘려서 에러가 남
- 그래서 `DELIMITER //`로 문장 끝 표시를 잠시 `//`로 바꾸고, 프로시저를 다 만든 뒤 `DELIMITER ;`로 원래대로 돌려놓음
- `DELIMITER`는 SQL 문법이 아니라 MySQL 클라이언트 도구가 처리하는 명령어임 → 애플리케이션 코드에서 실행할 때는 쓰지 않음

### 프로시저 생성

```sql
-- 구분자를 // 로 변경
delimiter //

create procedure sp_change_user_address(
    in user_id_param int,
    in new_address_param varchar(255)
)
begin
    -- 1. users 테이블의 주소 업데이트
    update users set address = new_address_param where user_id = user_id_param;

    -- 2. logs 테이블에 변경 이력 기록
    insert into logs (description)
    values (concat('User ID ', user_id_param, ' 주소 변경 ', new_address_param));
end //

-- 구분자를 다시 ; 로 원상 복구
delimiter ;
```

#### 코드 뜯어보기

- `in user_id_param int`: 호출할 때 값을 전달받는 입력(IN) 파라미터
- `begin ... end`: 프로시저 본문. 안의 SQL을 순서대로 실행함
- 결국 이 프로시저는 "주소 변경"과 "변경 이력 기록"이라는 두 작업을 이름 하나로 묶어둔 것임

> **주의** 파라미터 이름을 컬럼 이름과 똑같이 지으면 안 됨. MySQL은 이름이 겹치면 컬럼이 아니라 변수(파라미터)로 해석하기 때문에, 파라미터 이름이 `user_id`라면 `where user_id = user_id`가 파라미터끼리 비교하는 조건이 되어 모든 회원의 주소가 바뀌어 버릴 수 있음. 그래서 `_param` 같은 접미사를 붙여서 구분함

### 프로시저 호출과 삭제

```sql
-- 호출
call sp_change_user_address(2, '경기도 성남시2');

-- 결과 확인
select * from users where user_id = 2;  -- 주소가 바뀌어 있음
select * from logs;                      -- 'User ID 2 주소 변경 경기도 성남시2' 기록이 남아 있음

-- 삭제
drop procedure if exists sp_change_user_address;
```

### 파라미터 종류: IN, OUT, INOUT

| 종류 | 의미 |
|---|---|
| `IN` | 호출할 때 값을 전달받음 (아무것도 안 쓰면 IN) |
| `OUT` | 프로시저 안에서 값을 담아서 호출한 쪽으로 돌려줌 |
| `INOUT` | 값을 전달받고, 바꾼 값을 다시 돌려줌 |

```sql
delimiter //

create procedure sp_count_users(out user_count int)
begin
    select count(*) into user_count from users;
end //

delimiter ;

call sp_count_users(@cnt);  -- @cnt는 세션 변수
select @cnt;                -- 회원 수가 담겨 있음
```

- 프로시저는 반환값이 없어도 되고, 값을 돌려주고 싶으면 이렇게 OUT 파라미터나 SELECT 결과로 돌려줌

### 주의: 프로시저가 트랜잭션을 만들어주지는 않음

- 프로시저 안의 SQL들이 자동으로 하나의 트랜잭션으로 묶이는 게 아님
- autocommit이 켜져 있으면 UPDATE와 INSERT가 각각 따로 커밋됨 → INSERT가 실패해도 UPDATE는 이미 반영된 상태로 남음
- 두 작업을 정말 한 묶음으로 처리하려면 프로시저 안에서 `start transaction`과 `commit`을 직접 써야 함

---

## 3. 저장 함수

### 실습 준비

```sql
drop table if exists stored_items;

create table stored_items (
    item_id bigint auto_increment primary key,
    name varchar(255) not null,
    price int not null,
    discount_rate decimal(5, 2)
);

insert into stored_items (name, price, discount_rate) values
('고성능 노트북', 1500000, 10.00),
('무선 마우스', 25000, 20.00),
('기계식 키보드', 120000, 30.00),
('4K 모니터', 450000, 40.00),
('전동 높이조절 책상', 800000, 50.00);
```

### 함수 생성

```sql
delimiter //

create function fn_get_final_price(
    price_param int,
    discount_rate_param decimal(5, 2)
)
returns decimal(10, 2)  -- 반환 타입
deterministic           -- 같은 입력이면 항상 같은 결과
begin
    -- 최종 가격 = 가격 * (1 - 할인율 / 100)
    return price_param * (1 - discount_rate_param / 100);
end //

delimiter ;
```

#### 코드 뜯어보기

- `returns decimal(10, 2)`: 함수가 돌려줄 값의 타입. 함수는 반드시 값 하나를 반환해야 함
- `return ...`: 실제로 값을 돌려주는 부분
- 함수의 파라미터는 항상 입력(IN)이라서 `in`을 따로 쓰지 않음

#### DETERMINISTIC은 왜 붙였을까

- **DETERMINISTIC**: 같은 입력을 넣으면 항상 같은 결과가 나온다는 선언
    - 반대로 `NOW()`, `RAND()`처럼 실행할 때마다 결과가 달라지면 NOT DETERMINISTIC임
- MySQL 8.0은 바이너리 로그(복제와 복구에 쓰는 변경 기록)가 기본으로 켜져 있어서, 함수를 만들 때 `DETERMINISTIC`, `NO SQL`, `READS SQL DATA` 중 하나를 선언하지 않으면 에러(1418)가 남
- MySQL은 이 선언이 맞는지 검사하지 않고 그대로 믿기 때문에, 결과가 달라지는 함수에 DETERMINISTIC을 붙이면 안 됨

### 함수 사용

```sql
select
    name,
    price,
    discount_rate,
    fn_get_final_price(price, discount_rate) as final_price
from stored_items;
```

| name | price | discount_rate | final_price |
|---|---|---|---|
| 고성능 노트북 | 1500000 | 10.00 | 1350000.00 |
| 무선 마우스 | 25000 | 20.00 | 20000.00 |
| 기계식 키보드 | 120000 | 30.00 | 84000.00 |
| 4K 모니터 | 450000 | 40.00 | 270000.00 |
| 전동 높이조절 책상 | 800000 | 50.00 | 400000.00 |

- `concat`, `round` 같은 내장 함수처럼 SELECT 안에서 바로 쓸 수 있다는 게 함수의 장점임

### 함수 삭제

```sql
drop function if exists fn_get_final_price;
```

### 프로시저 vs 함수

| 구분 | 저장 프로시저 | 저장 함수 |
|---|---|---|
| 호출 방법 | `CALL`로 단독 호출 | SELECT, WHERE 같은 SQL 문 안에서 사용 |
| 반환값 | 없어도 됨 (OUT 파라미터나 조회 결과로 돌려줄 수 있음) | 반드시 값 하나를 `RETURN`으로 반환 |
| 파라미터 | IN, OUT, INOUT | IN만 가능 |
| 주 용도 | 데이터 변경을 포함한 여러 작업을 묶어서 실행 | 값을 계산해서 돌려주기 |
| 트랜잭션 제어 | 안에서 `start transaction`, `commit` 사용 가능 | 안에서 `commit`, `rollback` 사용 불가 |

---

## 4. 트리거

### 실습 준비

```sql
-- 이번 실습을 위한 탈퇴 회원 테이블
drop table if exists retired_users;

create table retired_users (
    id bigint primary key,
    name varchar(255) not null,
    email varchar(255) not null,
    retired_date date not null
);

-- 기존 탈퇴 회원 데이터
insert into retired_users (id, name, email, retired_date) values
(1, '션', 'sean@example.com', '2024-12-31'),
(7, '아이작 뉴턴', 'newton@example.com', '2025-01-10');
```

### 트리거 생성

```sql
delimiter //

create trigger trg_backup_user
before delete on users      -- users에서 DELETE가 실행되기 직전에
for each row                -- 삭제되는 행마다 한 번씩
begin
    insert into retired_users (id, name, email, retired_date)
    values (old.user_id, old.name, old.email, curdate());  -- old = 삭제되기 전의 행
end //

delimiter ;
```

#### 트리거 문법 뜯어보기

- 실행 시점(BEFORE / AFTER)과 이벤트(INSERT / UPDATE / DELETE)를 조합해서 언제 실행할지 정함

| 시점 | 의미 | 예시 |
|---|---|---|
| `BEFORE` | 이벤트가 실행되기 직전 | 저장하기 전에 값을 검사하거나 고치기 |
| `AFTER` | 이벤트가 실행된 직후 | 변경이 끝난 뒤 이력 남기기 |

- `for each row`: 영향을 받는 행마다 한 번씩 실행됨. 10개 행을 지우면 트리거도 10번 실행됨
- `OLD`와 `NEW`로 변경 전후의 행에 접근할 수 있음

| 이벤트 | OLD | NEW |
|---|---|---|
| INSERT | 없음 | 새로 들어올 행 |
| UPDATE | 수정 전 행 | 수정 후 행 |
| DELETE | 삭제될 행 | 없음 |

### 트리거 동작 확인

```sql
delete from users where user_id = 5;

select * from retired_users;  -- 5번 회원이 오늘 날짜로 백업되어 있음
```

- DELETE만 실행했는데, 트리거가 알아서 retired_users에 백업을 남김

### 트리거 삭제

```sql
drop trigger if exists trg_backup_user;
```

### 트리거를 쓸 때 주의할 점

- **보이지 않는 곳에서 실행됨**
    - 코드에는 DELETE 한 줄뿐인데 다른 테이블에 데이터가 생김 → 트리거가 있는 걸 모르면 동작을 이해하기 어려움 (CASCADE를 조심하는 이유와 같음)
- **원래 쿼리와 같은 트랜잭션으로 묶임**
    - 트리거가 실패하면 원래 쿼리도 실패함
    - 반대로 원래 쿼리가 실패하면(예: 주문이 있는 회원이라 외래 키 때문에 삭제 실패) 트리거가 한 작업도 같이 취소됨
- **대량 작업에서 느려짐**
    - 행마다 실행되기 때문에 한 번에 많은 행을 바꾸면 트리거도 그만큼 많이 실행됨
- **외래 키 CASCADE로 지워지는 행에는 실행되지 않음**
    - 예를 들어 회원 삭제가 CASCADE로 주문까지 지워도, orders에 걸린 DELETE 트리거는 동작하지 않음

---

## 5. 데이터베이스 로직의 함정과 현대적 대안

### 요즘 잘 쓰지 않는 이유

#### 1. 유지보수가 어려움 (어디에 로직이 있지?)

- 로직이 애플리케이션 코드와 DB에 흩어져 있어서, 문제가 생기면 어디부터 봐야 할지 알기 어려움
- DB 안의 로직은 버전 관리, 코드 리뷰, 단위 테스트, 디버깅을 적용하기가 애플리케이션 코드보다 훨씬 불편함

#### 2. 성능과 확장성 문제 (누가 일을 해야 할까?)

- **DB 병목**: 비즈니스 로직까지 DB에 몰리면, DB 서버의 CPU가 데이터 입출력에 더해 로직 처리까지 떠안아서 과부하가 걸림
- **확장성 차이**: 애플리케이션 서버는 서버를 여러 대로 늘리는 수평 확장이 쉬운데, DB는 수평 확장 비용이 매우 큼 → 일은 늘리기 쉬운 애플리케이션 서버가 하는 게 유리함

#### 3. 특정 DB에 종속됨 (한 번 종속되면 빠져나오기 어려움)

- DB마다 프로시저 문법이 다름 (MySQL, 오라클의 PL/SQL, PostgreSQL의 PL/pgSQL 등)
- 나중에 DB를 바꾸려면 프로시저, 함수, 트리거를 전부 새 문법으로 다시 짜야 함

### 현대의 대안: 역할을 명확히 나누기

| 계층 | 담당하는 일 |
|---|---|
| 애플리케이션 | 비즈니스 로직, 데이터 가공, 조건 처리, 절차 제어 등 판단이 필요한 모든 처리 |
| 데이터베이스 | 데이터 저장과 조회, 제약 조건을 통한 무결성 보장, 트랜잭션 관리처럼 데이터 본연의 역할 |

#### 실습 예제를 애플리케이션으로 옮긴다면

| DB 기능 | 애플리케이션에서는 |
|---|---|
| 프로시저: 주소 변경 + 이력 기록 | 서비스 메서드 하나에서 두 작업을 처리하고 `@Transactional`로 묶음 |
| 함수: 최종 가격 계산 | 상품 객체에 가격 계산 메서드를 두고 거기서 계산함 |
| 트리거: 탈퇴 회원 백업 | 탈퇴 처리 메서드에서 백업 저장을 명시적으로 함 (또는 소프트 삭제) |

### 그래도 알아둬야 하는 이유

- 오래된 시스템(레거시)에는 프로시저와 트리거로 짜인 로직이 아직 많이 남아 있어서, 유지보수하다 보면 만날 수 있음
- 대량 데이터 이관이나 일회성 배치 작업처럼 DB 안에서 처리하는 게 편한 경우에는 지금도 씀
- 처음 보는 DB라면 숨어 있는 로직이 있는지 먼저 확인해보는 게 좋음

```sql
show procedure status where db = 'my_shop2';  -- 프로시저 목록
show function status where db = 'my_shop2';   -- 함수 목록
show triggers from my_shop2;                  -- 트리거 목록
show create procedure sp_change_user_address; -- 프로시저 정의 보기
```

---

## 정리

### 프로시저, 함수, 트리거란

- 셋 다 DB 서버 안에 저장되어 DB에서 실행되는 작은 프로그램임
- 저장 프로시저는 여러 SQL을 이름 하나로 묶어둔 것으로 `CALL`로 호출하고, 저장 함수는 계산 결과를 반드시 하나 반환하며 SQL 문 안에서 내장 함수처럼 씀
- 트리거는 특정 테이블에 INSERT, UPDATE, DELETE가 일어나면 직접 호출하지 않아도 DB가 자동으로 실행함
- 예전에는 네트워크 왕복을 줄이는 성능 이점, 여러 애플리케이션이 로직을 함께 쓰는 재사용성, 테이블 대신 실행 권한만 주는 보안 때문에 많이 썼음

### 만들고 쓰는 법

- 본문에 세미콜론이 여러 개 들어가기 때문에, 만들기 전에 `DELIMITER //`로 문장 끝 표시를 바꾸고 다 만든 뒤 `DELIMITER ;`로 되돌림
- 프로시저는 IN, OUT, INOUT 파라미터를 쓸 수 있고 반환값이 없어도 되며, 안의 SQL들이 자동으로 하나의 트랜잭션이 되지는 않음
- 함수는 파라미터가 IN뿐이고 `RETURNS`로 반환 타입을 정하며, MySQL 8.0에서는 `DETERMINISTIC` 같은 특성을 선언해야 만들 수 있음
- 파라미터 이름이 컬럼 이름과 같으면 컬럼 대신 파라미터로 해석되므로, `_param` 같은 접미사로 구분함

### 트리거

- 실행 시점(BEFORE, AFTER)과 이벤트(INSERT, UPDATE, DELETE)를 정하고, `FOR EACH ROW`로 영향받는 행마다 실행됨
- `OLD`는 변경 전 행, `NEW`는 변경 후 행을 가리킴 (INSERT에는 NEW만, DELETE에는 OLD만 있음)
- 원래 쿼리와 같은 트랜잭션으로 묶여서 둘 중 하나가 실패하면 함께 취소되고, 외래 키 CASCADE로 지워지는 행에는 실행되지 않음
- 코드에 드러나지 않는 곳에서 데이터를 바꾸기 때문에 동작을 파악하기 어려움

### 현대에는 잘 쓰지 않는 이유와 대안

- 로직이 DB와 코드에 흩어져서 찾고 테스트하기 어렵고, DB에 일이 몰리면 확장하기 어려운 DB가 병목이 되며, DB마다 문법이 달라 특정 DB에 묶이게 됨
- 그래서 비즈니스 로직은 수평 확장이 쉬운 애플리케이션이 맡고, DB는 데이터 저장·조회, 제약 조건, 트랜잭션 관리라는 본연의 역할에 집중함
- 그래도 레거시 시스템이나 대량 데이터 이관에서는 만날 수 있으니, 개념과 확인 방법(`show triggers` 등)은 알아두면 좋음