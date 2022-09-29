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

Read through assignment requirement and specification [here](https://github.com/hadrihl/onestopgroceries/issues/4). In this assignment, we are required to develop a role-based authorization. 

![user-role-table](https://i.postimg.cc/8P8pT4Rk/user-role-authorization-drawio.png)

A `user` can have more than one role, and a `role` can be assigned to one or more users. In this scene, we have two role; 

* `VIEW_STORE` - user can view the store

*  `ADD_STORE` - user can add/delete the store

### Create an entity classes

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

### Create Unit Test - Creating Roles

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

###

