## Description

### PropertyResolver
KotlinPrimavera's core module add support for map-like access to [```PropertyResolver```](http://docs.spring.io/spring/docs/4.0.x/javadoc-api/org/springframework/core/env/PropertyResolver.html) ```getProperty()``` methods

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
### ToStringCreator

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
### StopWatch

We also include a DSLsy way to use [```StopWatch```](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/util/StopWatch.html)

```kotlin
import org.springframework.test.context.ContextConfiguration
import org.testng.annotations.Test
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.jdbc.core.JdbcTemplate
import org.kotlinprimavera.util.*
import org.kotlinprimavera.jdbc.TestBean
import org.testng.Assert
import org.springframework.jdbc.core.RowMapper
import java.sql.ResultSet


[ContextConfiguration]
public class PerformanceTest : JdbcTestBase() {

    [Autowired] var template: JdbcTemplate? = null

    [Test]
    fun performance() {
        //Creates an stopwatch
        val watch = stopWatch() {

            for (i in 1..10) {
                //Now everything inside the task body will be measured
                task("With DSL as parameter: $i run") {
                    val result = template!!.query(select, mapperFunction)
                    Assert.assertEquals(result.size(), 1000)
                }

                task("With DSL in line: $i run ") {
                    val result = template!!.query(select) { rs, i ->
                        rs.extract {
                            TestBean(int["id"]!!,
                                    string["description"]!!,
                                    date["create_date"]!!)
                        }
                    }
                    Assert.assertEquals(result.size(), 1000)
                }

                task("Without DSL: $i run") {
                    val result = template!!.query(select) { rs, i ->
                        TestBean(rs.getInt("id"),
                                rs.getString("description")!!,
                                rs.getDate("create_date")!!)

                    }
                    Assert.assertEquals(result.size(), 1000)
                }

                task("Without SAM: $i run") {
                    val result = template!!.query(select, object : RowMapper<TestBean> {
                        override fun mapRow(rs: ResultSet, rowNum: Int): TestBean {
                            return TestBean(rs.getInt("id"),
                                    rs.getString("description")!!,
                                    rs.getDate("create_date")!!)
                        }
                    })
                    Assert.assertEquals(result.size(), 1000)
                }
            }


        }
        println("watch.prettyPrint() = ${watch.prettyPrint()}")
    }


}
```


## Maven 

To use this module in your project 

```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>core</artifactId>
    <version>0.3_M10</version>
</dependency>
``` 