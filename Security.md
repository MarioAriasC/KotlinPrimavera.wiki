This module offers a more friendly DSL for [HttpSecurity](http://docs.spring.io/spring-security/site/docs/4.0.3.RELEASE/apidocs/org/springframework/security/config/annotation/web/builders/HttpSecurity.html) configuration 

Instead of this:

```java
@Override
protected void configure(HttpSecurity http) throws Exception {

	http
		.formLogin()
			.loginPage("/login")
			.permitAll()
			.and()
		.exceptionHandling()
			.accessDeniedPage("/denied")
			.and()
		.authorizeRequests()
			.antMatchers("/accounts/resources/**").permitAll()
			.antMatchers("/accounts/edit*").hasRole("EDITOR")
			.antMatchers("/accounts/account*").hasAnyRole("VIEWER", "EDITOR")
			.antMatchers("/accounts/**").authenticated()
			.and()
		.logout()
			.permitAll()
			.logoutSuccessUrl("/index.html");
}
```

You could write it in a more natural way

```kotlin
override fun configure(http: HttpSecurity) {

    http.formLogin {
        loginPage("/login")
        .permitAll()
    }.exceptionHandling {
        accessDeniedPage("/denied")
    }.authorizeRequests {
        antMatchers("/accounts/resources/**").permitAll()
        .antMatchers("/accounts/edit*").hasRole("EDITOR")
        .antMatchers("/accounts/account*").hasAnyRole("VIEWER", "EDITOR")
        .antMatchers("/accounts/**").authenticated()
    }.logout {
        permitAll()
        .logoutSuccessUrl("/index.html")
    }
}
```

## Maven 

To use this module in your project 

```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>security</artifactId>
    <version>0.5</version>
</dependency>
``` 