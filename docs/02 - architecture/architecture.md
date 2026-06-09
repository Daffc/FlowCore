# Architecture Document

## Overview

FlowCore is an event-driven order processing platform built as a Modular Monolith.

The system is organized around independent business domains and follows the principles of Domain-Driven Design (DDD), Clean Architecture, and Event-Driven Architecture (EDA).

The architecture is intentionally designed to support future extraction of modules into independent microservices while maintaining minimal changes to the domain model and application logic.

---

## Architectural Style

### Primary Style

* Modular Monolith

### Supporting Architectural Patterns

* Domain-Driven Design (DDD)
* Clean Architecture
* Event-Driven Architecture (EDA)
* CQRS (where appropriate)
* Domain Events
* Outbox Pattern (future evolution)

---

## High-Level Architecture

```mermaid
flowchart TB

    subgraph FlowCore["FlowCore (Modular Monolith)"]

        Orders["Orders Module"]
        Payments["Payments Module"]
        Notifications["Notifications Module"]

        EventBus["Internal Event Bus"]

        Orders --> EventBus
        Payments --> EventBus
        Notifications --> EventBus

        EventBus --> Orders
        EventBus --> Payments
        EventBus --> Notifications
    end

    Infrastructure["Infrastructure"]

    Database["PostgreSQL"]
    Broker["RabbitMQ (Future)"]

    FlowCore --> Infrastructure
    Infrastructure --> Database
    Infrastructure -.-> Broker
```

---

## Architectural Principles

### Module Independence

Each module owns:

* Its domain model
* Application layer
* Infrastructure layer
* Persistence concerns
* Domain events

Modules must not directly access internal implementation details of other modules.

---

### Event-Driven Communication

Modules communicate through events rather than direct service calls whenever possible.

Preferred:

```text
Orders
    ↓
OrderCreatedEvent
    ↓
Payments
```

Avoid:

```text
Orders
    ↓
Payments.Process()
```

This approach minimizes coupling and facilitates future service extraction.

---

### Dependency Direction

Dependencies must always point inward.

```mermaid
flowchart TB

    Infrastructure["Infrastructure"]
    Application["Application"]
    Domain["Domain"]

    Infrastructure --> Application
    Application --> Domain
```

The Domain layer must not depend on any external framework or infrastructure technology.

---

## Solution Structure

```text
src/
|
├── Api
│
├── BuildingBlocks
│   ├── SharedKernel
│   ├── EventBus
│   ├── Persistence
│   └── Observability
│
├── Modules
│   |
│   ├── Orders
│   │   ├── Domain
│   │   ├── Application
│   │   ├── Infrastructure
│   │   └── Contracts
│   │
│   ├── Payments
│   │   ├── Domain
│   │   ├── Application
│   │   ├── Infrastructure
│   │   └── Contracts
│   │
│   └── Notifications
│       ├── Domain
│       ├── Application
│       ├── Infrastructure
│       └── Contracts
│
└── Tests
```


---

## Modules

### Orders Module

Responsible for the order lifecycle.

#### Responsibilities

* Create orders
* Retrieve orders
* Manage order status transitions
* Publish order-related events

#### Produced Events

* OrderCreated
* OrderCancelled
* OrderCompleted

#### Consumed Events

* PaymentApproved
* PaymentRejected

#### Design Patterns

* State
* Command
* Factory Method
* Observer

---

### Payments Module

Responsible for payment processing.

#### Responsibilities

* Process payments
* Validate payment requests
* Simulate external payment providers
* Publish payment outcomes

#### Produced Events

* PaymentApproved
* PaymentRejected
* PaymentRefunded

#### Consumed Events

* OrderCreated

#### Design Patterns

* Strategy
* Template Method
* Adapter
* Facade

---

### Notifications Module

Responsible for user communication.

#### Responsibilities

* Consume domain events
* Generate notification messages
* Deliver notifications
* Maintain notification history

#### Consumed Events

* OrderCreated
* PaymentApproved
* PaymentRejected
* OrderCompleted

#### Produced Events

* NotificationSent
* NotificationFailed

#### Design Patterns

* Strategy
* Builder
* Decorator
* Chain of Responsibility

---

## Internal Communication

Modules communicate through an internal event bus abstraction.

Example workflow:

```mermaid
sequenceDiagram

    participant User
    participant Orders
    participant EventBus
    participant Payments
    participant Notifications

    User->>Orders: Create Order

    Orders->>EventBus: Publish OrderCreated

    EventBus->>Payments: OrderCreated

    Payments->>EventBus: Publish PaymentApproved

    EventBus->>Orders: PaymentApproved

    EventBus->>Notifications: PaymentApproved

    Notifications->>Notifications: Send Notification
```

This event-driven communication model mirrors the future distributed architecture.

---

## Persistence Strategy

Each module owns its persistence model.

Logical separation is maintained through:

* Dedicated DbContexts
* Dedicated schemas
* Independent repositories

Example:


```mermaid
flowchart LR

    subgraph PostgreSQL

        OrdersSchema["orders.*"]
        PaymentsSchema["payments.*"]
        NotificationsSchema["notifications.*"]

    end

    Orders["Orders Module"] --> OrdersSchema
    Payments["Payments Module"] --> PaymentsSchema
    Notifications["Notifications Module"] --> NotificationsSchema
```

Cross-module database access is prohibited.

---

## Event Bus

### Initial Implementation

Internal in-process event dispatching.

Possible implementations:

* MediatR
* Custom Event Dispatcher

### Future Evolution

External messaging infrastructure:

* RabbitMQ
* Azure Service Bus
* Kafka

The event contracts should remain unchanged during this transition.

---

## Testing Strategy

### Unit Tests

Validate:

* Domain rules
* State transitions
* Business invariants

### Integration Tests

Validate:

* Module interaction
* Persistence behavior
* Event publishing

### Architectural Tests

Validate:

* Dependency rules
* Module boundaries
* Clean Architecture constraints

---

## Observability

The platform should support:

* Structured logging
* Distributed tracing
* Metrics collection

Future integrations may include:

* OpenTelemetry
* Prometheus
* Grafana

---

## Security

Initial scope:

* Basic authentication
* Authorization policies
* Input validation

Advanced security concerns are outside the initial scope.

---

## Evolution Path

### Phase 1

Modular Monolith

```text
Single Process
Single Database
Internal Events
```

### Phase 2

Messaging Introduction

```text
Single Process
Single Database
RabbitMQ
```

### Phase 3

Service Extraction

```text
Order Service
Modular Monolith
```

### Phase 4

Distributed Architecture

```text
Order Service
Payment Service
Notification Service
RabbitMQ
API Gateway
```

---

## Architectural Goals

The architecture aims to achieve:

* High cohesion
* Low coupling
* Maintainability
* Testability
* Evolvability
* Clear domain boundaries
* Gradual migration to microservices

The system should remain easy to understand and modify while supporting future architectural growth.

---
## Future Distributed Architecture

```mermaid
flowchart LR

    Client["Client"]

    Gateway["API Gateway"]

    OrderService["Order Service"]

    PaymentService["Payment Service"]

    NotificationService["Notification Service"]

    RabbitMQ["RabbitMQ"]

    Client --> Gateway

    Gateway --> OrderService

    OrderService --> RabbitMQ

    RabbitMQ --> PaymentService

    PaymentService --> RabbitMQ

    RabbitMQ --> NotificationService
```