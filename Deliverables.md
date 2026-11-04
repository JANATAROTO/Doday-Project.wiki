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

This table compares each element of the [Product Vision Board](https://miro.com/app/board/uXjVH5kK3es=/) defined at the beginning of the project with what the final version delivers.

| Element | Initial Definition | Achievement Level | Evidence |
|---|---|---|---|
| **Vision** | A service for tourists and travelers in Medellín to find local cultural events near their accommodation, with location-based discovery, mood/interest filters, offline access and calendar integration. | **High (partial on two points)** | The app brings the city's events together and filters them by accommodation location, dates, category and price, and shows them on a map. It was built as a **responsive web application** (not a native mobile app). Offline access and calendar integration were not implemented (see section 6). |
| **Target group** | National and international tourists, residents, and businesses that want to promote their events. | **High** | Tourists: English interface and route from the accommodation (REQ-01, REQ-03, REQ-29). Residents: Spanish interface detected from the browser (REQ-29). Businesses and cultural managers: "Propose an event" form with moderation (REQ-24, REQ-25). |
| **Needs** | Problem: people lose time and experiences because they do not know about nearby events. Need: a centralized, geolocated platform. Benefit: time savings, route optimization and easy discovery. | **High** | A single catalog with search and filters (REQ-07, 08, 11, 14, 19, 20, 22), an interactive map (REQ-09, REQ-10), route and travel time to the event (REQ-03), and "Today", "This week" and "Free" badges (REQ-23). |
| **Product** | Clean and easy-to-use design, key event information, routes, Google Maps link, favorites, sharing, accounts with email, a panel for organizers to create, edit and delete events, a moderation panel; also notifications, offline maps, calendar sync, bookings, QR codes and discounts. | **High for Must / Should, low for Could / Won't** | Implemented: REQ-02, 03, 04, 05, 06, 12, 15, 16, 17, 18, 21, 24, 25, 28, 29. Not implemented: notifications, offline maps, calendar sync, bookings, QR codes and discounts (the last three were *Won't*). |
| **Business Goals** | Fast and scalable coordinate-based search and date filters; validate with real users; follow Scrum; be able to register for the event; integrate at least one external API; a working MVP by the end of the semester. | **High** | Radius and date filters (REQ-07, REQ-08). Three external APIs: OpenRouteService, Ticketmaster and Google Maps (REQ-01, 03, 09, 13). Four sprints with backlog, weekly reports and retrospectives. Heuristic usability evaluation (section 3). "Registering for the event" is covered by the link to the official ticket seller (REQ-21), not by our own bookings. |

### 1.2. Data Analytics Requirement Validation

Doday includes data analytics through the **Analytics component (REQ-30)**:

- **What is recorded:** every time a visitor opens an event, saves it to favorites or follows the "Buy tickets" link, the system stores an anonymous interaction (event, type and date; no user and no IP address).
- **What is not counted:** staff browsing, and repeated openings of the same event in the same session.
- **Where it is shown:** staff see the results on the **Analytics** dashboard (`/analytics/`), for the last 7, 30 or 90 days.
- **Insights:** the dashboard summarizes the main finding of each indicator in plain words.

| Analytics Feature | Data Used | Insight Generated | Decision Supported |
|---|---|---|---|
| Events with the most interest | Views, favorites and ticket clicks per event (interest = views + 3 × favorites + 5 × ticket clicks) | Which events attract the most people in the period | Which events to highlight and promote, and which organizers to partner with |
| Interest by category vs. supply | Interactions per category and number of published events per category | Categories with more demand than supply (interest per published event) | What kind of events to look for, sync or approve in moderation |
| Activity by day of the week | Date and time of each interaction | Days of the week with the most activity | When to publish and promote new events |
| Ticket click-through rate | Ticket clicks ÷ event views | How well the event detail leads to buying tickets | Improve the information of events with low conversion |
| Upcoming supply per week | Dates of the events published for the next 8 weeks | Weeks with few events | Sync Ticketmaster or look for events for those weeks |
| Free vs. paid | `is_free` field of the upcoming events | Balance of the offer for different budgets | Attract new audiences with more free events |

![Analytics dashboard](./images/analytics-dashboard-sprint4.png)

*The screenshot uses simulated data generated with `python manage.py generate_demo_interactions`, to show the dashboard with activity. On the deployed application the indicators are calculated from real visitor activity.*

### 1.3. Project Requirements

The Deliverable 1 specification had 27 functional requirements (REQ-01 to REQ-27). Three were added during development: REQ-28, REQ-29 and REQ-30. All 30 were implemented.

| Requirement Identifier | Requirement Description | Developed (Yes / No) | Sprint | Responsible Team Member |
|---|---|---|---|---|
| REQ-01 | The system MUST capture the user's accommodation address or geographic location on the interactive map. | Yes | 1 (geocoding in 3) | Sebastián Martínez |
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
| REQ-16 | The system SHOULD allow authenticated or guest users to bookmark events into a temporary favorites list. | Yes (logged-in users) | 2 | Samuel Aguilar |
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
| REQ-28 *(new)* | The system SHOULD allow authenticated users to remove events from their temporary favorites list. | Yes | 2 | Samuel Aguilar |
| REQ-29 *(new)* | The system COULD present the information of every page in a consistent, organized layout and allow users to switch the interface between English and Spanish. | Yes | 4 | Sebastián Martínez and Samuel Aguilar |
| REQ-30 *(new)* | The system SHOULD record anonymous visitor interactions with events and provide staff with an analytics dashboard to decide which events to promote. | Yes | 4 | Samuel Aguilar |

### 1.4. Deployment Validation

The application is deployed on **AWS Academy** (Amazon EC2 instance).

- **Deployment URL:** http://54.90.186.87:8000
- **Version deployed:** the final version of `main`. The server answers with the English / Spanish switcher, the "Propose an event" page (`/submit/`), and the Analytics (`/analytics/`) and Moderation (`/moderation/`) pages, which ask staff to log in.
- **Server:** Django development server (`runserver`, `WSGIServer/0.2`) on Python 3.12.14, listening on port 8000.
- **Screenshot of the deployed application** (page served by http://54.90.186.87:8000 on November 4, 2026):

![Deployed application](./images/deployed-app-sprint4.png)

**Deployment limitations:**

- **AWS Academy sessions:** the lab shuts down at the end of each session, so the application is only available while the lab is running. The public IP may change when the lab restarts unless an Elastic IP is used.
- **Database:** SQLite runs on the same instance. It is enough for the MVP, but not for several servers or heavy traffic.
- **Development server over HTTP:** the app runs with Django's `runserver` on port 8000 and without HTTPS. It is enough for the course demo; a production deployment would use Gunicorn behind Nginx with a TLS certificate.
- **Allowed hosts:** the public IP must be listed in `DJANGO_ALLOWED_HOSTS` (environment variable or `api_key.env`); if the IP changes, it has to be updated there.
- **API keys:** they are set as environment variables on the server. The Google Maps key must include the deployment's public address in its website restrictions; otherwise the map shows the "The map could not be loaded" notice.

## 2. System design

### 2.1. Deployment View

![Deployment Diagram (Sprint 4)](./images/deployment-diagram-sprint4.png)

**Changes from Deliverable 3**

- **Server:** the server is an AWS Academy EC2 instance (54.90.186.87) running Django's development server on port 8000 with Python 3.12.14. The allowed hosts are now configured with `DJANGO_ALLOWED_HOSTS`.
- **Analytics component:** the `analytics` app is added, with the `EventInteraction` table in the same SQLite database.
- **Internationalization:** the `locale/es` catalog is added, with `LocaleMiddleware`, the EN / ES switcher and Colombian number formatting.
- **External providers:** unchanged (OpenRouteService, Ticketmaster, Google Maps JavaScript API, and Leaflet with Esri tiles).

### 2.2. Implementation View

![Component Diagram (Sprint 4)](./images/component-diagram-sprint4.png)

**Changes from Deliverable 3**

- **Dependencies between requirements:** the dashed arrows now go directly from each requirement to the requirement it depends on (for example, REQ-08 and REQ-14 depend on REQ-01, and REQ-30 depends on REQ-02, REQ-16 and REQ-21).
- **REQ-24 and REQ-25:** belong to Events, with the public "Propose an event" form and the moderation screen.
- **REQ-29:** also belongs to Events, because the base template, the styles and the translation catalog live there.
- **Analytics component:** new; it provides REQ-30.
- **Only approved events:** Search, Navigation and Analytics only show approved events, through `Event.objects.published()`.

### 2.3. Data Model

![Data Model (Sprint 4)](./images/data-model-sprint4.png)

**Changes from Deliverable 3**

- **`Event`:** adds `status` (pending / approved / rejected, approved by default), `submitter_name` and `submitter_email` (REQ-24, REQ-25).
- **`Category`:** adds `name_en` and `name_es` (REQ-29). Known categories are filled in automatically, including the existing ones, through migration `0004`.
- **`EventInteraction` (REQ-30):** a new table, with a foreign key to `Event`, the interaction type and the date. It stores no personal data.

## 3. Usability analysis

We carried out three usability validation activities:

1. **Heuristic evaluation with Nielsen's 10 heuristics** ([evaluation sheet](https://docs.google.com/spreadsheets/d/1TDkKvTTqSL3f4c8Gp99jQ1FBGy9xv1wI/edit?usp=sharing&ouid=100604229554280686394&rtpof=true&sd=true)). The self-evaluation averaged **4.1 / 5**. The cross-evaluation with team Parqueando Ando averaged **4.8 / 5**. The lowest scores were aesthetic design (2), user language (3) and visibility of system status (3).
2. **Feedback from the professor at Sprint Review 3:** the interface mixed English and Spanish.
3. **Internal testing on each team member's computer:** for example, the map did not load on a teammate's computer because of a restriction on the Google key.

| Usability Issue | Severity (High / Medium / Low) | Improvement implemented |
|---|---|---|
| The interface mixed English and Spanish ("user language" heuristic: 3; also pointed out by the professor). | High | REQ-29: the whole interface uses one language at a time, with an EN / ES switcher and browser language detection. Badges, forms, messages and categories are translated too. |
| Basic aesthetic design: buttons of different sizes, inconsistent colors and unstyled forms ("aesthetic design" heuristic: 2). | High | REQ-29: brand color palette, one button size with a single primary action per screen, forms in cards, links in the brand color and a single style for notices. |
| Prices were hard to read, e.g. "$85000.00" ("consistency and standards" heuristic). | Medium | Prices in Colombian pesos without decimals and with a thousands separator: "$85,000" in English and "$85.000" in Spanish. |
| Low visibility of system status: mostly plain text, no confirmations (heuristic: 3). | Medium | Confirmation messages (proposal received, event approved or rejected), "Link copied!", a counter of pending proposals, status badges, and notices explaining why a filter does not apply. |
| When Google rejected the key, the map showed a grey box with no explanation. | Medium | The map shows a clear notice with a link to the event list, and the technical details go to the browser console. |
| Form errors appeared next to the wrong field, and internal jargon was visible ("REQ-09", "RF1", environment variable names). | Medium | Each error appears under its own field, and technical text was removed from the interface. |
| Deleting an event did not offer a clear way out ("user control and freedom" and "error prevention" heuristics). | Low | A confirmation page with a red delete button and a Cancel button. Moderation actions only run after an explicit submit. |

## 4. Repository

- **Repository:** https://github.com/JANATAROTO/Doday-Project
- **Commits per team member** (across all branches): Sebastián Martínez 20, Samuel Aguilar 18, Juan Felipe Martínez 8.
- **Commit messages:** they state the requirement being developed (for example "REQ-24/REQ-25: …", "REQ-30: …").
- **Workflow:** each requirement is developed on a `feature/...` branch and merged into `main` through a Pull Request.
- **README:** it lists the libraries, the commands to install them and the commands to run the program:

```
git clone https://github.com/JANATAROTO/Doday-Project.git
cd Doday-Project
python -m venv venv
venv\Scripts\activate          # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt   # Django 6.0.* and requests 2.32.* (Python 3.12 or later)
python manage.py migrate
python manage.py seed_events                                   # sample events
python manage.py sync_external_events --city "Medellín" --size 50   # optional, needs TICKETMASTER_API_KEY
python manage.py runserver
python manage.py test                                           # 126 tests
```

- **Optional environment variables:** `GOOGLE_MAPS_API_KEY`, `ORS_API_KEY`, `TICKETMASTER_API_KEY`, `ACCOMMODATION_ALLOWED_BOUNDS`, `DJANGO_SECRET_KEY` and `DJANGO_DEBUG`. Each one is described in the README.

## 5. Executive Project Infographic

![Doday executive infographic](./images/infographic-doday.png)

## 6. Limitations and Future Work

**Technical limitations**

- **SQLite on a single AWS Academy instance:** enough for the MVP, but it does not scale to heavy traffic and depends on the lab being running.
- **External APIs:** the route, geocoding and map depend on OpenRouteService and Google Maps, on their free quotas, and on the keys being configured correctly.
- **Driving routes:** the route uses OpenRouteService's driving profile, not public transport.

**Functional limitations**

- **Favorites in the session:** they are stored in the browser session, so they are not kept across devices.
- **Event content:** titles and descriptions are not translated; they are shown in the language they were published in.
- **No notice for proposers:** whoever proposes an event is not notified when it is approved or rejected.
- **Analytics without export:** only staff can see the analytics, and it cannot be exported.

**Planned features that were not completed** (from the Product Vision Board and Deliverable 1)

- **Calendar sync:** not implemented.
- **Notifications about upcoming events:** not implemented.
- **Offline maps:** not implemented.
- **Mood or interest filters:** not implemented.
- **Eventbrite:** only Ticketmaster was integrated.
- **Bookings, QR codes and discounts:** these were marked as *Won't*.

**Future enhancements**

- **Database and deployment:** PostgreSQL with PostGIS for faster geographic searches, and a permanent deployment with a domain and HTTPS.
- **Notifications:** email or push notifications for saved events and to notify proposers.
- **Recommendations:** personalized recommendations based on the analytics data, such as the categories with the most interest.
- **Public transport:** routes by public transport (Medellín's metro and buses).
- **Installable app:** an installable application (PWA) with offline use.

## 7. Project Management

### 7.1. Backlog

The product backlog is managed on the project's GitHub board. It includes the 30 requirements with acceptance criteria, status, priority, sprint, responsible member and linked issue:

https://github.com/users/JANATAROTO/projects/2/views/1

Status at the end of Sprint 4: all 30 requirements are **Done**. The issues for REQ-24 (#38), REQ-25 (#39) and REQ-30 (#43) were closed by Pull Requests #42 and #44.

### 7.2. Weekly Meetings

Weekly reports from each team member (what they did, what they will do and what obstacles they have): https://github.com/JANATAROTO/Doday-Project/wiki/Weeklies

Evidence of the Sprint 4 meetings, including the meetings with the Product Owner: <!-- paste the links or screenshots here -->

### 7.3. Retrospective

<!-- To be completed by the team after Sprint Review 4 (Nov 10). -->

- **What should we continue to do (best practices)?**
  - <!-- complete -->
- **What should we start doing (process improvements)?**
  - <!-- complete -->
- **What should we stop doing (process problems and bottlenecks)?**
  - <!-- complete -->

## 8. Sprint Review

It takes place in class on November 10. It consists of a pitch by one team member (different from previous reviews) and a demo, by team member, of the most valuable requirements on the deployed application:

- **Community proposals and moderation (REQ-24, REQ-25):** a proposal goes from "pending" to published.

![Proposal received](./images/proposal-received-sprint4.png)

![Moderation](./images/moderation-sprint4.png)

- **Analytics dashboard (REQ-30):** see section 1.2.
- **Organized, bilingual interface (REQ-29):** live language change with the EN / ES switcher.
