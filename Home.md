## The Clean Architecture Manga Reference Guide :cyclone:

Sample implementation of the **Clean Architecture Principles with .NET Core**. Use cases as central organizing structure, decoupled from frameworks and technology details. Built with small components that are developed and tested in isolation.

**Manga** is a virtual Wallet application in which a customer can register an account then manage the balance with `Deposits`, `Withdraws` and `Transfers`.

## Motivation

> Learn how to design modular applications.
>
> Explore the .NET Core features.

### Learn how to design modular applications

Learning how to design modular applications will help you become a better engineer. Designing modular applications is the holy grail of software architecture, it is hard to find engineers experienced in designing applications which allows adding new features in a steady speed. 

### Explore the .NET Core features

.NET Core brings a sweet development environment, an extensible and cross-platform framework. We will explore the benefits of it in the infrastructure layer and we will reduce its relevance in the application layer. The same rule is applied for modern C# language constructions.

### Learn from the open source community

This is continually updated, open source project.

[Contributions](#contributors-) are welcome!

## Contributing

> Learn from the community.

Feel free to submit pull requests to help:

* Fix errors
* Improve sections
* Add new sections
* Submit questions and bugs

## Index of Clean Architecture Manga

* [Use Cases](#use-cases)
* [Flow of Control](#register-flow-of-control)
  * [Register Flow of Control](#register-flow-of-control)
  * [Get Customer Details Flow of Control](#get-customer-details-flow-of-control)
* [Architecture Styles](#architecture-styles)
  * [Hexagonal Architecture Style](#ports-and-adapters-architecture-style)
    * [Ports](#ports)
    * [Adapters](#adapters)
    * [The Left Side](#the-left-side)
    * [The Right Side](#the-right-side)
  * [Onion Architecture Style](#onion-architecture-style)
  * [Clean Architecture Style](#clean-architecture-style)
* [Design Patterns](#design-patterns)
  * [Controller](#controller)
  * [ViewModel](#viewmodel)
  * [Presenter](#presenter)
    * [Standard Output](#standard-output)
    * [Error Output](#error-output)
    * [Alternative Output](#alternative-output)
  * [Unit of Work](#unit-of-work)
  * [First-Class Collections](#first-class-collections)
  * [Factory](#factory)
* [Domain-Driven Design Patterns](#domain-driven-design-patterns)
  * [Value Object](https://github.com/ivanpaulovich/clean-architecture-manga/wiki/Domain-Driven-Design-Patterns#value-object)
  * [Entity](https://github.com/ivanpaulovich/clean-architecture-manga/wiki/Domain-Driven-Design-Patterns#entity)
  * [Aggregate Root](https://github.com/ivanpaulovich/clean-architecture-manga/wiki/Domain-Driven-Design-Patterns#aggregate-root)
  * [Repository](https://github.com/ivanpaulovich/clean-architecture-manga/wiki/Domain-Driven-Design-Patterns#repository)
  * [Use Case](https://github.com/ivanpaulovich/clean-architecture-manga/wiki/Domain-Driven-Design-Patterns#use-case)
* [Separation of Concerns](#separation-of-concerns)
  * [Domain](#domain)
  * [Application](#application)
  * [Infrastructure](#infrastructure)
  * [User Interface](#user-interface)
* [Encapsulation](#encapsulation)
* [Test-Driven Development TDD](#test-driven-development-tdd)
  * [Fakes](#fakes)
* [SOLID](#solid)
  * [Single Responsibility Principle](#single-responsibility-principle)
  * [Open-Closed Principle](#open-closed-principle)
  * [Liskov Substitution Principle](#liskov-substitution-principle)
  * [Interface Segregation Principle](#interface-segregation-principle)
  * [Dependency Inversion Principle](#dependency-inversion-principle)
* [.NET Core Web API](#.net-core-webapi)
  * [Swagger and API Versioning](#swagger-and-api-versioning)
  * [Microsoft Extensions](#microsoft-extensions)
  * [Feature Flags](#feature-flags)
  * [Logging](#logging)
  * [Data Annotations](#data-annotations)
  * [Authentication](#authentication)
  * [Authorization](#authorization)
* [Entity Framework Core](#entity-framework-core)
  * [Add Migration](#add-migration)
  * [Update Database](#update-database)
* [Environment Configurations](#environment-configurations)
* [DevOps](#devops)
  * [Running the Application Locally](#running-the-application-locally)
  * [Running the Tests Locally](#running-the-tests-locally)
  * [Continuous Integration & Continuous Deployment](#continuous-integration-continuous-deployment)
* [Docker](#docker)
* [SQL Server](#sql-server)
* [Related Content and Projects](#related-content-and-projects)