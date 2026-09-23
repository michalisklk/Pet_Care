PetCare

PetCare is a university Java / Spring Boot project for managing pets, veterinarians and veterinary appointments.

We built the project as two separate Spring Boot applications: the main PetCare app and a small notification/catalog service that the main app calls through REST APIs.

Features

The main PetCare application supports:

pet and user management

veterinary appointment creation and updates

appointment status handling

role-based access for pet owners and veterinarians

REST API endpoints

JWT authentication for protected API routes

Swagger / OpenAPI documentation

H2 database for local development

communication with external services through HTTP

The notification/catalog service provides:

phone number validation and normalization

SMS notifications

a mock SMS mode for local testing

optional Routee integration

vaccine catalog endpoints

a simple SMS event monitor

Tech Stack

Java 21

Spring Boot

Spring Web

Spring Security

Spring Data JPA

Thymeleaf

H2 Database

JWT

Maven

Swagger / OpenAPI

Google libphonenumber

Caffeine Cache

Project Structure

Pet_Care/
├── petcare/
│   ├── src/
│   └── pom.xml
├── notification_catalog_service/
│   ├── src/
│   └── pom.xml
└── .gitignore

petcare

This is the main application and runs on port 8080.

It contains the UI, business logic, repositories, authentication, REST controllers and the clients used to communicate with the second service.

notification_catalog_service

This service runs on port 8081.

It handles phone validation, SMS-related functionality and vaccine catalog endpoints.

Configuration

Main application

The main application uses the following application.yml configuration:

spring:
  application:
    name: PetCare

  datasource:
    url: jdbc:h2:file:./LOCAL_DATA/h2/app;DB_CLOSE_DELAY=-1;DATABASE_TO_LOWER=TRUE
    username: ${DB_USERNAME:sa}
    password: ${DB_PASSWORD:changeme}
    driver-class-name: org.h2.Driver

  jpa:
    hibernate:
      ddl-auto: create-drop
    open-in-view: false
    properties:
      hibernate:
        dialect: org.hibernate.dialect.H2Dialect
        format_sql: true

  h2:
    console:
      enabled: true
      path: /h2-console

external:
  sms-service:
    url: ${SMS_SERVICE_URL:http://localhost:8081/api/v1/sms}

  phone-service:
    url: ${PHONE_SERVICE_URL:http://localhost:8081/api/v1/phone-numbers}

  vaccines-service:
    url: ${VACCINES_SERVICE_URL:http://localhost:8081/api/v1/vaccines}

security:
  jwt:
    issuer: petcare
    secret: ${JWT_SECRET:}
    expiration-minutes: 120

Notification service

Routee credentials are read from environment variables:

routee:
  app-id: ${ROUTEE_APP_ID:}
  app-secret: ${ROUTEE_APP_SECRET:}
  sender: ${ROUTEE_SENDER:}

If Routee credentials are not set, the service can fall back to the mock SMS implementation for local testing.

Environment Variables

PetCare

Variable

Description

Default

DB_USERNAME

H2 database username

sa

DB_PASSWORD

H2 database password

changeme

JWT_SECRET

Secret used to sign JWT tokens

none

SMS_SERVICE_URL

SMS service endpoint

http://localhost:8081/api/v1/sms

PHONE_SERVICE_URL

Phone validation endpoint

http://localhost:8081/api/v1/phone-numbers

VACCINES_SERVICE_URL

Vaccine catalog endpoint

http://localhost:8081/api/v1/vaccines

Notification Service

Variable

Description

ROUTEE_APP_ID

Routee application ID

ROUTEE_APP_SECRET

Routee application secret

ROUTEE_SENDER

SMS sender name

Example for PowerShell:

$env:JWT_SECRET="your-local-secret"
$env:ROUTEE_APP_ID="your-app-id"
$env:ROUTEE_APP_SECRET="your-app-secret"
$env:ROUTEE_SENDER="your-sender"

Real API keys, secrets, .env files and local database files should not be committed to the repository.

Running the Project

Start the notification service first.

Windows

cd notification_catalog_service
.\mvnw.cmd spring-boot:run

Then open a second terminal and start the main application:

cd petcare
.\mvnw.cmd spring-boot:run

Linux / macOS

cd notification_catalog_service
./mvnw spring-boot:run

Then:

cd petcare
./mvnw spring-boot:run

Local URLs

PetCare

Application: http://localhost:8080/

Swagger UI: http://localhost:8080/swagger-ui.html

H2 Console: http://localhost:8080/h2-console

Notification / Catalog Service

Service: http://localhost:8081/

Swagger UI: http://localhost:8081/swagger-ui.html

Demo Users

The development setup includes a few demo accounts.

Pet Owners

owner1@gmail.com

owner2@gmail.com

Veterinarians

vet1@gmail.com

vet2@gmail.com

Demo password:

password

These accounts are only for local testing.

Contributors

Michail Kolokotsios — michalisklk

Despoina Markou — 6espw

Stavros Mertekis — Mertek1s
