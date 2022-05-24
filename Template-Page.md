## Contents 
1. [First Section](#code1)

## Some Code Example <a name="code1"/>

Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
```java
public class CommandHelloWorld extends HystrixCommand<String> {

    private final String name;

    public CommandHelloWorld(String name) {
        super(HystrixCommandGroupKey.Factory.asKey("ExampleGroup"));
        this.name = name;
    }

    @Override
    protected String run() {
        // a real example would do work like a network call here
        return "Hello " + name + "!";
    }
}
```