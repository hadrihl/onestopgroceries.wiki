Welcome to the onestopgroceries wiki!


# Assignments

There are three (3) assignments designed for this course. The objective of the assignments is to familiarise students with common Spring Boot components such as `@entity`, `@repository`, `@service`, `@controller` and others.

## Background

The Grocery Store - `“One Stop Groceries”` is a popular 24X7 grocery store chain. With popularity of online shopping and take their business to next level they have recently given contract of developing a website for their store.

## Assignment 1

In this guide, we start of with Task 2, where we build classes and jsp pages. 

### Config Spring Boot Properties for MySQL

```conf
spring.datasource.url=jdbc:mysql://localhost:3306/springboot_osg
spring.datasource.username=root
spring.datasource.password=mynewpass
spring.datasource.driver=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQLInnoDBDialect

spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.format_sql=true

spring.mvc.view.prefix: /WEB-INF/jsp/
spring.mvc.view.suffix: .jsp
```

### Add Servlet dependency in pom.xml

```xml
<dependency>
    		<groupId>org.apache.tomcat.embed</groupId>
    		<artifactId>tomcat-embed-jasper</artifactId>
    		<version>9.0.44</version>
		</dependency>
		<dependency>
    		<groupId>javax.servlet</groupId>
    		<artifactId>jstl</artifactId>
    		<version>1.2</version>
		</dependency>
```

### Create an Entity Store

```java
package com.example.osg.entity;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "Store")
public class Store {
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String name;
	private String info;
	private String phone;
	private String address;
	private String img;
	
	public Integer getId() {
		return id;
	}
	
	public void setId(Integer id) {
		this.id = id;
	}
	
	public String getName() {
		return name;
	}
	
	public void setName(String name) {
		this.name = name;
	}
	
	public String getInfo() {
		return info;
	}
	
	public void setInfo(String info) {
		this.info = info;
	}
	
	public String getPhone() {
		return phone;
	}
	
	public void setPhone(String phone) {
		this.phone = phone;
	}
	
	public String getAddress() {
		return address;
	}
	
	public void setAddress(String address) {
		this.address = address;
	}
	
	public String getImg() {
		return img;
	}
	
	public void setImg(String img) {
		this.img = img;
	}
}
```

### Create a Repository

```java
package com.example.osg.repository;

import java.util.List;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.data.jpa.repository.Query;
import org.springframework.data.repository.query.Param;

import com.example.osg.entity.Store;

public interface StoreRepository extends JpaRepository<Store, Integer> {
	
	@Query("SELECT s FROM Store s WHERE s.name = ?1")
	public Store findStoreByName(String store_name);
	
	@Query(value = "SELECT s FROM Store s WHERE s.name LIKE '%' || :keyword || '%'"
			+ " OR s.info LIKE '%' || :keyword || '%'"
			+ " OR s.address LIKE '%' || :keyword || '%'")
	public List<Store> search(@Param("keyword") String keyword);

}
```

### Create a Service Class

```java
package com.example.osg.service;

import java.util.List;

import javax.transaction.Transactional;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

import com.example.osg.entity.Store;
import com.example.osg.repository.StoreRepository;

@Service
@Transactional
public class StoreService {

	@Autowired
	private StoreRepository repo;
	
	public List<Store> getAllStores() {
		return repo.findAll();
	}
	
	public void saveStore(Store store) {
		repo.save(store);
	}
	
	public Store getStoreById(Integer store_id) {
		return repo.findById(store_id).get();
	}
	
	public void deleteStore(Integer store_id) {
		repo.deleteById(store_id);
	}
	
	public List<Store> search(String keyword) {
		return repo.search(keyword);
	}
}
```

### Create a Controller class

```java
package com.example.osg.controller;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.util.CollectionUtils;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.ModelAttribute;
import org.springframework.web.bind.annotation.PostMapping;

import com.example.osg.entity.Store;
import com.example.osg.service.StoreService;

@Controller
public class StoreController {
	
	@Autowired
	private StoreService service;

	@GetMapping("/")
	public String getHomePage() {
		return "index";
	}
	
	@GetMapping("/stores")
	public String getStoresPage(Model model) {
		java.util.List<Store> stores = service.getAllStores();
		model.addAttribute("stores", stores);
		return "stores";
	}
	
	@GetMapping("/new-store")
	public String newStorePage() {
		return "new-store";
	}
	
	@PostMapping("/add-store")
	public String addNewStore(@ModelAttribute("store") Store store) {
		service.saveStore(store);
		
		return "redirect:stores";
	}
}
```

### Create homepage, store page, and add new store page

First of all, create a directories (`webapp`, `WEB-INF`, `jsp`) in main directory by following this project directory structure.

```
src > main > webapp > WEB-INF > jsp
```

Then develop the homepage, stores page, and add new store page. 

```html
<!-- file: index.jsp -->
<!DOCTYPE html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>One Stop Groceries</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-iYQeCzEYFbKjA/T2uDLTpkwGzCiq6soy8tYaI1GyVh/UjpbCx/TYkiZhlZB6+fzT" crossorigin="anonymous">
  </head>
  <body>
  	<nav class="navbar navbar-expand-sm navbar-light bg-light border-bottom fixed-top">
  		<div class="container">
  			<span class="navbar-brand mt-1 h1">One<span class="text-warning">Stop</span>Groceries
  				<i class="fa-solid fa-truck"></i>
  			</span>

            <button type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" class="navbar-toggler" 
            aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle Navigation"><span class="navbar-toggler-icon"></span></button>
    
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav">
                    <li class="nav-item active">
                        <a href="#" class="nav-link">Home</a>
                    </li>
                    <li class="nav-item active">
                        <a href="#" class="nav-link">About</a>
                    </li>
                    <li class="nav-item active">
                        <a href="/stores" class="nav-link">LocateMe</a>
                    </li>
                </ul>
  		</div>
  	</nav>
 
    <!-- main section -->
    <main>
        <section class="py-4 text-center container">
            <div class="row py-lg-5">
                <div class="col-lg-6 mx-auto">
                    <img class="img-fluid mb-3" src="assets/img/store6_pexels-tim-mossholder-942320.jpg" alt="welcome">
                    <h2 class="fw-light mb-2">Welcome to One Stop Groceries!</h2>
                    <p class="lead text-muted">We are a digital store platform where you can choose 
                    from our wide variety of fresh and high-quality essentials for your everyday 
                    kicthen and household needs. Make it delivered to your doorstep!</p>
                   
                </div>
            </div>
        </section>
    </main>
  	
  	<!-- footer -->	
 	<div class="container">
 		<footer class="mb-5">&copy; 2022. Made with <i class="fa-solid fa-heart"></i> in Penang. </footer>
 	</div>
    
    <script src="https://kit.fontawesome.com/e19fcdf015.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-u1OknCvxWvY5kfmNBILK2hRnQC3Pr17a+RTT6rIHI7NnikvbZlHgTPOOmMi466C8" crossorigin="anonymous"></script>
  </body>
</html>
```

```html
<!-- file: stores.jsp -->
<!DOCTYPE html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>One Stop Groceries</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-iYQeCzEYFbKjA/T2uDLTpkwGzCiq6soy8tYaI1GyVh/UjpbCx/TYkiZhlZB6+fzT" crossorigin="anonymous">
  </head>
  <body>
  	<nav class="navbar navbar-expand-sm navbar-light bg-light border-bottom fixed-top">
  		<div class="container">
  			<span class="navbar-brand mt-1 h1">One<span class="text-warning">Stop</span>Groceries
  			<i class="fa-solid fa-truck"></i>
  			</span>

            <button type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" class="navbar-toggler" 
            aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle Navigation"><span class="navbar-toggler-icon"></span></button>
    
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav col-lg-9">
                    <li class="nav-item active">
                        <a href="/" class="nav-link">Home</a>
                    </li>
                    <li class="nav-item active">
                        <a href="#" class="nav-link">About</a>
                    </li>
                    <li class="nav-item active">
                        <a href="/stores" class="nav-link">LocateMe</a>
                    </li>
                </ul>
        
  		</div>
  	</nav>
 
    <!-- main section -->
    <main>
        <section class="py-4 text-center container mt-5">
            <div class="row py-lg-5">
                <div class="col-lg-9 mx-auto">
                    <h2 class="fw-light">Locate your nearest store!</h2>
                    <p class="lead text-muted">We are a digital learing and talents platform with the mission to deliver growth for talents and enterprises in the digital economy.</p>
                	<a href="/stores"><i class="fa-solid fa-shop"></i> View Stores</a></t>
                    <a href="/new-store"><i class="fa-solid fa-plus"></i> Add Store</a>
                </div>
            </div>

            <div class="input-group mt-5 mb-5">
            
            	<c:url var="get_search_url" value="search" />
            	<form action="${get_search_url}" method="get" class="input-group mb-3">
            		<input class="form-control" type="search" name="keyword"
                		placeholder="Type location or address to find your nearest store here" aria-label="Search">
                	<button type="button" class="btn btn-secondary">Search</button>	
                </form>
                
            </div>
        </section>

        <section class="container">

        </section>
    </main>

    <div class="container mb-5">
        <div class="row row-cols-1 row-cols-md-3 g-4">
        
        	<c:if test="${empty stores}">
        		<div class="container">
        			<h4 class="text-danger text-center"> No store Found. </h4>	
        		</div>
        	</c:if>
        
        	<c:if test="${not empty stores}">
        	<c:forEach var="store" items="${stores}">
        	<div class="col">
              <div class="card h-100">
                <img src="assets/img/${store.img}" class="card-img-top" alt="...">
                <div class="card-body">
                  <h5 class="card-title">${store.name}</h5>
                  <p class="card-text"><i class="fa-solid fa-tag"></i> ${store.info}</p>
                  <p class="card-text"><i class="fa-solid fa-phone"></i> ${store.phone}</p>
                  <p class="card-text"><i class="fa-solid fa-location-dot"></i> ${store.address}</p>
                  <a href="#" class="btn btn-light"><i class="fa-solid fa-store"></i> View Shop</a>
                </div>
                <div class="card-footer">
                  <small class="text-muted">Last updated 3 mins ago</small>
                  <a href="/edit-store?store_id=${store.id}"><i class="fa-solid fa-pen-to-square"style="float: right; display: inline-block;"></i></a>
                </div>
              </div>
            </div>
            </c:forEach>
            </c:if>

        </div>
    </div>
  	
  	<!-- footer -->	
 	<div class="container">
 		<footer class="mb-5">&copy; 2022. Made with <i class="fa-solid fa-heart"></i> in Penang. </footer>
 	</div>
    
    <script src="https://kit.fontawesome.com/e19fcdf015.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-u1OknCvxWvY5kfmNBILK2hRnQC3Pr17a+RTT6rIHI7NnikvbZlHgTPOOmMi466C8" crossorigin="anonymous"></script>
  </body>
</html>
```

```html
<!-- file: new-store.jsp -->
<!DOCTYPE html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>One Stop Groceries</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.1/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-iYQeCzEYFbKjA/T2uDLTpkwGzCiq6soy8tYaI1GyVh/UjpbCx/TYkiZhlZB6+fzT" crossorigin="anonymous">
  </head>
  <body>
  	<nav class="navbar navbar-expand-sm navbar-light bg-light border-bottom fixed-top">
  		<div class="container">
  			<span class="navbar-brand mt-1 h1">One<span class="text-warning">Stop</span>Groceries
  			<i class="fa-solid fa-truck"></i>
  			</span>

            <button type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" class="navbar-toggler" 
            aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle Navigation"><span class="navbar-toggler-icon"></span></button>
    
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav">
                    <li class="nav-item active">
                        <a href="#" class="nav-link">Home</a>
                    </li>
                    <li class="nav-item active">
                        <a href="#" class="nav-link">About</a>
                    </li>
                    <li class="nav-item active">
                        <a href="/stores" class="nav-link">LocateMe</a>
                    </li>
                </ul>
  		</div>
 
  	</nav>
 
    <!-- main section -->
    <main>
        <section class="py-4 text-center container">
            <div class="row mt-5">
                <div class="col-lg-9 mx-auto">
                    <h2 class="fw-light">Add New Store</h2>
                </div>
            </div>
        </section>
    </main>

    <div class="container" style="width: 40rem; margin: auto;">
      <div class="mb-4">
        <h5>Basic Information</h5>
      </div>
      
      <form action="/add-store" method="post">

        <div class="mb-3">
          <label class="form-label">*Store name: </label>
          <input type="text" class="form-control" name="name" id="name" aria-label="Store name" required />
        </div>

        <div class="mb-3">
          <label class="form-label">*Store description: </label>
          <input type="text" class="form-control" name="info" id="info" aria-label="Store description" required />
        </div>

        <div class="mb-3">
          <label class="form-label">*Phone: </label>
          <input type="tel" class="form-control" name="phone" id="phone" aria-label="Store phone number" required />
        </div>

        <div class="mb-3">
          <label class="form-label">*Address: </label>
          <input type="text" class="form-control" name="address" id="address" aria-label="Store address" required />
        </div>
        
      <div class="mb-3">
        <label class="form-label" for="customFile">Store photo:</label>
        <input type="file" name="img" class="form-control" id="customFile" required />
      </div>

      <div class="py-5">
        <a href="/stores" class="btn btn-danger">Cancel</a>
        <button type="submit" class="btn btn-primary">Submit</button>
      </div>
     </form>
      
    </div>

    
  	
  	<!-- footer -->	
 	<div class="container py-lg-5">
 		<footer class="mb-5">&copy; 2022. Made with <i class="fa-solid fa-heart"></i> in Penang. </footer>
 	</div>
    
    <script src="https://kit.fontawesome.com/e19fcdf015.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.1/dist/js/bootstrap.bundle.min.js" integrity="sha384-u1OknCvxWvY5kfmNBILK2hRnQC3Pr17a+RTT6rIHI7NnikvbZlHgTPOOmMi466C8" crossorigin="anonymous"></script>
  </body>
</html>
```

### Setup database

```sql
create table `store` (
    id integer not null auto_increment,
    name varchar(255) not null,
    info varchar(255) not null,
    phone varchar(20),
    address varchar(255),
    img varchar(255),
    primary key (id)
);
```

### Demo

![Demo](/src/main/resources/static/assets/gif/demo1.gif)

## Assignment 2

TODO

## Assignment 3

Read through assignment requirement and specification [here](https://github.com/hadrihl/onestopgroceries/issues/4). 

### Task 1 - proposed solution

In this assignment 3 - Task 1, we are required to develop a role-based authorization. 

![user-role-table](https://i.postimg.cc/8P8pT4Rk/user-role-authorization-drawio.png)

A `user` can have more than one role, and a `role` can be assigned to one or more users. In this scene, we have two role; 

* `VIEW_STORE` - user can view the store

*  `ADD_STORE` - user can add/delete the store

### Create an entity classes for User and Role

Creating a `User` entity and `Role` entity as follow. A `user` entity has a set of Roles, but the `role` does not have any references of `User`. That means updating a `User` object would not change the associated `Role` objects. 

```java
/* file: User.java */
@Entity
@Table(name = "users")
public class User {

	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String email;
	private String username;
	private String password;
	
	@ManyToMany
	@JoinTable(
			name = "user_roles",
			joinColumns = @JoinColumn(name = "user_id"),
			inverseJoinColumns = @JoinColumn(name = "role_id")
			)
	private Set<Role> roles = new HashSet<>();

        // Getters and Setters
```

```java
/* file: Role.java */
@Entity
@Table(name = "role")
public class Role {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String name;

        // Getters and Setters
```

Create Tables

the `users` table store credentials and the `roles` table stores authorities (rights). The entity relationship between `users` and `roles` is many-to-many. A user can have one or more roles, and a role can be assigned to one or more users. Therefore we need intermediate table `user_roles` to realize many-to-many association. 

```sql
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

create table `user_roles` (
    user_id int not null,
    role_id int not null,
    key `user_fk_idx` (`user_id`),
    key `role_fk_idx` (`role_id`),
    constraint `role_fk` foreign key (`role_id`) references `roles` (`id`),
    constraint `user_fk` foreign key (`user_id`) references `users` (`id`)
);
```

### Create a Repository

```java
/* file: UserRepository.java */
public interface UserRepository extends JpaRepository<User, Integer> {

}

/* file: RoleRepository.java */
public interface RoleRepository extends JpaRepository<Role, Integer> {

}
```

### Create Unit Test - Create Roles

Let us develop simple test class for persisting `role` objects:

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = Replace.NONE)
@Rollback(false)
public class UserRepositoryTest {
	
	@Autowired private RoleRepository repo;
	
	@Test
	public void testCreateRoles() {
		Role viewStore = new Role("VIEW_STORE");
		Role addStore = new Role("ADD_STORE");
		
		repo.saveAll(List.of(viewStore, addStore));
		
		List<Role> list = repo.findAll();
		assertThat(list.size()).isEqualTo(2);
	}
}
```

Run the `CreateRolesTest` method, now 2 new rows inserted to the roles table, named 'VIEW_STORE` and `ADD_STORE`. 

### Create Unit Test - Create User, Add Roles

To test add roles to users, create a simple class named `UserRepositoryTest` to test adding roles to user. This test below create a new `user`:

```java
        @Test
	public void testCreateNewUser() {
		User admin = new User();
		admin.setEmail("adm@example.com");
		admin.setUsername("admin");
		admin.setPassword("password");
		
		User savedUser = userRepo.save(admin);
		User existUser = entityManager.find(User.class, savedUser.getId());
		
		assertThat(existUser.getEmail()).isEqualTo(savedUser.getEmail());
	}
```

This test add `role` to new user.

```java
        @Test
	public void testAddRoleToNewUser() {
		User user = new User();
		user.setEmail("hadrihl@example.com");
		user.setUsername("hadrihl");
		user.setPassword("password");
		
		// add a role "VIEW_STORE" to a new user
		Role role = roleRepo.getRoleById(1);
		user.setRoles(role);
		
		User savedUser = userRepo.save(user);
		
		assertThat(savedUser.getRoles().size()).isEqualTo(1);
	}
```

The test below add `roles` to existing user:

```java
        @Test
	public void testAddRoleToExistingUser() {
		// get 
		User user = userRepo.findById(1).get();
		
		// get roles (VIEW_STORE, ADD_STORE)
		Role view = roleRepo.getRoleById(1);
		Role add = roleRepo.getRoleById(2);
		
		// set roles
		user.setRoles(view);
		user.setRoles(add);
		
		User savedUser = userRepo.save(user);
		assertThat(savedUser.getRoles().size()).isEqualTo(2);
	}
```

### Create a login page

Here we build a simple login page.

```html
<!DOCTYPE html>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html lang="en">
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Sign in</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-gH2yIJqKdNHPEq0n4Mqa/HGKIhSkIHeL5AyhkYV8i59U5AR6csBvApHHNl/vI1Bx" crossorigin="anonymous">
  </head>
  <body>
  
    <form class="mt-5" action="#" method="post">
    	<input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
						
        <div class="card" style="width: 20rem; margin: auto;">
            <div class="card-body text-center">
                <h1 class="mb-4">Sign in</h1>
                <div class="form-group mt-2">
                    <label for="email" class="visually-hidden">email</label>
                    <input type="email" name="email" class="form-control" placeholder="Email" required autofocus>
                </div>
                <div class="form-group mt-2">
                    <label for="password" class="visually-hidden">password</label>
                    <input type="password" name="password" class="form-control" placeholder="Password">
                </div>
                <div class="form-group mt-3 mb-4">
                    <label>
                        <input type="checkbox" id="remember-me"> Remember me
                    </lael>
                </div>
                <div class="form-group d-grid gap-2">
                    <button type="submit" class="btn btn-success w-100"> Sign in with Email</button>
                </div>
                
                <c:if test="${error_string != null}">
					<div class="alert alert-danger mt-3">
						${error_string}
					</div>
				</c:if>
				
                <footer class="mt-5 text-muted">&copy; 2022. <a href="/">OneStopGroceries</a> portal.<br/>
                    Made with <i class="fa-solid fa-heart"></i> in Penang.<br/>
                    <i class="fa-brands fa-github"></i>
                    <a href="https://github.com/hadrihl/onestopgroceries"> onestopgroceries</a>
                </footer>
            </div>
        </div>
    </form>

    <script src="https://kit.fontawesome.com/e19fcdf015.js" crossorigin="anonymous"></script>
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.2.0/dist/js/bootstrap.bundle.min.js" integrity="sha384-A3rJD856KowSb7dwlZdYEkO39Gagi7vIsF0jrRAoQmDKKtQBHUuLZ9AsSv4jD4Xa" crossorigin="anonymous"></script>
  </body>
</html>
```

### Create a custom UserDetails class to implement UserDetails

Spring Security requires an implemenation of `UserDetails` interface in order to know about the authenticated user information. So here we created `CustomUserDetails` class. 

```java
public class CustomUserDetails implements UserDetails {
	
	private User user;
	
	public CustomUserDetails(User user) {
		this.user = user;
	}

	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		Set<Role> roles = user.getRoles();
		
		List<SimpleGrantedAuthority> authorities = new ArrayList<>();
		
		for(Role role: roles) {
			authorities.add(new SimpleGrantedAuthority(role.getName()));
		}
		
		return authorities;
	}

	@Override
	public String getPassword() {
		return user.getPassword();
	}

	@Override
	public String getUsername() {
		return user.getUsername();
	}

	@Override
	public boolean isAccountNonExpired() {
		return true;
	}

	@Override
	public boolean isAccountNonLocked() {
		return true;
	}

	@Override
	public boolean isCredentialsNonExpired() {
		return true;
	}

	@Override
	public boolean isEnabled() {
		return true;
	}
}
```

### Create an implementation of UserDetailsService class

Here we code an implementation of `UserDetailsService` interface defined by Spring Security. This class make use an instance of `UserRepository` interface in the load `loadUserByUsername` method which will be invoked by Spring Security when authenticating the users. 

```java
public class UserDetailsServiceImpl implements UserDetailsService {
	
	@Autowired
	private UserRepository userRepository;

	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		User user = userRepository.getUserByEmail(username);
		
		if(user == null) {
			throw new UsernameNotFoundException("user not found.");
		}
		
		return new CustomUserDetails(user);
	}
}
```

### Configure Spring Security Authentication & Authorization

First create a package for security (in my case `com.example.onestopgroceries.security`. Then create a `SecurityConfig.java` class. 

```java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
	
	@Bean
	public UserDetailsService userDetailsService() {
		return new UserDetailsServiceImpl();
	}
	
	@Bean
	public BCryptPasswordEncoder passwordEncoder() {
		return new BCryptPasswordEncoder();
	}
	
	@Bean
	public DaoAuthenticationProvider authenticationProvider() {
		DaoAuthenticationProvider auth = new DaoAuthenticationProvider();
		
		auth.setUserDetailsService(userDetailsService());
		auth.setPasswordEncoder(passwordEncoder());
		
		return auth;
	}
	
	@Bean
	public SecurityFilterChain configure(HttpSecurity http) throws Exception {
		
		http
			.authorizeHttpRequests()
				.antMatchers(HttpMethod.GET, "/").permitAll()
				.antMatchers(HttpMethod.GET, "/assets/**").permitAll()
				.antMatchers(HttpMethod.GET, "/about").permitAll()
				.antMatchers(HttpMethod.GET, "/contact").permitAll()
				.antMatchers(HttpMethod.GET, "/signup").permitAll()
				.antMatchers(HttpMethod.POST, "/process_signup").permitAll()
				.antMatchers(HttpMethod.GET, "/verify").permitAll()
				.antMatchers(HttpMethod.GET, "/forgot_password").permitAll()
				.antMatchers(HttpMethod.POST, "/forgot_password").permitAll()
				.antMatchers(HttpMethod.GET, "/reset_password").permitAll()
				.antMatchers(HttpMethod.POST, "/reset_password").permitAll()
				.antMatchers(HttpMethod.GET, "/reset_success").permitAll()
				.antMatchers(HttpMethod.GET, "/dashboard").permitAll()
				.antMatchers(HttpMethod.GET, "/profile").permitAll()
				.antMatchers(HttpMethod.POST, "/profile").permitAll()
				.anyRequest().authenticated()
				.and()
			.formLogin()
				.loginPage("/signin")
				.loginProcessingUrl("/login")
				.usernameParameter("email")
				.defaultSuccessUrl("/dashboard")
				.permitAll()
				.and()
			.logout()
				.invalidateHttpSession(true)
				.permitAll();
		
		return http.build();
	}
}
```







