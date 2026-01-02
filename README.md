# 🏠 Smart House - Application Conteneurisée

[![GitHub](https://img.shields.io/badge/GitHub-Mouad2027-blue?style=flat&logo=github)](https://github.com/Mouad2027)
[![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED?style=flat&logo=docker)](https://www.docker.com/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-6DB33F?style=flat&logo=springboot)](https://spring.io/projects/spring-boot)
[![Angular](https://img.shields.io/badge/Angular-Latest-DD0031?style=flat&logo=angular)](https://angular.io/)

## 📋 Description

**Smart House** est une application full-stack moderne pour la gestion de maison intelligente, conteneurisée avec Docker. Le projet utilise une architecture microservices avec un backend Spring Boot, un frontend Angular/React, une base de données MySQL, et phpMyAdmin pour la gestion de la base de données.

### 🎯 Fonctionnalités Principales

- 🔐 Gestion d'authentification et d'autorisation
- 🏡 Contrôle et monitoring des dispositifs intelligents
- 📊 Tableau de bord en temps réel
- 💾 Persistance des données avec MySQL
- 🐳 Architecture entièrement conteneurisée avec Docker
- 🔄 API RESTful pour la communication frontend-backend

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Docker Network                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐ │
│  │   Frontend   │  │   Backend    │  │    MySQL     │ │
│  │  (Nginx)     │◄─┤ (Spring Boot)│◄─┤  (Database)  │ │
│  │  Port: 80    │  │  Port: 8085  │  │  Port: 3306  │ │
│  └──────────────┘  └──────────────┘  └──────────────┘ │
│         │                                      ▲        │
│         │          ┌──────────────┐           │        │
│         └──────────┤ phpMyAdmin   │───────────┘        │
│                    │  Port: 8081  │                    │
│                    └──────────────┘                    │
└─────────────────────────────────────────────────────────┘
```

## 🚀 Démarrage Rapide

### Prérequis

- 🐳 [Docker Desktop](https://www.docker.com/products/docker-desktop) (v20.10+)
- 💻 4 GB RAM minimum
- 🌐 Ports disponibles : 80, 3306, 8081, 8085

### Installation

```bash
# 1. Cloner le dépôt
git clone https://github.com/Mouad2027/smarthouse.git
cd smarthouse

# 2. Construire et lancer les conteneurs
docker-compose build
docker-compose up -d

# 3. Vérifier l'état des conteneurs
docker-compose ps
```

### Accès aux Services

| Service | URL | Description |
|---------|-----|-------------|
| 🌐 **Frontend** | http://localhost | Interface utilisateur web |
| 🔧 **Backend API** | http://localhost:8085 | API REST Spring Boot |
| 🗄️ **phpMyAdmin** | http://localhost:8081 | Interface de gestion MySQL |
| 💾 **MySQL** | localhost:3306 | Base de données (accès interne) |

## 📁 Structure du Projet

```
TP-24-Conteneurisation-Spring-Angular/
├── 📄 docker-compose.yml          # Configuration Docker Compose
├── 📄 README.md                   # Documentation principale
├── 📄 .gitignore                  # Fichiers à ignorer par Git
├── 📂 dockerfiles/                # Dockerfiles pour chaque service
│   ├── Dockerfile.backend         # Configuration du conteneur backend
│   └── Dockerfile.frontend        # Configuration du conteneur frontend
├── 📂 docs/                       # Documentation complémentaire
│   ├── DEPLOYMENT-GUIDE.md        # Guide de déploiement détaillé
│   └── screenshots/               # Captures d'écran
├── 📂 Smart_Home_back/            # Code source du backend (Spring Boot)
└── 📂 smartHome-front/            # Code source du frontend (Angular/React)
```

## 🛠️ Technologies Utilisées

### Backend
- ☕ **Java 17** - Langage de programmation
- 🍃 **Spring Boot 3.x** - Framework backend
- 🗄️ **Spring Data JPA** - ORM pour la persistance
- 🔐 **Spring Security** - Sécurité et authentification
- 🐬 **MySQL** - Base de données relationnelle
- 📦 **Maven** - Gestion des dépendances

### Frontend
- 🅰️ **Angular/React** - Framework frontend
- 📘 **TypeScript** - Langage de programmation
- 🎨 **Bootstrap/Material UI** - Framework CSS
- 🔄 **RxJS** - Programmation réactive

### DevOps
- 🐳 **Docker** - Conteneurisation
- 🔧 **Docker Compose** - Orchestration multi-conteneurs
- 🌐 **Nginx** - Serveur web pour le frontend

## 📖 Commandes Utiles

### Gestion des Conteneurs

```bash
# Démarrer tous les services
docker-compose up -d

# Arrêter tous les services
docker-compose stop

# Redémarrer un service spécifique
docker-compose restart backend

# Voir les logs d'un service
docker-compose logs -f backend

# Reconstruire un service
docker-compose build backend
docker-compose up -d backend

# Supprimer tous les conteneurs
docker-compose down

# Supprimer conteneurs + volumes (⚠️ efface la base de données)
docker-compose down -v
```

### Inspection et Monitoring

```bash
# Vérifier l'état des conteneurs
docker-compose ps

# Voir l'utilisation des ressources
docker stats

# Entrer dans un conteneur
docker exec -it smarthouse-backend sh

# Vérifier la santé du backend
curl http://localhost:8085/actuator/health
```

## 🔧 Configuration

### Configuration Backend

Le fichier `application.properties` doit contenir :

```properties
# Configuration de la base de données
spring.datasource.url=jdbc:mysql://mysql:3306/smart-house
spring.datasource.username=root
spring.datasource.password=root

# Configuration JPA
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

# Port du serveur
server.port=8085
```

### Configuration Frontend

Le fichier `environment.ts` doit pointer vers le backend :

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:8085/api'
};
```

## 🐛 Résolution de Problèmes

### Port déjà utilisé

```bash
# Windows
netstat -ano | findstr :80
taskkill /PID <PID> /F

# Linux/Mac
sudo lsof -i :80
sudo kill -9 <PID>
```

### MySQL ne démarre pas

```bash
# Vérifier les logs
docker-compose logs mysql

# Réinitialiser MySQL
docker-compose down -v
docker-compose up -d mysql
```

### Backend ne se connecte pas à MySQL

```bash
# Vérifier que MySQL est UP
docker-compose ps mysql

# Tester la connexion
docker exec -it smarthouse-backend sh
ping mysql
```

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à :

1. 🍴 Fork le projet
2. 🌿 Créer une branche (`git checkout -b feature/AmazingFeature`)
3. 💾 Commit vos changements (`git commit -m 'Add some AmazingFeature'`)
4. 📤 Push vers la branche (`git push origin feature/AmazingFeature`)
5. 🔃 Ouvrir une Pull Request

## 📝 Licence

Ce projet est sous licence MIT. Voir le fichier `LICENSE` pour plus de détails.

## 👨‍💻 Auteur

**Goaichi Mouad**

- 🌐 GitHub: [@Mouad2027](https://github.com/Mouad2027)
- 📧 Email: [contact via GitHub](https://github.com/Mouad2027)

## 🙏 Remerciements

- Spring Boot Documentation
- Docker Documentation
- Angular/React Community
- Tous les contributeurs open source

---

<div align="center">
  
**⭐ Si ce projet vous a aidé, n'hésitez pas à lui donner une étoile ! ⭐**

Made with ❤️ by [Goaichi Mouad](https://github.com/Mouad2027)

</div>
