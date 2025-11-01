Order Service 

📌 Overview

The Order Service is part of a microservice-based food ordering system.
It handles:

Creating orders

Fetching user details from User Service

Storing orders in MongoDB

Returning Order details back to client UI

The service receives order details from frontend (React/Angular/Web), fetches user details internally, assigns an order ID, and stores the final order document.

| Category | Technology / Tool | Purpose |
|---------|-------------------|--------|
| Language | Java 17 | Backend development |
| Framework | Spring Boot | Microservice architecture & REST APIs |
| Database | MongoDB | Order storage |
| ORM / Data Layer | Spring Data MongoDB | Database interaction |
| Communication | RestTemplate *(future: OpenFeign)* | Inter-service API calls (User Service) |
| Mapping Library | MapStruct | DTO ↔ Entity conversion |
| API Layer | Spring Web | REST endpoints |
| Build Tool | Maven | Dependency & build management |
| Dependency Boilerplate | Lombok | Remove getters/setters boilerplate |
| Containerization *(optional)* | Docker | Deployment & packaging |
| Service Discovery *(optional)* | Eureka | Microservice registry |
| Server | Embedded Tomcat | Runs Spring Boot |
| Version Control | Git | Code management |
| Testing *(optional)* | JUnit / Mockito | Unit & integration testing |

