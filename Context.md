## Description

This module add map-like support for [```Model```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/ui/Model.html) and [```ModelMap```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/ui/ModelMap.html)

So you could write this code:

```java
@RequestMapping("/clients")
public String listClients(Model model){
	model.addAttribute("clients", clientService.findAllClients());
	return "clients";
}
```

In this way:

```kotlin
import org.kotlinprimavera.ui.*

[RequestMapping(array("/clients"))]
public fun listClients(model: Model): String{
	model["clients"] = clientService.findAllClients()
	return "clients"
}
```


## Maven 

To use this module in your project 

```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>context</artifactId>
    <version>0.2.4_M.6.2</version>
</dependency>
``` 