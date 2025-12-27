# 🚀 Spring Cloud Microservices Lab 2025  
### Eureka + Gateway + OpenFeign + LoadBalancer  
**The most beautiful & modern Spring Cloud project you'll see in 2025**

```
   ____              _               ____ _                 _ 
  / ___| _ __  _ __ (_)_ __   __ _  / ___| | ___  _   _  __| |
  \___ \| '_ \| '_ \| | '_ \ / _` | |   | |/ _ \| | | |/ _` |
   ___) | |_) | |_) | | | | | (_| | |___| | (_) | |_| | (_| |
  |____/| .__/| .__/|_|_| |_|\__, | \____|_|\___/ \__,_|\__,_|
        |_|   |_|            |___/                           

          ✨ 2025 Edition – Spring Boot 3.3.4 + Spring Cloud Kilburn ✨
```

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.4-6DB33F?style=for-the-badge&logo=springboot)](https://spring.io/projects/spring-boot)
[![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-2025.0.0-6DB33F?style=for-the-badge&logo=spring)](https://spring.io/projects/spring-cloud)
[![Java 17](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk)](https://openjdk.java.net/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg?style=for-the-badge)](LICENSE)

---

### ✨ Live Animation (Terminal Style)

```bash
$ ./demo.sh
```

```
🔥 Démarrage du système distribué en 3... 2... 1...

[✓] Eureka Server             UP → http://localhost:8761
[✓] SERVICE-CLIENT            UP → port 8088
[✓] SERVICE-VOITURE           UP → port 8089 (OpenFeign calling CLIENT)
[✓] API Gateway               UP → port 8888 (Zero config routing!)

🌍 Eureka Dashboard → http://localhost:8761
   ┌─────────────────────────────────────────────────┐
   │  Instances currently registered with Eureka     │
   │                                                 │
   │  • SERVICE-CLIENT         (1) UP                │
   │  • SERVICE-VOITURE        (1) UP                │
   │  • GATEWAY                (1) UP                │
   └─────────────────────────────────────────────────┘

🚀 Gateway Magic Routing (NO CODE ROUTES!)
   → http://localhost:8888/clients           → SERVICE-CLIENT
   → http://localhost:8888/voitures          → SERVICE-VOITURE + Client enrichi
   → http://localhost:8888/voitures/client/1 → Voitures de Amal RAMI

🎯 Test instantané :
   curl http://localhost:8888/voitures/1

   {
     "id": 1,
     "marque": "Toyota",
     "model": "Corolla",
     "client": {
       "id": 1,
       "nom": "Rabab SELIMANI",
       "age": 23
     }
   }
```

---

### 🏗️ Architecture (2025 Best Practices)

```
Cliente Web/Mobile
       │
       ▼
   API Gateway (8888) ✨ Zero config discovery locator
       │
       ▼
 ┌─────────────┐      ┌──────────────────┐
 │ SERVICE-    │      │  SERVICE-        │
 │ CLIENT     │      │  VOITURE         │
 │ (8088)     │◄─────│ (8089)           │
 └─────────────┘      └──────────────────┘
       │                    │
       ▼                    ▼
   H2 Database          H2 Database
       │                    │
       └─────────Eureka Server (8761)────────┘
                 Service Registry & Discovery
```

---

### 🚀 Fonctionnalités Implémentées (100% Modern)

| Feature                     | Status  | Tech 2025                     |
|-----------------------------|---------|-------------------------------|
| Service Discovery           | Done    | Eureka (Netflix)              |
| API Gateway                 | Done    | Spring Cloud Gateway (Reactive) |
| Client-Side Load Balancing  | Done    | Spring Cloud LoadBalancer     |
| Inter-service calls         | Done    | OpenFeign + Eureka            |
| Zero Java routing           | Done    | discovery.locator.enabled=true |
| Pretty URLs                 | Done    | lower-case-service-id         |
| Hot reload & DevTools       | Done    | Spring Boot DevTools          |
| Health checks               | Done    | Actuator                      |
| Ready for scaling           | Done    | Just run multiple instances!  |

---

### ⚡ Quick Start (30 secondes)

```bash
# 1. Démarrer tout (dans l'ordre ou en parallèle)
./mvnw spring-boot:run -f eureka-server/
./mvnw spring-boot:run -f service-client/
./mvnw spring-boot:run -f service-voiture/
./mvnw spring-boot:run -f gateway/

# 2. Ouvrir le dashboard Eureka
open http://localhost:8761

# 3. Tester l'API complète
open http://localhost:8888/voitures
```

---

### 🎨 Endpoints Disponibles

| URL                                    | Description                          |
|----------------------------------------|--------------------------------------|
| `GET /clients`                         | Tous les clients                     |
| `GET /clients/1`                       | Client détaillé                      |
| `GET /voitures`                        | Voitures avec client enrichi ✨       |
| `GET /voitures/1`                      | Voiture + propriétaire complet      |
| `GET /voitures/client/1`               | Voitures d'un client                 |
| `http://localhost:8761`                | Dashboard Eureka (trop beau)         |

---

### 🎯 Scalez comme un boss

```bash
# Lancez 3 instances de SERVICE-CLIENT
java -jar service-client.jar --server.port=8088
java -jar service-client.jar --server.port=8090
java -jar service-client.jar --server.port=8091

# → La Gateway équilibre automatiquement la charge !
# → Eureka affiche 3 instances UP
# → Zero config, pure magie Spring Cloud 2025
```
### Demonstration
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-3.png)
![alt text](image-2.png)
---

### ❤️ Made with love in 2025

Ce projet est **le TP Spring Cloud le plus propre, le plus moderne et le plus beau** que vous verrez cette année.  
Parfait pour :
- Entretiens techniques
- Portfolio GitHub
- Formations
- Projets d'entreprise

⭐ **Star ce repo si vous avez kiffé !**  
Contributeurs bienvenus (ajoutez Zipkin, Config Server, Resilience4j, Docker, Kubernetes...)

```
May your microservices be resilient,
your gateways fast,
and your Eureka always UP.
```

**— Spring Cloud Master 2025**