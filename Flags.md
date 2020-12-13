## Running Alternatives
```sh
./redis-key-dashboard
./redis-key-dashboard -serverPort=9090
./redis-key-dashboard -basicAuthActive=true -adminUser=user1 -adminPass=password
./redis-key-dashboard -basicAuthActive=true -adminUser=user1 -adminPass=password -serverPort=9090
```

### serverPort
> Defines which port the Dashboard should work with. If not used, it will default to ': 8080'.

> http://localhost:8080

```sh
./redis-key-dashboard -serverPort=9090
```

### basicAuthActive
![](https://github.com/hto/redis-key-dashboard/blob/master/docs/basicauth.png?raw=true )

> You can use it if you want the dashboard to be protected with a username and password.

> Once activated, you must enter your own information with '-adminUser=root -adminPass=password'.

> Default admin:pass

```sh
./redis-key-dashboard -basicAuthActive=true
./redis-key-dashboard -basicAuthActive=true -adminUser=user1 -adminPass=password
```