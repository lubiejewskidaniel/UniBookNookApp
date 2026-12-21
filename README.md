# UniBookNook

**University bookstore | Java full-stack engineering case study**

Java 17 · Servlets · JSP · JDBC · SQLite · Maven

UniBookNook is a university bookstore application developed in 2025 as an academic software engineering project. It brings catalogue discovery, shopping carts, checkout and administrative workflows into a server-rendered Java web application, with explicit separation between presentation, controllers, domain models and persistence.

## Product capabilities

| Student experience | Administrative experience |
| --- | --- |
| Browse and search books and accessories | Dashboard and catalogue management |
| Account login and personal dashboard | User management |
| Shopping cart and checkout | Add or remove catalogue items |
| Order history and order details | Review orders and user activity |

## Architecture

The application is organised around the Model–View–Controller (MVC) pattern. Servlet controllers coordinate requests, Java models represent application data, JSP views render the interface, and DAOs encapsulate database interactions through JDBC.

```mermaid
flowchart LR
    U[Student or administrator] --> C[Servlet controllers]
    C --> V[JSP views]
    C --> M[Java domain models]
    C --> D[Data access objects]
    D --> DB[(SQLite database)]
    M --> V
    V --> U
```

### Engineering decisions

| Concern | Approach |
| --- | --- |
| Application logic | Java 17 and Servlet controllers |
| Presentation | JSP, HTML, CSS and JavaScript |
| Persistence | JDBC and SQLite |
| Build and packaging | Maven and WAR packaging |
| Testing tooling | JUnit Jupiter, Mockito and Maven Surefire |

## Source organisation

```text
UniBookNookApp/
├── BookNook/
│   ├── pom.xml
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   ├── controller/
│       │   │   ├── DAO/
│       │   │   └── model/
│       │   ├── resources/
│       │   └── webapp/
│       └── test/java/test/
├── Diagrams/
└── README.md
```

Representative controllers include `HomeServlet`, `SearchBookServlet`, `CartServlet`, `CheckoutServlet`, `AdminDashboardServlet` and `AdminOrdersServlet`. They reflect distinct application responsibilities rather than concentrating all interactions in one controller.

## Design artefacts

The repository includes the original modelling work alongside the implementation:

- [Use case diagrams](Diagrams/Use%20Case%20Diagrams) — functional scope and actor interactions.
- [Robustness diagrams](Diagrams/Robustness%20Diagrams) — conceptual boundaries and responsibilities.
- [Sequence diagrams](Diagrams/Sequence%20Diagrams) — interactions across application components.

## Local development

Prerequisites: JDK 17, Maven and a compatible Servlet container. The original project used NetBeans and Apache Tomcat. Review the declared Jakarta EE and legacy Javax Servlet/JSTL dependencies in the POM when selecting a compatible runtime.

```bash
cd BookNook
mvn test
mvn package
```

The Maven configuration defines WAR packaging. Deploy the resulting artefact to the configured compatible container after reviewing the local database configuration.

**Database configuration:** the original implementation requires a machine-specific absolute path to the SQLite database. Review the database configuration and JDBC DAO before launch, use a sanitised local database and avoid real personal data. Portable path resolution remains a development opportunity.

## Verification and limitations

The project includes Java test classes under `BookNook/src/test/java/test/` and declares JUnit and Mockito dependencies. Test execution and application deployment have not been revalidated for this documentation update.

The application is an academic prototype, not an audited production ecommerce platform. No live payment gateway or production security certification is claimed.

Further engineering work would focus on:

- Portable database configuration and dependency/runtime compatibility.
- Expanded test coverage, input validation, authorisation and error handling.
- Data sanitisation and exclusion of sensitive local database files from version control.
- Accessible interface improvements and more robust checkout workflows.

## Author

**Daniel Lubiejewski** — Software engineering portfolio

[GitHub profile](https://github.com/lubiejewskidaniel) · [Code Consulting Studio](https://codeconsultingstudio.com/)
