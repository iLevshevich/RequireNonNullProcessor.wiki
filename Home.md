"_RequireNonNull Processor_" is annotation processor for create a proxy wrapper over the original function call to check return null-value.

### For using:
#### _Add the library path in pom.xml:_

    <repositories>
        <repository>
            <id>jcenter</id>
            <url>https://jcenter.bintray.com</url>
        </repository>
    </repositories>

    <dependencies>
        <dependency>
            <groupId>github.ilevshevich.annotation-processor</groupId>
            <artifactId>require-non-null-processor</artifactId>
            <version>1.0.1</version>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-compiler-plugin</artifactId>
                <configuration>
                    <annotationProcessorPaths>
                        <path>
                            <groupId>github.ilevshevich.annotation-processor</groupId>
                            <artifactId>require-non-null-processor</artifactId>
                            <version>1.0.1</version>
                        </path>
                    </annotationProcessorPaths>
                </configuration>
            </plugin>
        </plugins>
    </build>

#### _Mark a method with annotation @RequireNonNull:_
For example: 
```java
public class NonNullExample extends Something {
    ...
    @RequireNonNull
    public Boolean example(final Boolean v) {
        return v;
    }
    ...
}
```
#### _Processor generate:_
```java
public class NonNullExample extends Something {
    ...
    private Boolean example$$RequireNonNullProxy(final Boolean v) {
        return v;
    }

    public Boolean example(Boolean v) {
        return (Boolean)Objects.requireNonNull(this.example$$RequireNonNullProxy(v));
    }
    ...
}
```
#### _Warning:_
The processor depends on tools.jar from the Oracle Java 1.8 distribution (path: `${java.home}/../lib/tools.jar`). Before building, you need to install a link to tools.jar in the local maven repository: 
```
> mvn install:install-file -DgroupId=com.sun -DartifactId=tools -Dversion=1.8 -Dpackaging=jar -Dfile=${java.home}/../lib/tools.jar
```