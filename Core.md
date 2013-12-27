## Description

This module add support for [```ToStringCreator```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/core/style/ToStringCreator.html)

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
    <version>0.2.4_M.6.2</version>
</dependency>
``` 