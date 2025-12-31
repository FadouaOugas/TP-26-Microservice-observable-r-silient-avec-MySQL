# Services Book et Pricing

Application microservices pour la gestion de livres avec service de tarification.

## Services

- Book Service - Gestion des livres
- Pricing Service - Calcul des prix

## Technologies

- Spring Boot 3.3.0
- Java 17
- Docker Compose
- MySQL 8.4
- Maven

## Installation

### Prérequis

- Docker et Docker Compose installés
- Java 17 (pour développement local)

### Démarrage

```bash
docker-compose up -d
```

Les services seront disponibles sur :
- Book Service : http://localhost:8081 (et instances sur 8083, 8084)
- Pricing Service : http://localhost:8082
- MySQL : localhost:3306

## Utilisation

Le Book Service expose des APIs REST pour la gestion des livres et utilise le Pricing Service pour calculer les prix.

## Auteur

Fadoua Ougas
