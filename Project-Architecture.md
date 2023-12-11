# Project Architecture and Design Patterns

This project utilizes a Layered Architecture approach, organized into various layers each with distinct responsibilities and technologies. Before diving into the layers, let's clarify some key aspects:

- **SKU as Products:** For simplicity, SKUs are referred to as Products.
- **Cabinet Identification:** Cabinets are identified using a GUID to distinguish them uniquely, as they don't have a key value like JanCode for Products.

## Architecture Overview

The project is structured from the bottom (Layer 6) to the top (Layer 1):

### 6. Solution Items
- Contains crucial project files like the `sku.csv` model.

### 5. Tests
- Implements both unit and integration tests using MS Test.
- Utilizes the [Builder Design Pattern](https://refactoring.guru/design-patterns/builder) for creating complex objects like cabinets, simplifying test development.

### 4. Infrastructure
- Manages database communication, specifically with Redis, which is cloud-hosted.
- Employs the [Repository Pattern](https://medium.com/@kerimkkara/implementing-the-repository-pattern-in-c-and-net-5fdd91950485) to segregate domain logic and facilitate testing via interface mocking.

### 3. Services Layer
- Acts as the intermediary between user interface and backend logic.
- Introduces DTOs (Data Transfer Objects) to isolate the Infrastructure layer from direct user access.
- Implements [Strategy Pattern](https://refactoring.guru/design-patterns/strategy/csharp/example) for validation, enforcing single responsibility and integrating with the [Notification Pattern](https://dev.to/rcarneironet/notification-pattern-with-c-and-net-core-hka) for robust error feedback.
- Handles business logic, including user login and cabinet validations.
- Service classes invoke strategies, transform data into entities, and interact with repositories.

### 2. Client
- Intended for the user interface (web or desktop application) but currently undeveloped.

### 1. API
- The entry point of the application, featuring dependency injections, configuration settings, Docker setup, Azure publishing profile, Swagger configuration, and Controllers with authorization.

## Design Patterns and Practices

The project incorporates various design patterns and best practices:

- **Builder Pattern:** Simplifies the creation of complex objects.
- **Repository Pattern:** Decouples domain logic from database interaction.
- **Strategy Pattern:** Encapsulates algorithms and validations.
- **Notification Pattern:** Enhances error reporting and user feedback.
- **Domain-Driven Design (DDD):** Focuses on complex domain logic.
- **Clean Code & Architecture:** Ensures maintainability and scalability.

