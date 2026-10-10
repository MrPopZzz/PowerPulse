# PowerPulse - Smart Home Energy Monitoring System

**A microservices-based energy monitoring platform for collecting, processing, and analyzing smart-device energy consumption data, with AI-powered insights.**

PowerPulse is a backend-focused smart home energy monitoring system built with Java and Spring Boot. It uses a distributed microservices architecture to manage users and devices, ingest energy data, track consumption, generate alerts, and provide actionable insights.

The project explores real-world backend engineering concepts, including event-driven communication, API gateway routing, service resilience, time-series data storage, containerization, and AI-assisted recommendations.

## Key Features

- **Microservices Architecture:** Separates user management, device management, energy ingestion, usage tracking, alerts, and insights into independent services.
- **API Gateway:** Provides a centralized entry point for routing client requests to backend services.
- **Event-Driven Processing:** Uses Apache Kafka for asynchronous communication and energy-data processing.
- **Energy Usage Monitoring:** Tracks energy consumption data for analysis and reporting.
- **Time-Series Storage:** Uses InfluxDB to support efficient storage and querying of time-dependent energy measurements.
- **AI-Powered Insights:** Integrates Spring AI with Ollama to explore intelligent, context-aware energy recommendations.
- **Authentication and Security:** Uses OAuth2 and Keycloak for centralized identity and access management.
- **Resilience:** Incorporates Resilience4j to help services handle failures and improve fault tolerance.
- **Containerized Environment:** Uses Docker Compose to simplify local infrastructure setup.
- **Testing:** Uses Testcontainers for integration testing with containerized dependencies.

## Architecture

The application is organized into independently deployable backend services.

```mermaid
flowchart TD
    Client[Client Application]
    Gateway[API Gateway]
    Auth[Keycloak]
    User[User Service]
    Device[Device Service]
    Ingestion[Ingestion Service]
    Kafka[Apache Kafka]
    Usage[Usage Service]
    Alert[Alert Service]
    Insight[Insight Service]
    MySQL[(MySQL)]
    Influx[(InfluxDB)]
    AI[Spring AI + Ollama]

    Client --> Gateway
    Gateway --> Auth
    Gateway --> User
    Gateway --> Device
    Gateway --> Usage
    Gateway --> Alert
    Gateway --> Insight

    Device --> MySQL
    User --> MySQL
    Ingestion --> Kafka
    Kafka --> Usage
    Kafka --> Alert
    Usage --> Influx
    Insight --> Influx
    Insight --> AI
```

*The diagram illustrates the intended high-level architecture. Adjust individual connections to match the actual event flows and database ownership implemented in the code.*

## Microservices

| Service | Responsibility |
|---|---|
| `api-gateway` | Centralized request routing and gateway-level concerns |
| `user-service` | User-related operations |
| `device-service` | Smart-device management |
| `ingestion-service` | Ingestion of incoming energy data |
| `usage-service` | Energy consumption tracking and processing |
| `alert-service` | Energy-related alerts and notifications |
| `insight-service` | Energy analytics and AI-assisted insights |

## Technology Stack

| Category | Technologies |
|---|---|
| Language | Java |
| Backend | Spring Boot, Spring Framework |
| Architecture | Microservices, REST APIs |
| Messaging | Apache Kafka |
| API Gateway | Spring Cloud Gateway |
| Security | OAuth2, Keycloak |
| Resilience | Resilience4j |
| Relational Database | MySQL |
| Time-Series Database | InfluxDB |
| AI Integration | Spring AI, Ollama |
| Containerization | Docker, Docker Compose |
| Testing | JUnit, Testcontainers |

## Getting Started

### Prerequisites

Ensure the following tools are installed:

- Java — the version required by the project
- Docker Engine or Docker Desktop
- Docker Compose
- Git

### 1. Clone the repository

```bash
git clone https://github.com/MrPopZzz/PowerPulse.git
cd PowerPulse
```

### 2. Configure the environment

Review `docker-compose.yml` and the configuration files of each service.

Before starting the application, verify:

- Database credentials and connection URLs
- Kafka broker configuration
- InfluxDB connection settings
- Keycloak realm, client, and authentication configuration
- Ollama availability and the configured model
- Required environment variables and service ports

Avoid committing passwords, access tokens, or other secrets to version control.

### 3. Start the infrastructure

From the project root, run:

```bash
docker compose up -d
```

Check the running containers:

```bash
docker compose ps
```

Review container logs when troubleshooting:

```bash
docker compose logs -f
```

### 4. Run the application

Start the Spring Boot services using the build configuration and startup procedure defined in each service.

For a Maven-based service, for example:

```bash
cd user-service
./mvnw spring-boot:run
```

On Windows, use `mvnw.cmd` where applicable.

Repeat for the other services, ensuring that their dependencies and configuration are available before startup.

### 5. Stop the environment

To stop the containers:

```bash
docker compose down
```

This stops and removes the Compose containers and network. Named volumes are normally retained unless explicitly removed.

## Engineering Concepts Demonstrated

PowerPulse provides practical experience with several backend engineering concepts:

- **Service decomposition:** Separating application responsibilities into independent services.
- **Asynchronous communication:** Using Kafka to decouple event producers and consumers.
- **Data management:** Working with relational data and time-series measurements.
- **Security:** Integrating centralized authentication and authorization.
- **Fault tolerance:** Applying resilience patterns to distributed service communication.
- **AI integration:** Connecting application logic to locally hosted language models.
- **Containerized development:** Managing application infrastructure with Docker Compose.
- **Integration testing:** Testing interactions with external dependencies using Testcontainers.

## Future Improvements

- Add comprehensive API documentation using OpenAPI/Swagger.
- Introduce centralized observability with metrics, logs, and distributed tracing.
- Add automated CI/CD workflows and deployment configurations.
- Publish measured ingestion throughput, API latency, and resource utilization.
- Add reproducible load tests and end-to-end integration tests.
- Improve dashboarding and historical consumption visualizations.

## Contributing

Contributions, suggestions, and bug reports are welcome. Open an issue to discuss a proposed change before submitting a pull request.

## License

See the `LICENSE` file for licensing information.

---

## Author

**Sayan Chakraborty**

Java Backend Developer

GitHub: [@MrPopZzz](https://github.com/MrPopZzz)

---

**Built with Java, Spring Boot, and a focus on modern backend engineering.**

