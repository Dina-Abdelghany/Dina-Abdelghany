# Dina Abdelghany

### Junior Java Backend Developer

Computer Science graduate focused on building backend applications with Java and Spring Boot. Interested in REST APIs, transaction handling, security, asynchronous processing and maintainable service design.

[Email](mailto:dina.abdelghany.000@gmail.com) · [LinkedIn](https://www.linkedin.com/in/dina-abdelghany)

## Featured projects

### [NearMe](https://near-me.tech) · [case study](https://github.com/Dina-Abdelghany/nearme-case-study)
A live loyalty card platform for small shops in Egypt. Customers scan a shop's QR code and get a stamp card in Google Wallet, with no app to install. Merchants manage branches, rewards and campaigns. Wallet updates run in background workers outside database transactions, retries can't double-count stamps, and tenants are isolated at the database level. The code is private because it's a real product; the case study explains the design.

**Stack:** Java 21, Spring Boot, PostgreSQL, React, Docker Compose, Caddy

### [Sentinel Bank](https://github.com/Dina-Abdelghany/sentinel-bank)
Banking REST API: JWT authentication with login lockout, accounts, deposits, withdrawals and transfers. Balances are updated under row locks taken in a fixed order (no deadlocks), retries are safe with idempotency keys, and every outgoing transaction goes through rule-based fraud detection with admin review and an audit log. Covered by unit, integration and concurrency tests.

**Stack:** Java 21, Spring Boot, Spring Security, Spring Data JPA, PostgreSQL, Flyway, JUnit, Docker, GitHub Actions

### [CallCraft](https://github.com/Dina-Abdelghany/callcraft-api)
AI call analytics API for sales and support teams. Managers upload recorded calls, and an AI model returns a transcript, agent scores and coaching tips, and shows whether lost deals come from marketing or from the sales team. Processing is asynchronous: transactional outbox, RabbitMQ with retry and dead-letter queues, optimistic locking against duplicate messages, and multi-tenant data isolation.

**Stack:** Java 21, Spring Boot, Spring Security, PostgreSQL, RabbitMQ, MinIO, Gemini API, Docker, GitHub Actions

### [Retivio Smart Library API](https://github.com/Dina-Abdelghany/Retivio-Smart-Library-API)
Spring Boot library API with endpoints for books, users, borrowing history, reviews, search logging, and recommendations. The current repository uses JSON-backed repositories.

**Stack:** Java 17, Spring Boot, OpenAPI/Swagger, Maven

## Skills

- **Languages:** Java, SQL
- **Backend:** Spring Boot, REST APIs, Spring Security (JWT), Spring Data JPA, validation, layered architecture
- **Messaging and storage:** RabbitMQ, transactional outbox, MinIO (S3)
- **Databases:** PostgreSQL, Flyway, H2
- **Testing:** JUnit 5, Mockito, integration tests
- **Tools:** Maven, Git, GitHub Actions, Docker, Swagger/OpenAPI
- **Currently learning:** design patterns and system design

## Contact

- Email: [dina.abdelghany.000@gmail.com](mailto:dina.abdelghany.000@gmail.com)
- LinkedIn: [linkedin.com/in/dina-abdelghany](https://www.linkedin.com/in/dina-abdelghany)
