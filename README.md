# Warehouse Management System (WMS)

A full-stack web-based Warehouse Management System developed as an academic project at the University of the Thai Chamber of Commerce (UTCC) for **SP343: Special Topics in Computer Science Laboratory 2** and **SP333: Software Engineering**.

The application supports end-to-end inventory tracking, storage location management, stock movement logging (inbound, outbound, and internal transfers), and session-based user authentication.

## Key Features

- **Authentication & Access Control:** User registration, login, and server-side session filtering (`SessionFilter`, `AuthController`).
- **Admin User Management:** Manage system user accounts through an administrative interface.
- **Inventory & Location Management:** Create, update, and browse products and warehouse storage locations.
- **Stock Movement Tracking:** Record and review **Inbound**, **Outbound**, and **Transfer** logs for inventory auditing.
- **Operational Dashboard:** Centralized web interface for daily warehouse workflows.

## Tech Stack

- **Backend:** Java 23, Spring Boot 3.4.3 (Spring Web, Spring Data JPA, Bean Validation, Lombok)
- **Database:** MySQL 8 (`mysql-connector-j`, Hibernate ORM)
- **Frontend:** HTML5, Modular CSS3, Vanilla JavaScript
- **Build Tool:** Apache Maven (Maven Wrapper included)

## Project Structure

```text
wms/
├── pom.xml
└── src/main/
    ├── java/com/example/wms/
    │   ├── config/        # SessionFilter (session authentication)
    │   ├── controller/    # REST controllers (Auth, User, Product, Location, Inbound, Outbound, Transfer)
    │   ├── model/         # JPA entities
    │   ├── repository/    # Spring Data JPA repositories
    │   └── service/       # Business logic layer
    └── resources/
        ├── application.properties
        └── static/        # HTML pages, modular CSS, and client-side JS
```

## Getting Started

### Prerequisites

- Java 23+
- MySQL 8.0+

### Setup & Run

1. Clone the repository:

   ```bash
   git clone https://github.com/Tampopoz/WMS-Mini-Project.git
   cd WMS-Mini-Project/wms
   ```

2. Configure your local MySQL credentials using environment variables (do not commit real passwords to version control):

   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3306/wms_db?useSSL=false&serverTimezone=UTC&createDatabaseIfNotExist=true
   spring.datasource.username=${DB_USERNAME:root}
   spring.datasource.password=${DB_PASSWORD:}
   ```

3. Run the application:

   ```powershell
   # Windows
   .\mvnw.cmd spring-boot:run
   ```

   ```bash
   # macOS / Linux
   ./mvnw spring-boot:run
   ```

4. Open `http://localhost:8080` in your browser.

## Courses & Advisors

- **SP343:** Special Topics in Computer Science Laboratory 2 — Asst. Prof. Watsawee Sansrimahachai
- **SP333:** Software Engineering — Asst. Prof. Auttawit Kapilakarn

## Contributors

- **Seksan Thienthong** — System Coordination, UI Design, Implementation & Quality Review
- **Nanthika Charnpradit** — Development & Implementation
