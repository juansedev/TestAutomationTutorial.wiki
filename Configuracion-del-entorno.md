# Configuración del entorno

### JDK 

[Amazon Corretto 11.8.13](https://docs.aws.amazon.com/es_es/corretto/latest/corretto-11-ug/downloads-list.html)

## IDE
![a](https://dashboard.snapcraft.io/site_media/appmedia/2017/10/logo_zjwX5FR.png)
### [IntelliJ: ](https://www.jetbrains.com/es-es/idea/download/#section=windows)
Un entorno de desarrollo integrado​ o entorno de desarrollo interactivo, en inglés Integrated Development Environment (IDE), es una aplicación informática que proporciona servicios integrales para facilitarle al desarrollador o programador el desarrollo de software.

![Estableciendo versión de JDK en IntelliJ](https://resources.jetbrains.com/help/img/idea/2021.2/project_structure_project.png)
[Estructura del proyecto](https://www.jetbrains.com/help/idea/project-settings-and-structure.html), en esta ocasión se debe de seleccionar la version del JDK que se haya descargado. Para lo proyectos que vamos a trabajar sera el [Amazon Corretto 11.8.13](https://docs.aws.amazon.com/es_es/corretto/latest/corretto-11-ug/downloads-list.html)


## Apache Maven
![Apache Maven](http://javadesde0.com/wp-content/uploads/apache-maven.png)

Apache Maven es una herramienta que estandariza la configuración de un proyecto en todo su ciclo de vida, como por ejemplo en todas las fases de compilación y empaquetado y la instalación de mecanismos de distribución de librerías, para que puedan ser utilizadas por otros desarrolladores y equipos de desarrollo.

### [Maven repository](https://mvnrepository.com/) : Gestión de dependencias y ciclo de vida del proyecto.
* [TestNG 7.3](https://mvnrepository.com/artifact/org.testng/testng/7.3.0)

```
<!-- https://mvnrepository.com/artifact/org.testng/testng -->
<dependency>
    <groupId>org.testng</groupId>
    <artifactId>testng</artifactId>
    <version>7.3.0</version>
    <scope>test</scope>
</dependency>
```

* [Apache Log4j Core » 2.13.0](https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-core/2.13.0)
```
<!-- https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-core -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-core</artifactId>
    <version>2.13.0</version>
</dependency>
```

* [Apache Log4j API » 2.13.0](https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-api/2.13.0)
```
<!-- https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-api -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-api</artifactId>
    <version>2.13.0</version>
</dependency>
```

* [Apache Log4j SLF4J Binding](https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-slf4j-impl)
```
<!-- https://mvnrepository.com/artifact/org.apache.logging.log4j/log4j-slf4j-impl -->
<dependency>
    <groupId>org.apache.logging.log4j</groupId>
    <artifactId>log4j-slf4j-impl</artifactId>
    <version>2.13.0</version>
    <scope>test</scope>
</dependency>

```

* [Selenium Java](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java/3.141.59)
```
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-java -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-java</artifactId>
    <version>3.141.59</version>
</dependency>
```
* [Selenium Support » 3.141.59](https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-support/3.141.59)
```
<!-- https://mvnrepository.com/artifact/org.seleniumhq.selenium/selenium-support -->
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-support</artifactId>
    <version>3.141.59</version>
</dependency>
```
* [Java Faker » 1.0.2](https://mvnrepository.com/artifact/com.github.javafaker/javafaker/1.0.2)
```
<!-- https://mvnrepository.com/artifact/com.github.javafaker/javafaker -->
<dependency>
    <groupId>com.github.javafaker</groupId>
    <artifactId>javafaker</artifactId>
    <version>1.0.2</version>
</dependency>

```
* [WebDriverManager » 4.3.1](https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager/4.3.1)

![](https://camo.githubusercontent.com/8ea8f646e11d6aa410c3632808cb3b9769b12ee90b865715f7765289cc358029/68747470733a2f2f626f6e696761726369612e6769746875622e696f2f696d672f77646d2e706e67)
```
<!-- https://mvnrepository.com/artifact/io.github.bonigarcia/webdrivermanager -->
<dependency>
    <groupId>io.github.bonigarcia</groupId>
    <artifactId>webdrivermanager</artifactId>
    <version>4.3.1</version>
</dependency>
```

