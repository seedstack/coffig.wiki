# Enabling function calls

To enable function calls, you must enable the `org.seedstack.coffig.evaluator.FunctionEvaluator` class. This can be done when building the Coffig instance:

```java
Coffig.builder()
      .withProviders(...)
      .withEvaluators(new FunctionEvaluator())
      .build();
```

or by registering an evaluator in `META-INF/services/org.seedstack.coffig.spi.ConfigurationEvaluator`:

```plain
org.seedstack.coffig.evaluator.FunctionEvaluator
```

# Usage

Function calls allow to call predefined Java methods from configuration nodes. Function calls use the `$fn()` syntax:

```yaml
symbols: [ '!', '.', '?' ]
message: $greet('World', symbols, 0)
```  

The `greet` function is implemented as a method annotated with {{< java "org.seedstack.coffig.spi.ConfigFunction" "@" >}}
in a class implementing {{< java "org.seedstack.coffig.spi.ConfigFunctionHolder" >}}:

```java
package org.seedstack.samples.config;

public class GreetFunctionHolder implements ConfigFunctionHolder {
    private Coffig coffig;
    
    @Override
    public void initialize(Coffig coffig) {
        this.coffig = coffig;
    }

    @ConfigFunction
    private String greet(String name, String[] symbols, int index) {
        return String.format("Hello %s %s", name, symbols[index]);
    }
}
```

The `GreetFunctionHolder` class must be registered with the Java [ServiceLoader](https://docs.oracle.com/javase/8/docs/api/java/util/ServiceLoader.html) mechanism,
with the following file:

```plain
src/main/resources
    └ META-INF
        └ services
            └ org.seedstack.coffig.spi.ConfigFunctionHolder
```

containing:

```plain
org.seedstack.samples.config.GreetFunctionHolder
```

{{% callout warning %}}
The holder is not injectable because it is possible for configuration functions to be called before the injector is ready.
You must implement your functions in a way that doesn't rely on injection.
{{% /callout %}}

# Evaluation

In the example above, the node `message` will be evaluated to "Hello World!". Parameters are automatically mapped to their
Java type, allowing to pass complex objects to configuration functions. String literals can be passed as parameters by
enclosing them with single quotes. Parameters that reference other nodes must specify their full path.
 
# Escaping

Function calls can be avoided by escaping the dollar sign with a backslash: `\$greet('World', symbols, 0)` will be 
evaluated to "$greet('World', symbols, 0)".

# Nesting

Parameters can be other functions calls: `$greet('World', $getSymbols(), 0)` will use the return value of the `getSymbols()` 
function call as second parameter.
