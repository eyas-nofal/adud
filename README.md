<p align="center">
  <img src="./assets/adud-logo.jpg" width="140" alt="Adud (عضد) official logo" />
</p>

# Adud · عضد

Adud helps people with disabilities connect with nearby volunteers for everyday assistance and discover accessible workshops and university support services in their community. The platform supports both **Arabic** and **English**.

**Role:** Team Lead · Eyas Nofal  
**Mobile Stack:** Flutter, Dart, Provider, Firebase  
**Live Public Landing Page:** [aduddashboard.web.app/landing.html](https://aduddashboard.web.app/landing.html)

> **Repository scope:** This repository is the canonical public showcase and case study for Adud. All application source code is maintained in private repositories.

---

## Validation & Recognition

We ran field and user acceptance testing with **33 participants**. When asked whether they would use Adud, **93.9% said yes**. That result measures stated willingness to use the product during evaluation rather than post-launch adoption.

The project also received a **community innovation grant** through an EU-supported initiative.

---

## Platform Preview (Public Web Landing Page)

*Live screenshots captured from the public bilingual landing page at [aduddashboard.web.app/landing.html](https://aduddashboard.web.app/landing.html) (web showcase, separate from the private Flutter mobile application).*

### English (LTR) Overview
<p align="center">
  <img src="./assets/landing-hero-en.png" width="100%" alt="Adud public web landing page hero section in English LTR showing ecosystem partners" />
</p>

### Arabic (RTL) & Core Platform Flows

| Arabic (RTL) View | Three-Step Support Workflow |
| :---: | :---: |
| <img src="./assets/landing-hero-ar.png" width="100%" alt="Adud public web landing page hero section in Arabic RTL" /> | <img src="./assets/landing-how-it-works-en.png" width="100%" alt="How Adud Works three-step workflow: Request Support, Connect with a Helper, Receive Assistance" /> |

### Accessibility Support Categories
<p align="center">
  <img src="./assets/landing-categories-en.png" width="100%" alt="Adud accessibility support categories including exam support, mobility, transportation, sign language, advisory, and event accompaniment" />
</p>

---

## Core Mobile User Flows

- **Request everyday assistance:** A user describes the help needed—such as mobility, exam support, sign language, or transportation—and connects with a nearby volunteer. Integrated maps and geolocation help both sides coordinate a meeting point clearly.
- **Discover local workshops:** Users browse accessible community events and workshops and join sessions that match their interests.
- **Track requests & stay safe:** Push notifications keep users updated as a request progresses, supported by user profiles, verification flows, and in-app reporting tools.

---

## System Architecture

```mermaid
flowchart LR
    subgraph Mobile["Flutter Mobile App (Arabic & English)"]
        UI["UI Screens & Localization"]
        State["Provider State Management"]
        Maps["Google Maps, Geolocator & Geocoding"]
        UI <--> State
        State <--> Maps
    end

    subgraph Firebase["Firebase Backend Services"]
        Auth["Firebase Authentication"]
        DB["Cloud Firestore"]
        Storage["Cloud Storage"]
        Fn["Cloud Functions"]
        FCM["Firebase Cloud Messaging"]
    end

    State <--> Auth
    State <--> DB
    State <--> Storage
    DB --> Fn
    Fn --> FCM
    FCM --> UI
```

---

## Technical Breakdown

| Layer | Technologies |
| :--- | :--- |
| **Mobile UI & State** | Flutter, Dart, Provider |
| **Authentication & Data** | Firebase Authentication, Cloud Firestore, Cloud Storage |
| **Serverless & Notifications** | Cloud Functions, Firebase Cloud Messaging (FCM) |
| **Location & Maps** | Google Maps, Geolocator, Geocoding |

---

## Team

- **Eyas Nofal** — Team Lead
- **Omar Dandis** — Developer
- **Mohammad Zatar** — Developer

---

## Contact

For inquiries, technical walkthroughs, or partnership discussions, reach out on [LinkedIn](https://www.linkedin.com/in/eyasnofal/) or via [eyasnofalb@gmail.com](mailto:eyasnofalb@gmail.com).
