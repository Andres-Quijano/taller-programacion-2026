# taller-programacion-2026

Semester project for the Taller de Programación course (Software Engineering, Universidad Manuela Beltrán — 2026-262). The application models a small e-commerce store: customers, products, a shopping cart and orders, built as a Java 21 console/service application with Gradle.

## Purpose

This repository is the working space for Didactic Unit 1: Advanced Programming Fundamentals with AI — OOP, SOLID and GitHub Copilot. The goal is not only to make the code run, but to build it with a professional workflow: a clean layered architecture, custom exception hierarchies, functional interfaces, the five SOLID principles, unit tests, and a critical evaluation of every suggestion produced by GitHub Copilot. AI-generated code is never committed as-is: it is reviewed, corrected and documented.

## Domain

The store domain demonstrates the six pillars of OOP:

- Abstraction — abstract base types such as `Product` expose only what clients need.
- Encapsulation — private fields with controlled access and validation in constructors.
- Inheritance — specialized products (physical and digital) extend the base type.
- Polymorphism — pricing and shipping behave differently per product type.
- Association — an `Order` is composed of `OrderItem` objects and references a `Customer`.
- Cohesion — each class keeps a single, well-defined responsibility.

## Project structure

```
src/
├── main/java/com/umb/taller/
│   ├── domain/          # Entities, value objects, exceptions, interfaces
│   ├── application/     # Services and use cases
│   └── infrastructure/  # Repositories and technical adapters
└── test/java/com/umb/taller/
```

## Tech stack

- Java 21 (LTS)
- Gradle (Groovy DSL)
- JUnit 5 + AssertJ for testing
- SLF4J + Logback for logging
- VS Code + GitHub Copilot

## Build and run

```bash
./gradlew build     # compile and run tests
./gradlew test      # run the test suite only
./gradlew run       # start the application
```

## Conventions

Commits follow the Conventional Commits specification (`feat:`, `fix:`, `refactor:`, `test:`, `docs:`). Every feature is developed in its own branch and merged through a pull request written in English.

## Authors

- Andrés Felipe Quijano Niño — Universidad Manuela Beltrán
- Daniel Alejandro Niño Cicuamia — Universidad Manuela Beltrán
- Zhadyth Alejandra Puentes Velandia — Universidad Manuela Beltrán

## License

Academic use only — Universidad Manuela Beltrán, 2026.
