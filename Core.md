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

@Configuration
public open class ApplicationConfig {
   @Autowired lateinit var env: Environment

    @Bean public open fun dataSource(): DataSource {
        return with(JDBCDataSource()) {
            setUrl(env["db.url"])
            setUser(env["db.user"])
            setPassword(env["db.password"])
            this
        }
    }
}
```
### System.getProperty/System.setProperty

Map access like to ```System.getProperty```/```System.setProperty```

```kotlin
class SysPropertyTest {
    @Test fun setAndGetProperty() {
        sysProperty["org.kotlinprimavera.test"] = "kotlin"
        Assert.assertEquals(sysProperty["org.kotlinprimavera.test"] , "kotlin")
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

fun toString(): String {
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
package org.kotlinprimavera.jdbc.core

import org.kotlinprimavera.beans.uninitialized
import org.springframework.test.context.ContextConfiguration
import org.testng.annotations.Test
import org.springframework.beans.factory.annotation.Autowired
import org.springframework.jdbc.core.JdbcTemplate
import org.kotlinprimavera.util.*
import org.kotlinprimavera.jdbc.TestBean
import org.testng.Assert
import org.springframework.jdbc.core.RowMapper
import java.sql.ResultSet


@ContextConfiguration
class PerformanceTest : JdbcTestBase() {

    @Autowired var template: JdbcTemplate = uninitialized()



    @Test
    fun performance() {
        val watch = stopWatch() {

            for (i in 1..10) {
                task("With DSL as parameter: $i run") {
                    val result = template.query(select, mapperFunction)
                    Assert.assertEquals(result.size(), 1000)
                }

                task("With DSL in line: $i run ") {
                    val result = template.query(select) { rs, i ->
                        rs.extract {
                            TestBean(int["id"]!!,
                                    string["description"]!!,
                                    date["create_date"]!!)
                        }
                    }
                    Assert.assertEquals(result.size(), 1000)
                }

                task("Without DSL: $i run") {
                    val result = template.query(select) { rs, i ->
                        TestBean(rs.getInt("id"),
                                rs.getString("description")!!,
                                rs.getDate("create_date")!!)

                    }
                    Assert.assertEquals(result.size(), 1000)
                }

                task("Without SAM: $i run") {
                    val result = template.query(select, object : RowMapper<TestBean> {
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
That will print:

```
watch.prettyPrint() = StopWatch '': running time (millis) = 325
-----------------------------------------
ms     %     Task name
-----------------------------------------
00055  017%  With DSL as parameter: 1 run
00042  013%  With DSL in line: 1 run 
00032  010%  Without DSL: 1 run
00021  006%  Without SAM: 1 run
00022  007%  With DSL as parameter: 2 run
00016  005%  With DSL in line: 2 run 
00008  002%  Without DSL: 2 run
00008  002%  Without SAM: 2 run
00009  003%  With DSL as parameter: 3 run
00010  003%  With DSL in line: 3 run 
00006  002%  Without DSL: 3 run
00007  002%  Without SAM: 3 run
00008  002%  With DSL as parameter: 4 run
00006  002%  With DSL in line: 4 run 
00003  001%  Without DSL: 4 run
00003  001%  Without SAM: 4 run
00005  002%  With DSL as parameter: 5 run
00007  002%  With DSL in line: 5 run 
00003  001%  Without DSL: 5 run
00002  001%  Without SAM: 5 run
00005  002%  With DSL as parameter: 6 run
00005  002%  With DSL in line: 6 run 
00003  001%  Without DSL: 6 run
00001  000%  Without SAM: 6 run
00004  001%  With DSL as parameter: 7 run
00004  001%  With DSL in line: 7 run 
00002  001%  Without DSL: 7 run
00001  000%  Without SAM: 7 run
00004  001%  With DSL as parameter: 8 run
00004  001%  With DSL in line: 8 run 
00002  001%  Without DSL: 8 run
00002  001%  Without SAM: 8 run
00002  001%  With DSL as parameter: 9 run
00002  001%  With DSL in line: 9 run 
00002  001%  Without DSL: 9 run
00002  001%  Without SAM: 9 run
00002  001%  With DSL as parameter: 10 run
00002  001%  With DSL in line: 10 run 
00001  000%  Without DSL: 10 run
00002  001%  Without SAM: 10 run
```

## Maven 

To use this module in your project 

```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>core</artifactId>
    <version>0.5</version>
</dependency>
``` 