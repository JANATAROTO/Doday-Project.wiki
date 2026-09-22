# 📌 Deliverable 1: Project definition and software requeriments specification 

# 1. Introduction

## 1.1 Product Perspective
DODAY is an independent web designed for real-time, hyperlocal discovery of cultural, entertainment, and local events for travelers and 
residents. While functioning autonomously, the system integrates with external third-party services and APIs to populate its event catalog and render dynamic interactive maps.

### System & Interface Constraints:
* **a) System Interfaces:** Compatible with modern desktop and mobile web browsers (Google Chrome, Mozilla Firefox, Apple Safari, Microsoft Edge) through a Responsive Web Design (RWD) framework.
* **b) User Interfaces:** Graphical User Interface (GUI) centered on an interactive spatial map displaying geolocalized event markers, a temporal date-range selector, distance radius sliders, and category filter chips.
* **c) Hardware Interfaces:** Operates on client devices (smartphones, tablets, laptops) equipped with active Internet connectivity and Global Positioning System (GPS) sensors for automated geolocation.
* **d) Software Interfaces:**
  * Map & Geolocation APIs: Google Maps API / Mapbox API / OpenStreetMap for spatial rendering and distance matrix calculations.
  * External Event Aggregator APIs: Eventbrite API, Ticketmaster API for periodic event catalog ingestion.
  * Relational Database Management System: PostgreSQL with PostGIS extension for spatial querying.
* **e) Communications Interfaces:** HTTPS protocol with TLS 1.3 encryption for consuming and exposing RESTful APIs.
* **f) Memory & Operations:** Cloud-hosted client-server architecture using client-side caching mechanisms to minimize redundant spatial database queries.
* **g) Site Adaptation Requirements:** Requires explicit browser/device permissions to access current user geolocation coordinates.

## 1.2 Product Functions
DODAY provides the following primary functions:
1. **Accommodation & Travel Window Input:** Captures the traveler's accommodation address/coordinates (via GPS or manual input) and stay date range.
2. **Hyperlocal Distance Radius Filtering:** Filters and retrieves events within a user-defined radius (e.g., 1 km, 5 km, 10 km) centered at the accommodation.
3. **Interactive Map Visualization:** Displays surrounding events as interactive markers grouped by category and proximity.
4. **Detailed Event Exploration:** Provides detailed event descriptions, start/end schedules, venue info, ticket costs, and direct links to official ticketing platforms.
5. **Route Preview & Distance Calculation:** Calculates estimated distance and transit routes (walking, public transport, driving) from the accommodation to the event venue.

## 1.3 User Characteristics
DODAY targets three primary user profiles:
* **National and International Tourists:** Travelers visiting a city for leisure over a short stay, seeking fast, hassle-free discovery of nearby activities without a technical learning curve.
* **Digital Nomads & Frequent Travelers:** Tech-savvy users looking for spontaneous local events and live activities near their temporary co-living or work accommodations.
* **Business Travelers:** Professionals with brief evening free-time windows prioritizing events within walking or short commuting distance from their hotels.

**Technical Expertise Required:** Low to Medium. Users only require basic familiarity with standard map navigation and date picker interfaces.

## 1.4 Limitations
The operational limitations of DODAY include:
* **External API Dependency:** System availability and refresh rate depend on rate limits and service quotas enforced by external event APIs (Ticketmaster, Eventbrite) and mapping services.
* **Internet Connectivity:** Requires an active cellular or Wi-Fi Internet connection to fetch real-time event updates and map tiles.
* **GPS Accuracy:** Positioning accuracy is constrained by the user's hardware device capabilities and environmental signal quality.
* **Data Privacy Compliance:** User coordinates must not be stored persistently without explicit consent, strictly adhering to Law 1581 (Colombia) and GDPR privacy standards.

---

## 2.1 Functional Requirements (FR)

### Top 10 Prioritized Functional Requirements (MoSCoW Method)
| Requirement ID | Name | Requirement |
|---|---|---|
| REQ-01 | Location Input | The system MUST capture the user's accommodation address or geographic location on the interactive map. |
| REQ-02 | Information of Events | The system MUST present detailed event information, including title, venue, schedule, price, full description, and organizer data. |
| REQ-07 | Date Range Filtering | The system MUST filter events based on user-specified check-in and check-out stay dates. |
| REQ-08 | Search Radius Selector | The system MUST filter events located within a user-defined distance radius in kilometers from the accommodation. |
| REQ-09 | Interactive Map Visualization | The system MUST render an interactive web map displaying markers for all filtered events. |
| REQ-10 | Map Marker Interaction & Preview | The system MUST allow users to interact with map markers to view quick event summary pop-up cards. |
| REQ-11 | Category Filtering | The system MUST filter events according to user-selected cultural and leisure categories. |
| REQ-14 | Event Proximity Sorting | The system MUST display a list view of events sorted by physical proximity distance to the accommodation or start date. |
| REQ-03 | Routes to the Event | The system MUST calculate and display estimated transit distance and routes from the accommodation to the selected event. |
| REQ-13 | External API Synchronization | The system MUST periodically fetch and ingest event data from third-party APIs (e.g., Ticketmaster, Eventbrite). |

---

### Complete List of 27 Functional Requirements (MoSCoW Framework)

#### 🔴 MUST HAVE (Essential Core Requirements for MVP)
| Requirement ID | Name | Requirement |
|---|---|---|
| REQ-01 | Location Input | The system MUST capture the user's accommodation address or geographic location on the interactive map. |
| REQ-02 | Information of Events | The system MUST present detailed event information, including title, venue, schedule, price, full description, and organizer data. |
| REQ-03 | Routes to the Event | The system MUST calculate and display estimated transit distance and travel time from the accommodation to the selected event. |
| REQ-07 | Date Range Filtering | The system MUST filter events based on user-specified check-in and check-out stay dates. |
| REQ-08 | Search Radius Selector | The system MUST filter events located within a user-defined distance radius in kilometers from the accommodation. |
| REQ-09 | Interactive Map Visualization | The system MUST render an interactive web map displaying markers for all filtered events. |
| REQ-10 | Map Marker Interaction & Preview | The system MUST allow users to interact with map markers to view quick event summary pop-up cards. |
| REQ-11 | Category Filtering | The system MUST filter events according to user-selected cultural and leisure categories. |
| REQ-13 | External API Synchronization | The system MUST periodically fetch and ingest event data from external APIs (e.g., Ticketmaster, Eventbrite). |
| REQ-14 | Event Proximity Sorting | The system MUST display a list view of events sorted by physical proximity distance to the accommodation or start date. |
| REQ-15 | External Navigation Link | The system MUST provide a direct link to open event coordinates in external web mapping tools. |
| REQ-21 | External Ticketing Link | The system MUST display direct web links to official external ticketing platforms for purchasing admission. |

#### 🟡 SHOULD HAVE (Important Requirements for Complete User Experience)
| Requirement ID | Name | Requirement |
|---|---|---|
| REQ-12 | Create an Account | The system SHOULD allow users and cultural managers to register and create a personal account. |
| REQ-16 | Save Event Favorites | The system SHOULD allow authenticated or guest users to bookmark events into a temporary favorites list. |
| REQ-17 | View Saved Favorites | The system SHOULD provide a dedicated interface panel to view and manage saved favorite events. |
| REQ-18 | Share Event Link | The system SHOULD enable users to copy direct web URLs of specific event detail pages to share externally. |
| REQ-19 | Keyword Event Search | The system SHOULD allow users to search events using text keywords matched against titles and descriptions. |
| REQ-20 | Reset Search Filters | The system SHOULD provide a single control action to clear all active search filters and restore default parameters. |
| REQ-26 | Geographical Boundary Validation | The system SHOULD validate that input accommodation addresses fall within supported city service boundaries. |

#### 🟢 COULD HAVE (Desirable Administrative & Community Features)
| Requirement ID | Name | Requirement |
|---|---|---|
| REQ-04 | Create Events | The system COULD provide an administrative web interface to manually create custom local events. |
| REQ-05 | Edit Events | The system COULD allow authorized administrators to modify existing event details in the database. |
| REQ-06 | Delete Events | The system COULD allow authorized administrators to remove existing events from the system database. |
| REQ-22 | Free Admission Filter | The system COULD allow filtering events to display exclusively free-entry activities. |
| REQ-23 | Real-Time Event Badges | The system COULD display visual badge indicators for real-time status such as "Happening Today" or "Free Entry". |
| REQ-24 | Community Event Submission | The system COULD provide a public web form allowing local cultural managers to submit event proposals. |
| REQ-25 | Admin Submission Moderation | The system COULD provide administrative workflows to approve or reject community-submitted events. |
| REQ-27 | Layout View Switcher | The system COULD allow users to toggle UI layout modes between a split map/list view and a full-screen map view. |



## 2.2. Usability requirements

Usability requirements define measurable effectiveness, efficiency, and satisfaction criteria for the Doday platform, ensuring travelers can accomplish their goals with minimal effort and error.

| Requirement ID | Name | Requirement | Validation Criteria |
|---|---|---|---|
| REQ-01 | Accommodation Location Input | The system must capture the user's accommodation location on the map. | 90% of users successfully pin their accommodation location in under 30 seconds during usability testing. |
| REQ-04 | Search Radius Selector | The system must filter events within a user-defined radius. | Users adjust the search radius and see updated results in under 2 seconds, with 90% completing the task unassisted. |
| REQ-06 | Map Marker Interaction | The system must enable marker interaction to show event summary pop-ups. | 95% of users successfully open a marker's summary pop-up within 2 taps/clicks on first use. |
| REQ-07 | Event Preview Card | The system must display a preview card for the selected marker. | Preview card loads within 1 second of marker selection; 90% of users correctly identify title, date, and distance without further navigation. |
| REQ-08 | Event Proximity Sorting | The system must sort the event list by proximity. | 90% of users correctly identify the closest event from the sorted list within 10 seconds. |
| REQ-11 | Favorite Events Saving | The system should save events to a session-based favorites list. | Users save an event to favorites in 1 click/tap, with visual confirmation shown within 1 second in 100% of test cases. |
| REQ-16 | Keyword Event Search | The system should search events by keyword. | 90% of users successfully retrieve a target event using keyword search in under 15 seconds. |
| REQ-18 | Search Filter Reset | The system should clear all applied search filters. | Filters reset to default in 1 click, with 90% of users locating the reset control unassisted on first use. |

## 2.2 Usability requirements

| Requirement ID | Requirement Name | Usability Criterion | Description |
| :--- | :--- | :--- | :--- |
| **USAB-01** | Navigation Speed | Efficiency | The web application MUST allow users to access the full details of any displayed event from the main interactive map in no more than 3 clicks. |
| **USAB-02** | Responsive Layout | Satisfaction | The web application layout MUST automatically adapt to be fully functional on desktop, tablet, and mobile web viewports without horizontal scrolling. |
| **USAB-03** | Error Feedback | Effectiveness | The system MUST display a clear, actionable feedback message (e.g., "No events found. Try expanding your search radius") when a user's filter criteria yield zero results. |
| **USAB-04** | Intuitive Map Controls | Efficiency | The interactive map MUST support standard intuitive gesture controls (e.g., scroll-to-zoom, drag-to-pan) to facilitate spatial exploration without requiring user training. |
| **USAB-05** | Visual Contrast | Satisfaction | The user interface MUST enforce a minimum color contrast ratio of 4.5:1 for all text elements against their backgrounds to ensure readability for all users (WCAG 2.1 AA). |
| **USAB-06** | Filter Reset Control | Effectiveness | The system MUST provide a single, easily visible "Clear Filters" button that instantly resets all date, distance, and category filters to their default states. |

## 2.3 Logical database requirements

| Requirement ID | Requirement Name | Database Aspect Covered | Description |
| :--- | :--- | :--- | :--- |
| **DBR-01** | Event Entity & Spatial Data | Data Entities, Information Types & Accessing Capabilities | The database MUST store event entities with attributes including unique ID, title, description, category ID, start timestamp, end timestamp, venue address, ticket URL, price, and a PostGIS `GEOMETRY(Point, 4326)` field for spatial coordinates. The database MUST support high-frequency spatial distance read queries indexed via GIST spatial indexes. |
| **DBR-02** | Accommodation Session Data | Types of Information & Frequency of Use | The database MUST temporarily store user accommodation search sessions, containing session tokens, accommodation coordinates (`GEOMETRY(Point, 4326)`), search radius, and check-in/check-out dates. Read/write operations MUST support high frequency during active user exploration sessions. |
| **DBR-03** | Category Taxonomy Entity | Entities, Relationships & Accessing Capabilities | The database MUST maintain a normalized `Categories` entity (ID, category name, icon identifier, description) linked via a 1-to-N relationship to the `Events` entity. Access capabilities MUST allow concurrent, read-heavy queries with low write/update frequency. |
| **DBR-04** | API Sync Log Entity | Information Types & Data Integrity | The database MUST maintain an `API_Sync_Logs` entity to track automated ingestion jobs from third-party APIs (Eventbrite, Ticketmaster), recording sync timestamp, records fetched count, status code, and error traces. Writes MUST occur on a periodic batch schedule. |
| **DBR-05** | Bookmarked Favorites Junction | Data Entities & Relationships | The database MUST manage a Many-to-Many (M:N) relationship table (`User_Favorites`) linking session/user IDs to favorited Event IDs, enforcing foreign key constraints with cascading deletes when an event is deleted. |
| **DBR-06** | Data Retention & Referential Integrity | Integrity Constraints & Data Retention Requirements | The database MUST enforce integrity constraints including non-null mandatory start timestamps, valid geographical boundary checks for PostGIS coordinates, and automated retention policies that archive or purge past events 30 days after their scheduled end date. |

# 3. Video

* **Video Link:** [https://youtu.be/JK-keD23kvc]
* **Video Duration:** [e.g., 05:45] (Must be between 5:00 and 7:00 minutes)
* **Team Members Present:** Samuel, Sebastián, Felipe.

### Video Agenda Breakdown:
1. **Introduction & Team Presentation:** Project name (DODAY) and presentation of team members.
2. **Problem & Opportunity:** Friction faced by tourists and travelers finding nearby events during their stay in Medellín.
3. **Proposed Solution & Value Proposition:** DODAY as a dynamic, hyperlocal cultural radar web application connecting users with real-time nearby activities.
4. **Top 10 Functional Requirements:** Explanation of the Top 10 prioritized functional requirements (REQ-01, REQ-02, REQ-07, REQ-08, REQ-09, REQ-10, REQ-11, REQ-14, REQ-03, REQ-13) and how they support the core MVP user flow.
5. **Sprint 1 Project Status & Closing:** Overview of the initial web architecture, external API integration plans, and next steps.

---

# 4. Project Management

## 4.1 GitHub Project Board & Sprint 1 Backlog
Our team manages software requirements and development tasks using GitHub Projects. User stories and technical tasks for Sprint 1 have been created, estimated, and assigned based on our prioritized Functional Requirements.

* **GitHub Repository:** https://youtu.be/JK-keD23kvc
* **GitHub Project Board:** https://github.com/JANATAROTO/Doday-Project/projects

---

## 4.2 Sprint 1 Retrospective Report

* **What should we continue to do (Best Practices)?**
  * Maintain clear async updates on Discord/WhatsApp alongside weekly sync meetings.
  * Enforce standard GitHub commit conventions and link PRs directly to backlog issue IDs (REQ-XX).
  * Keep functional requirements implementation-free and structured around user value.

* **What should we start doing (Process Improvements)?**
  * Establish automated unit testing workflows in GitHub Actions for API integration modules.
  * Mock external API response payloads early to allow parallel frontend and backend development.

* **What should we stop doing (Process Problems & Bottlenecks)?**
  * Postponing Wiki documentation updates until right before deliverable deadlines.
  * Discussing non-MVP features (e.g., advanced user profiles) before completing core location search functionality.

---

# 📌 Deliverable 2: Solution design + Functionality preview

<!--
INSTRUCCIONES (borrar todo este bloque de comentarios antes de publicar en la Wiki):
- Reemplaza cada placeholder [entre corchetes] con la información real del proyecto.
- Los comentarios HTML como este no se muestran en la página renderizada, pero bórralos
  cuando termines de llenar cada sección para dejar la wiki limpia.
- Sube las imágenes de los diagramas/mockups a la wiki (arrastrándolas al editor de GitHub)
  y luego referencia el nombre de archivo que GitHub les asigne.
-->

## 1. Architecture & Data

### 1.1. Deployment Diagram (Ctrl + for zoom) 

![Deployment Diagram](./images/deployment-diagram.png)

**Nodes and technologies:**

| Node | Technology | Version | Description |
| :--- | :--- | :--- | :--- |
| Client device (PC / Mobile) | HTML5 / CSS3 / Django Templates | — | Browser rendering the responsive web UI. |
| Server (hosting TBD) | Linux | — | Execution environment for the Django app. |
| Server | Python | 3.10 | Runtime language. |
| Server | Django | 6.1 | Web framework (MTV). Hosts the apps: events, search, navigation. |
| Server | requests | (per requirements.txt) | HTTP client used to call the Google Distance Matrix API. |
| Database | SQLite3 | — | Stores Event, Category, Accommodation and User (django.contrib.auth). |
| External service | Google Distance Matrix API | — | Calculates transit distance/time between accommodation and event. |

### 1.2. Component Diagram (Ctrl + for zoom) 

![Component Diagram](./images/component-diagram.png)

**Modules:**

| Component | Description | Depends on |
| :--- | :--- | :--- |
| Events | Core module: create/edit/delete events, event detail info, save/view favorites, share event link, external ticketing link. Covers REQ-02, REQ-04, REQ-05, REQ-06, REQ-16, REQ-17, REQ-18, REQ-21. | Navigation (REQ-15 external navigation link), SQLite3 database. |
| Search | Keyword search, category filtering, date range filtering, free-admission filter, reset filters. Covers REQ-07, REQ-11, REQ-19, REQ-20, REQ-22. | Events (queries the event catalog). |
| Navigation | Captures accommodation location input and calculates routes/distance to the event. Covers REQ-01, REQ-03. | Google Distance Matrix API (external), Events (destination coordinates). |

### 1.3. Data Model  (Ctrl + for zoom) 

![Data Model](./images/data-model.png)

---

## 2. Mockups


### 2.1. [Screen photos]


## photo 1

<img width="960" height="730" alt="image" src="https://github.com/user-attachments/assets/071667f0-0ab8-42ec-818d-72cd2e1c346d" />

The filtering section is displayed, allowing you to filter by keywords, event type, or date range. In the top right corner is the favorites section, where the events are located.
## photo 2

<img width="949" height="893" alt="Captura de pantalla 2026-09-01 202657" src="https://github.com/user-attachments/assets/15449806-8754-4bee-9528-2fc4ae77d70b" />

You can see two buttons: one labeled "Buy Tickets," which redirects you to Ticketmaster, and another labeled "Save to Favorites," which saves the event to the favorites section.

## photo 3

<img width="954" height="544" alt="Captura de pantalla 2026-09-01 202709" src="https://github.com/user-attachments/assets/b5fd7e13-cd44-401e-ade0-f061d516f63f" />

You can view the favorites section, which already lists an event.

## photo 4

<img width="957" height="569" alt="image" src="https://github.com/user-attachments/assets/becf8dc8-46af-49cd-ac56-0e467cef8e47" />

The keyword-based event filter searches for the word in the event title or description.

## photo 5

<img width="1024" height="964" alt="imagen" src="https://github.com/user-attachments/assets/8da6a00c-2255-4ed4-b193-b41f0133b8a8" />

## photo 6 

<img width="1024" height="609" alt="imagen" src="https://github.com/user-attachments/assets/a63fd9c5-0cbd-41be-9306-9b44e2f1e27c" />

---

## 3. Repository

- **GitHub Repository:** https://github.com/JANATAROTO/Doday-Project
- [ ] Commits from every team member, with clear and descriptive messages.
- [ ] `requirements.txt` lists all libraries needed to run the project.
- [ ] `README.md` includes step-by-step run instructions with any required commands/parameters.

---

## 4. Video

- **Video Link:** https://youtu.be/IoefEPDVPvg
- **Duration:** 5:00 

### Video Agenda Breakdown

1. **Pitch** (by one member) — team, project name, problem, solution, where you are/where you're going. **[00:01:00]**
2. **Requirements explanation** (not read verbatim) for this delivery. **[00:02:00]**
3. **Evidence of compliance** with the requirements planned for this iteration. **[00:02:00]**

---

## 5. Project Management

### 5.1. Weekly Meetings

https://github.com/JANATAROTO/Doday-Project/wiki/Weeklies

### 5.2. Sprint 2 Retrospective

- **What should we continue to do (Best Practices)?**
  - [...]

- **What should we start doing (Process Improvements)?**
  - [...]

- **What should we stop doing (Process Problems & Bottlenecks)?**
  - [...]

### 5.3. Class Assignments

https://github.com/JANATAROTO/Doday-Project/wiki/Activities

### 5.4. Requirements Status

https://github.com/users/JANATAROTO/projects/2/views/1

---

# 📌 Deliverable 3:

## logo de la app

<img width="1408" height="600" alt="Gemini_Generated_Image_pfu5tqpfu5tqpfu5" src="https://github.com/user-attachments/assets/cfe0d279-e8e0-441b-af81-6dda806e2c6e" />

## diagramas actualizados

### Deployment Diagram

![Deployment Diagram (Sprint 3)](./images/deployment-diagram-sprint3.png)

Cambios respecto al Entregable 2: **OpenRouteService (ORS)** reemplaza a Google Distance Matrix para REQ-03 (ya en `main`), se agrega **Google Maps JavaScript API** del lado del cliente para el mapa interactivo (REQ-09/REQ-10, en desarrollo este sprint), y la caja de `apps` ahora muestra los 3 modulos reales del codigo (events, search, navigation).

### Component Diagram

![Component Diagram (Sprint 3)](./images/component-diagram-sprint3.png)

En dorado: los requisitos nuevos de este sprint (REQ-08, REQ-09, REQ-10, REQ-14, REQ-23). REQ-15 se corrigio de Navigation a **Events** (asi quedo implementado realmente: `Event.google_maps_url`). Se agrego la dependencia **Search -> Navigation**, nueva este sprint: Search necesita la ubicacion del alojamiento (Navigation) para calcular el radio de busqueda (REQ-08) y el orden por proximidad (REQ-14).

### DATA MODEL

![Data Model (Sprint 3)](./images/data-model-sprint3.png)

Se agrego la columna `ticket_url` a `Event` (RF21, ya en `main`). No se necesitan tablas nuevas para REQ-08/09/10/14/23 — todas leen columnas que ya existian (`latitude`/`longitude` de Event y Accommodation, `date_time`/`end_date` de Event); REQ-23 (badges en tiempo real) se calcula al momento de renderizar, no se guarda en la base de datos.

## EVALUACION DE UX

https://docs.google.com/spreadsheets/d/1TDkKvTTqSL3f4c8Gp99jQ1FBGy9xv1wI/edit?usp=sharing&ouid=100604229554280686394&rtpof=true&sd=true
