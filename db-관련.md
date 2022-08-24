# Oracle
### User 계정 생성
 - reference : https://ajdahrdl.tistory.com/2
 - 시스템 계정으로 로그인 

```
// create user account 
create user ATDVA identified by "deadbeef1!"
default tablespace users
temporary tablespace temp;

// grant 
grant connect, resource, dba to ATDVA;
```

