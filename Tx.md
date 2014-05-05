This module add Kotlin annotations for ```org.springframework.transaction.support.TransactionCallback``` 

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
```xml
<dependency>
    <groupId>org.kotlinprimavera</groupId>
    <artifactId>tx</artifactId>
    <version>0.2.4_M7</version>
</dependency>
``` 