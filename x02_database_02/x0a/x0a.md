# 데이터 무결성

## 데이터 무결성이 중요한 이유

### 컴퓨터 과학의 격언
- Gabage In, Garbage Out(GIGO)
- 잘못된 데이터가 데이터베이스에 저장되는 순간, 그 데이터를 기반으로 한 모든 분석, 보고서, 그리고 애플리케이션의 동작은 신뢰를 잃고 심각한 오류를 야기하게 됨

### 쓰레기 데이터가 초래하는 재앙
- 잘못된 비즈니스 결정: 매출액이 음수로 찍힌 보고서를 믿고 다음 달 사업 계획을 세울 수는 없음
- 치명적인 시스템 오류: 애플리케이션 코드는 상품 가격이 항상 양수일 것이라고 가정하고 만들었는데, 음수 가격을 마주치는 순간 예외를 발생기키며 멈춰버릴 수 있음
- 데이터 불일치: users 테이블에서는 탈퇴한 고객을 삭제했는데, orders 테이블에는 그 고객의 주문 기록이 그대로 남아 "주인 없는 주문"이라는 유령 데이터가 되어 떠돌아다님

### 쓰레기 데이터에 대한 책임
- 1차적으로 데이터가 입력되는 애플리케이션에서 검증해야 함
    - 애플리케이션에 미처 발견하지 못한 버그가 있을 수 있음
    - 여러 다른 종류의 애플리케이션이 하나의 데이터베이스에 접근할 수도 있음
    - 개발자나 관리자가 데이터베이스에 직접 접속해서 데이터를 수정할 수 있음
    > 결론: 데이터베이스를 데이터를 지키는 최후의 보루로 만들어야 함
- 데이터의 정확성, 일관성, 유효성을 유지하려는 성질을 **데이터 무결성**이라고 함
- 데이터 무결성을 강제하기 위해, 테이블의 특정 컬럼을 설정하는 규칙이 **제약 조건(Constraints)**

### 제약 조건(Constraints)의 역할
- 데이터를 INSERT, UPDATE, DELETE 할 때, 이 규칙을 어기면 절대 안돼라고 외치는 문지기와 같음
    - price 컬럼에는 0이상의 값만 받도록 규칙을 정하고, 음수 값을 넣으려는 시도는 거부함
    - email 컬럼에는 중복된 값이 들어올 수 없도록 규칙을 정하고, 이미 가입된 이메일은 거부함
    - orders 테이블의 user_id는 반드시 users 테이블에 존재하는 user_id 값만 받도록 규칙을 정하고, 유령 회원의 주문은 거부함

---
## 기본 제약 조건

### NOT NULL: NULL 값 방지
- 역할: 해당 컬럼에 NULL 값이 저장되는 것을 허용하지 않음(반드시 필요한 정보가 누락되는 것을 막음)
- 문법 예시: `email VARCHAR(255) NOT NULL`

### 위반 시나리오
- 회원 가입 시 필수 정보인 이메일을 실수로 NULL로 입력하려고 시도해 보자
```sql
insert into users(name, email) values('냐옹이', null);
-- SQL Error [1048] [23000]: Column 'email' cannot be null
```
- 데이터베이스는 email 컬럼이 null일 수 없다는 명확한 에러 메시지를 반환함

### UNIQUE: 중복 값 방지
- 역할: 해당 컬럼에 들어가는 모든 값은 테이블 내에서 반드시 고유해야 함(중복 데이터 쌓임 방지)
- 문법 예시: `email VARCHAR(255) UNIQUE`

### 위반 시나리오
- 이미 가입한 이메일로 재가입
```sql
insert into users(name, email, address) values('가짜 션', 'sean@example.com', '서울시 어딘가');
-- SQL Error [1062] [23000]: Duplicate entry 'sean@example.com' for key 'users.email'
```
- users.email 키에 대해 중복되었다는 에러와 함게 insert를 거부함

### PRIMARY KEY(기본 키): 행의 대표 식별자
- 역할: 테이블의 각 행을 고유하게 식별할 수 있는 단 하나의 대표 키
    - not null과 unique 제약 조건의 특징을 모두 포함
    - 기본 키 컬럼은 절대 null일 수 없으면 절대 중복될 수 없음
- 특징: 테이블 당 오직 하나만 설정할 수 있으며, 이 기본 키를 기준으로 데이터가 저장되고 검색되므로 성능에도 매우 중요함(MySQL은 기본 키에 자동으로 고성능 인덱스를 생성함)
- 문법 예시: `user_id BIGINT PRIMARY KEY`

### 위반 시나리오
- 이미 존재하는 user_id 1번으로 새로운 데이터를 삽입하려고 하거나, id를 null로 삽입하려고 시도
```sql
insert into users(user_id, name, email) values (1, '누군가', 'someone@example.com');
-- SQL Error [1062] [23000]: Duplicate entry '1' for key 'users.PRIMARY'
```
- 참고로 users 테이블의 user_id는 AUTO_INCREMENT를 사용
- 따라서 자동 증가하는 값이기 때문에 null을 입력해도 값이 자동으로 입력됨
- AUTO_INCREMENT를 사용하지 않으면 null을 입력할 경우 거부함

### DEFAULT: 기본 값 설정
- 역할: 특정 컬럼에 값을 명시적으로 입력하지 않았을 겨우, 자동으로 설정된 기본값을 지정함
    - 엄밀히 말해 무결성을 강제하는 규칙이라기보다는 데이터 누락을 방지하고 입력을 편리하게 해주는 기능
- 문법 예시: `status VARCHAR(50) DEFAULT 'PENDING';
- 주문 테이블 DDL
```sql
create table orders(
    status varchar(50) default 'pending',
)
```

### 활용 시나리오
```sql
insert into orders(user_id, product_id, quantity) values(2, 2, 1);
select * from orders;
```
- pending으로 설정된 것을 확인할 수 있음

---
## 외래 키 제약 조건

### 참조 무결성
- **두 테이블의 관계가 항상 유효하고 일관된 상태를 유지해야 한다는 원칙**
- orders 테이블의 user_id 컬럼은 반드시 users 테이블에 실제로 존재하는 id 값만을 참조해야 함
- **이러한 테이블 간의 관계 무결성을 강제하는 가장 강력한 제약 조건이 바로 외래 키**

### 외래 키의 역할: 유령 데이터를 막아라
- 자식 테이블에 insert, update할 때: 부모 테이블(users)에 존재하지 않는 user_id 값을 자식 테이블(orders)의 user_id 컬럼에 넣으려는 시도를 막음 (유령 주문 생성 방지)
- 부모 테이블(users)에서 delete, update 할 때: 자식 테이블(orders)에서 참조하고 있는 user_id 값을 가진 행을 함부로 삭제하거나 변경하지 못하게 막음 (기존 주문을 유령 주문으로 만드는 것을 방지)

### 위반 시나리오
- 유령 주문 생성 시도
```sql
insert into orders(user_id, product_id, quantity) values(999, 1, 1);
-- SQL Error [1452] [23000]: Cannot add or update a child row: a foreign key constraint fails (`my_shop2`.`orders`, CONSTRAINT `fk_orders_users` FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`))
```

- 주문이 있는 고객 삭제 시도
```sql
select * from orders where user_id = 1;
delete from users where user_id = 1;
-- SQL Error [1451] [23000]: Cannot delete or update a parent row: a foreign key constraint fails (`my_shop2`.`orders`, CONSTRAINT `fk_orders_users` FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`))
```

- 주문이 있는 고객을 삭제하고 싶다면
    - 자식을 먼저 지우고
    - 부모를 지우기

### ON DELETE / ON UPDATE 옵션
- 데이터베이스가 부모 데이터의 삭제나 수정을 무조건 막는 것이 기본값(RESTRICT)이며 가장 안전한 정책
- 하지만 때로는 비즈니스 규칙에 따라 다른 정책이 필요할 수도 있음
- 회원이 탈퇴하면, 그 회원의 모든 주문 기록도 함께 삭제되어야 한다 같은 경우

- 이럴 때 사용하는 것이 외래 키의 on delete / on update 옵션
    - restrict(기본값): 자식 테이블에 참조하는 행이 있으면 부모 테이블의 행을 삭제/.수정할 수 없음
    - cascade: 부모 테이블의 행이 삭제/수정되면, 그를 참조하는 자식 테이블의 행도 함께 자동으로 삭제/수정
    - set null: 부모 테이블의 행이 삭제/수정되면, 자식 테이블의 해당 외래 키 컬럼 값을 null로 설정(단 이 옵션을 사용하려면 자식 테이블의 외래 키 컬럼이 null을 허용해야 함)

### on delete cascade 실습
```sql
-- 실습을 위해 기존 테이블 삭제 후 CASCADE 옵션으로 재생성
DROP TABLE orders;
CREATE TABLE orders (
order_id BIGINT AUTO_INCREMENT,
user_id BIGINT NOT NULL,
product_id BIGINT NOT NULL,
order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
quantity INT NOT NULL,
status VARCHAR(50) DEFAULT 'PENDING',
PRIMARY KEY (order_id),
CONSTRAINT fk_orders_users FOREIGN KEY (user_id)
REFERENCES users(user_id) ON DELETE CASCADE, -- CASCADE 옵션 추가
CONSTRAINT fk_orders_products FOREIGN KEY (product_id)
REFERENCES products(product_id)
);

-- 주문 데이터 다시 입력
INSERT INTO orders(user_id, product_id, quantity, status) VALUES
(1, 1, 1, 'COMPLETED'),
(1, 4, 2, 'COMPLETED'),
(2, 2, 1, 'SHIPPED');
```

```sql
delete from users where user_id = 1;
select * from orders where user_id = 1;
```
- CASCADE 옵션은 매우 편리하지만, 의도치 않은 대량의 데이터 삭제를 유발할 수 있으므로, 반드시 비즈니스 로직을 명확히 이해하고 신중에 신중을 가해서 사용

### CASCADE - 실무 이야기
- **애플리케이션 게층에서 명시적으로 관련된 데이터를 처리하는 방식이 더 선호됨**
- 명시적으로 각각 역순으로 삭제하는 방식을 사용함

---
## CHECK 제약 조건

### 내용 자체에 대한 규칙 적용
- 상품의 가격(price)이나 재고 수량(stock_quantity)은 절대 음수일 수 없음
- 할인율(discount_rate)은 0% ~ 100% 사이의 값이어야 함
> NOT NULL / UNIQUE 제약 조건으로 내용을 제약할 수는 없음

### CHECK 제약 조건의 역할과 문법
- 역할: insert / update가 일어날 때마다 지정된 조건식이 참인지를 검사함
    - 만약 조건식이 거짓이면 데이터베이스는 해당 데이터의 입력을 거부하고 에러를 발생시킴
- 문법: `chekc (조건식)`

```sql
-- 실습을 위해 기존 테이블들을 삭제한다.
DROP TABLE IF EXISTS orders;
DROP TABLE IF EXISTS products;
-- CHECK 제약 조건을 추가하여 products 테이블 재생성
CREATE TABLE products (
product_id BIGINT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(255) NOT NULL,
category VARCHAR(100),
price INT NOT NULL CHECK (price >= 0), -- 
stock_quantity INT NOT NULL CHECK (stock_quantity >= 0), -- 
discount_rate DECIMAL(5, 2) DEFAULT 0.00 CHECK (discount_rate BETWEEN 0.00
AND 100.00)
);
```

### 위반 시나리오
- 가격에 음수가 들어가는 경우
```sql
insert into products (name, category, price, stock_quantity)
values ('오류 상품', '전자기기', -5000, 10);
-- SQL Error [3819] [HY000]: Check constraint 'products_chk_1' is violated.
```

- 할인율에 벗어난 값을 입력
```sql
insert into products(name, category, price, stock_quantity, discount_rate)
values ('오류 상품', '전자기기', 55000, 10, 120.00);
-- SQL Error [3819] [HY000]: Check constraint 'products_chk_3' is violated.
```

### check 제약 조건 이름 적기
```sql
constraint product_chk_price check(price >= 0)
```
