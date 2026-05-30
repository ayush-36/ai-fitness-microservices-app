# AI Fitness Microservices

An AI-powered fitness tracking platform built using Spring Boot Microservices architecture. Users can log fitness activities such as running, walking, and cycling, while an AI service analyzes activity data and provides personalized fitness insights, recommendations, improvements, and safety guidance.

---

## Features

### User Management

* User registration and authentication
* OAuth2/OpenID Connect security using Keycloak
* Secure API access through Spring Cloud Gateway

### Activity Tracking

Users can log fitness activities including:

* Running
* Walking
* Cycling

Each activity contains:

* Activity Type
* Calories Burned
* Duration (Minutes)

### AI-Powered Analysis

The AI Service processes activity data and generates:

* Overall fitness analysis
* Personalized recommendations
* Performance improvement suggestions
* Health and safety guidance

### Microservices Communication

#### Synchronous Communication

* User Service ↔ Activity Service
* Implemented using Spring WebClient
* Used for validating user information before activity processing

#### Asynchronous Communication

* Activity Service → AI Service
* Implemented using Apache Kafka
* AI analysis is generated asynchronously after activity creation

---

## Architecture

```text
Client (React)
       |
       v
Spring Cloud Gateway
       |
       v
+------------------------+
|      Eureka Server     |
+------------------------+

       |
       |
+------+------+------+
|             |      |
v             v      v

User       Activity   AI
Service    Service    Service

             |
             |
             v
        Apache Kafka
             |
             v
         AI Service

```

---

## Tech Stack

### Backend

* Java
* Spring Boot
* Spring Cloud Gateway
* Spring Cloud Netflix Eureka
* Spring Cloud Config Server
* Spring Security
* OAuth2
* Keycloak
* Spring WebClient

### Messaging

* Apache Kafka

### Databases

* PostgreSQL
* MongoDB

### Frontend

* React.js

### AI Integration

* Google Gemini API

---

## Services

### User Service

Responsibilities:

* User management
* User validation
* User-related business logic

### Activity Service

Responsibilities:

* Activity creation
* Activity management
* User validation via User Service
* Kafka producer

### AI Service

Responsibilities:

* Kafka consumer
* Activity analysis
* AI-generated recommendations
* Gemini API integration

### API Gateway

Responsibilities:

* Centralized routing
* Security configuration
* OAuth2 authentication
* Request filtering

### Eureka Server

Responsibilities:

* Service discovery and registration

### Config Server

Responsibilities:

* Centralized configuration management

---

## Security

Authentication and authorization are implemented using:

* Keycloak
* OAuth2
* Spring Security

All security configuration is managed through the API Gateway.

---

## Workflow

1. User authenticates using Keycloak.
2. User submits a fitness activity.
3. Activity Service validates the user through User Service using WebClient.
4. Activity data is stored.
5. Activity Service publishes an event to Kafka.
6. AI Service consumes the event.
7. Gemini API generates analysis and recommendations.
8. AI response is stored and returned to the user.

---

## Future Improvements

* Fitness goals tracking
* Progress dashboard
* Activity history analytics
* Real-time notifications
* Wearable device integration
* Advanced AI coaching

---

## Author

Developed as a Spring Boot Microservices project demonstrating:

* Microservices Architecture
* Service Discovery
* API Gateway Pattern
* OAuth2 Security
* Event-Driven Architecture
* AI Integration
* Cloud-Native Development
