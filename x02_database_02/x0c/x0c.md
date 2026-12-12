# 프로시저, 함수, 트리거

## 프로시저, 함수, 트리거 - 소개

### 데이터베이스 속 작은 프로그램들
- 저장 프로시저
    - 정의: 이름이 부여된 일련의 SQL 작업 묶음

- 저장 함수
    - 정의: 특정 계산을 수앵하고 반드시 **하나의 값을 반환하는 프로그램**

- 트리거
    - 정의: 특정 테이블에 특정 이벤트가 발생했을 때, 자동으로 실행되는 약속된 프로그램

### 왜 존재할까?
- 성능: 과거에는 애플리케이션 성능이 좋지 않았음
- 코드 재사용과 중앙화
- 보안

---
## 프로시저, 함수, 트릭거 - 실습

### 실무 이야기
- 깊이 있게 이것들을 이해하기보다는 이런 게 있다정도만 알고가자
- 현대에는 잘 사용하지 않는 기능들

### 저장 프로시저
- 실습 준비
```sql
DROP TABLE IF EXISTS logs;
CREATE TABLE logs (
id INT AUTO_INCREMENT PRIMARY KEY,
description VARCHAR(255),
created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);
```

- 저장 프로시저 생성
```sql
-- 구분자를 // 로 변경
DELIMITER //
CREATE PROCEDURE sp_change_user_address(
IN user_id_param INT,
IN new_address_param VARCHAR(255)
)
BEGIN
-- 1. users 테이블의 주소 업데이트
UPDATE users SET address = new_address_param WHERE user_id =
user_id_param;
-- 2. logs 테이블에 변경 이력 기록
INSERT INTO logs (description)
VALUES (CONCAT('User ID ', user_id_param, ' 주소 변경 ', new_address_param));
END //
-- 구분자를 다시 ; 로 원상 복구
DELIMITER ;
```

- 저장 프로시저 사용
```sql
CALL sp_change_user_address(2, '경기도 성남시2');
```

- 저장 프로시저 삭제
```sql
DROP PROCEDURE IF EXISTS sp_change_user_address;
```

### 저장 함수 실습
- 실습 준비
```sql
DROP TABLE IF EXISTS stored_items;
CREATE TABLE stored_items (
item_id BIGINT AUTO_INCREMENT PRIMARY KEY,
name VARCHAR(255) NOT NULL,
price INT NOT NULL,
discount_rate DECIMAL(5, 2)
);
INSERT INTO stored_items (name, price, discount_rate) VALUES
('고성능 노트북', 1500000, 10.00),
('무선 마우스', 25000, 20.00),
('기계식 키보드', 120000, 30.00),
('4K 모니터', 450000, 40.00),
('전동 높이조절 책상', 800000, 50.00);
```

- 저장 함수 생성
```sql
DELIMITER //
CREATE FUNCTION fn_get_final_price(
price_param INT,
discount_rate_param DECIMAL(5, 2)
)
RETURNS DECIMAL(10, 2)
DETERMINISTIC
BEGIN
-- 최종 가격을 계산 (가격 * (1 - 할인율/100))
RETURN price_param * (1 - discount_rate_param / 100);
END //
DELIMITER ;
```

- 저장 함수 사용
```sql
SELECT
name,
price,
discount_rate,
fn_get_final_price(price, discount_rate) AS final_price
FROM stored_items;
```

- 저장 함수 삭제
```sql
DROP FUNCTION IF EXISTS fn_get_final_price;
```

### 트리거 실습
- 실습 준비
```sql
-- 본 실습을 위한 탈퇴 고객 테이블 생성
DROP TABLE IF EXISTS retired_users;
CREATE TABLE retired_users (
id BIGINT PRIMARY KEY,
name VARCHAR(255) NOT NULL,
email VARCHAR(255) NOT NULL,
retired_date DATE NOT NULL
);
-- 탈퇴 고객 데이터 입력
INSERT INTO retired_users (id, name, email, retired_date) VALUES
(1, '션', 'sean@example.com', '2024-12-31'),
(7, '아이작 뉴턴', 'newton@example.com', '2025-01-10');
```

- 트리거 생성
```sql
DELIMITER //
CREATE TRIGGER trg_backup_user
BEFORE DELETE ON users
FOR EACH ROW
BEGIN
INSERT INTO retired_users (id, name, email, retired_date)
VALUES (OLD.user_id, OLD.name, OLD.email, CURDATE());
END //
DELIMITER ;
```

- 트리거 사용
```sql
DELETE FROM users WHERE user_id = 5;
```

- 트리거 삭제
```sql
DROP TRIGGER IF EXISTS trg_backup_user;
```

---
## 데이터베이스 로직의 함정과 현대적 대안

### 현대에는 잘 사용하지 않는 이유
- 유지보수의 어려움(어디에 로직이 있지?)

- 성능 및 확장성 문제(누가 일을 해야 할까?)
    - 데이터베이스의 병목 현상: 모든 비즈니스 로직이 DB에 집중되면 DB 서버의 CPU는 데이터 입출력 뿐만 아니라 애플리케이션 로직까지 처리하느라 과부하에 걸리게 됨
    - 확장성의 차이: 현대적인 웹 서비스는 수평적 확장에 유리하도록 설계됨
        - DB의 수평적 확장 비용은 매우 큼

- 특정 데이터베이스에 대한 종속성(한 번 종속되면 빠져나올 수 없음)
    - DB마다 문법이 다름

### 현대의 대안: 명확한 역할 분리
- 애플리케이션 계층: 비즈니스 로직, 데이터 가공, 조건 처리, 절차 제어 등 모든 지능적인 처리를 담당
- 데이터베이스 계층: 오직 데이터의 저장, 조회, 무결성 보장(제약 조건), 트랜잭션 관리라는 데이터 본인의 역할에만 충실
