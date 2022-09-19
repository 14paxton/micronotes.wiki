# MYSQL
## example yml for connecting locally to mysql db
```yml
micronaut:
  server:
    port: 8082
  application:
    name: crudData
datasources:
  default:
    url: jdbc:mysql://localhost:3306/micro_person
    username: root
    password: T@l3nt
    driverClassName: com.mysql.cj.jdbc.Driver
    db-type: mysql
    schema-generate: CREATE_DROP
    dialect: MYSQL
netty:
  default:
    allocator:
      max-order: 3
#vertx:
#  mysql:
#    client:
#      port: 3306
#      host: localhost
#      database: micro_person
#      user: root
#      password: T@l3nt
#      maxSize: 5
```