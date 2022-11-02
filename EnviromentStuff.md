# Run in Development
> replace application
```java
public class Application {
    public static void main(String[] args) {
           Micronaut.build(args)
                .mainClass(Application.class)
                .defaultEnvironments(Environment.DEVELOPMENT)
                .start();
    }
}

```

> add to build.gradle
```groovy
run {
    systemProperty('micronaut.environments', 'dev')
}
```

> cli

```bash
./gradlew -Dmicronaut.environments=dev run
```