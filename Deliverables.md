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

# 📌 Deliverable 3: MVP

## 1. Architecture & Data

### 1.1. Deployment Diagram

![Deployment Diagram (Sprint 3)](./images/deployment-diagram-sprint3.png)

**Cambios respecto al Entregable 2**

- **OpenRouteService (ORS)** reemplaza a Google Distance Matrix: el servicio de *Directions* calcula distancia, tiempo y ruta hacia el evento (REQ-03) y el de *Geocoding* convierte la dirección del alojamiento en coordenadas (REQ-01). Se consume desde el servidor Django con la variable de entorno `ORS_API_KEY`.
- Se agrega **Google Maps JavaScript API**, consumida del lado del cliente (navegador), para el mapa interactivo de eventos con marcadores y tarjeta de resumen (REQ-09 y REQ-10). Se configura con `GOOGLE_MAPS_API_KEY`.
- Se agrega la **API de Ticketmaster (Discovery)** para sincronizar eventos externos (REQ-13) mediante el comando de gestión `sync_external_events`, con la variable `TICKETMASTER_API_KEY`.
- La página de detalle del evento dibuja la ruta con **Leaflet** y teselas de Esri (REQ-03 y REQ-27).
- La capa de aplicación Django ahora se muestra con sus 3 módulos reales: `events`, `search` y `navigation`.
- El servidor requiere **Python 3.12 o superior** (Django 6.0 y `requests` 2.32), y el diagrama incluye el recuadro de variables de entorno que activa cada integración.

### 1.2. Component Diagram

![Component Diagram (Sprint 3)](./images/component-diagram-sprint3.png)

**Cambios respecto al Entregable 2**

- En dorado se resaltan los requisitos de este sprint, ya integrados en `main`: REQ-08, REQ-09, REQ-10, REQ-13, REQ-14, REQ-23, REQ-26 y REQ-27. REQ-28 (quitar de favoritos) se agrega bajo Events.
- **REQ-15** (enlace a Google Maps) se corrigió de Navigation a **Events**: quedó implementado como la propiedad `Event.google_maps_url`.
- Dependencias entre módulos (flechas punteadas ①–④): Events → Search, Events → Navigation, **Search → Navigation** (Search usa la ubicación del alojamiento y el cálculo de distancia para el radio de búsqueda, REQ-08, y el orden por proximidad, REQ-14) y **Navigation → Search** (el mapa reutiliza los filtros).
- **Navigation** concentra el mapa interactivo (REQ-09/10), la ruta de tránsito (REQ-03) y la validación de la frontera geográfica del alojamiento (REQ-26, configurable con `ACCOMMODATION_ALLOWED_BOUNDS`).
- **Events** incluye el servicio de sincronización con Ticketmaster (REQ-13).
- El mapa `/map/` reutiliza los filtros del módulo Search (`EventFilterForm` y `filter_events`), así que muestra exactamente los eventos que el catálogo listaría con los mismos filtros.

### 1.3. Data Model

![Data Model (Sprint 3)](./images/data-model-sprint3.png)

**Cambios respecto al Entregable 2**

- `Event.ticket_url` (enlace de boletería externa, REQ-21).
- `Event.external_source` y `Event.external_id` (REQ-13): identifican el evento en la API de origen y evitan duplicados al sincronizar (el par se usa para deduplicación).
- Restricción única condicional sobre (`external_source`, `external_id`) cuando `external_source` no está vacío: los eventos manuales no se ven afectados.
- REQ-26 no agrega columnas: `Accommodation.clean()` valida `latitude`/`longitude` contra `ACCOMMODATION_ALLOWED_BOUNDS`.
- No se necesitan tablas nuevas para REQ-08, 09, 10, 14, 23 ni 26: leen columnas existentes (`latitude`/`longitude` de Event y Accommodation, `date_time`/`end_date` de Event). Los badges de REQ-23 se calculan al renderizar y no se guardan en la base de datos.

## 2. Corporate Image

### Logo

<img width="1408" height="600" alt="Gemini_Generated_Image_pfu5tqpfu5tqpfu5" src="https://github.com/user-attachments/assets/cfe0d279-e8e0-441b-af81-6dda806e2c6e" />

### Slogan

> **Find events in Medellín**

### Color palette

| Color | Hex | Uso en la interfaz |
|---|---|---|
| Coral (primario) | `#FF5A5F` | Encabezado, botones principales, enlaces de acción |
| Carbón | `#1F2933` | Texto principal y títulos |
| Gris | `#6B7280` | Texto secundario y metadatos |
| Fondo | `#F7F7F8` | Fondo de las páginas |
| Blanco | `#FFFFFF` | Tarjetas de eventos y formularios |
| Rosa claro | `#FFE3E4` | Etiqueta de categoría del evento |
| Azul | `#2563EB` | Botón *Share* |
| Rojo oscuro | `#B91C1C` | Acciones de eliminar y mensajes de error |

Tipografía: **Segoe UI** (con *system-ui* como alternativa).

### Interfaces principales con la identidad de marca

<!-- Pegar aquí las capturas de pantalla (arrastrar las imágenes al editor de la wiki). -->

1. Listado de eventos con filtros
2. Mapa de eventos (`/map/`) con la tarjeta de resumen de un marcador
3. Detalle del evento con la ruta
4. Ubicación del alojamiento ("My accommodation")
5. Favoritos

## 3. Repository

- **Repositorio:** https://github.com/JANATAROTO/Doday-Project
- **Dependencias** (`requirements.txt`): `Django==6.0.*` y `requests==2.32.*`. Requiere Python 3.12 o superior.
- **Ejecución local** (las instrucciones completas están en el `README.md`):

```
git clone https://github.com/JANATAROTO/Doday-Project.git
cd Doday-Project
python -m venv venv
venv\Scripts\activate          # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

- **Variables de entorno** (opcionales; sin ellas el proyecto corre y la función correspondiente se desactiva):

| Variable | Para qué sirve |
|---|---|
| `GOOGLE_MAPS_API_KEY` | Mapa interactivo de eventos, `/map/` (REQ-09 y REQ-10). Requiere habilitar *Maps JavaScript API*. |
| `ORS_API_KEY` | Distancia, tiempo y ruta de tránsito al evento (REQ-03), con OpenRouteService. |
| `TICKETMASTER_API_KEY` | Sincronización de eventos externos (REQ-13). |
| `ACCOMMODATION_ALLOWED_BOUNDS` | Frontera `sur,norte,oeste,este` para validar alojamientos (REQ-26). Por defecto: `6.10,6.40,-75.70,-75.45`. |
| `DJANGO_SECRET_KEY` y `DJANGO_DEBUG` | Configuración de Django para producción. |

- **Pruebas:** `python manage.py test`
- **Flujo de trabajo:** ramas por requisito (`feature/...`), Pull Requests hacia `main` y commits de cada integrante con mensajes descriptivos.

## 4. Video

**Enlace al video:** <!-- pegar aquí el enlace de YouTube o Vimeo -->

Duración: entre 4:00 y 5:00 minutos. Participan todos los integrantes.

| # | Parte | Duración |
|---|---|---|
| 1 | Pitch (un integrante): equipo, nombre del proyecto, problema, solución, dónde estamos y hacia dónde vamos | 1:00 |
| 2 | Explicación breve de los requisitos de esta entrega | 1:00 |
| 3 | Evidencia de cumplimiento de los requisitos planeados para esta iteración | 2:00 |
| 4 | Percepciones del Product Owner o de usuarios potenciales | 1:00 |

### Evaluación de UX

https://docs.google.com/spreadsheets/d/1TDkKvTTqSL3f4c8Gp99jQ1FBGy9xv1wI/edit?usp=sharing&ouid=100604229554280686394&rtpof=true&sd=true

## 5. Project Management

### 5.1. Backlog

El backlog del producto (26 requisitos con responsable, estado, criterio de aceptación e issue asociado) se gestiona en el tablero del proyecto en GitHub:

https://github.com/users/JANATAROTO/projects/2/views/1

### 5.2. Weekly Meetings

Reportes semanales de cada integrante: https://github.com/JANATAROTO/Doday-Project/wiki/Weeklies

Evidencia de las reuniones (incluida la reunión con el Product Owner): <!-- pegar aquí los enlaces o capturas -->
<img width="1257" height="288" alt="Captura de pantalla 2026-10-13 002428" src="https://github.com/user-attachments/assets/948bd8f9-cf40-42f4-8a59-0ab3ce95ff02" />

<img width="835" height="378" alt="Captura de pantalla 2026-10-13 002417" src="https://github.com/user-attachments/assets/e5273f5c-8fea-41d1-b79d-9f00a5d3695f" />

<img width="1258" height="811" alt="Captura de pantalla 2026-10-13 001848" src="https://github.com/user-attachments/assets/e0199ccb-20f5-4f51-be8c-1014b827549e" />

<img width="1013" height="351" alt="Captura de pantalla 2026-10-13 001023" src="https://github.com/user-attachments/assets/c8a381fa-c9cf-4a21-99a8-90852ed58a4d" />

<img width="963" height="113" alt="Captura de pantalla 2026-10-13 000945" src="https://github.com/user-attachments/assets/a1349853-839d-4d29-a42a-26c765003d9e" />


### 5.3. Retrospective

- **¿Qué debemos seguir haciendo (buenas prácticas)?**
  - <!-- completar -->
- **¿Qué debemos empezar a hacer (mejoras al proceso)?**
  - <!-- completar -->
- **¿Qué debemos dejar de hacer (problemas y cuellos de botella)?**
  - <!-- completar -->

## 6. Sprint Review

listado de los eventos con los filtros visibles:
<img width="848" height="770" alt="Captura de pantalla 2026-10-13 005544" src="https://github.com/user-attachments/assets/556b55a6-3399-4ae3-99ca-1e92e5f9714a" />

mapa con la tarjeta de marcador visible:
<img width="803" height="464" alt="Captura de pantalla 2026-10-13 005517" src="https://github.com/user-attachments/assets/506b484a-03c3-4d52-bec8-18992ca88b36" />

detalles de un evento con el mapa y su ruta:
<img width="720" height="832" alt="Captura de pantalla 2026-10-13 005608" src="https://github.com/user-attachments/assets/8e395cd4-4d1e-4968-a8a1-e6f76915067f" />

seccion my accomodation para la ubicacion del usuario:
<img width="788" height="245" alt="Captura de pantalla 2026-10-13 005622" src="https://github.com/user-attachments/assets/24040fd0-44dd-4cda-b213-06c401b07e40" />



Se realiza en clase: pitch de un integrante y demostración de los requisitos de mayor valor del sprint.

---

# 📌 Deliverable 4: PMV + Documentation

## 1. Validation of Product Vision and Course Requirements

### 1.1. Product Vision Board Validation

La validación compara cada elemento del [Product Vision Board](https://miro.com/app/board/uXjVH5kK3es=/) definido al inicio del proyecto con lo que entrega la versión final.

| Elemento | Definición inicial | Nivel de logro | Evidencia |
|---|---|---|---|
| **Vision** | Un servicio para turistas y viajeros en Medellín que les permita encontrar eventos culturales cerca de su alojamiento, con descubrimiento por ubicación, filtros por interés, acceso sin conexión e integración con el calendario. | **Alto (parcial en dos puntos)** | La app reúne los eventos de la ciudad, los filtra por ubicación del alojamiento, fechas, categoría y precio, y los muestra en un mapa. Se construyó como aplicación **web responsive** (no app nativa). El acceso sin conexión y la integración con el calendario no se implementaron (ver sección 6). |
| **Target group** | Turistas nacionales e internacionales, residentes y negocios que quieren promocionar sus eventos. | **Alto** | Turistas: interfaz en inglés y ruta desde el alojamiento (REQ-01, REQ-03, REQ-29). Residentes: interfaz en español detectada por el navegador (REQ-29). Negocios y gestores culturales: formulario "Proponer un evento" con moderación (REQ-24, REQ-25). |
| **Needs** | Problema: se pierde tiempo y experiencias por no conocer los eventos cercanos. Necesidad: una plataforma centralizada y geolocalizada. Beneficio: ahorro de tiempo, optimización de rutas y descubrimiento fácil. | **Alto** | Catálogo único con búsqueda y filtros (REQ-07, 08, 11, 14, 19, 20, 22), mapa interactivo (REQ-09, REQ-10), ruta y tiempo al evento (REQ-03), insignias "Hoy", "Esta semana" y "Gratis" (REQ-23). |
| **Product** | Diseño limpio y fácil de usar, información importante del evento, rutas, enlace a Google Maps, favoritos, compartir, cuentas con correo, panel para que los organizadores creen, editen y borren eventos, panel de moderación; además notificaciones, mapas sin conexión, sincronización con calendario, reservas, códigos QR y descuentos. | **Alto en Must / Should, bajo en Could / Won't** | Implementados: REQ-02, 03, 04, 05, 06, 12, 15, 16, 17, 18, 21, 24, 25, 28, 29. No implementados: notificaciones, mapas sin conexión, calendario, reservas, QR y descuentos (estos tres últimos eran *Won't*). |
| **Business Goals** | Búsqueda por coordenadas y fechas rápida y escalable; validar con usuarios reales; cumplir Scrum; poder registrarse al evento; integrar al menos una API externa; MVP funcional al final del semestre. | **Alto** | Filtros por radio y fechas (REQ-07, REQ-08). Tres APIs externas: OpenRouteService, Ticketmaster y Google Maps (REQ-01, 03, 09, 13). Cuatro sprints con backlog, weeklies y retrospectivas. Evaluación heurística de usabilidad (sección 3). El "registro al evento" se resolvió con el enlace a la boletería oficial (REQ-21), no con reservas propias. |

### 1.2. Data Analytics Requirement Validation

Doday incorpora analítica de datos con el **componente Analytics (REQ-30)**:

- **Qué registra:** cada vez que un visitante abre un evento, lo guarda en favoritos o sigue el enlace "Comprar boletas", el sistema guarda una interacción anónima (evento, tipo y fecha; sin usuario ni IP).
- **Qué no cuenta:** la navegación del personal, y las aperturas repetidas del mismo evento en la misma sesión.
- **Dónde se ve:** el personal consulta los resultados en el panel **Analítica** (`/analytics/`), con periodos de 7, 30 o 90 días.
- **Hallazgos:** el panel resume en texto el hallazgo principal de cada indicador.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Eventos con más interés | Vistas, favoritos y clics en boletas por evento (interés = vistas + 3 × favoritos + 5 × clics) | Qué eventos atraen más al público en el periodo | Qué eventos destacar y promocionar, y con qué organizadores buscar alianzas |
| Interés por categoría frente a la oferta | Interacciones por categoría y número de eventos publicados por categoría | Categorías con más demanda que oferta (interés por evento publicado) | Qué tipo de eventos buscar, sincronizar o aprobar en moderación |
| Actividad por día de la semana | Fecha y hora de cada interacción | Días de la semana con más actividad | Cuándo publicar y promocionar los eventos nuevos |
| Tasa de clic a boletas | Clics en boletas ÷ vistas de eventos | Qué tanto el detalle del evento lleva a la compra | Mejorar la información de los eventos con baja conversión |
| Oferta próxima por semana | Fechas de los eventos publicados en las próximas 8 semanas | Semanas con poca oferta | Sincronizar Ticketmaster o buscar eventos para esas semanas |
| Gratis frente a pagos | Campo `is_free` de los próximos eventos | Balance de la oferta para distintos presupuestos | Atraer público nuevo con más eventos gratuitos |

![Panel de analítica](./images/analytics-dashboard-sprint4.png)

*La captura usa datos simulados generados con `python manage.py generate_demo_interactions`, para mostrar el panel con actividad. En la aplicación desplegada los indicadores se calculan con la actividad real de los visitantes.*

### 1.3. Project Requirements

La especificación del Entregable 1 tenía 27 requisitos funcionales (REQ-01 a REQ-27). Durante el desarrollo se agregaron tres: REQ-28, REQ-29 y REQ-30. Los 30 quedaron implementados.

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| REQ-01 | The system MUST capture the user's accommodation address or geographic location on the interactive map. | Yes | 1 (geocodificación en el 3) | Sebastián Martínez |
| REQ-02 | The system MUST present detailed event information, including title, venue, schedule, price, full description, and organizer data. | Yes | 1 | Sebastián Martínez |
| REQ-03 | The system MUST calculate and display estimated transit distance and travel time from the accommodation to the selected event. | Yes | 1 | Juan Felipe Martínez |
| REQ-04 | The system COULD provide an administrative web interface to manually create custom local events. | Yes | 1 | Samuel Aguilar |
| REQ-05 | The system COULD allow authorized administrators to modify existing event details in the database. | Yes | 1 | Samuel Aguilar |
| REQ-06 | The system COULD allow authorized administrators to remove existing events from the system database. | Yes | 1 | Samuel Aguilar |
| REQ-07 | The system MUST filter events based on user-specified check-in and check-out stay dates. | Yes | 1 | Sebastián Martínez |
| REQ-08 | The system MUST filter events located within a user-defined distance radius in kilometers from the accommodation. | Yes | 3 | Sebastián Martínez |
| REQ-09 | The system MUST render an interactive web map displaying markers for all filtered events. | Yes | 3 | Samuel Aguilar |
| REQ-10 | The system MUST allow users to interact with map markers to view quick event summary pop-up cards. | Yes | 3 | Samuel Aguilar |
| REQ-11 | The system MUST filter events according to user-selected cultural and leisure categories. | Yes | 1 | Juan Felipe Martínez |
| REQ-12 | The system SHOULD allow users and cultural managers to register and create a personal account. | Yes | 1 | Juan Felipe Martínez |
| REQ-13 | The system MUST periodically fetch and ingest event data from external APIs (e.g., Ticketmaster, Eventbrite). | Yes (Ticketmaster) | 3 | Juan Felipe Martínez |
| REQ-14 | The system MUST display a list view of events sorted by physical proximity distance to the accommodation or start date. | Yes | 3 | Sebastián Martínez |
| REQ-15 | The system MUST provide a direct link to open event coordinates in external web mapping tools. | Yes | 2 | Juan Felipe Martínez |
| REQ-16 | The system SHOULD allow authenticated or guest users to bookmark events into a temporary favorites list. | Yes (usuarios con sesión) | 2 | Samuel Aguilar |
| REQ-17 | The system SHOULD provide a dedicated interface panel to view and manage saved favorite events. | Yes | 2 | Samuel Aguilar |
| REQ-18 | The system SHOULD enable users to copy direct web URLs of specific event detail pages to share externally. | Yes | 2 | Sebastián Martínez |
| REQ-19 | The system SHOULD allow users to search events using text keywords matched against titles and descriptions. | Yes | 2 | Sebastián Martínez |
| REQ-20 | The system SHOULD provide a single control action to clear all active search filters and restore default parameters. | Yes | 2 | Juan Felipe Martínez |
| REQ-21 | The system MUST display direct web links to official external ticketing platforms for purchasing admission. | Yes | 2 | Sebastián Martínez |
| REQ-22 | The system COULD allow filtering events to display exclusively free-entry activities. | Yes | 2 | Juan Felipe Martínez |
| REQ-23 | The system COULD display visual badge indicators for real-time status such as "Happening Today" or "Free Entry". | Yes | 3 | Sebastián Martínez |
| REQ-24 | The system COULD provide a public web form allowing local cultural managers to submit event proposals. | Yes | 4 | Samuel Aguilar |
| REQ-25 | The system COULD provide administrative workflows to approve or reject community-submitted events. | Yes | 4 | Samuel Aguilar |
| REQ-26 | The system SHOULD validate that input accommodation addresses fall within supported city service boundaries. | Yes | 3 | Juan Felipe Martínez |
| REQ-27 | The system COULD allow users to toggle UI layout modes between a split map/list view and a full-screen map view. | Yes | 3 | Juan Felipe Martínez |
| REQ-28 *(nuevo)* | The system SHOULD allow authenticated users to remove events from their temporary favorites list. | Yes | 2 | Samuel Aguilar |
| REQ-29 *(nuevo)* | The system COULD present the information of every page in a consistent, organized layout and allow users to switch the interface between English and Spanish. | Yes | 4 | Sebastián Martínez y Samuel Aguilar |
| REQ-30 *(nuevo)* | The system SHOULD record anonymous visitor interactions with events and provide staff with an analytics dashboard to decide which events to promote. | Yes | 4 | Samuel Aguilar |

### 1.4. Deployment Validation

La aplicación está desplegada en **AWS Academy** (instancia Amazon EC2).

- **URL de despliegue:** <!-- pegar aquí la URL o IP pública, por ejemplo http://xx.xx.xx.xx:8000 -->
- **Captura de la aplicación desplegada:**

<!-- pegar aquí la captura de la aplicación abierta desde la URL pública (arrastrar la imagen al editor de la wiki) -->

**Limitaciones del despliegue:**

- **Sesiones de AWS Academy:** el laboratorio se apaga al terminar cada sesión, así que la aplicación solo está disponible mientras el laboratorio esté encendido. La IP pública puede cambiar al reiniciarlo si no se usa una IP elástica.
- **Base de datos:** se usa SQLite dentro de la misma instancia. Es suficiente para el MVP, pero no para varios servidores ni para mucho tráfico.
- **Llaves de las APIs:** se configuran como variables de entorno en el servidor. La llave de Google Maps debe incluir la dirección pública del despliegue en sus restricciones de sitio web. Si no la incluye, el mapa muestra el aviso "El mapa no se pudo cargar".

## 2. System design

### 2.1. Deployment View

![Deployment Diagram (Sprint 4)](./images/deployment-diagram-sprint4.png)

**Cambios respecto al Entregable 3**

- **Servidor:** el servidor es una instancia EC2 de AWS Academy. La distribución de Linux y el servidor web se confirman con el equipo que hizo el despliegue.
- **Componente Analytics:** se agrega la app `analytics`, con la tabla `EventInteraction` en la misma base SQLite.
- **Internacionalización:** se agrega el catálogo `locale/es`, con `LocaleMiddleware`, el selector EN / ES y el formato de números colombiano.
- **Proveedores externos:** no cambian (OpenRouteService, Ticketmaster, Google Maps JavaScript API y Leaflet con teselas de Esri).

### 2.2. Implementation View

![Component Diagram (Sprint 4)](./images/component-diagram-sprint4.png)

**Cambios respecto al Entregable 3**

- **REQ-24 y REQ-25:** van en Events, con el formulario público "Proponer un evento" y la pantalla de moderación.
- **REQ-29:** también va en Events, porque ahí viven la plantilla base, los estilos y el catálogo de idiomas.
- **Componente Analytics:** es nuevo y ofrece REQ-30. Tiene dos dependencias nuevas: Events → Analytics, porque Events registra las vistas, los favoritos y los clics, y Analytics → Events, porque el panel lee los eventos y las categorías.
- **Solo eventos aprobados:** Search, Navigation y Analytics muestran únicamente eventos aprobados, mediante `Event.objects.published()`.

### 2.3. Data Model

![Data Model (Sprint 4)](./images/data-model-sprint4.png)

**Cambios respecto al Entregable 3**

- **`Event`:** se agregan `status` (pending / approved / rejected, por defecto approved), `submitter_name` y `submitter_email` (REQ-24, REQ-25).
- **`Category`:** se agregan `name_en` y `name_es` (REQ-29). Las categorías conocidas se llenan solas, incluidas las que ya existían, mediante la migración `0004`.
- **`EventInteraction` (REQ-30):** es una tabla nueva, con FK a `Event`, tipo de interacción y fecha. No guarda datos personales.

## 3. Usability analysis

Hicimos tres actividades de validación de usabilidad:

1. **Evaluación heurística con las 10 heurísticas de Nielsen** ([hoja de evaluación](https://docs.google.com/spreadsheets/d/1TDkKvTTqSL3f4c8Gp99jQ1FBGy9xv1wI/edit?usp=sharing&ouid=100604229554280686394&rtpof=true&sd=true)). La autoevaluación dio un promedio de **4,1 / 5**. La evaluación cruzada con el equipo Parqueando Ando dio **4,8 / 5**. Las notas más bajas fueron diseño estético (2), lenguaje del usuario (3) y visibilidad del estado del sistema (3).
2. **Retroalimentación de la profesora en el Sprint Review 3:** la interfaz mezclaba inglés y español.
3. **Pruebas internas en los computadores de cada integrante:** por ejemplo, el mapa no cargaba en el equipo de un compañero por una restricción de la llave de Google.

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|
| La interfaz mezclaba inglés y español (heurística "lenguaje del usuario": 3; señalado también por la profesora). | High | REQ-29: toda la interfaz en un solo idioma a la vez, con selector EN / ES y detección del idioma del navegador. Las insignias, los formularios, los mensajes y las categorías también se traducen. |
| Diseño estético básico: botones de tamaños distintos, colores sin criterio y formularios sin estilo (heurística "diseño estético": 2). | High | REQ-29: paleta de la marca, un solo tamaño de botón con una acción principal por pantalla, formularios en tarjetas, enlaces con el color de la marca y un estilo único para los avisos. |
| Precios difíciles de leer, por ejemplo "$85000.00" (heurística "consistencia y estándares"). | Medium | Precios en pesos sin decimales y con separador de miles: "$85,000" en inglés y "$85.000" en español. |
| Poca visibilidad del estado del sistema: casi solo texto, sin confirmaciones (heurística: 3). | Medium | Mensajes de confirmación (propuesta recibida, evento aprobado o rechazado), "¡Enlace copiado!", contador de propuestas pendientes, insignias de estado y avisos que explican por qué un filtro no aplica. |
| Cuando Google rechazaba la llave, el mapa quedaba como una caja gris sin explicación. | Medium | El mapa muestra un aviso claro con enlace al listado de eventos, y el detalle técnico queda en la consola del navegador. |
| Los errores de un formulario aparecían junto al campo equivocado, y se veía jerga interna ("REQ-09", "RF1", nombres de variables de entorno). | Medium | Cada error sale debajo de su propio campo y se quitaron los textos técnicos de la interfaz. |
| Eliminar un evento no ofrecía una salida clara (heurísticas "control y libertad" y "prevención de errores"). | Low | Página de confirmación con botón rojo de eliminar y botón Cancelar. Las acciones de moderación solo se ejecutan con un envío explícito. |

## 4. Repository

- **Repositorio:** https://github.com/JANATAROTO/Doday-Project
- **Commits por integrante** (en todas las ramas): Sebastián Martínez 20, Samuel Aguilar 18, Juan Felipe Martínez 8.
- **Mensajes de commit:** indican el requisito que desarrollan (por ejemplo "REQ-24/REQ-25: …", "REQ-30: …").
- **Flujo de trabajo:** cada requisito se desarrolla en una rama `feature/...` y entra a `main` mediante Pull Request.
- **README:** incluye las librerías, los comandos para instalarlas y los comandos para correr el programa:

```
git clone https://github.com/JANATAROTO/Doday-Project.git
cd Doday-Project
python -m venv venv
venv\Scripts\activate          # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt   # Django 6.0.* y requests 2.32.* (Python 3.12 o superior)
python manage.py migrate
python manage.py seed_events                                   # eventos de ejemplo
python manage.py sync_external_events --city "Medellín" --size 50   # opcional, requiere TICKETMASTER_API_KEY
python manage.py runserver
python manage.py test                                           # 126 pruebas
```

- **Variables de entorno opcionales:** `GOOGLE_MAPS_API_KEY`, `ORS_API_KEY`, `TICKETMASTER_API_KEY`, `ACCOMMODATION_ALLOWED_BOUNDS`, `DJANGO_SECRET_KEY` y `DJANGO_DEBUG`. La descripción de cada una está en el README.

## 5. Executive Project Infographic

![Infografía ejecutiva de Doday](./images/infographic-doday.png)

## 6. Limitations and Future Work

**Limitaciones técnicas**

- **SQLite en una sola instancia de AWS Academy:** es suficiente para el MVP, pero no escala a mucho tráfico y depende de que el laboratorio esté encendido.
- **APIs externas:** la ruta, la geocodificación y el mapa dependen de OpenRouteService y Google Maps, de sus cuotas gratuitas y de que las llaves estén bien configuradas.
- **Ruta en carro:** el cálculo de la ruta usa el perfil de carro de OpenRouteService, no transporte público.

**Limitaciones funcionales**

- **Favoritos en la sesión:** se guardan en la sesión del navegador, así que no se conservan entre dispositivos.
- **Contenido de los eventos:** los títulos y las descripciones no se traducen. Se muestran en el idioma en que se publicaron.
- **Proponentes sin aviso:** quien propone un evento no recibe una notificación cuando se aprueba o se rechaza.
- **Analítica sin exportación:** la analítica solo la ve el personal y no se puede exportar.

**Funcionalidades planeadas que no se completaron** (del Product Vision Board y del Entregable 1)

- **Sincronización con el calendario:** no se implementó.
- **Notificaciones de eventos próximos:** no se implementaron.
- **Mapas sin conexión:** no se implementaron.
- **Filtros por estado de ánimo o intereses:** no se implementaron.
- **Eventbrite:** solo se integró Ticketmaster.
- **Reservas, QR y descuentos:** las reservas, los códigos QR y los descuentos estaban marcados como *Won't*.

**Mejoras futuras**

- **Base de datos y despliegue:** PostgreSQL con PostGIS para búsquedas geográficas más rápidas, y un despliegue permanente con dominio y HTTPS.
- **Notificaciones:** por correo o push para eventos guardados y para avisar a quien propone un evento.
- **Recomendaciones:** recomendaciones personalizadas con los datos de la analítica, por ejemplo categorías con más interés.
- **Transporte público:** rutas en transporte público (metro y buses de Medellín).
- **App instalable:** aplicación instalable (PWA) con uso sin conexión.

## 7. Project Management

### 7.1. Backlog

El backlog del producto se gestiona en el tablero del proyecto en GitHub. Incluye los 30 requisitos con criterio de aceptación, estado, prioridad, sprint, responsable e issue asociado:

https://github.com/users/JANATAROTO/projects/2/views/1

Estado al cierre del Sprint 4: los 30 requisitos están en **Done**. Los issues de REQ-24 (#38), REQ-25 (#39) y REQ-30 (#43) se cerraron con los Pull Requests #42 y #44.

### 7.2. Weekly Meetings

Reportes semanales de cada integrante (qué hizo, qué va a hacer y qué obstáculos tiene): https://github.com/JANATAROTO/Doday-Project/wiki/Weeklies

Evidencia de las reuniones del Sprint 4, incluidas las reuniones con el Product Owner: <!-- pegar aquí los enlaces o capturas -->

### 7.3. Retrospective

<!-- Completar en equipo después del Sprint Review 4 (10/11). -->

- **¿Qué debemos seguir haciendo (buenas prácticas)?**
  - <!-- completar -->
- **¿Qué debemos empezar a hacer (mejoras al proceso)?**
  - <!-- completar -->
- **¿Qué debemos dejar de hacer (problemas y cuellos de botella)?**
  - <!-- completar -->

## 8. Sprint Review

Se realiza en clase el 10/11. Consiste en el pitch de un integrante (distinto a los de los reviews anteriores) y la demostración, por integrante, de los requisitos de mayor valor sobre la aplicación desplegada:

- **Propuestas de la comunidad y moderación (REQ-24, REQ-25):** una propuesta pasa de "pendiente" a publicada.

![Propuesta recibida](./images/proposal-received-sprint4.png)

![Moderación](./images/moderation-sprint4.png)

- **Panel de analítica (REQ-30):** ver la sección 1.2.
- **Interfaz bilingüe y estandarizada (REQ-29):** cambio de idioma en vivo con el selector EN / ES.
