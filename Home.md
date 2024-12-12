# Onlineshop

**Team:** Magdalena, Rosani, Yannick

## Überblick des Projekts
In diesem Projekt wird eine moderne Plattform entwickelt, die auf einer **Microservices-Architektur** basiert. Die Plattform stellt grundlegende Funktionen für das Online-Shopping bereit und verwendet dabei bewährte **Microservices-Patterns** sowie Best Practices, um eine skalierbare und wartbare Architektur zu gewährleisten.

## Technologie Stack

### Frontend
- **React.js**: Für die Entwicklung einer **Single Page Application**
- **TypeScript**: Für Typensicherheit und skalierbaren Code
- **Tailwind CSS**: Für das Design und die Umsetzung eines responsiven Layouts

### Backend
- **Spring Boot**: Für die schnelle Entwicklung von Microservices
- **Spring Cloud**: Für die Implementierung von Cloud-nativen Services
- **Spring Data JPA**: Für die Datenbankinteraktion und ORM
- **Spring Security**: Für die Sicherheit und Authentifizierung

### Infrastruktur
- **Docker & Docker Compose**: Für die Containerisierung und Verwaltung von Microservices
- **MySQL**: Als relationale Datenbank zur Speicherung der Service-Daten
- **Apache Kafka**: Für eine **Event-Driven Architecture** und asynchrone Kommunikation
- **Eureka Server**: Für die **Service Discovery**
- **Spring Cloud Gateway**: Als API Gateway für die Kommunikation zwischen Frontend und Backend

## Systemarchitektur

Die Architektur der Plattform folgt einem **Microservices-Ansatz**, bei dem jeder Service eine spezifische Funktion übernimmt und über APIs miteinander kommuniziert. Hier ist eine grundlegende Übersicht:


<img width="365" alt="Bildschirmfoto 2024-12-12 um 07 56 15" src="https://github.com/user-attachments/assets/41d23a6a-f9e1-4c23-8daa-b6207861a117" />



**Abbildung 1:** Systemarchitektur der Online-Shop Plattform (dies kann durch ein Diagramm ergänzt werden)

### Microservices und ihre Funktionen

- **API Gateway**:
  - Zentraler Einstiegspunkt für alle Client-Anfragen
  - Routing der Anfragen an die entsprechenden Microservices
  - Implementierung von **Circuit Breaker Patterns** zur Fehlervermeidung
  - **Load Balancing** und **Health Checking**
  - **Service Discovery (Eureka)** zur automatischen Service-Erkennung

- **Auth Service**:
  - **Benutzerauthentifizierung** über **JWT Tokens**
  - **Rollenbasierte Zugriffskontrolle** zur Gewährleistung von Berechtigungen
  - Enge Integration mit dem **API Gateway** für die Autorisierung

- **Core Services**:
  - **User Service**: Verwaltung von Benutzerprofilen und Adressen
  - **Product Service**: Verwaltung des Produktkatalogs und Produktsuche
  - **Cart Service**: Verwaltung des Warenkorbs und Preisberechnung
  - **Order Service**: Abwicklung und Management von Bestellungen und Bestellhistorie

### Infrastruktur

- **Datenbank**:
  - Eine zentrale **MySQL-Datenbank** für alle Services
  - Verwendung von **separaten Schemas** pro Service zur besseren Trennung der Daten
  - Konsistente Datenhaltung und Synchronisation zwischen den Services

- **Message Bus**:
  - **Apache Kafka** für die asynchrone Kommunikation zwischen den Microservices
  - Implementierung von **Event Sourcing**, um den Zustand der Anwendung basierend auf Ereignissen zu verfolgen

## Entwicklungsprozess

- **Versionskontrolle** mit **Git**
- **CI/CD Pipeline** über **GitLab** für kontinuierliche Integration und Bereitstellung
- Regelmäßige **Code Reviews** und wöchentliche **Iterationen**
- Alle relevanten Informationen und Dokumentationen werden im **Wiki** gepflegt

## Projektablauf

### Sprint 1 (05.12.2024):
- Projektdefinition und Repository-Setup
- Setup der grundlegenden Infrastruktur und Initialisierung des Projekts

### Sprint 2 (12.12.2024):
- Entwurf der Systemarchitektur
- Erstellung des ersten Prototyps der Microservices und API-Integration
- Einrichtung des **API Gateways** und der ersten **Core Services**

### Finale Abgabe (16.01.2024):
- Fertigstellung der gesamten Microservices-Plattform
- Durchführung von umfassenden Tests und Code Reviews
- Vorbereitung der Enddokumentation und Übergabe der Projektarbeit
