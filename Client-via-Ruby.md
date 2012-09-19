=== Login
```
> irb -r restclient
irb> RestClient.post 'http://localhost:8888/rest/login/', :j_username=>'veny', :j_password=>'123'
=> "LOGED IN\r\n"
```
