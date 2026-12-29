<p align="center">
  <img src="./assets/adud-logo.jpg" width="140" alt="Adud (عضد) official logo" />
</p>

# Adud · عضد

Adud helps people with disabilities connect with nearby volunteers for everyday assistance and discover accessible workshops in their community. The mobile application supports **Arabic** and **English**.

**Role:** Team Lead · Eyas Nofal  
**Mobile Stack:** Flutter, Dart, Provider, Firebase  
**Companion Website:** [eyas-nofal/Adud-web](https://github.com/eyas-nofal/Adud-web) *(public Next.js & TypeScript source)*

> **Repository scope:** This repository is the canonical public case study for the Adud mobile project. The mobile application source code is kept in a private repository.

---

## Validation & Recognition

We ran field and user acceptance testing with **33 participants**. When asked whether they would use Adud, **93.9% said yes**. That result measures stated willingness to use the product during evaluation rather than post-launch adoption.

The project also received a **community innovation grant** through an EU-supported initiative.

---

## Core User Flows

- **Request everyday assistance:** A user describes the help needed and connects with a nearby volunteer. Integrated maps and geolocation help both sides coordinate a meeting point clearly.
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
| **Web Companion** | Next.js, TypeScript, Tailwind CSS ([Adud-web](https://github.com/eyas-nofal/Adud-web)) |

---

## Team

- **Eyas Nofal** — Team Lead
- **Omar Dandis** — Developer
- **Mohammad Zatar** — Developer

---

## Contact

For inquiries, technical walkthroughs, or partnership discussions, reach out on [LinkedIn](https://www.linkedin.com/in/eyasnofal/) or via [eyasnofalb@gmail.com](mailto:eyasnofalb@gmail.com).
