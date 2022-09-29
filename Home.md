Welcome to the onestopgroceries wiki!


# Assignments

There are three (3) assignments designed for this course. The objective of the assignments is to familiarise students with common Spring Boot components such as `@entity`, `@repository`, `@service`, `@controller` and others.

## Background

The Grocery Store - `“One Stop Groceries”` is a popular 24X7 grocery store chain. With popularity of online shopping and take their business to next level they have recently given contract of developing a website for their store.

## Assignment 1

TODO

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








