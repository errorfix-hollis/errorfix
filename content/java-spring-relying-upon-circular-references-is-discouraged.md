---
error: "Relying upon circular references is discouraged and they are prohibited by default."
error_full: |
  ***************************
  APPLICATION FAILED TO START
  ***************************

  Description:

  The dependencies of some of the beans in the application context form a cycle:

  ┌─────┐
  |  orderService defined in file [.../OrderService.class]
  ↑     ↓
  |  customerService defined in file [.../CustomerService.class]
  └─────┘

  Action:

  Relying upon circular references is discouraged and they are prohibited by default. Update your application to remove the dependency cycle between beans. As a last resort, it may be possible to break the cycle automatically by setting spring.main.allow-circular-references to true.
cat: java
description: "Two or more Spring beans depend on each other (A needs B, B needs A). Spring Boot 2.6 and later refuse to start with such a cycle instead of silently resolving it."
tldr: "Break the cycle: move the shared logic into a third bean, or replace one direct dependency with an event or a method parameter. As a quick workaround inject one side lazily with `@Lazy` on the constructor parameter. Only as a last resort set `spring.main.allow-circular-references=true`."
keywords: spring boot relying upon circular references is discouraged prohibited by default dependencies of some of the beans form a cycle allow-circular-references @Lazy BeanCurrentlyInCreationException
related: [java-spring-field-required-a-bean-of-type-that-could-not-be-found, java-failed-to-load-applicationcontext, java-stackoverflowerror]
---
## What it means

The box in the error shows the cycle: each bean listed needs the next one, and the last needs the first. Since Spring Boot 2.6, circular references between beans are prohibited by default, so the application context fails to start. With constructor injection a cycle could never be resolved anyway (you'd get `BeanCurrentlyInCreationException`); with field/setter injection older versions worked around it, which is why upgrading often surfaces this error in code that "used to work".

A cycle is usually a design smell: two services that each know too much about the other.

## Fix 1: extract the shared part into a new bean (best)

Typical shape:

```java
@Service
class OrderService {
    OrderService(CustomerService customers) { ... }   // needs customers
}

@Service
class CustomerService {
    CustomerService(OrderService orders) { ... }      // needs orders, only for countOrders()
}
```

Move what both need into a third component that depends on neither:

```java
@Service
class OrderQueries {
    private final OrderRepository repo;
    OrderQueries(OrderRepository repo) { this.repo = repo; }
    long countOrders(long customerId) { return repo.countByCustomerId(customerId); }
}

@Service
class CustomerService {
    CustomerService(OrderQueries orderQueries) { ... }   // no longer needs OrderService
}
```

Now the graph is `OrderService → CustomerService → OrderQueries`, with no loop.

## Fix 2: pass data instead of the bean

If one service only needs a value from the other for a single call, make it a method argument rather than an injected dependency.

## Fix 3: decouple with application events

When A only needs to *notify* B:

```java
@Service
class OrderService {
    private final ApplicationEventPublisher events;
    OrderService(ApplicationEventPublisher events) { this.events = events; }

    void place(Order o) {
        // ...
        events.publishEvent(new OrderPlaced(o.getCustomerId()));
    }
}

@Component
class CustomerStats {
    @EventListener
    void on(OrderPlaced e) { /* update customer */ }
}
```

## Fix 4: `@Lazy` on one injection point (workaround)

`@Lazy` injects a proxy, so the real bean is only looked up on first use:

```java
@Service
class CustomerService {
    private final OrderService orders;
    CustomerService(@Lazy OrderService orders) { this.orders = orders; }
}
```

The cycle still exists, but startup succeeds. Use it to unblock an upgrade, then refactor.

## Fix 5: allow circular references (last resort)

```properties
# application.properties
spring.main.allow-circular-references=true
```

This restores the old behaviour for field/setter injection. It does not help when every bean in the cycle uses constructor injection.

## Cycles you didn't write

The cycle can go through configuration classes, e.g. a `@Configuration` class that defines a `PasswordEncoder` bean and also injects a service that needs that encoder (common in Spring Security setups). Move the `@Bean` method into its own small configuration class, or make it `static`.
