## Description

KotlinPrimavera's core module add support for array-like access to [```PropertyResolver```](http://docs.spring.io/spring/docs/4.0.x/javadoc-api/org/springframework/core/env/PropertyResolver.html) ```getProperty()``` methods

```kotlin
package org.kotlinprimavera.jdbc

import org.springframework.context.annotation.Configuration
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.core.env.Environment
import javax.sql.DataSource
import org.springframework.context.annotation.Bean
import org.hsqldb.jdbc.JDBCDataSource
import org.kotlinprimavera.core.env.*

[Configuration]
public open class ApplicationConfig {
    [Autowired] public var env: Environment? = null

    [Bean] public open fun dataSource(): DataSource {
        return with(JDBCDataSource()) {
            setUrl(env!!["db.url"])
            setUser(env!!["db.user"])
            setPassword(env!!["db.password"])
            this
        }
    }
}
```
---

This module also add support for [```ToStringCreator```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/core/style/ToStringCreator.html)

So you could write this code:

```java
public String toString() {
        return new ToStringCreator(this)
                .append("id", this.getId())
                .append("new", this.isNew())
                .append("lastName", this.getLastName())
                .append("firstName", this.getFirstName())
                .append("address", this.address)
                .append("city", this.city)
                .append("telephone", this.telephone)
                .toString();
    }
```

In this way:

```kotlin
import org.kotlinprimavera.core.style.*

public fun toString(): String {
        return ToStringCreator(this) {
            append["id"] = id
            append["new"] = isNew()
            append["lastName"] = lastName
            append["firstName"] = firstName
            append["address"] = address
            append["city"] = city
            append["telephone"] = telephone
        }.toString()!!
    }
```


## Maven 

To use this module in your project 

```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>core</artifactId>
    <version>0.2.5_M8</version>
</dependency>
``` 