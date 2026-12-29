# Spring Modulith — Build a Modular Monolith That Doesn’t Turn Into a Big Ball of Mud

https://medium.com/javarevisited/spring-modulith-build-a-modular-monolith-that-doesnt-turn-into-a-big-ball-of-mud-79b07b02abb2

You start with a clean Spring Boot monolith. Three months in, everything still makes sense and you can understand how the code works.
Six months later, OrderService depends on InventoryService, which depends on PaymentService, which somehow calls back into OrderService. Your @Service classes form a tangled dependency graph. Integration tests require booting the entire application context because there's no clear boundary between modules.
Sound familiar?
The typical response is “let’s break it into microservices.” But microservices bring distributed system complexity — network failures, eventual consistency, operational overhead. For many teams, that’s overkill.
Spring Modulith offers a middle ground: the modular monolith. One deployable JAR with clear internal boundaries. Modules communicate through well-defined APIs and events. You get the maintainability benefits of separation without the operational cost of distribution.
This blog walks through building a modular monolith with Spring Modulith — package structure, module verification, event-driven communication, and integration testing. All with working Java code.


# The Problem: Package-by-Layer Creates a Tangled Mess
Most Spring Boot applications follow package-by-layer:

```
com.example.ecommerce
├── controller
│   ├── OrderController
│   ├── ProductController
│   └── PaymentController
├── service
│   ├── OrderService
│   ├── ProductService
│   └── PaymentService
├── repository
│   ├── OrderRepository
│   ├── ProductRepository
│   └── PaymentRepository
└── model
    ├── Order
    ├── Product
    └── Payment
```

The trap: Everything is visible to everything else. OrderService can inject ProductRepository directly. PaymentController can call methods on OrderService. There are no enforced boundaries.
Over time, this leads to:
Circular dependencies — Order → Payment → Inventory → Order
Hard to test — mocking half the application to test one component
Unclear ownership — which team is responsible for PaymentService?
No migration path — if you decide to extract a microservice, where do you draw the line?

# The Modular Monolith Alternative
Instead of organizing by technical layers, organize by domain modules (bounded contexts from DDD):

```
com.example.ecommerce
├── Application.java
├── order
│   ├── Order.java
│   ├── OrderService.java
│   ├── OrderRepository.java
│   ├── OrderController.java
│   └── internal
│       └── OrderEventListener.java
├── product
│   ├── Product.java
│   ├── ProductService.java
│   ├── ProductRepository.java
│   └── internal
│       └── InventoryManager.java
└── payment
    ├── PaymentService.java
    ├── PaymentGateway.java
    └── internal
        └── PaymentEventHandler.java
```
Each top-level package is a module. Modules:
- Own their data — OrderRepository lives in the order module
- Expose APIs — public interfaces or Spring beans outside internal
- Hide implementation — anything in internal is private to the module
- Communicate via events — asynchronous, decoupled inter-module calls

Spring Modulith enforces these boundaries at build time and provides tooling for verification, testing, and documentation.

# Setting Up Spring Modulith
Maven Dependencies

```
<dependencies>
    <!-- Spring Boot -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-data-jpa</artifactId>
    </dependency>
    <!-- Spring Modulith -->
    <dependency>
        <groupId>org.springframework.modulith</groupId>
        <artifactId>spring-modulith-starter-core</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.modulith</groupId>
        <artifactId>spring-modulith-starter-jpa</artifactId>
    </dependency>
    <!-- Testing -->
    <dependency>
        <groupId>org.springframework.modulith</groupId>
        <artifactId>spring-modulith-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
    <!-- Documentation -->
    <dependency>
        <groupId>org.springframework.modulith</groupId>
        <artifactId>spring-modulith-docs</artifactId>
        <scope>test</scope>
    </dependency>
    <!-- Observability (optional) -->
    <dependency>
        <groupId>org.springframework.modulith</groupId>
        <artifactId>spring-modulith-observability</artifactId>
    </dependency>
</dependencies>
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.modulith</groupId>
            <artifactId>spring-modulith-bom</artifactId>
            <version>1.2.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

Application Structure

```
com.example.ecommerce
├── EcommerceApplication.java      ← Main class
├── order                           ← Order module
│   ├── Order.java
│   ├── OrderService.java
│   ├── OrderRepository.java
│   ├── api
│   │   └── OrderAPI.java          ← Public API
│   └── internal
│       └── OrderEventListener.java ← Hidden
├── product                         ← Product module
│   ├── Product.java
│   ├── ProductService.java
│   └── internal
│       └── StockManager.java
└── payment                         ← Payment module
    ├── PaymentService.java
    └── internal
        └── GatewayClient.java
```

Key rules Spring Modulith enforces:
- Code in `order` cannot access code in `product.internal`
- Code in `order` can access public APIs in `product`
- Circular dependencies between modules are forbidden

# Module Verification: Catching Violations at Build Time

Spring Modulith provides a test that verifies your module structure.

```java
package com.example.ecommerce;

import org.junit.jupiter.api.Test;
import org.springframework.modulith.core.ApplicationModules;
import org.springframework.modulith.docs.Documenter;

class ModularityTest {
    ApplicationModules modules = ApplicationModules.of(EcommerceApplication.class);
    @Test
    void verifiesModularStructure() {
        // Fails the build if modules violate rules
        modules.verify();
    }
    @Test
    void createModuleDocumentation() throws Exception {
        new Documenter(modules)
            .writeDocumentation()
            .writeModulesAsPlantUml()
            .writeIndividualModulesAsPlantUml();
    }
}
```

Run this test. If OrderService tries to directly inject ProductRepository, the test fails:
```
Violations:
- Module 'order' depends on non-exposed type 'com.example.ecommerce.product.internal.StockManager' in module 'product'!
```

This is architecture as code. Your desired structure is tested and enforced automatically.

# Building the Domain: Order Module
Let’s build an e-commerce order module step-by-step.

## Order Entity

```java
package com.example.ecommerce.order;

import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.Instant;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

@Entity
@Table(name = "orders")
public class Order {
    @Id
    private UUID id;
    private String customerId;
    @Enumerated(EnumType.STRING)
    private OrderStatus status;
    @ElementCollection
    private List<OrderItem> items = new ArrayList<>();
    private BigDecimal total;
    private Instant createdAt;
    protected Order() {}
    public static Order create(String customerId, List<OrderItem> items, BigDecimal total) {
        var order = new Order();
        order.id = UUID.randomUUID();
        order.customerId = customerId;
        order.status = OrderStatus.PENDING;
        order.items = new ArrayList<>(items);
        order.total = total;
        order.createdAt = Instant.now();
        return order;
    }
    public void confirm() {
        if (status != OrderStatus.PENDING) {
            throw new IllegalStateException("Only pending orders can be confirmed");
        }
        this.status = OrderStatus.CONFIRMED;
    }
    public void cancel() {
        if (status == OrderStatus.SHIPPED) {
            throw new IllegalStateException("Cannot cancel shipped orders");
        }
        this.status = OrderStatus.CANCELLED;
    }
    // Getters
    public UUID getId() { return id; }
    public String getCustomerId() { return customerId; }
    public OrderStatus getStatus() { return status; }
    public List<OrderItem> getItems() { return items; }
    public BigDecimal getTotal() { return total; }
}

enum OrderStatus {
    PENDING, CONFIRMED, SHIPPED, CANCELLED
}

@Embeddable
record OrderItem(String productId, int quantity, BigDecimal price) {}

```

## The Repository

```java
package com.example.ecommerce.order;

import org.springframework.data.jpa.repository.JpaRepository;
import java.util.List;
import java.util.UUID;

interface OrderRepository extends JpaRepository<Order, UUID> {
    List<Order> findByCustomerId(String customerId);
}
```

Notice the package-private interface. It’s not public, so other modules can’t inject it directly.

## Defining the Public API

```java
package com.example.ecommerce.order.api;

import com.example.ecommerce.order.OrderItem;
import java.math.BigDecimal;
import java.util.List;
import java.util.UUID;

public interface OrderAPI {
    UUID createOrder(CreateOrderRequest request);
    void confirmOrder(UUID orderId);
    void cancelOrder(UUID orderId);
    OrderSummary getOrder(UUID orderId);
}

public record CreateOrderRequest(
        String customerId,
        List<OrderItem> items,
        BigDecimal total
) {}

public record OrderSummary(
        UUID orderId,
        String customerId,
        String status,
        BigDecimal total
) {}
```

## The Service Implementation

```java
package com.example.ecommerce.order;

import com.example.ecommerce.order.api.*;
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
import java.util.UUID;

@Service
@Transactional
class OrderService implements OrderAPI {
    private final OrderRepository repository;
    private final ApplicationEventPublisher events;
    OrderService(OrderRepository repository, ApplicationEventPublisher events) {
        this.repository = repository;
        this.events = events;
    }
    @Override
    public UUID createOrder(CreateOrderRequest request) {
        var order = Order.create(
                request.customerId(),
                request.items(),
                request.total()
        );
        repository.save(order);
        // Publish event for other modules
        events.publishEvent(new OrderCreated(
                order.getId(),
                order.getCustomerId(),
                order.getTotal()
        ));
        return order.getId();
    }
    @Override
    public void confirmOrder(UUID orderId) {
        var order = repository.findById(orderId)
                .orElseThrow(() -> new IllegalArgumentException("Order not found"));
        order.confirm();
        repository.save(order);
        events.publishEvent(new OrderConfirmed(orderId, order.getCustomerId()));
    }
    @Override
    public void cancelOrder(UUID orderId) {
        var order = repository.findById(orderId)
                .orElseThrow(() -> new IllegalArgumentException("Order not found"));
        order.cancel();
        repository.save(order);
        events.publishEvent(new OrderCancelled(orderId, order.getCustomerId()));
    }
    @Override
    public OrderSummary getOrder(UUID orderId) {
        var order = repository.findById(orderId)
                .orElseThrow(() -> new IllegalArgumentException("Order not found"));
        return new OrderSummary(
                order.getId(),
                order.getCustomerId(),
                order.getStatus().name(),
                order.getTotal()
        );
    }
}
```

## Event-Driven Communication Between Modules

Instead of direct bean dependencies, modules communicate via domain events.

Publishing Events

```java
package com.example.ecommerce.order;

import java.math.BigDecimal;
import java.time.Instant;
import java.util.UUID;

public record OrderCreated(
        UUID orderId,
        String customerId,
        BigDecimal total,
        Instant occurredAt
) {
    public OrderCreated(UUID orderId, String customerId, BigDecimal total) {
        this(orderId, customerId, total, Instant.now());
    }
}

public record OrderConfirmed(UUID orderId, String customerId, Instant occurredAt) {
    public OrderConfirmed(UUID orderId, String customerId) {
        this(orderId, customerId, Instant.now());
    }
}

public record OrderCancelled(UUID orderId, String customerId, Instant occurredAt) {
    public OrderCancelled(UUID orderId, String customerId) {
        this(orderId, customerId, Instant.now());
    }
}
```
Events are public — they’re the contract between modules.

## Consuming Events in Another Module

The Payment module listens for OrderConfirmed to initiate payment processing.

```java
package com.example.ecommerce.payment.internal;

import com.example.ecommerce.order.OrderConfirmed;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.modulith.events.ApplicationModuleListener;
import org.springframework.stereotype.Component;

@Component
class PaymentEventListener {
    private static final Logger log = LoggerFactory.getLogger(PaymentEventListener.class);
    
    private final PaymentService paymentService;
    PaymentEventListener(PaymentService paymentService) {
        this.paymentService = paymentService;
    }
    
    @ApplicationModuleListener
    void on(OrderConfirmed event) {
        log.info("Processing payment for order {}", event.orderId());
        paymentService.processPayment(event.orderId(), event.customerId());
    }
}
```

Key details:

- @ApplicationModuleListener — Spring Modulith's event listener annotation
- The listener is in the internal package — it's an implementation detail, not part of the public API
- The event is consumed asynchronously and transactionally (persisted to an event log, retried on failure)

# Asynchronous Event Processing with Event Publication Registry
By default, Spring publishes events synchronously within the same transaction. Spring Modulith adds an event publication registry that:
- Persists events to a database table
- Processes them asynchronously in a background thread
- Retries on failure
- Marks them as completed once handled

# Enable Async Event Processing

```yaml
# application.yml
spring:
  modulith:
    events:
      jdbc:
        schema-initialization:
          enabled: true
```

This creates an `event_publication` table to track event delivery.

# Mark Events as Externalized (Optional)

For events that should be published to Kafka/RabbitMQ instead of just handled internally:

```java
package com.example.ecommerce.order;

import org.springframework.modulith.events.Externalized;

@Externalized("orders::order-created")
public record OrderCreated(UUID orderId, String customerId, BigDecimal total) {}
```

Spring Modulith can route `@Externalized` events to external message brokers.

# Integration Testing: Test One Module in Isolation
Instead of booting the entire application, test just the order module.

```java
package com.example.ecommerce.order;

import com.example.ecommerce.order.api.CreateOrderRequest;
import com.example.ecommerce.order.api.OrderAPI;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.modulith.test.ApplicationModuleTest;
import org.springframework.modulith.test.Scenario;
import java.math.BigDecimal;
import java.util.List;
import static org.assertj.core.api.Assertions.*;

@ApplicationModuleTest
class OrderModuleIntegrationTest {
    @Autowired
    OrderAPI orderAPI;
    @Test
    void shouldCreateAndConfirmOrder() {
        var request = new CreateOrderRequest(
                "cust-123",
                List.of(new OrderItem("prod-1", 2, BigDecimal.valueOf(9.99))),
                BigDecimal.valueOf(19.98)
        );
        var orderId = orderAPI.createOrder(request);
        assertThat(orderId).isNotNull();
        orderAPI.confirmOrder(orderId);
        var summary = orderAPI.getOrder(orderId);
        assertThat(summary.status()).isEqualTo("CONFIRMED");
    }
    @Test
    void shouldPublishOrderCreatedEvent(Scenario scenario) {
        var request = new CreateOrderRequest(
                "cust-456",
                List.of(new OrderItem("prod-2", 1, BigDecimal.valueOf(49.99))),
                BigDecimal.valueOf(49.99)
        );
        scenario.stimulate(() -> orderAPI.createOrder(request))
                .andWaitForEventOfType(OrderCreated.class)
                .matching(event -> event.customerId().equals("cust-456"))
                .toArrive();
    }
}
```

What `@ApplicationModuleTest` does:
- Bootstraps only the order module and its dependencies
- Other modules (payment, product) are not loaded
- Tests run fast because the Spring context is minimal
Scenario is a testing DSL for event-driven flows:

```java
scenario.stimulate(() -> orderAPI.createOrder(request))
        .andWaitForEventOfType(OrderCreated.class)
        .toArrive();
```

This verifies that the event was published and handled correctly.

# Cross-Module Communication: Synchronous API Calls

Not everything should be event-driven. Sometimes you need a synchronous response.

# Product Module Public API

```java
package com.example.ecommerce.product.api;

import java.util.Optional;

public interface ProductAPI {
    Optional<ProductInfo> findProduct(String productId);
    boolean isInStock(String productId, int quantity);
}
public record ProductInfo(String id, String name, String description, double price) {}
```

Using the API in Order Module

```java
package com.example.ecommerce.order;

import com.example.ecommerce.product.api.ProductAPI;
import org.springframework.stereotype.Service;

@Service
class OrderValidator {
    private final ProductAPI productAPI;
    OrderValidator(ProductAPI productAPI) {
        this.productAPI = productAPI;
    }
    void validateOrder(CreateOrderRequest request) {
        for (var item : request.items()) {
            var product = productAPI.findProduct(item.productId())
                    .orElseThrow(() -> new IllegalArgumentException("Product not found: " + item.productId()));
            if (!productAPI.isInStock(item.productId(), item.quantity())) {
                throw new IllegalArgumentException("Insufficient stock for product: " + product.name());
            }
        }
    }
}
```

This is a compile-time dependency on the `product.api` package, but not on `product.internal`. Spring Modulith allows this — APIs are meant to be shared.

# Generating Documentation
Spring Modulith auto-generates PlantUML diagrams showing module dependencies.
Run the `ModularityTest` we created earlier:

```java
@Test
void createModuleDocumentation() throws Exception {
    new Documenter(modules)
        .writeDocumentation()
        .writeModulesAsPlantUml()
        .writeIndividualModulesAsPlantUml();
}
```

Output in `target/modulith-docs/`:

```
components.puml           ← All modules and their relationships
module-order.puml         ← Just the Order module
module-product.puml
module-payment.puml
```

Rendered PlantUML example:

```
[Order] --> [Product] : uses ProductAPI
[Order] ..> [Payment] : publishes OrderConfirmed
[Payment] ..> [Order] : listens to OrderConfirmed
```

Solid arrows = synchronous dependencies. Dotted arrows = event-driven.

# Observability: Module-Level Tracing
Spring Modulith integrates with Micrometer to add module boundaries as trace spans.

```
<dependency>
    <groupId>org.springframework.modulith</groupId>
    <artifactId>spring-modulith-observability</artifactId>
</dependency>
```

When a request crosses module boundaries, you’ll see spans like:

```
order.OrderService.createOrder (100ms)
├─ product.ProductAPI.findProduct (20ms)
└─ order.OrderEventPublisher.publish (10ms)
    └─ payment.PaymentEventListener.on (50ms)
```

Each module is a trace span. You can see exactly where time is spent across logical boundaries, not just HTTP calls.

# Migration Path: From Modular Monolith to Microservices
One of the hidden benefits: Spring Modulith gives you a clean extraction path if you later need microservices.
## Before (Tangled Monolith)

```
OrderService → PaymentService → InventoryService → OrderService
```
You can’t extract any service without untangling the entire graph.

## After (Modular Monolith)


```
order (module)
  ├─ publishes: OrderCreated, OrderConfirmed
  └─ depends on: ProductAPI

payment (module)
  ├─ listens to: OrderConfirmed
  └─ publishes: PaymentProcessed

product (module)
  └─ exposes: ProductAPI
```
Extracting `payment` as a microservice:
- The module is already isolated — no circular dependencies
- Events are already the communication mechanism — just swap `ApplicationEventPublisher` for Kafka
- The API contracts are already defined and tested


