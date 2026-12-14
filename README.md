
<h1 align="center">SağlamQal</h1>

<p align="center">
  <strong>AI-powered health & wellness application</strong>
</p>

<p align="center">
  Healthier habits. Smarter choices. Better living.
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=az.saglamqal.app">
    <img src="https://img.shields.io/badge/Google_Play-Download-4CAF50?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play">
  </a>
</p>

---

## Overview

SağlamQal is a mobile health and wellness application designed to help users build healthier daily habits through AI-powered nutritional insights, hydration tracking and physical activity monitoring.

The application combines a modern mobile experience with a modular backend infrastructure.

## Key Features

| Feature | Description |
| --- | --- |
| AI Food Recognition | Analyze meals using photos and AI-powered nutritional estimation. |
| Nutritional Insights | View estimated calories, protein, carbohydrates and fats. |
| Hydration Tracking | Monitor daily water consumption. |
| Activity Tracking | Track steps, distance and active energy expenditure. |
| Healthy Recipes | Discover healthy meals and recipes. |
| Favorites | Save preferred meals and recipes. |
| Personalized Profile | View estimated daily nutritional requirements. |
| Localization | Azerbaijani, English, Turkish and Russian. |

## Technology Stack

### Mobile

- Flutter & Dart
- BLoC / Cubit
- Clean Architecture
- Dependency Injection
- Dio
- Apple HealthKit
- Android Health Connect

### Backend

- NestJS
- TypeScript
- Node.js
- PostgreSQL
- TypeORM
- REST API

## System Architecture

```mermaid
graph TD
    A[Flutter Mobile Application] --> B[REST API]
    B --> C[NestJS Backend]
    C --> D[PostgreSQL Database]
    C --> E[AI Nutrition Estimation]
    A --> F[Apple HealthKit]
    A --> G[Android Health Connect]
```

## Engineering Highlights

- Feature-based modular architecture
- Separation of presentation, domain and data layers
- Centralized dependency management
- Global error handling and application resilience
- Secure authentication and session management
- Localization infrastructure
- Native health platform integrations

## Product Roadmap

- [x] AI-powered food recognition
- [x] Nutritional estimation
- [x] Hydration tracking
- [x] Healthy meals and recipes
- [x] Physical activity tracking
- [x] Google Play release
- [ ] Personalized hydration goals and reminders
- [ ] Daily calorie tracking
- [ ] Advanced health statistics
- [ ] Dietitian platform

## Project Status

**Active development · Available on Google Play**

SağlamQal is continuously evolving with new features, performance improvements and user experience enhancements.

## Developer

**Nihad Huseynov**

Mobile & Full-Stack Development

[GitHub Profile](https://github.com/HuseynovNihad)

## Source Code

This repository serves as a public product and technical showcase. The production source code is maintained in private repositories.

---

<p align="center">
  <strong>SağlamQal</strong><br>
  Sağlam həyat sənin əlindədir.
</p>
