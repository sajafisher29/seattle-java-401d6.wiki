* We will take a look at the basics of application security when using Spring Security
* How security is applied in web applications using filters and method annotations
* Guide to understanding (at a high level) how to a secure application works, how it can be customized, and general application security
* Will refer to Spring Boot as it provides some default behavior for a secure application. Understanding how that fits in with the overall architecture will be useful.
* Principles discussed can be applied to applications that do not use Spring Boot

## Authentication and Access Control
* Spring Security has architecture designed to separate authentication from authorization with strategies and extension points for both

### Authentication
* AuthenticationManager is the main strategy interface
1) returns an Authentication if it can verify that the input represents a valid principal
2) throws an AuthenticationException if it cannot verify that the input represents an invalid principal
3) returns null if it cannot decide

````
public interface AuthenticationManager {

  Authentication authenticate(Authentication authentication)
    throws AuthenticationException;

}
````

* is a runtime exception, usually handled by an application, not caught and handled by user code
* commonly used implementation: ProviderManager which delegates to a chain of AuthenticationProvider instances
* AuthenticationProvider is like AuthenticationManager with extra method to allow caller to query if it supports a given Authentication type:

````
public interface AuthenticationProvider {

	Authentication authenticate(Authentication authentication)
			throws AuthenticationException;

	boolean supports(Class<?> authentication);

}
````

* Class<?> argument in the supports() method <=> Class<? extents Authentication>
* only asked if it supports something that will be passed into the authenticate() method
* ProviderManager can support multiple, different authentication mechanisms in the same application by delegating to a chain of AuthenticationProviders
* if a ProviderManager doesn't recognize an Authentication instance type it will be skipped
* ProviderManager has optional parent to consult if all providers return null. If the parent is not available then null Authentication results in AuthenticationException
* logical groups of protected resources within an application can each have a dedicated AuthenticationManager, often a ProviderManager with a shared parent
* the parent is then a 'global' resource, acting as a fallback for all providers

![An AuthenticationManager hierarchy using ProviderManager](https://github.com/spring-guides/top-spring-security-architecture/raw/master/images/authentication.png)

#### Customizing Authentication Managers
* Spring Security has configuration helpers to get common authentication manager features set up in the application
* most commonly used is AuthenticationManagerBuilder, valuable for setting up in-memory, JDBC, LDAP user details, adding custom UserDetailsService
* application configuring global 'parent' AuthenticationManager:
````
@Configuration
public class ApplicationSecurity extends WebSecurityConfigurerAdapter {

   ... // web stuff here

  @Autowired
  public void initialize(AuthenticationManagerBuilder builder, DataSource dataSource) {
    builder.jdbcAuthentication().dataSource(dataSource).withUser("dave")
      .password("secret").roles("USER");
  }

}
````

### Authorization (access control)


## References
* Spring Security Architecture: https://spring.io/guides/topicals/spring-security-architecture/
* Spring Auth Cheat Sheet: https://github.com/codefellows/seattle-java-401d2/blob/master/SpringAuthCheatSheet.md