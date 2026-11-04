# 🗺️ Doday - Project Wiki

Welcome to the official Wiki for the **Doday** project! This repository contains the source code, documentation, and progress reports for our Integrator Project course.

---

## 📌 Project Overview

**Problem Statement:**
> "Tourists lose time and experiences by not knowing about local events near their accommodation during their stay."

**Description:**
**Doday** is a web/mobile platform designed to connect travelers with local culture. By entering their travel dates and lodging location (or using GPS), tourists can discover real-time nearby events (concerts, festivals, fairs, gastronomy, and cultural activities) displayed on an interactive map.

---

## 👥 Team Members & Roles

| Name | Role | Responsibilities |
| :--- | :--- | :--- |
| **Samuel Aguilar Villada** | Scrum Master / Backend Dev | Agile management, API integration, database design |
| **Sebastian Martinez Maya** | Frontend Developer | UI/UX implementation, interactive maps, responsive design |
| **Juan Felipe Martinez De La Ossa** | Full-Stack Developer | Business logic, location filtering, server management |


---

## 🚀 Key Features

* 📍 **Geolocated Event Search:** Discover events based on proximity to accommodation.
* 📅 **Date Filtering:** Filter events matching the user's specific travel dates.
* 🗺️ **Interactive Map View:** Visual representation of lodging and surrounding event pins.
* 🏷️ **Category Tags:** Filter by event type (Music, Art, Food, Free events, etc.).
* 🚗 **Route Calculation:** Basic directions/distance estimation from hotel to venue.

---

## 🛠️ Architecture & Tech Stack

* **Backend & Web Framework:** Python 3.12+ & Django 6.0 (MTV architecture), apps `events`, `search`, `navigation` and `analytics`
* **Frontend:** Django Templates (HTML5, CSS3, JavaScript), bilingual interface (English / Spanish)
* **Database:** SQLite
* **Maps & Routes:** Google Maps JavaScript API (event map), Leaflet 1.9.4 + Esri tiles (event detail), OpenRouteService (routes and geocoding)
* **Event data:** Ticketmaster Discovery API, staff-created events and community proposals with moderation
* **Deployment:** AWS Academy (Amazon EC2)

---

## 📅 Project Status & Sprint Planning

* **Current Phase:** Sprint 4 (final) — Deliverable 4: PMV + Documentation
* **Status:** All 30 requirements implemented 🟢

---

## 🔗 Useful Links

* 🎨 [Miro Board - Product Vision Board](https://miro.com/app/board/uXjVH5kK3es=/)
* 📄 [Google Docs - Shared Documentation](https://eafit.sharepoint.com/:x:/s/DepartamentoInformticaySistemas/IQDksxaZhCDFRKtk-Ii6DcLIASHjyMNOuN-YN37FMiyrvhQ?e=Zx0WDb)
* 📊 [Weekly Progress Reports](./)