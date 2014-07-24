## Description

This module add Kotlin annotations for [```org.springframework.transaction.support.TransactionCallback```](http://docs.spring.io/spring/docs/4.0.x/javadoc-api/org/springframework/transaction/support/TransactionCallback.html) 

```kotlin
transactionTemplate.execute{ status: TransactionStatus -> //The type is TransactionStatus no TransactionStatus?
  try {
    updateOperation1()
    updateOperation2()
  } catch (ex: SomeBusinessExeption) {
    status.setRollbackOnly()
  }
}
```
## Maven 

To use this module in your project 

```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>tx</artifactId>
    <version>0.2.5_M8</version>
</dependency>
``` 