Welcome to the Plantdex-test wiki!

Dans POM 
```xml
                <dependency>
			<groupId>org.springdoc</groupId>
			<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
			<version>2.2.0</version>
		</dependency>
		<dependency>
			<groupId>org.springdoc</groupId>
			<artifactId>springdoc-openapi-starter-common</artifactId>
			<version>2.2.0</version>
		</dependency>
```

l'adresse swagger =#REST DOC http://localhost:8080/swagger-ui/index.html#/

Dans application.properties

```
springdoc.swagger-ui.operationsSorter=method
springdoc.api-docs.path=/api-docs
```

Pour l'identifiant ID 
```java
private final String id = UUID.randomUUID().toString();
```