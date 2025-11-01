Order Service – README
📌 Overview

The Order Service is part of a microservice-based food ordering system.
It handles:

Creating orders

Fetching user details from User Service

Storing orders in MongoDB

Returning Order details back to client UI

The service receives order details from frontend (React/Angular/Web), fetches user details internally, assigns an order ID, and stores the final order document.

🏗️ Tech Stack
Technology	Purpose
Java 17	Backend language
Spring Boot	Application framework
MongoDB	Database
MapStruct	DTO ↔ Entity mapping
RestTemplate	Inter-service communication
Lombok	Boilerplate code reduction
Microservices Architecture	Modular components
Eureka/Service Discovery (if used)	Service Registry
Feign/RestTemplate	Calling User Service
