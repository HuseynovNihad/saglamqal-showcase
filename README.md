
<p align="center">
  <img src="assets/banner.png" alt="SağlamQal — AI-powered health and wellness application" width="100%"/>
</p>

<p align="center">
  <a href="https://play.google.com/store/apps/details?id=az.saglamqal.app">
    <img src="https://img.shields.io/badge/Google_Play-Download-4CAF50?style=for-the-badge&logo=googleplay&logoColor=white" alt="Google Play"/>
  </a>
</p>

---

## Overview

SağlamQal is a mobile health and wellness application designed to help users build healthier daily habits through AI-powered nutritional insights, hydration tracking and physical activity monitoring.

The application combines a modern mobile experience with a modular backend infrastructure.

## Application Screenshots

### AI Food Recognition

Capture food photos, analyze products using AI and explore estimated nutritional values.

<p align="center">
  <img src="screenshots/scan_page_mock.png" width="30%" alt="AI Food Scan"/>
  <img src="screenshots/scan_process_mock.png" width="30%" alt="AI Processing"/>
  <img src="screenshots/scan_result_mock.png" width="30%" alt="Nutritional Results"/>
</p>

### Daily Wellness

Access personalized nutritional recommendations, monitor water intake and discover healthy recipes.

<p align="center">
  <img src="screenshots/home_mock.png" width="30%" alt="Home Dashboard"/>
  <img src="screenshots/hydration_mock.png" width="30%" alt="Hydration Tracking"/>
  <img src="screenshots/daily_food_mock.jpeg" width="30%" alt="Healthy Recipes"/>
</p>

### Activity Tracking

Monitor daily steps, active energy expenditure, distance and historical activity statistics through native health platform integrations.

<p align="center">
  <img src="screenshots/activity_1_mock.png" width="30%" alt="Activity Overview"/>
  <img src="screenshots/activity_2_mock.png" width="30%" alt="Activity Statistics"/>
</p>

### Personal Experience

Manage saved products, personal preferences, account settings and notifications.

<p align="center">
  <img src="screenshots/favorite_mock.png" width="30%" alt="Favorites"/>
  <img src="screenshots/profile_mock.png" width="30%" alt="User Profile"/>
</p>

## Key Features

| Feature | Description |
| --- | --- |
| AI Food Recognition | Analyze meals using photos and AI-powered nutritional estimation. |
| Nutritional Insights | View estimated calories, protein, carbohydrates and fats. |
| Hydration Tracking | Monitor daily water consumption. |
| Activity Tracking | Track steps, distance and active energy expenditure. |
| Healthy Recipes | Discover healthy meals and recipes. |
| Favorites | Save preferred products. |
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
