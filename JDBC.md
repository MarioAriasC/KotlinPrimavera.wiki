## Description

This module has extensive support for many common uses of Spring JDBC Module

### PrepareStatement

Now is more easy to add arguments to a [```PrepareStatement```](http://docs.oracle.com/javase/6/docs/api/java/sql/PreparedStatement.html)

```kotlin
import org.kotlinprimavera.jdbc.core.*

val prepareStatement = connection!!.prepareStatement("select * from programmer where main_language = ? and age > ?")!!
prepareStatement.arguments{
  string[1] = "python"
  int[2] = "30"
}
```

### ResultSet

[```ResultSet```](http://docs.oracle.com/javase/6/docs/api/java/sql/ResultSet.html) get support to build object easily 

```kotlin
return rs.build {
  val pet = JdbcPet()
  pet.id = int["id"]
  pet.name = string["name"]
  pet.birthDate = DateTime(date["birth_date"])
  pet.typeId = int["type_id"]
  pet.ownerId = int["owner_id"]
  pet
}
```

Compared to:
```java
JdbcPet pet = new JdbcPet();
pet.setId(rs.getInt("id"));
pet.setName(rs.getString("name"));
Date birthDate = rs.getDate("birth_date");
pet.setBirthDate(new DateTime(birthDate));
pet.setTypeId(rs.getInt("type_id"));
pet.setOwnerId(rs.getInt("owner_id"));
return pet;
```

### JdbcOperations/JdbcTemplate 

Due to the great support for SAM in Kotlin [```JdbcOperations```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/jdbc/core/JdbcOperations.html) don't need a lot of Extension Functions. I just add three to deal with vararg arguments

```kotlin
jdbcTemplate.kpQuery("SELECT specialty_id FROM vet_specialties WHERE vet_id=?", vet.id!!) { rs, row ->
  rs.build {
    int[1]!!
  }
}
```

All the Extension Functions that could had a conflict name had a ```kp``` prefix to avoid it

### SqlParameterSource

KotlinPrimavera add more ways to constructs [```SqlParameterSource```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/jdbc/core/namedparam/SqlParameterSource.html)

```kotlin
import org.kotlinprimavera.jdbc.core.namedparam.*

//From a bean
val sps: BeanPropertySqlParameterSource = myBean.toSqlParameterSource()
//From a map
val msps: MapSqlParameterSource = myMap.toSqlParameterSource()
```

Also [```MapSqlParameterSource```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/jdbc/core/namedparam/MapSqlParameterSource.html) get map-like operations

```kotlin
fun createVisitParameterSource(visit: Visit): MapSqlParameterSource {
  val source = MapSqlParameterSource()
  source["id"] = visit.id
  source["visit_date"] = visit.date.toDate()!!
  source["description"] = visit.description!!
  source["pet_id"] = visit.pet!!.id!!
  return source
}
```

### EmptyResultDataAccessException

if you don't want to deal with [```EmptyResultDataAccessException```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/dao/EmptyResultDataAccessException.html) you could use two functions

If you prefer dealing with nulls

```kotlin
val pet: Pet? = emptyResultToNull{
  myRepository.findById(i)
}
```
Or with funKTionale's [```Option```](https://github.com/MarioAriasC/funKTionale/wiki/Option) 

```kotlin
val pet: Option<Pet> = emptyResultToOption{
  myRepository.findById(i)
}

``` 

## Maven 

To use this module in your project 

```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>jdbc</artifactId>
    <version>0.2.3_M6.2</version>
</dependency>
``` 