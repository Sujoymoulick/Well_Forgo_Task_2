# Wells Fargo Software Engineering Job Simulation - Task 2

## Project Overview
This task involves creating the data model for a financial counseling tool. The goal is to implement JPA (Java Persistence API) entity classes that represent the relationship between Financial Advisors, Clients, Portfolios, and Securities.

## Database Schema (ER Diagram)
The following diagram represents the relational structure implemented using JPA entities.

```mermaid
erDiagram
    FINANCIAL_ADVISOR ||--o{ CLIENT : manages
    CLIENT ||--|| PORTFOLIO : owns
    PORTFOLIO ||--o{ SECURITY : contains

    FINANCIAL_ADVISOR {
        Long advisorId PK
        String firstName
        String lastName
        String email
        String phoneNumber
    }

    CLIENT {
        Long clientId PK
        Long advisorId FK
        String firstName
        String lastName
        String email
        String phoneNumber
    }

    PORTFOLIO {
        Long portfolioId PK
        Long clientId FK
        LocalDate createdDate
    }

    SECURITY {
        Long securityId PK
        Long portfolioId FK
        String name
        String category
        LocalDate purchaseDate
        BigDecimal purchasePrice
        Integer quantity
    }
```

## Entity Details

### 1. Financial Advisor (`FinancialAdvisor.java`)
- **Role**: Represents the advisor managing multiple clients.
- **Relationships**: One-to-Many relationship with `Client`.

### 2. Client (`Client.java`)
- **Role**: Represents a customer of the firm.
- **Relationships**: 
    - Many-to-One with `FinancialAdvisor`.
    - One-to-One with `Portfolio`.

### 3. Portfolio (`Portfolio.java`)
- **Role**: A container for a client's investments.
- **Relationships**:
    - One-to-One with `Client`.
    - One-to-Many with `Security`.

### 4. Security (`Security.java`)
- **Role**: Represents an individual investment (e.g., stock, bond) within a portfolio.
- **Relationships**: Many-to-One with `Portfolio`.

## Technical Stack
- **Java**: 19
- **Spring Boot**: 3.0.4
- **JPA / Hibernate**: For ORM (Object-Relational Mapping)
- **H2 Database**: In-memory database for development and testing

## How to Run
1. Ensure you have Java 19 installed.
2. Use the Maven wrapper to build the project:
   ```bash
   ./mvnw clean compile
   ```
3. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```

## Development Notes
- The project uses `jakarta.persistence` annotations, consistent with Spring Boot 3 standards.
- All primary keys are generated using the `IDENTITY` strategy.
- Cascading is applied to the `Client-Portfolio` relationship to ensure data integrity.
