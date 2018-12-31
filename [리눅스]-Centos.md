## 동시접속자 확인

### LISTEN 되는 모든 포트
    $ watch 'netstat -an | grep EST | wc -l'
### 웹 동시 접속목록
    $ netstat -nap | grep :80 | grep ESTABLISHED | wc -l
