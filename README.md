# 🗺️ GeoEvents — Web App for Geolocation-Based Event Management

[![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)](https://www.java.com)
[![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=spring-boot&logoColor=white)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)](https://www.mysql.com)
[![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazon-aws&logoColor=white)](https://aws.amazon.com)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

Full-stack microservices web application for real-time collection, publication, and interactive visualization of geolocated events. Users can report events tied to geographic coordinates, explore them on a live interactive map, and filter by category, date, and source.

---

## ✨ Features

- 📍 **Interactive map** with real-time event visualization and dynamic filters (category, date, source)
- 📡 **Multi-source data ingestion** — static files (CSV), user contributions, and third-party APIs
- 🔐 **User authentication & authorization** with role-based access control
- 📊 **Analytics module** for trends, metrics, and activity reports
- 🔄 **Microservices architecture** — 6 independent, loosely coupled services
- 🌐 **REST APIs** with standardized communication between all services

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Frontend (UI)                     │
│           JavaScript · HTML · CSS · Thymeleaf        │
└──────────────────────┬──────────────────────────────┘
                       │ HTTP / REST
┌──────────────────────▼──────────────────────────────┐
│               Aggregator Service                     │
│         Central API · Business Logic · Filters       │
└──┬────────────┬─────────────┬──────────┬────────────┘
   │            │             │          │
┌──▼──┐    ┌───▼───┐    ┌────▼───┐  ┌───▼──────┐
│Static│   │Dynamic│   │ Proxy  │  │Statistics│
│Source│   │Source │   │Service │  │  Module  │
└──┬───┘   └───┬───┘   └────┬───┘  └──────────┘
   │           │             │
   └─────┬─────┘    External APIs / Third-party services
         │
┌────────▼────────┐    ┌──────────────────┐
│  MySQL Database  │    │  User Management │
│   (Hibernate)    │    │  Auth / Profiles │
└──────────────────┘    └──────────────────┘
```

---

## 🧩 Microservices

| Service | Responsibility |
|---|---|
| **Static Source** | Ingests historical data from CSV files and internal databases |
| **Dynamic Source** | Handles real-time user-submitted events |
| **Proxy Service** | Standardizes and transforms data from third-party APIs |
| **Aggregator Service** | Central hub — merges all sources, applies business logic, exposes unified REST API |
| **Statistics Module** | Processes analytics: trends, metrics, and activity reports |
| **User Management** | Authentication, authorization, and user profile management |

---

## 🛠️ Tech Stack

| Layer | Technologies |
|---|---|
| Backend | Java, Spring Boot, WebClient, Maven |
| Frontend | JavaScript, HTML5, CSS3, Thymeleaf, Leaflet.js |
| Database | MySQL, Hibernate ORM |
| Architecture | Microservices, REST APIs, Layered Architecture |
| Cloud & DevOps | AWS, GitHub, Maven |
| Quality | ISO 25000 standards |

---

## 🚀 Getting Started

### Prerequisites

- Java 17+
- Maven 3.8+
- MySQL 8.0+
- Node.js (optional, for frontend tooling)

### 1. Clone the repository

```bash
git clone https://github.com/JavierFernandez2002/Aplicacion-Web-de-Gestion-y-Visualizacion-de-Hechos-Geolocalizados.git
cd Aplicacion-Web-de-Gestion-y-Visualizacion-de-Hechos-Geolocalizados
```

### 2. Set up the database

```sql
CREATE DATABASE geoevents;
```

Update `application.properties` in each service with your DB credentials:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/geoevents
spring.datasource.username=your_user
spring.datasource.password=your_password
```

### 3. Run the backend services

Start each microservice from its folder:

```bash
# Aggregator (start this first)
cd back-end/aggregator
mvn spring-boot:run

# Then start the other services
cd back-end/static-source && mvn spring-boot:run
cd back-end/dynamic-source && mvn spring-boot:run
cd back-end/proxy-service && mvn spring-boot:run
cd back-end/statistics && mvn spring-boot:run
cd back-end/user-management && mvn spring-boot:run
```

### 4. Open the frontend

```bash
cd front-end
# Open index.html in your browser or serve with any static server
```

---

## 📁 Project Structure

```
├── back-end/
│   ├── aggregator/        # Central API — merges all sources
│   ├── static-source/     # CSV + historical data ingestion
│   ├── dynamic-source/    # Real-time user contributions
│   ├── proxy-service/     # Third-party API adapter
│   ├── statistics/        # Analytics and reporting
│   └── user-management/   # Auth and user profiles
│
└── front-end/
    ├── index.html         # Interactive map view
    ├── css/               # Styles
    └── js/                # Map logic, API calls, filters
```

---

## 🎓 Academic Context

Developed as a practical project for the *Diseño de Sistemas de Información* course at **Universidad Tecnológica Nacional (UTN-BA)**. The project applies software engineering principles including microservices architecture, REST API design, and ISO 25000 quality standards.

---

## 👤 Author

**Javier Fernandez**
Software Engineer @ Globant

- 🌐 [LinkedIn](https://www.linkedin.com/in/javierfernandez)
- 💻 [GitHub](https://github.com/JavierFernandez2002)
- 📧 fernandezjavier2002@gmail.com
