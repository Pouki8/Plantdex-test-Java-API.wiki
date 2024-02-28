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

1- creer une base de données plantdex

2- creer un projet spring boot avec les dependances data, mariadb web et lombok + devtools + manuellement dans pom le necessaire pour swagger

3-  configurer le fichier application.properties comme il faut pour la partie sql et la partie swagger

4- creer ses classes de model comme il faut pour jpa

5- creer ses repos

6- tester que les donnee sont bien sauvées dans SQL

7- attaquer la partie controller