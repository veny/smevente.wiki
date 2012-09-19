```
> irb -r restclient
irb> site = RestClient::Resource.new 'http://localhost:8888'
```

### Login
```ruby
irb> resp = site['/rest/login/'].post :j_username=>'veny', :j_password=>'123'
=> "LOGED IN\r\n"
```

### User Info
```ruby
irb> site['/rest/user/info/'].get :cookies => resp.cookies
=> "{\"memberships\":[{\"id\":...
```


### Unit Info
```ruby
irb> site["/rest/unit/#{CGI::escape('#9:1')}/info/"].get :cookies => resp.cookies
=> "{\"medicalHelpCategories\":...
```
