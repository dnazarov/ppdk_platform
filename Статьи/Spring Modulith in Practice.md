# Spring Modulith in Practice: Easy to Run, Harder to Design (A Guide to Choosing Module Boundaries)

Key takeaways
- Spring Modulith turns module boundaries into something your build checks, instead of something code review has to remember.
- The tooling is the easy part. Deciding where the boundaries go is the hard part, and no library can make that decision for you.
- Treat boundary design as an ongoing decision. Start coarse, verify continuously, and split only when you have evidence.
- Integrate modules through events and use the event publication registry for reliability. Because failed publications are retried, design every listener to tolerate repeats.
- Match the version to your Spring Boot line. According to the project’s compatibility matrix, 1.4 is compiled against Spring Boot 3.5, and 2.0 is compiled against Spring Boot 4.0.

# Why a modular monolith

Teams often feel they have two bad options. One is a monolith where everything depends on everything. The other is a set of microservices, which brings network calls, separate deployments and distributed debugging before the business has asked for any of that.
A modular monolith is the middle path: one deployable application with strict internal boundaries. Spring Modulith, which its documentation calls “an opinionated toolkit to build domain-driven, modular applications with Spring Boot,” is the Spring project aimed at building one and keeping it that way.
The rest of this guide has two halves. The first half covers what the toolkit does, checked against the reference documentation. The second half covers the harder question: how to decide where one module ends and the next begins.

# What Spring Modulith provides

Spring Modulith is not a framework you run inside. It is a set of conventions plus libraries that detect, verify, test and document modules. Here is what the reference documentation says about each piece.
Modules come from packages. By default, “each direct sub-package of the main package is considered an application module package.” The main package is the one containing your @SpringBootApplication class. You can change the detection with spring.modulith.detection-strategy=explicitly-annotated or a custom detection strategy.
Public API versus internals. In a simple module with no sub-packages, the API is every public type in the package. In a module with sub-packages, the base package is the API, and sub-packages such as order.internal are internal. The documentation says code in those internal packages "must not be referred to from other modules."
There is a subtlety worth knowing. The Java compiler cannot stop another module from referencing a public class inside an internal package. The documentation says as much, which is exactly why the verification step exists.
Verification. Calling verify() enforces three rules according to the verification page:

- Dependencies between modules form a directed acyclic graph, meaning no cycles.
- All references to types in other modules’ internal packages are rejected (open modules are an exception).
- If a module declares allowedDependencies, dependencies on modules not in that list are rejected.

If a violation is found, `verify()` throws an exception. You can call `detectViolations()` instead if you want to inspect or filter violations.
Event-based integration. Modules communicate through application events instead of direct bean calls, covered in detail below.
Testing and documentation. You can bootstrap a single module in a test, and you can generate diagrams and module overviews from the code.

A typical layout, adapted from your draft. One change: the draft marked `OrderService` as public API but showed it as a package-private class. A package-private type cannot be used from another module anyway, so the only parts of this module that other modules rely on here are public types in the root package, such as the event.

```
com.shop
├── ShopApplication.java
├── order                      <- module
│   ├── OrderCompleted.java    (public event, part of the API)
│   ├── OrderService.java      (package-private here, used inside the module)
│   └── internal               (hidden from other modules)
├── inventory                  <- module
│   └── internal
└── payment                    <- module
```

# Easy to run, harder to design


Here is a pattern that shows up again and again with module-based architectures, stated as a general observation and not as a personal story: once modules exist, they are cheap to live with. Boundaries are explicit, a test verifies the structure, and it is clear where new code belongs.
The expensive part happens earlier. The tooling enforces a decision, but it cannot make the decision. Where one module ends and the next begins is a business and design judgment, and there are usually several defensible answers.
Your draft had a placeholder asking for a concrete example of a boundary debate. Since no real example was provided, here is a clearly invented one, offered only to show the shape of such a debate:

- Suppose a shop has order and billing modules, and both need a "customer."
- In ordering, a customer is a person with a delivery address and a cart.
- In billing, a customer is a legal entity with a tax number and a payment history.
- One option is a shared customer module that both depend on. The cost is that every change to "customer" now touches two teams.
- Another option is for each module to keep its own small representation and exchange only identifiers and events. The cost is some duplication.
- Neither answer is wrong. The right one depends on how often the two meanings diverge, which only the business can tell you.

That is the kind of decision the next section helps with.

# How to decide module boundaries

A caution before the list. The Spring Modulith documentation describes how modules are detected, verified and tested. It does not tell you how to choose them. Everything in this section is design guidance from domain-driven design practice and general engineering judgment, and none of it is a quote from the documentation. Use it as a set of questions, not as rules.


1. Start from business capabilities
Name modules after what the business does (orders, inventory, payments), not after technical roles (controllers, services, repositories). A good test: can you explain a module’s purpose in one sentence without technical vocabulary? If so, it is probably a sound boundary.
2. Follow the language
When the same word means different things in different parts of the business, that is often a boundary. A “customer” in sales and a “customer” in billing may be different concepts that happen to share a name. The idea comes from the bounded context in domain-driven design.
3. Look at what changes together
Code that changes together should live together. If a change in one module routinely forces changes in another, the boundary may be in the wrong place. Version control history is a cheap source of evidence here: look at which files change in the same commits.
4. Respect data ownership
Each module should own its data. If two modules read and write the same tables, the boundary exists only on paper. Decide which module owns each concept, and let the others access it through that module’s public API or through events.
5. Mind the transaction boundaries
Work that must succeed or fail as a unit usually belongs in one module. Across modules, expect eventual consistency through events. This follows directly from how the event listener shortcut works, described in the next section: the listener runs in its own transaction, after the publisher’s transaction.
6. Check ownership by people
If two teams would own one module, or one team would own five tiny ones, reconsider. Boundaries often work best when they match how people collaborate.
7. Start coarse and split later
It is generally easier to split a module than to merge several that were cut too fine. A module per class creates noise and forces coupling through events. Begin with a few cohesive modules and divide them when pain appears. This one is judgment, and teams with strong domain knowledge may reasonably start finer.
8. Write the decision down
Record boundary decisions in short architecture decision records, including the alternatives you considered. Months later, the reasoning will matter more than the diagram.
9. Revisit regularly
Boundaries are not permanent. The documentation generator described below can produce diagrams from the code, which makes them handy in review meetings. Ask whether the structure still reflects the business.

# Making the decision enforceable
Once you decide, encode it. The fundamentals page shows three forms of `allowedDependencies`:

```
@ApplicationModule(allowedDependencies = "order")        // root package of order
@ApplicationModule(allowedDependencies = "order :: spi") // named interface "spi" only
@ApplicationModule(allowedDependencies = "order :: *")   // all named interfaces
```

A sketch from your draft, placed in `package-info.java` of the `inventory` module:

```java
// package-info.java in the inventory module
@org.springframework.modulith.ApplicationModule(allowedDependencies = "order")
package com.shop.inventory;
```

This says the inventory module may depend on the root package of order, and nothing else. An accidental new dependency then fails verification.
The documentation notes that modules without explicit dependencies can access both a module’s root package and its spi named interface.
Exposing more than the root package
Sometimes a module needs to expose a second package, for example a set of extension types. You do that with a named interface, declared in that package’s `package-info.java`:

```java
@org.springframework.modulith.NamedInterface("spi")
package com.shop.order.spi;
```

Other modules can then be allowed to depend on order :: spi. This keeps the exposed surface a deliberate choice.

# Open modules and shared modules
Two escape hatches exist, and both deserve suspicion:
- `@ApplicationModule(type = Type.OPEN)` allows other modules to access that module's internals. The documentation says it is meant for legacy code migration, because in a fully modularized application it "usually hints at sub-optimal modularization."
- `@Modulithic(sharedModules = ...)` names modules that are always included in application module integration tests.

Treat both as temporary tools, not as a place to park design problems.

# Verify the structure in a test

```java
class ModularityTests {

    ApplicationModules modules = ApplicationModules.of(ShopApplication.class);

    @Test
    void verifiesModularStructure() {
        modules.verify();
    }

    @Test
    void writesDocumentation() {
        new Documenter(modules).writeDocumentation();
    }
}
```

`verify()` enforces the three rules listed earlier, and a violation fails the build. The Documenter class has a no-argument `writeDocumentation()` method in the project source, so the call above is valid.

- According to the documentation page on documenting modules, the Documenter produces Asciidoc snippets of two kinds:
Component diagrams in C4 or UML style, rendered via PlantUML. `writeModulesAsPlantUml()` covers all modules, and `writeIndividualModulesAsPlantUml()` creates diagrams for each module and the modules it directly depends on.
- Application module canvases, described as “a tabular overview about the module and the most relevant elements in those,” including Spring beans, aggregate roots, events published and listened to, and configuration properties. `writeModuleCanvases()` creates these.

By default the output goes to a `spring-modulith-docs` folder in the build output folder.
One caveat on the draft’s wording. It said generated documentation “can’t drift from the implementation.” The accurate version is that it is regenerated from the code each time the test runs, so it does not drift as long as you keep running the test.

# Integrate through events

Instead of a direct call from the order module to the inventory module, publish an event:

```java
// order module
public record OrderCompleted(UUID orderId) {}

@Service
class OrderService {
    private final ApplicationEventPublisher events;

    OrderService(ApplicationEventPublisher events) {
        this.events = events;
    }

    @Transactional
    void complete(Order order) {
        // business logic
        events.publishEvent(new OrderCompleted(order.id()));
    }
}
```

```java
// inventory module
@Component
class InventoryManagement {

    @ApplicationModuleListener
    void on(OrderCompleted event) {
        // reserve stock
    }
}
```
The constructor was added to the first snippet, because the draft declared the field without ever assigning it.

# What @ApplicationModuleListener actually is

The annotation’s own source documentation calls it “an Async Spring TransactionalEventListener that runs in a transaction itself,” and “syntactic sugar for the generally recommend setup to integrate application modules via events.” In the source, it is meta-annotated with three things:

- @Async
- @Transactional(propagation = Propagation.REQUIRES_NEW)
- @TransactionalEventListener

So the draft’s description holds up: the listener runs asynchronously, in its own transaction, tied to the commit of the publishing transaction. The reference page says the transactional event listener runs “at transaction commit.”

The reference documentation spells out the cost of this setup: “This now effectively decouples the original transaction from the execution of the listener.” And it warns that “the event publication is lost, unless each listener actually implements its own safety net.”

That is the reliability question. If the application stops between the commit and the listener, the event can be lost.

# The event publication registry

The registry is the safety net. Per the documentation, entries are written “into an event publication log as part of the original business transaction.” Each transactional event listener is wrapped in an aspect that “marks that log entry as completed if the execution of the listener succeeds.” If it fails, “the log entry stays untouched so that retry mechanisms can be deployed.”

![](life_event_publication.webp)

Details confirmed from the pages:
- Stores. The registry is backed by an EventPublicationRepository with implementations for JPA, JDBC and MongoDB, and the starter list also includes Neo4j (via Spring Data Neo4j). MongoDB needs a replica set because it requires transactions.
- Completion modes. By default, completion sets a completion date. The spring.modulith.events.completion-mode property can switch to delete (remove the entry) or archive (move it to an archive).
- Lifecycle. The current docs list five states: PUBLISHED (stored and waiting), PROCESSING (a listener has claimed it), COMPLETED, FAILED and RESUBMITTED (a failed publication is pending again).
- Staleness. A background task periodically marks stale publications as failed. The durations live under spring.modulith.events.staleness, and the documentation says that if they are all zero, which is the default, "no automatic marking as failed occurs." The check interval defaults to one minute.
- Restart republishing. Automatic republication is enabled with spring.modulith.events.republish-outstanding-events-on-restart. The property defaults to false, and the configuration appendix says enabling it is usually not recommended for multi-instance deployments.

The draft said Modulith 2.0 “revamped” the registry with an explicit lifecycle of “submitted, started, completed, failed.” Two corrections. The state names in the current documentation are the five listed above, not those four. And although I could confirm the current lifecycle, the pages I read did not say which release introduced it, so the “2.0” attribution could not be confirmed.
## Design listeners for repeats

The documentation does not contain an explicit “at-least-once delivery” statement. What it does say is that failed publications stay in the log for retries and that they can be resubmitted. From that, a conclusion follows that is an inference and not a quote: a listener can be run more than once for the same event, so it should be safe to run twice.

Practical consequences:
- Make listeners idempotent. Reserving stock twice for one order should not double-reserve. A unique constraint on the order id in the reservation table is one way to make a repeat harmless.
- Decide who owns failed publications. Someone needs to look at entries that stay incomplete, and to decide whether to resubmit them.
- Keep events small and stable. Events become part of a module’s public contract.

## Test one module at a time

```java
@ApplicationModuleTest
class InventoryIntegrationTests {

    @Test
    void reservesStockWhenOrderCompletes(Scenario scenario) {
        scenario.publish(new OrderCompleted(orderId))
                .andWaitForStateChange(() -> stockRepository.findByOrder(orderId))
                .andVerify(stock -> assertThat(stock).isPresent());
    }
}
```

This is a sketch: orderId and stockRepository would need to be defined in the test class.
What the testing page confirms:
- `@ApplicationModuleTest` bootstraps only the module the test belongs to, "similar to what @SpringBootTest would have achieved but with the bootstrap actually limited to the application module the test resides in." It needs the spring-modulith-starter-test dependency.
- The bootstrap mode defaults to `STANDALONE`. `DIRECT_DEPENDENCIES` also starts the modules the current one directly depends on, and `ALL_DEPENDENCIES` starts the whole dependency tree.
- If the module’s beans reference beans in modules that are not started, bootstrapping fails. The documentation recommends mocking them with `@MockitoBean`, and says many cross-module dependencies usually signal high coupling, which events can replace.
- `scenario.publish(...)` publishes an event in a transaction. By default, "non-null values and non-empty Optionals will be considered a conclusive state change," which is why the Optional returned by findByOrder works in the example.
- State changes triggered by the stimulus are never rolled back, so they must be cleaned up manually, for example with `andCleanup(...)`.
- Timing can be adjusted per scenario with `.customize(cf -> cf.atMost(Duration.ofSeconds(2)))`.

The draft said the API details changed between 1.x and 2.x. The page I read documents version 2.1.1 and has no migration section, so I could not confirm specific differences. The advice to check the documentation for your version still stands.
There is also a build-time feature worth knowing about: change-aware test execution, added in 1.3 through the `spring-modulith-junit` dependency, which selects tests based on which modules changed. It backs off when running from an IDE or when build files change.

## Additional capabilities

- Event externalization to Kafka (via Spring Kafka), AMQP (Spring AMQP) and JMS (Spring’s JMS support, which does not support routing keys), plus Spring Messaging. This is useful when a module later becomes a separate service.
- Observability. With the `spring-modulith-observability-core` dependency, components that form a module's API are decorated so that invocations create Micrometer spans, tagged with the module identifier, invocation type, method and module name. Spring Modulith also registers counters for published domain events, module.events.published and one per event type. The draft said event counting arrived "since 1.4." The pages did not say which version added it, so that is not claimed here.
- Module-aware Flyway migrations. The runtime documentation says “As of Spring Modulith 2.0, we support the execution of module-specific Flyway migrations.” Module migrations live in a folder per module, with a separate tracking table per module. It is enabled with spring.modulith.runtime.flyway-enabled.
- Runtime verification at startup. With the `spring-modulith-runtime` dependency, startup verification runs only if spring.modulith.runtime.verification-enabled is true. The configuration appendix lists the default as false, so the draft's "off by default" is confirmed.

# Which version should you pick?

The compatibility table in the appendix lists, for each Modulith line, the Spring Boot version it was compiled against:
- Modulith 1.1 against Spring Boot 3.2
- Modulith 1.2 against 3.3
- Modulith 1.3 against 3.4
- Modulith 1.4 against 3.5
- Modulith 2.0 against 4.0

Each 1.x line was also tested against a range of older Boot 3.x versions. The 2.0 row in the copy of the table I read was still marked as a snapshot, and had no row for 2.1.x. The reference documentation I read was for 2.1.1, and the project’s main branch builds against a Spring Boot 4.x milestone. So “1.4.x with Boot 3.5, and 2.0 and later with Boot 4” is a fair summary, with one hedge: the table I read did not explicitly list stable 2.x releases, so confirm your exact combination in the compatibility appendix for the version you use.

# Common pitfalls

- Modules that are too small. This turns a design tool into noise and pushes everything into events.
- A “shared” package that becomes a dumping ground. It hides coupling that the verification would otherwise show.
- Event overuse. Use events for genuine cross-module reactions, not for every call.
- Shared tables between modules. The module boundary then exists only in the package structure.
Suppressing verification failures. Each exemption slowly erodes the model. The open module type in particular is documented as a migration aid.
Forgetting the registry. The listener shortcut is asynchronous. Without the registry, the documentation says the publication can be lost.

# Adoption checklist

- Choose a Modulith version that matches your Spring Boot line.
- Sketch modules from business capabilities, and keep the first version coarse.
- Record boundary decisions in short design notes.
- Add the ModularityTests class and make verify() part of CI.
- Declare allowed dependencies for modules that need strict control.
- Replace direct cross-module calls with events where the reaction can be asynchronous.
- Enable the event publication registry and make listeners idempotent.
- Decide who monitors and resubmits failed publications.
- Add module-level integration tests.
- Generate the documentation and review it with the team regularly.

# When not to use it

For a very small application, the conventions and the learning curve may not pay off. And Spring Modulith checks dependencies between packages. It does not check business correctness. Good design remains your responsibility.

# Modular monolith first, microservices if you must

Clear boundaries create options. If a module later needs to scale independently or be owned by a separate team, its public API and events are already defined, which makes extraction cheaper than untangling a ball of mud. The externalization support mentioned earlier is one concrete help here.
Often you never need to extract anything, and a well-structured monolith is simpler to deploy, debug and test than a distributed system. That last claim is a common engineering view, not a measured result, so weigh it against your own situation.

# Conclusion

Spring Modulith makes the structure of a modular monolith visible and enforceable. The tooling is the easy part. The valuable work, and the harder one, is deciding where the boundaries belong. Make that decision from the business domain, write it down, enforce it in the build, and revisit it as the system and the business evolve.

# What I could and could not confirm

Confirmed from the documentation and source I read
- Module detection (direct sub-packages of the main package), API versus internal packages, named interfaces, the three forms of allowedDependencies, open and shared modules (Fundamentals page).
- The three rules verify() enforces and detectViolations() (Verification page).
- Documenter outputs, method names and default output folder (Documentation page), and that writeDocumentation() exists (project source on GitHub).
- @ApplicationModuleListener is meta-annotated with @Async, @Transactional(REQUIRES_NEW) and @TransactionalEventListener (project source and Events page).
- Registry behavior, stores, completion modes, the five lifecycle states, staleness defaults, and restart republishing (Events page and Appendix).
- @ApplicationModuleTest, bootstrap modes, the Scenario API behavior (Testing page).
- Externalization targets, tracing and event metrics, module-aware Flyway from 2.0, runtime verification default false (Events, Production-ready, Runtime pages and Appendix).
- The compatibility table rows for 1.1 to 1.4 and 2.0.

# Could not confirm, and how I handled it

- Which release introduced the five-state registry lifecycle and the event-count metrics: not stated on the pages. Dropped the “2.0” and “since 1.4” attributions.
- Differences in the testing API between 1.x and 2.x: no migration section. Kept as “check your version.”
An explicit “at-least-once” or idempotency statement: not in the docs. Presented as an inference from the retry behavior.
- Stable 2.x to Spring Boot mapping: the table I read lists 2.0 as a snapshot, and has no 2.1 row. Hedged.
- The nine boundary heuristics, “start coarse,” and the modular-monolith-versus-microservices claims: design judgment from domain-driven design practice, not from the docs. Labeled as such. I did not fetch a source on bounded contexts or Eric Evans’s book.
- I did not compile or run any code in this article, and I did not run a Spring Modulith build. The snippets are the ones from your draft with the fixes noted below, checked against the documentation and source by reading.
