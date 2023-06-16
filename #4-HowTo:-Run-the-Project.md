### Pre-requisites

The app was setup with this development environment in mind, the list as follow:

* Java 17

* Spring Boot 2.7.4

* XAMPP for hosting the web server

## Follow this guide to run the app. 

### Clone the repository

```console
$ git clone git@github.com:hadrihl/onestopgroceries.git
```

### Setup Database Schema

Since I am using XAMPP, I will create manually through XAMPP `phpmyadmin` page. Create a schema named `onestopgroceries`. 

```sql
create database `onestopgroceries`;
```

### Update Persistence in Spring Configuration

Change the existing written schema to your schema so that we are accessing the corect database (`onestopgroceries`). Also update your database `username` and `password` accordingly. 

```conf
spring.datasource.url=jdbc:mysql://localhost:3306/onestopgroceries
spring.datasource.username=root
spring.datasource.password=mynewpass
spring.datasource.driver=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQLInnoDBDialect
```

### Setup Tables

In this project, we have a number of tables. This can be found in `com.example.osg.entity` package. 

![list of entities](https://i.postimg.cc/d3sf0Smp/Capture.png)

Create the tables:

```sql
create table `store` (
    id integer not null auto_increment,
    name varchar(255) not null,
    info varchar(255) not null,
    img varchar(255),
    primary key (id)
);

create table `local` (
    id int not null auto_increment,
    name varchar(255) not null,
    address varchar(255) not null,
    phone varchar(25) not null,
    img varchar(255) not null,
    primary key (id)
);

create table `users` (
    id int not null auto_increment,
    email varchar(255) not null,
    username varchar(255) not null,
    password varchar(64) not null,
    primary key (id)
);

create table `roles` (
    id int not null auto_increment,
    name varchar(255) not null,
    primary key (id)
);

create table `users_roles` (
    user_id int not null,
    role_id int not null,
    key `user_fk_idx` (`user_id`),
    key `role_fk_idx` (`role_id`),
    constraint `role_fk` foreign key (`role_id`) references `roles` (`id`),
    constraint `user_fk` foreign key (`user_id`) references `users` (`id`)
);
```

### Create Roles and Accounts

At this stage, our database is empty. The first thing you should do is creating an authority. 

Execute `testCreateRole` unit test on `RoleRepositoryTest.java` (`src/test/java` directory). Right click > `Run As` > `1 JUnit Test`.

![create role](https://i.postimg.cc/43qg0ZGP/create-role.gif)

You should be able to verify the roles in your table. 

![view role](https://i.postimg.cc/02PqFcTT/Capture.png)

Next create an account. You can create an account through:

* Signup page: You may access it through `http://localhost:8080/signup`. We have open it but you may disable it through Spring Security later. Default account was setup with a role as `VIEW_STORE` authority only. 

* OR Unit Tests: Checkout sample unit tests at `src/test/java` > `com.example.osg` directory. You can create `admin` account here.

Execute `testCreateNewUser`, `testAddRoleToUser` and `testAddRoleToExistingUser` unit tests on `UserRepositoryTest.java` (`src/test/java` directory). Right click > `Run As` > `1 JUnit Test`.

![run create user unit test](https://i.postimg.cc/jSkHB3Fv/run-user-unit-test.gif) 

### Run the app

Run the app now. Right click on `OsgApplication.java` > `Run As` > `2 Java Application`.  

![run the app](https://i.postimg.cc/44K5ZGgt/run-app.gif)

### Login

You may now login with dummy accounts (`admin@example.com` or `hadrihl@example.com`. the password is `password`).

![login](https://i.postimg.cc/Hx0BG45x/login.gif)


### Add new localities to store

![add-localities](https://i.postimg.cc/VkYh6nwx/ezgif-com-video-to-gif-3.gif)








