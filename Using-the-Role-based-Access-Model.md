# Using the Role-based Access Model

This page presents the role-based access model and give suggestions on how to best use it.

- [Role-based Access Control](#role-based-access-control)
- [Functional Privilege Levels](#functional-privilege-levels)
- [Users and Groups](#users-and-groups)
- [Authentication Methods](#authentication-methods)
- [Multi-mission Considerations](#multi-mission-considerations)

## Role-based Access Control

Of the many approaches to control access to a software system, its functions and its data, "Role-based Access Control" (RBAC) provides a good balance between flexibility of control and ease of use (and implementation). Its basic approach is not to assign privileges individually to users (or accounts), but to group privileges according to organizational roles and assign those roles to individual users. This allows for easier checking of the appropriateness of granted privileges for a specific user (by comparing the roles to the actual tasks the user is expected to execute), and for easier assignment of privileges to a user.

The general approach for RBAC is to
- Determine the granularity, to which functions of the system shall be managed by low-level privileges,
- Define the low-level functional privileges and assign the system functions to them,
- Define organizational roles and grant functional privileges to them,
- For any new user, select and assign the appropriate organizational roles.
For further reading on RBAC see the [Wikipedia entry](https://en.wikipedia.org/wiki/Role-based_access_control).

prosEO does not implement any form of hierarchy in its role-based access model, neither at the level of privileges nor at the level of roles (which are termed "groups" in prosEO in accordance with the database schema for [Spring JDBC Authentication](https://docs.spring.io/spring-security/reference/servlet/authentication/passwords/jdbc.html)).


## Functional Privilege Levels

TODO


## Users and Groups

TODO


## Authentication Methods

TODO


## Multi-mission Considerations

TODO
