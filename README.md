# 🚆 FIND MY TRAIN – Train Tracker

**Find My Train** is a React-based web application that helps users find train information in India. Users can check live train status, discover trains between two stations, and view complete train schedules.

The application integrates Firebase Authentication, railway APIs, and locally stored train and station datasets to provide a convenient train-search experience.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Application Workflow](#-application-workflow)
- [Project Architecture](#-project-architecture)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Core Modules](#-core-modules)
- [Installation and Setup](#-installation-and-setup)
- [Environment and API Configuration](#-environment-and-api-configuration)

---

## 🎯 Overview

Find My Train provides three major railway information services:

1. **Spot My Train:** Retrieve live running status and current train location.
2. **Trains Between Stations:** Find trains operating between a selected source and destination station.
3. **Train Schedule:** View complete train schedules, including arrival time, departure time, distance, and halt information.

Users can register and log in using Firebase Authentication before accessing the application's main features.

---

## ✨ Features

### 1. User Authentication
- User registration using email and password.
- Login using Firebase Authentication.
- Logout functionality.
- Authentication error handling.

### 2. Spot My Train – Live Train Status
- Search trains using train number or train name.
- Select the journey start day.
- Retrieve live running status through the RapidAPI railway API.
- Display current train location and running information.
- Refresh and view updated train information.
- Voice-based train status using browser Speech Synthesis API.

### 3. Trains Between Stations
- Search source and destination stations.
- Station suggestions using station codes and names.
- Identify common trains operating between two stations.
- Display train timings and journey-related information.
- Swap source and destination stations.
- Display operating-day information.

### 4. Train Schedule
- Search trains using train number or train name.
- Display train number and train name.
- Show origin and destination stations.
- Display days on which the train operates.
- Show arrival and departure times at each station.
- Display halt time, distance covered, and journey day.

### 5. User Interface
- React-based component architecture.
- React Router navigation.
- Material UI icons.
- Interactive search interfaces.
- Responsive page styling and animations.

---

## 🔄 Application Workflow

The following diagram represents the overall application workflow.

```mermaid
flowchart TD
    A[User Opens Application] --> B[Login / Register]

    B --> C{Firebase Authentication}

    C -->|New User| D[Create Account]
    D --> E[Firebase Authentication]

    C -->|Existing User| E

    E -->|Success| F[Home Page]
    E -->|Failure| B

    F --> G{Select Feature}

    G --> H[Spot My Train]
    G --> I[Trains Between Stations]
    G --> J[Train Schedule]

    H --> K[Enter Train Number / Name]
    K --> L[Select Journey Start Day]
    L --> M[RapidAPI Live Train Status Request]
    M --> N[Receive Live Train Data]
    N --> O[Display Train Running Status]
    O --> P[Voice Status / Refresh]

    I --> Q[Enter Source Station]
    Q --> R[Enter Destination Station]
    R --> S[Search Station Dataset]
    S --> T[Find Common Trains]
    T --> U[Match Train Schedules]
    U --> V[Display Available Trains]

    J --> W[Enter Train Number / Name]
    W --> X[Search Train Dataset]
    X --> Y[Retrieve Schedule Data]
    Y --> Z[Display Complete Train Schedule]

    P --> AA[Logout]
    V --> AA
    Z --> AA
