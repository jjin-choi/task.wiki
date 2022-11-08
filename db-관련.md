# Oracle
### User 계정 생성
 - reference : https://ajdahrdl.tistory.com/2

```
// login system account

// create user account 
create user ATDVA identified by "deadbeef1!"
default tablespace users
temporary tablespace temp;

// grant 
grant connect, resource, dba to ATDVA;
```

# Database
### 제약 조건
 - 테이블 단위에서 데이터의 무결성 보장하는 규칙
 - 데이터, 테이블 수정 작업의 경우 잘못된 트랜젝션 수행을 방지
 - 테이블 간 제약 조건이 있어서 종속성이 있는 경우 테이블 삭제 방지

### Primary Key (PK) 기본키 
 - 각각을 고유하게 구별할 수 있으며 최대한 변하지 않는 데이터
 - 또한 비어있어도 안되고 (NOT NULL) 중복되어서도 안된다 (Unique) 
 - 테이블 생성 시 단 한개의 PK 설정
 - 고유 index 자동 생성

```
// create Primary Key - table level 정의 
CREATE TABLE 테이블명 ( 
   ... 
    CONSTRAINT 제약 조건 PRIMARY KEY (컬럼) 
);

// create Primary Key - column level 정의
CREATE TABLE 테이블명 ( 
   컬럼 데이터타입 CONSTRAINT 제약 조건 PRIMARY KEY, 
   ... 
);
```

### Foreign Key (FK) 외래키 
 - 참조하는 테이블과 참조하는 관계를 나타낸다. 
 - 외부 식별자키로 테이블 간 관계를 의미
   + FK 선언한 테이블이 하위 테이블
   + 참조하는 테이블이 부모 (상위) 테이블
   + 참조가 되면 해당 상위 테이블과 데이터 삭제나 변경이 불가 
 - 두 테이블 간 종속이 필요한 관계이며 그 접점이 되는 컬럼을 FK 로 지정하여 서로 참조. 
 - 테이블 간 잘못된 매핑을 방지 
   + [ON_DELETE CASCADE]: 참조되는 상위 테이블 행에 대한 DELETE 허용 (상위, 하위 같이 삭제) 
   + 참조하는 컬럼 데이터타입 일치
   + 참조되는 컬럼은 PK, UK 만 가능 

```
// create Foreign Key - table level 정의
 CREATE TABLE 테이블명 ( 
   ...
   CONSTRAINT 제약 조건 FOREIGN KEY (컬럼) 
   REFERENCE 참조테이블 (참조컬럼) [ON DELETE CASCADE]
);

// create Foreign Key - column level 정의
 CREATE TABLE 테이블명 ( 
   ...
   컬럼명 데이터타입 CONSTRAINT 제약 조건 FOREIGN KEY
   REFERENCE 참조테이블 (참조컬럼) [ON DELETE CASCADE]
);
```

### Unique Key (UK) 고유키
 - 중복된 값을 허용하지 않지만 여러 개 NULL 값은 허용

```
// create Foreign Key - table level 정의
CREATE TABLE 테이블명 (
   ...
   CONSTRAINT 제약 조건 UNIQUE (컬럼)
);

// create Foreign Key - column level 정의
CREATE TABLE 테이블명 (
   컬럼 데이터타입 CONSTRAINT 제약 조건 UNIQUE, 
   ...
);
```

### Example 

```
CREATE TABLE ipr_label
(   
    id          NUMBER(4),
    project_id  NUMBER(10), 
    evt         NUMBER(7, 3),
    ip          VARCHAR2(400),
    create_time DATE,
    -- PRIMARY KEY 
    CONSTRAINT id_pk PRIMARY KEY (id),
    -- FOREIGN KEY 
    CONSTRAINT project_id_fk FOREIGN KEY (project_id) 
    REFERENCES ANTSDB.ANTS13_PROJECT_INFO (id) ON DELETE CASCADE
);

COMMENT ON TABLE ipr_label IS 'IP Regression label';

COMMENT ON COLUMN ipr_label.id IS 'IPR label ID';
COMMENT ON COLUMN ipr_label.project_id IS 'IPR project ID (Foreign Key Reference : ANTSDB.ANTS13_PROJECT_INFO)';
COMMENT ON COLUMN ipr_label.evt IS 'IPR evt';
COMMENT ON COLUMN ipr_label.ip IS 'IPR ip name';
COMMENT ON COLUMN ipr_label.create_time IS 'IPR label create time';

COMMIT;
```

### Sequence 
 - Sequence 생성해서 Table 에 입력하기
```
CREATE SEQUENCE dva_user_seq START WITH 1 INCREMENT BY 1; commit;

INSERT INTO atdva.dva_user (id, knox_id) 
SELECT dva_user_seq.NEXTVAL, knox_id FROM (SELECT DISTINCT knox_id FROM antsdb.ants13_dv_lr_report WHERE knox_id IS NOT NULL);
```





안녕하세요, 정민님

유선상 말씀드린 것처럼 id 에 대한 것은 외부에서 작업해줄 필요없이 table 에서 알아서 auto increment 로 처리하면 말씀하신 문제는 없을 듯 합니다.

 

예제는 아래와 같습니다

 

CREATE OR REPLACE TRIGGER TRG_DVUR_JOB_ID_INC

BEFORE INSERT ON DVUR_JOB

FOR EACH ROW

BEGIN

SELECT SEQ_DVUR_JOB.NEXTVAL INTO :NEW.ID FROM DUAL;

END;

/

 

감사합니다.