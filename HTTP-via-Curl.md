### Login

```
> curl -c /tmp/cookies.txt -d "j_username=veny&j_password=123" http://localhost:8888/rest/login/
LOGED IN
```

### User Info

```
> curl -b /tmp/cookies.txt http://localhost:8888/rest/user/info/
{"memberships":[{"id":"#10:1","version":2,"deleted":false, ...
```