An evaluator is a Coffig component type responsible for evaluating value node contents to resolve them if necessary. An evaluator implements the `org.seedstack.coffig.spi.ConfigurationEvaluator` interface.

# Programmatic registration

To register an evaluator programmatically, you create an instance of the evaluator and add it as a parameter to the `withEvaluators()` Coffig builder method:

```java
Coffig.builder()
      .withEvaluators(new MyEvaluator())
      .build();
```

# Declarative registration

You can also register an evaluator automatically by adding its fully qualified class name in `META-INF/services/org.seedstack.coffig.spi.ConfigurationEvaluator`:

```plain
org.myorg.myapp.MyEvaluator
```
