KotlinPrimavera is a set of [Kotlin](http://kotlin.jetbrains.com) libraries to support [Spring](http://springsource.org) portfolio projects

##Philosophy

In M6 version Kotlin add complete support for SAM (Single Abstract Methods) Constructs. This is a huge help to add support for different frameworks because free the developer to the burden of provide Wrapper/Extension Functions for every class in the project.

In this case KotlinPrimavera add Extension functions just when is totally necessary or/and add value to the API. Whit the time that I save no writing Extension Functions I create a more natural (And I hope that easy to use) API

## Maven

You must configure your ```pom.xml``` file using JCenter repository

```xml

<repository>
  <id>central</id>
  <name>bintray</name>
  <url>http://jcenter.bintray.com</url>
</repository>
```

## Modules

* [Beans](https://github.com/MarioAriasC/KotlinPrimavera/wiki/Beans)
* [Context](https://github.com/MarioAriasC/KotlinPrimavera/wiki/Context)
* [Core](https://github.com/MarioAriasC/KotlinPrimavera/wiki/Core)
* [JDBC](https://github.com/MarioAriasC/KotlinPrimavera/wiki/JDBC)
* [WebMVC](https://github.com/MarioAriasC/KotlinPrimavera/wiki/WebMVC)
* [Tx](https://github.com/MarioAriasC/KotlinPrimavera/wiki/Tx)