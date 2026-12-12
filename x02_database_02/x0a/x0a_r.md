# 데이터 무결성

## 학습 목표

- 데이터 무결성이 무엇이고, 애플리케이션 검증만으로는 부족해서 **DB에서도 지켜야 하는 이유**를 설명할 수 있음
- NOT NULL, UNIQUE, PRIMARY KEY, DEFAULT, CHECK 제약 조건이 각각 어떤 역할을 하는지 설명하고 테이블에 적용할 수 있음
- 외래 키가 **참조 무결성**을 지키는 원리와 ON DELETE / ON UPDATE 옵션(RESTRICT, CASCADE, SET NULL)의 차이를 설명할 수 있음
- 제약 조건을 어겼을 때 나오는 에러 메시지를 보고 어떤 규칙을 어겼는지 파악할 수 있음
- 실무에서 CASCADE를 신중하게 쓰는 이유를 설명할 수 있음

---

## 1. 데이터 무결성이 중요한 이유

### Garbage In, Garbage Out

- 쓰레기가 들어가면 쓰레기가 나온다는 컴퓨터 과학의 유명한 격언임 (GIGO)
- 잘못된 데이터가 DB에 저장되는 순간, 그 데이터를 기반으로 한 분석, 보고서, 애플리케이션 동작이 전부 신뢰를 잃고 심각한 오류로 이어짐

### 쓰레기 데이터가 초래하는 문제

| 문제 | 예시 |
|---|---|
| 잘못된 비즈니스 결정 | 매출액이 음수로 찍힌 보고서를 믿고 다음 달 사업 계획을 세울 수는 없음 |
| 치명적인 시스템 오류 | 상품 가격은 항상 양수라고 가정하고 짠 코드가 음수 가격을 만나는 순간 예외를 던지며 멈춰버릴 수 있음 |
| 데이터 불일치 | users에서 탈퇴한 회원을 지웠는데 orders에 그 회원의 주문이 그대로 남아서, 주인 없는 "유령 주문"이 떠돌아다님 |

### 쓰레기 데이터는 누가 막아야 할까

- 1차적으로는 데이터가 처음 들어오는 애플리케이션에서 검증해야 함
- 하지만 애플리케이션 검증만으로는 부족함
    - 애플리케이션에 아직 발견하지 못한 버그가 있을 수 있음
    - 여러 애플리케이션(서비스 서버, 관리자 페이지, 배치 프로그램 등)이 하나의 DB에 접근할 수 있음
    - 개발자나 관리자가 DB에 직접 접속해서 SQL로 데이터를 고칠 수 있음

> **결론** 어떤 경로로 데이터가 들어오든 막을 수 있도록, DB를 데이터를 지키는 **최후의 보루**로 만들어야 함

- 애플리케이션 검증은 사용자에게 친절한 에러 메시지를 주는 1차 방어선이고, DB 제약 조건은 어떤 상황에서도 규칙을 지키는 최후의 방어선임 → 둘 중 하나만 고르는 게 아니라 둘 다 필요함

### 데이터 무결성과 제약 조건

- **데이터 무결성**(Data Integrity): 데이터의 정확성, 일관성, 유효성을 유지하려는 성질
- **제약 조건**(Constraints): 데이터 무결성을 DB가 강제하도록 테이블이나 컬럼에 거는 규칙
- 제약 조건은 INSERT, UPDATE, DELETE가 일어날 때마다 "이 규칙을 어기면 절대 안 돼!"라고 막아서는 문지기 역할을 함
    - price 컬럼에는 0 이상의 값만 받고, 음수를 넣으려는 시도는 거부함
    - email 컬럼에는 중복 값을 받지 않고, 이미 가입된 이메일은 거부함
    - orders 테이블의 user_id에는 users 테이블에 실제로 있는 user_id만 받고, 유령 회원의 주문은 거부함

### 무결성의 종류

| 종류 | 의미 | 지키는 방법 |
|---|---|---|
| 개체 무결성 | 모든 행은 고유하게 식별할 수 있어야 함 | PRIMARY KEY |
| 참조 무결성 | 다른 테이블을 참조하는 값은 실제로 존재하는 값이어야 함 | FOREIGN KEY |
| 도메인 무결성 | 컬럼 값은 정해진 타입과 범위 안에 있어야 함 | 데이터 타입, NOT NULL, CHECK, DEFAULT |

- 여기에 "이메일은 중복되면 안 됨" 같은 규칙을 UNIQUE로 지키는 것까지 더해서 데이터를 보호함

### 이 글에서 다룰 제약 조건

| 제약 조건 | 역할 | 예시 |
|---|---|---|
| NOT NULL | NULL 값을 막음 | 이메일은 반드시 입력해야 함 |
| UNIQUE | 중복 값을 막음 | 같은 이메일로 두 번 가입할 수 없음 |
| PRIMARY KEY | 행을 대표하는 식별자 (NOT NULL + UNIQUE) | user_id는 비어 있거나 겹칠 수 없음 |
| DEFAULT | 값을 안 넣으면 기본값을 채움 | 주문 상태를 안 넣으면 'PENDING' |
| FOREIGN KEY | 존재하지 않는 대상을 참조하는 것을 막음 | 없는 회원의 주문은 만들 수 없음 |
| CHECK | 조건식에 맞지 않는 값을 막음 | 가격은 0 이상이어야 함 |

---

## 2. 기본 제약 조건

### NOT NULL: NULL 값 방지

- 역할: 해당 컬럼에 NULL이 저장되는 걸 허용하지 않음 → 반드시 필요한 정보가 빠지는 걸 막음
- 문법: `email VARCHAR(255) NOT NULL`

#### 위반 시나리오

- 회원 가입 필수 정보인 이메일을 실수로 NULL로 넣어보면

```sql
insert into users(name, email) values('냐옹이', null);
-- SQL Error [1048] [23000]: Column 'email' cannot be null
```

- email 컬럼은 NULL일 수 없다는 명확한 에러와 함께 INSERT가 거부됨

### UNIQUE: 중복 값 방지

- 역할: 해당 컬럼의 값은 테이블 안에서 반드시 고유해야 함 → 중복 데이터가 쌓이는 걸 막음
- 문법: `email VARCHAR(255) UNIQUE`

#### 위반 시나리오

- 이미 가입된 이메일로 다시 가입해보면

```sql
insert into users(name, email, address) values('가짜 션', 'sean@example.com', '서울시 어딘가');
-- SQL Error [1062] [23000]: Duplicate entry 'sean@example.com' for key 'users.email'
```

- `users.email` 키에서 값이 중복됐다는 에러와 함께 INSERT가 거부됨

#### 알아두면 좋은 것

- UNIQUE 컬럼에도 **NULL은 여러 개 들어갈 수 있음**. NULL은 "값이 없음"이라서 NULL끼리 같다고 보지 않기 때문임 → NULL까지 막으려면 `NOT NULL UNIQUE`로 같이 씀
- MySQL은 UNIQUE 제약 조건을 걸면 중복 검사를 빠르게 하려고 인덱스를 자동으로 만듦 (그래서 에러 메시지에 `for key`가 나옴)
- 여러 컬럼을 묶어서 **조합**이 중복되지 않게 할 수도 있음

```sql
-- 한 회원이 같은 상품을 장바구니에 두 번 담지 못하게 하기
create table cart_items (
    cart_item_id bigint auto_increment primary key,
    user_id bigint not null,
    product_id bigint not null,
    quantity int not null,
    constraint uk_cart_items_user_product unique (user_id, product_id)
);
```

### PRIMARY KEY: 행의 대표 식별자

- 역할: 테이블의 각 행을 고유하게 식별하는 **대표 키**
    - NOT NULL과 UNIQUE의 특징을 모두 가짐 → 기본 키 값은 절대 NULL일 수 없고, 절대 중복될 수 없음
- 특징: 테이블당 **딱 하나만** 만들 수 있음
    - 하나의 기본 키를 여러 컬럼으로 구성할 수는 있음 (복합 기본 키)
    - MySQL(InnoDB)은 기본 키를 기준으로 데이터를 정렬해서 저장하고 기본 키 인덱스를 자동으로 만들기 때문에, 성능에도 매우 중요함
- 문법: `user_id BIGINT PRIMARY KEY`

#### 위반 시나리오

- 이미 있는 user_id 1번으로 새 데이터를 넣어보면

```sql
insert into users(user_id, name, email) values (1, '누군가', 'someone@example.com');
-- SQL Error [1062] [23000]: Duplicate entry '1' for key 'users.PRIMARY'
```

- 그럼 user_id에 NULL을 넣으면?
    - users 테이블의 user_id는 `AUTO_INCREMENT`를 쓰고 있음
    - `AUTO_INCREMENT` 컬럼에 NULL을 넣으면 에러 대신 다음 번호가 자동으로 들어감
    - `AUTO_INCREMENT`가 없는 기본 키라면 `Column 'user_id' cannot be null` 에러로 거부됨

> **참고** 기본 키로는 이메일처럼 의미 있는 값(자연 키)보다 의미 없는 일련번호(대리 키, `AUTO_INCREMENT`)를 많이 씀. 의미 있는 값은 언젠가 바뀔 수 있는데, 기본 키가 바뀌면 그걸 참조하는 다른 테이블까지 전부 영향을 받기 때문임

### DEFAULT: 기본값 설정

- 역할: 값을 명시적으로 입력하지 않았을 때 자동으로 들어갈 기본값을 정함
    - 엄밀히 말하면 무결성을 강제하는 규칙이라기보다는, 데이터 누락을 막고 입력을 편하게 해주는 기능임
- 문법: `status VARCHAR(50) DEFAULT 'PENDING'`

```sql
create table orders (
    -- (다른 컬럼은 생략)
    order_date datetime default current_timestamp,  -- 안 넣으면 현재 시각
    status varchar(50) default 'PENDING'            -- 안 넣으면 'PENDING'
);
```

#### 활용 시나리오

```sql
insert into orders(user_id, product_id, quantity) values(2, 2, 1);
select * from orders;
```

- status를 넣지 않았는데 `'PENDING'`이 들어가 있고, order_date에는 주문한 시각이 들어가 있음

#### 주의: NULL을 직접 넣으면 기본값이 안 들어감

- 기본값은 INSERT에서 **컬럼을 아예 생략했을 때**만 들어감
- NULL을 직접 넣으면 기본값이 아니라 NULL이 그대로 들어감 (NULL을 허용하는 컬럼이라면)

```sql
insert into orders(user_id, product_id, quantity, status) values(2, 2, 1, null);
-- status에는 'PENDING'이 아니라 NULL이 들어감
```

- 그래서 실무에서는 `status varchar(50) not null default 'PENDING'`처럼 **NOT NULL과 DEFAULT를 같이** 쓰는 경우가 많음

---

## 3. 외래 키 제약 조건

### 참조 무결성

- **참조 무결성**: 두 테이블의 관계가 항상 유효하고 일관된 상태를 유지해야 한다는 원칙
- 예: orders 테이블의 user_id는 반드시 users 테이블에 실제로 존재하는 user_id만 참조해야 함
- 이런 테이블 간의 관계 무결성을 강제하는 가장 강력한 제약 조건이 바로 **외래 키**(FOREIGN KEY)임

### 외래 키 문법

```sql
constraint fk_orders_users          -- 제약 조건 이름
    foreign key (user_id)           -- 자식 테이블(orders)의 컬럼
    references users (user_id)      -- 부모 테이블(users)의 컬럼
```

- 참조하는 쪽(orders)을 **자식 테이블**, 참조당하는 쪽(users)을 **부모 테이블**이라고 함
- 부모 쪽 컬럼은 보통 기본 키(또는 UNIQUE)이고, 자식 컬럼과 데이터 타입이 같아야 함
- MySQL은 외래 키 검사를 빠르게 하려고 자식 테이블의 외래 키 컬럼에 인덱스를 자동으로 만듦

### 외래 키의 역할: 유령 데이터 막기

| 상황 | 외래 키가 막는 것 |
|---|---|
| 자식(orders)에 INSERT, UPDATE | 부모(users)에 없는 user_id를 넣는 것 → 유령 주문 생성 방지 |
| 부모(users)에서 DELETE, UPDATE | 자식(orders)이 참조 중인 user_id를 지우거나 바꾸는 것 → 기존 주문이 유령 주문이 되는 것 방지 |

#### 위반 시나리오 1: 유령 주문 생성

```sql
insert into orders(user_id, product_id, quantity) values(999, 1, 1);
-- SQL Error [1452] [23000]: Cannot add or update a child row: a foreign key constraint fails
-- (`my_shop2`.`orders`, CONSTRAINT `fk_orders_users` FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`))
```

- 999번 회원이 users에 없어서 자식 행(주문)을 추가할 수 없다는 에러임

#### 위반 시나리오 2: 주문이 있는 회원 삭제

```sql
select * from orders where user_id = 1;  -- 1번 회원의 주문이 있음
delete from users where user_id = 1;
-- SQL Error [1451] [23000]: Cannot delete or update a parent row: a foreign key constraint fails
-- (`my_shop2`.`orders`, CONSTRAINT `fk_orders_users` FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`))
```

- 1번 회원을 참조하는 주문이 있어서 부모 행(회원)을 지울 수 없다는 에러임
- 주문이 있는 회원을 정말 지워야 한다면 **자식을 먼저 지우고, 그다음 부모를 지우면 됨**

```sql
delete from orders where user_id = 1;  -- 1. 자식(주문) 먼저
delete from users where user_id = 1;   -- 2. 그다음 부모(회원)
```

> **팁** 에러 메시지에 `child row`가 나오면 자식 쪽 문제(1452), `parent row`가 나오면 부모 쪽 문제(1451)임

### ON DELETE / ON UPDATE 옵션

- 참조 중인 부모 데이터의 삭제나 수정을 막는 게 기본 동작이고, 가장 안전한 정책임
- 하지만 비즈니스 규칙에 따라 다른 동작이 필요할 때도 있음
    - 예: "회원이 탈퇴하면 그 회원의 주문 기록도 함께 삭제되어야 한다"
- 이럴 때 외래 키에 `on delete`, `on update` 옵션을 붙임

| 옵션 | 부모 행을 삭제·수정하면 | 이럴 때 씀 |
|---|---|---|
| `RESTRICT` / `NO ACTION` | 참조하는 자식 행이 있으면 거부함. 옵션을 생략했을 때의 기본 동작 | 주문이 있는 회원은 탈퇴하지 못하게 할 때 |
| `CASCADE` | 참조하는 자식 행도 같이 삭제·수정됨 | 게시글을 지우면 댓글도 같이 지울 때 |
| `SET NULL` | 자식 행의 외래 키 값을 NULL로 바꿈 (자식 컬럼이 NULL을 허용해야 함) | 작성자가 탈퇴해도 게시글은 남기고 작성자만 비울 때 |

- MySQL에서는 `RESTRICT`와 `NO ACTION`이 똑같이 동작하고, 둘 다 옵션을 아예 안 쓴 것과 같음
- 표준 SQL의 `SET DEFAULT`는 MySQL(InnoDB)에서 지원하지 않음
- `on update`는 부모의 기본 키 값이 바뀔 때 동작하는데, 기본 키는 보통 `AUTO_INCREMENT`라서 바뀔 일이 거의 없음 → 주로 `on delete`를 신경 씀

### ON DELETE CASCADE 실습

```sql
-- 실습을 위해 기존 orders 테이블을 지우고 CASCADE 옵션을 넣어서 다시 만듦
drop table orders;

create table orders (
    order_id bigint auto_increment,
    user_id bigint not null,
    product_id bigint not null,
    order_date datetime default current_timestamp,
    quantity int not null,
    status varchar(50) default 'PENDING',
    primary key (order_id),
    constraint fk_orders_users foreign key (user_id)
        references users(user_id) on delete cascade,  -- CASCADE 옵션 추가
    constraint fk_orders_products foreign key (product_id)
        references products(product_id)
);

-- 주문 데이터 다시 입력
insert into orders(user_id, product_id, quantity, status) values
(1, 1, 1, 'COMPLETED'),
(1, 4, 2, 'COMPLETED'),
(2, 2, 1, 'SHIPPED');
```

```sql
delete from users where user_id = 1;
select * from orders where user_id = 1;  -- 조회 결과 없음
```

- 이번엔 에러 없이 1번 회원이 삭제되고, 1번 회원의 주문 2건도 같이 사라짐
- 편리하지만 **의도치 않은 대량 삭제**를 일으킬 수 있음 → 비즈니스 로직을 정확히 이해하고 신중에 신중을 기해서 써야 함

### 실무 이야기: CASCADE는 신중하게

- 실무에서는 CASCADE보다 **애플리케이션 계층에서 관련 데이터를 명시적으로 처리하는 방식**을 더 선호함
    - 자식 데이터부터 역순으로 하나씩 지우는 코드를 직접 작성함
- 이유
    - CASCADE는 코드에 보이지 않는 곳에서 삭제가 일어나서, 코드만 봐서는 무엇이 지워지는지 알기 어려움
    - 테이블이 여러 단계로 연결되어 있으면 삭제가 연쇄적으로 퍼져서 생각보다 훨씬 많은 데이터가 지워질 수 있음
    - 애플리케이션에서 처리하면 삭제 전 검증이나 로그 남기기 같은 작업을 함께 할 수 있음
- 주문 내역처럼 함부로 지우면 안 되는 데이터도 많아서, 실제로 지우지 않고 "탈퇴", "삭제됨" 같은 상태만 표시하는 **소프트 삭제**(soft delete)를 쓰는 경우도 많음
- 참고로 트래픽이 큰 서비스에서는 락과 성능 부담, 샤딩 같은 이유로 외래 키 제약 조건 자체를 걸지 않고 애플리케이션에서 참조 무결성을 관리하기도 함. 이건 팀마다 정책이 다름

---

## 4. CHECK 제약 조건

### 값의 내용에 대한 규칙

- 상품 가격(price)이나 재고 수량(stock_quantity)은 절대 음수일 수 없음
- 할인율(discount_rate)은 0%에서 100% 사이여야 함
- 하지만 NOT NULL은 값이 있는지만, UNIQUE는 값이 겹치는지만 볼 뿐이라 **값의 내용 자체는 검사할 수 없음** → 이럴 때 쓰는 게 CHECK

### CHECK 제약 조건의 역할과 문법

- 역할: INSERT, UPDATE가 일어날 때마다 지정한 조건식이 참인지 검사함
    - 조건식이 거짓이면 해당 데이터의 입력을 거부하고 에러를 발생시킴
- 문법: `CHECK (조건식)`

> **주의** MySQL은 **8.0.16부터** CHECK 제약 조건을 실제로 검사함. 그 전 버전은 문법만 받아주고 무시했기 때문에, 버전이 낮으면 CHECK를 걸어도 음수가 그냥 들어감

```sql
-- 실습을 위해 기존 테이블 삭제 (orders가 products를 참조하고 있어서 orders부터 지워야 함)
drop table if exists orders;
drop table if exists products;

-- CHECK 제약 조건을 넣어서 products 테이블 다시 만들기
create table products (
    product_id bigint auto_increment primary key,
    name varchar(255) not null,
    category varchar(100),
    price int not null check (price >= 0),
    stock_quantity int not null check (stock_quantity >= 0),
    discount_rate decimal(5, 2) default 0.00 check (discount_rate between 0.00 and 100.00)
);
```

#### 위반 시나리오

```sql
-- 가격에 음수를 넣는 경우
insert into products(name, category, price, stock_quantity)
values ('오류 상품', '전자기기', -5000, 10);
-- SQL Error [3819] [HY000]: Check constraint 'products_chk_1' is violated.

-- 할인율 범위를 벗어난 값을 넣는 경우
insert into products(name, category, price, stock_quantity, discount_rate)
values ('오류 상품', '전자기기', 55000, 10, 120.00);
-- SQL Error [3819] [HY000]: Check constraint 'products_chk_3' is violated.
```

- `products_chk_1`, `products_chk_3`은 이름을 따로 안 붙였을 때 MySQL이 자동으로 붙인 이름임 (`테이블명_chk_순번`)

### CHECK 제약 조건에 이름 붙이기

- 자동으로 붙은 `products_chk_1`만 봐서는 어떤 규칙을 어긴 건지 알기 어려움
- `constraint 이름 check (조건식)`으로 이름을 붙이면 에러 메시지만 보고도 원인을 바로 알 수 있고, 나중에 제약 조건을 지우거나 바꾸기도 쉬움

```sql
create table products (
    -- (다른 컬럼은 생략)
    price int not null,
    constraint chk_products_price check (price >= 0)
);
-- 위반하면: Check constraint 'chk_products_price' is violated.
```

- 제약 조건 이름은 보통 `pk_`, `fk_`, `uk_`, `chk_` 같은 접두사 + 테이블명 + 컬럼명으로 지음 (예: `fk_orders_users`, `uk_users_email`, `chk_products_price`)

### 알아두면 좋은 것

- **조건식 결과가 NULL이면 통과함**
    - CHECK는 결과가 거짓일 때만 거부하는데, NULL이 끼면 결과가 참도 거짓도 아닌 UNKNOWN이 돼서 통과함
    - 위 예제의 discount_rate는 NOT NULL이 없어서 NULL을 넣으면 그냥 들어감 → NULL도 막으려면 NOT NULL을 같이 써야 함
- **여러 컬럼을 비교하는 규칙**도 만들 수 있음
    - 이때는 컬럼 옆이 아니라 테이블 끝에 따로 적어야 함 (컬럼 옆에 쓴 CHECK는 그 컬럼만 참조할 수 있음)

```sql
create table events (
    event_id bigint auto_increment primary key,
    start_date date not null,
    end_date date not null,
    constraint chk_events_period check (end_date >= start_date)  -- 종료일은 시작일 이후
);
```

- 다른 테이블을 조회하는 서브쿼리나 `NOW()`처럼 실행할 때마다 결과가 달라지는 함수는 CHECK에 쓸 수 없음

---

## 5. 기존 테이블에 제약 조건 추가·삭제하기

- 테이블을 만들 때뿐 아니라, 이미 있는 테이블에도 `alter table`로 제약 조건을 추가하거나 지울 수 있음

```sql
-- 추가
alter table users add constraint uk_users_email unique (email);
alter table products add constraint chk_products_price check (price >= 0);
alter table orders add constraint fk_orders_users
    foreign key (user_id) references users(user_id);

-- 삭제
alter table users drop index uk_users_email;          -- UNIQUE는 인덱스로 만들어져서 drop index로 지움
alter table products drop check chk_products_price;
alter table orders drop foreign key fk_orders_users;
```

- NOT NULL과 DEFAULT는 컬럼 정의의 일부라서, `alter table users modify email varchar(255) not null;`처럼 컬럼 정의를 바꾸는 방식으로 추가함
- 이미 규칙을 어기는 데이터가 있으면 제약 조건 추가가 실패함 → 예를 들어 음수 가격이 하나라도 있으면 CHECK를 추가할 수 없으니 데이터를 먼저 정리해야 함
- 이름을 붙여뒀기 때문에 지울 때 바로 지정할 수 있음 → 제약 조건에 이름을 붙여야 하는 또 하나의 이유

---

## 정리

### 데이터 무결성이 중요한 이유

- 잘못된 데이터가 한 번 저장되면 그 데이터를 쓰는 분석, 보고서, 애플리케이션이 전부 틀어짐 (Garbage In, Garbage Out)
- 1차 검증은 애플리케이션에서 하지만 버그, 여러 애플리케이션, DB 직접 접속처럼 검증을 우회하는 경로가 있어서, DB가 최후의 보루가 되어야 함
- 데이터의 정확성, 일관성, 유효성을 유지하려는 성질을 데이터 무결성이라고 하고, DB가 이를 강제하도록 테이블에 거는 규칙이 제약 조건임
- 무결성은 크게 개체 무결성(PRIMARY KEY), 참조 무결성(FOREIGN KEY), 도메인 무결성(데이터 타입, NOT NULL, CHECK 등)으로 나눔

### 기본 제약 조건

- NOT NULL은 필수 값이 비는 걸 막고, UNIQUE는 값이 중복되는 걸 막음 (UNIQUE 컬럼이라도 NULL은 여러 개 들어갈 수 있음)
- PRIMARY KEY는 NOT NULL과 UNIQUE를 합친 행의 대표 식별자로, 테이블당 하나만 만들 수 있음 (여러 컬럼을 묶은 복합 키도 가능)
- `AUTO_INCREMENT` 기본 키에 NULL을 넣으면 에러 대신 다음 번호가 자동으로 들어감
- DEFAULT는 컬럼을 생략했을 때 기본값을 채워줌. NULL을 직접 넣으면 NULL이 들어가기 때문에 보통 NOT NULL과 같이 씀

### 외래 키 제약 조건

- 외래 키는 자식 테이블의 값이 부모 테이블에 실제로 있는 값만 참조하도록 강제해서 참조 무결성을 지킴
- 자식 쪽에서는 부모에 없는 값을 넣는 걸 막고(1452 에러), 부모 쪽에서는 자식이 참조 중인 행을 지우거나 바꾸는 걸 막음(1451 에러)
- 참조 중인 부모를 지우려면 자식을 먼저 지우고 부모를 지움

### ON DELETE / ON UPDATE 옵션

- 옵션을 생략하면 참조 중인 부모의 삭제·수정을 거부하는 게 기본 동작이고, MySQL에서는 RESTRICT, NO ACTION이 모두 이렇게 동작함
- CASCADE는 부모가 삭제·수정되면 자식도 같이 삭제·수정하고, SET NULL은 자식의 외래 키 값을 NULL로 바꿈 (자식 컬럼이 NULL을 허용해야 함)
- CASCADE는 보이지 않는 곳에서 대량 삭제를 일으킬 수 있어서, 실무에서는 애플리케이션에서 자식부터 명시적으로 지우거나 소프트 삭제를 쓰는 경우가 많음

### CHECK 제약 조건

- CHECK는 INSERT, UPDATE 때마다 조건식을 검사해서 값의 내용 자체를 제한함 (예: 가격은 0 이상, 할인율은 0에서 100 사이)
- MySQL은 8.0.16부터 CHECK를 실제로 검사하고, 그 전 버전은 문법만 받아주고 무시함
- 조건식 결과가 NULL(UNKNOWN)이면 통과하므로, NULL까지 막으려면 NOT NULL을 같이 써야 함
- 제약 조건에 이름을 붙이면 에러 메시지만 보고 원인을 알 수 있고, 나중에 `alter table`로 지우거나 바꾸기도 쉬움
