# Introduction
I have chosen **Clean Architecture**, **Vertical Slice**, **Modular Monolith**, and **Domain-Driven Design** (DDD) together to create a powerful and future-proof software architecture, especially for a platform as ambitious as 116.

### Clean Architecture
Clean Architecture is a way of designing a system so that the core business rules and logic are completely independent of external factors like user interfaces, databases, or third-party services. It organizes your system in concentric layers, where each inner layer depends only on the one inside it, and never on the outer ones. This separation ensures that changes to things like data storage, APIs, or the way users interact with the system won’t break or alter the core rules of your application. Essentially, the system’s purpose and rules stay intact no matter how the outer technologies evolve.

This approach creates a strong boundary between what your system does (its purpose and rules) and how it interacts with the world (inputs, outputs, storage). For a business, it means you can confidently change or upgrade your external systems—like your admin dashboards, mobile apps, or content delivery channels—without needing to rewrite the critical parts of your logic. The result is a design that prioritizes long-term flexibility, maintainability, and adaptability, making it easier to grow and evolve as new requirements emerge.

### Modular Monolith
A Modular Monolith is a way of organizing an application into well-defined, self-contained modules while keeping it as a single deployable unit. Instead of building one giant, interconnected system where all parts are tightly coupled, a Modular Monolith splits functionality into smaller sections (modules), each responsible for its own domain or area of concern. These modules are independent in their responsibilities and internal structures but live in the same codebase and are deployed together.

This design strikes a balance between the simplicity of a single system and the organization of distributed systems. It allows teams to work on separate parts of the application without affecting unrelated areas, reduces duplication of logic, and ensures that boundaries between features are respected. For a growing business, it keeps development fast and organized while leaving the door open to eventually split modules into separate systems in the future if the scale demands it.

### Domain-Driven Design (DDD)
Domain-Driven Design (DDD) is a methodology focused on understanding and modeling a system based on the real-world domain it represents. It encourages teams to collaborate closely with domain experts to develop a shared vocabulary and clear understanding of business concepts. The system is then divided into distinct “bounded contexts,” each representing a specific area of the business, like content management, user engagement, or monetization. This prevents overlapping concerns and makes each part of the system reflect its specific domain.

DDD also emphasizes capturing the rules, behaviors, and relationships of the business domain in code in a way that mirrors how people in the organization talk about them. It prioritizes clarity and alignment with real-world processes, reducing the gap between technical implementation and business needs. This leads to systems that are more intuitive, easier to maintain, and capable of evolving as business requirements change.

### Vertical Slice Architecture
Vertical Slice Architecture is an approach that organizes code around features or use cases, rather than generic technical layers like “controllers,” “services,” or “repositories.” Each vertical slice contains all the necessary parts—request handling, business rules, and data access—to handle one specific action in the system. These slices are self-contained and independent, meaning they can be developed, tested, and maintained in isolation from other features.

This design focuses development on delivering complete, meaningful functionality rather than building out generic layers first. For businesses, it means faster time-to-market for new features, less risk of unintended side effects when changing a feature, and easier onboarding for new developers, since they can work within a single slice without needing to understand the entire system. It also supports future scaling by allowing individual slices to be extracted as separate systems if necessary.

## Backend Modules
### 1️⃣ Core Module – The Heart of the System
The Core module acts as the foundation of your entire platform. It encapsulates all the shared logic, utilities, and cross-cutting concerns that are essential for consistency and scalability across the system. This module ensures that every other module operates within a unified set of rules and standards. It provides common functionality like system-wide constants, utility methods (e.g., for generating SEO-friendly slugs, date/time formatting, and content sanitization), notification mechanisms (emails, push notifications, in-app alerts), and lifecycle events that other modules can subscribe to or trigger.

It also centralizes error handling, logging, and messaging conventions so that user-facing and admin-facing components present consistent feedback and behavior. Moreover, Core provides mechanisms for data validation and normalization, ensuring data integrity even when multiple modules interact with the same resource.

Essentially, Core reduces duplication, enforces clean separation of concerns, and serves as the glue that binds all modules together.

### 2️⃣ User Module – Accounts, Roles, and Access Control
The User module manages the identities, credentials, and permissions of all people interacting with the system—whether they are platform clients consuming content or admins managing it. It includes everything required for user authentication (login, logout, password reset), authorization (who can do what), and role management (SuperAdmins, Moderators, Clients).

Admins are subdivided into permission tiers: SuperAdmins with full control, Moderators with limited approval/edit rights, and possibly future tiers for specialized tasks (like analytics-only roles). Clients have minimal roles: reading articles, watching videos, interacting with content (likes, shares, bookmarks), but no content creation rights.

The module also keeps an audit trail of admin actions for transparency and accountability (e.g., who approved or rejected a piece of content). For user-centric features like bookmarks and playlists, it maintains each client’s personal data store.

This module acts as the security gatekeeper for the platform, ensuring that only authorized users can access protected resources or perform sensitive actions.

### 3️⃣ Content Module – Content Taxonomy, Categories, and Pricing Rules
The Content module provides a flexible framework for defining and organizing content structures, categories, and monetization schemes. It does not handle individual content items (like articles or videos) but focuses on the meta-structure and business logic around content types.

Admins use this module to define and manage:

Content Types: e.g., Article, Video, and potential future types (e.g., Podcasts, Photo Galleries).

Categories: hierarchical groupings like “Music Videos,” “Industry News,” “Gossip,” or “Documentaries.”

Promotion Tiers and Pricing Plans: specifying rules and costs for paid placements such as Alaune (headline), Sponsored content, Featured content, or lower-tier visibility options.

By decoupling content taxonomy from the actual content, this module allows for future flexibility. New categories or pricing models (e.g., premium pricing for seasonal content like year-end recaps) can be added without modifying the Article or Video modules. It is the central authority for defining how content is classified and monetized on the platform.

### 4️⃣ Article Module – Articles Lifecycle & User Engagement
The Article module manages the entire lifecycle of articles—from creation to approval, publishing, and archiving—and supports all user interactions with them. Admins can draft, edit, submit for review, and approve or reject articles. SuperAdmins or Moderators can assign promotional tags like Alaune, Sponsored, or Featured to increase an article’s visibility based on client payments defined in the Content module.

For end users (clients), the module provides full interactivity:

Reading and navigating articles

Liking, commenting, sharing, and bookmarking articles

Search and filter functionality based on category, tags, authors, or popularity

SEO-friendly article slugs and metadata to maximize discoverability both on the platform and on search engines.

This module also enforces comment moderation workflows for admin-approved user comments and integrates sharing mechanisms with social platforms. The focus is on creating a dynamic content ecosystem where articles aren’t just read but actively engaged with.

### 5️⃣ Video Module – Video Management, Metadata & Playlists
The Video module handles all aspects of video content management, including uploading, categorization, metadata enrichment, publishing, and promotion. It leverages the taxonomy and pricing rules from the Content module, allowing admins to assign each video to categories like “Flexbeat,” “Behind The Lyrics,” “Le Focus,” or “Discovery.”

Each video can be tagged with artists, hosts, or featured guests, providing richer context and enabling smarter search/discovery features for end users. Videos are linked to their respective YouTube sources, with the platform displaying only the latest comments (e.g., top 10) while offering a direct link to the full discussion on YouTube.

For end users, this module supports:

Watching videos on the platform

Sharing, bookmarking, and rating videos (1–5 stars)

Creating personal playlists for later viewing

### 6️⃣ Ads Module – Smart Advertising & Revenue Engine
The Ads module is the core of the platform’s monetization strategy. It manages the creation, scheduling, prioritization, and display of advertisements across all areas of the platform. Ads come in two primary forms:

Banner Ads: static or rotating ads placed in strategic areas (homepage, article pages, video pages)

Popup Ads: immersive story-like popups that appear after set intervals, cycling through multiple ads similar to Instagram Stories.

Admins can:

Define ad campaign durations (weeks, months) and pricing tiers

Set priority rules: high-tier (premium) ads dominate prime locations, while lower-tier ads are rotated to ensure fair visibility.

Monitor ad performance metrics (impressions, clicks, conversions)

The module ensures advertisers get the visibility they pay for while maximizing inventory utilization for the platform.


It also supports promotional workflows for featured placements and integrates SEO metadata for optimized video discovery outside the platform.

### 7️⃣ Analytics Module – Engagement Tracking & Insights
The Analytics module captures and aggregates data across all other modules to provide actionable insights for platform administrators. It tracks user behaviors and content performance, including:

Article metrics: reads, likes, comments, shares, bookmarks

Video metrics: views, ratings, shares, playlists

Ad metrics: impressions, click-through rates, engagement

Social media metrics: shares, link clicks from Facebook, Twitter, Instagram, and YouTube

Admins can view this data in comprehensive dashboards featuring:

Top-performing articles and videos

Most active categories

Revenue reports from ad campaigns and promoted content

Trends in user engagement over time

This module equips decision-makers with the knowledge needed to fine-tune content strategies, ad pricing models, and promotional efforts.

## Tech Stack
**The Tech Stack powering 116 is built on C# and .NET, leveraging ASP.NET Core as the backbone of the application.** This robust foundation provides a modern, scalable, and high-performance environment for building both the modular monolith backend and API services. To enhance development productivity, maintainability, and performance, we have integrated a range of carefully selected libraries and tools. These include:

- Carter – for defining lightweight, minimal APIs with a clean routing layer.

- FluentValidation – for declarative, fluent validation of requests and business rules.

- Mapster – to handle object mapping between domain models, DTOs, and view models efficiently.

- Entity Framework Core (with NPGSQL for PostgreSQL) – as the ORM for database access, using a code-first approach for schema management and migrations.

- Scrutor – for automatic dependency injection and service registration.

- Microsoft.Extensions. packages* – for configuration, caching, and dependency injection primitives.

- Redis – used as a distributed cache to accelerate API responses and reduce database load.

- RabbitMQ (with MassTransit) – enabling asynchronous communication between modules and supporting event-driven workflows.

- Serilog (with Seq sink) – for structured logging, diagnostics, and operational monitoring. ⚠️ **Note**: This can be changed later to use OpenTelemetry with Grafana.

- Keycloak – as the identity provider, supporting OAuth2 and OpenID Connect for secure authentication and authorization workflows.

This technology stack is designed around modern software architecture principles, including Clean Architecture, Domain-Driven Design (DDD), Vertical Slice Architecture, and CQRS patterns. It enables the building of a modular, maintainable system while allowing for reliable messaging (via the Outbox pattern) and scalable event-driven processes across the platform.

### ✅ ASP.NET Core (Minimal APIs)
ASP.NET Core acts as the backbone of the application, providing the framework to build lightweight, high-performance HTTP APIs. Using Minimal APIs (via Carter), you can define clean and expressive HTTP endpoints directly. These APIs act as entry points and are isolated from business logic, delegating work to the application and domain layers.

Minimal APIs make it easier to wire up features per module, reduce ceremony, and naturally align with Vertical Slice Architecture since each feature slice can expose its endpoints.

### ✅ Carter
Carter is used as a routing library for Minimal APIs. It promotes defining endpoints per feature or module, keeping controllers out of the picture. This fits perfectly with the Vertical Slice and modular approach since each feature can encapsulate its HTTP routes alongside its business logic.

It keeps the API surface minimal, reduces boilerplate, and makes each module independently testable and maintainable.

### ✅ FluentValidation
FluentValidation provides a declarative way to define validation rules for commands and queries. When combined with CQRS, every Command or Query (like CreateArticleCommand or UploadVideoCommand) has its validator. These validators ensure that inputs are correct before passing them into business logic, helping to maintain a clean separation of concerns.

This also integrates with MediatR pipeline behaviors to enforce validation globally across all requests.

### ✅ Mapster - Can be replaced by 
Mapster is a lightweight and high-performance object-mapping library. It’s used to map between domain models, DTOs, and view models without writing repetitive code. This supports Clean Architecture by keeping the API layer’s DTOs decoupled from domain entities, enforcing clear boundaries between layers.

For example, a domain Article entity can be mapped to an ArticleDto for API responses or data persistence.

### ✅ Microsoft.EntityFrameworkCore + Npgsql (PostgreSQL Provider)
Entity Framework Core is the ORM for data persistence, with PostgreSQL as the primary database. EF Core supports the repository pattern to abstract data access in the infrastructure layer and fits with DDD principles by handling aggregates and value objects.

Npgsql provides PostgreSQL support, letting you take advantage of JSONB columns, full-text search, and other PostgreSQL-specific features that are useful for content-heavy platforms.

EF Migrations allow version-controlled database schema changes and easy deployment.

### ✅ Scrutor
Scrutor extends .NET’s dependency injection with assembly scanning and decoration. It’s used to automatically register services, repositories, and handlers from modules. This aligns with modularity and Clean Architecture, making it easy to add or remove modules without touching central configuration files.

Scrutor also supports decorating services, which is useful for cross-cutting concerns like caching (using Redis) or logging.

### ✅ Microsoft.Extensions.Caching.StackExchangeRedis (Redis)
Redis serves as a distributed caching layer. It’s ideal for caching frequently accessed data like featured articles, video metadata, ads, or analytics counters. It supports the Cache-Aside Pattern, where data is first fetched from Redis and falls back to PostgreSQL if not found.

It improves read performance and reduces load on the database, which is essential for scalability as user traffic grows.

### ✅ Serilog + Seq - Later will replace with OpenTelemetry/Grafana
Serilog handles structured logging throughout the system. Logs can be enriched with contextual data (like user IDs or correlation IDs), which is vital for debugging and monitoring.

Seq acts as a centralized log aggregator and viewer. This helps monitor the system’s health, detect anomalies, and audit API usage across all modules.

### ✅ CQRS (Command Query Responsibility Segregation) with MediatR
CQRS splits operations into Commands (write operations) and Queries (read operations). Each operation is self-contained and processed via MediatR handlers. This supports Vertical Slice Architecture by isolating each feature’s workflow.

Commands: Create, update, delete (e.g., CreateArticleCommandHandler)

Queries: Fetch data (e.g., GetFeaturedVideosQueryHandler)

It enhances clarity, maintainability, and scalability by ensuring no mixing of read/write responsibilities.

### ✅ Outbox Pattern for Reliable Messaging
The Outbox Pattern ensures reliable publishing of domain events (like ArticlePublished or VideoUploaded) to RabbitMQ. When a transaction saves changes to the database, it also saves outgoing messages into an Outbox table.

A background processor reads this Outbox table and publishes messages asynchronously. This avoids issues like losing events due to transaction failures, ensuring eventual consistency between modules or external systems.

### ✅ RabbitMQ + MassTransit
RabbitMQ provides asynchronous inter-module communication. It’s ideal for decoupled processes like notifying the Analytics module when a video is viewed or triggering an Ads campaign when a new content category is created.

MassTransit simplifies working with RabbitMQ by handling connections, retries, and message serialization. It also supports sagas for complex workflows.

### ✅ OAuth2 + OpenID Connect with Keycloak
Keycloak is used as the identity provider for authentication and authorization. It supports OAuth2 and OpenID Connect flows for secure token-based access control.

Admins authenticate against Keycloak, and the API validates JWT tokens for each request. Role-based access control ensures permissions are enforced across modules.

### ✅ Docker Compose (Keycloak, RabbitMQ, PostgreSQL, Redis)
Docker Compose manages service dependencies during development and deployment. It orchestrates Keycloak, RabbitMQ, PostgreSQL, Redis, and Seq, allowing you to spin up the full stack locally or in CI/CD pipelines.

This supports rapid testing and reduces friction when onboarding new developers.

