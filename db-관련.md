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

