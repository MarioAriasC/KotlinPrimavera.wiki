## Description

This module add map-like support for [```ModelAndView```](http://docs.spring.io/spring/docs/3.2.x/javadoc-api/org/springframework/web/servlet/ModelAndView.html)

So you could write this code:

```java
@RequestMapping(value = "/owners/*/pets/{petId}/visits", method = RequestMethod.GET)
public ModelAndView showVisits(@PathVariable int petId) {
  ModelAndView mav = new ModelAndView("visitList");
  mav.addObject("visits", this.clinicService.findPetById(petId).getVisits());
  return mav;
}
```

In this way:

```kotlin
import org.kotlinprimavera.web.servlet.*

[RequestMapping(value = array("/owners/*/pets/{petId}/visits"), method = array(RequestMethod.GET))]
public fun showVisits([PathVariable] petId: Int): ModelAndView {
  val mav = ModelAndView("visitList")
  mav["visits"] = clinicService.findPetById(petId).getVisits()
  return mav
}
```


## Maven 

To use this module in your project 

```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>webmvc</artifactId>
    <version>0.2.3_M6.2</version>
</dependency>
``` 