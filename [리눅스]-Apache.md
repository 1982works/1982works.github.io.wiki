## 동시접속자 확인

### (LISTEN 되는 모든 포트)
    $ netstat -l 또는 netstat -nap | grep LISTEN 
### 모든 서비스 동시 접속자 수
    $ netstat -nap | grep ESTABLISHED | wc -l
### 웹 동시 접속자 수
    $ netstat -nap | grep :80 | grep ESTABLISHED | wc -l
### 웹서버 커넥션수 체크
    $ netstat -n|grep -F :80|egrep '(ESTAB|SYN)'|awk '{print $5}'|sed 's/:[0-9]*//'|sort -u|wc -l 