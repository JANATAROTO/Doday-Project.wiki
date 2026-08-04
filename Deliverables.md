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
1. **[REQ-01] [Accommodation Location Input]:** The system MUST capture the user's accommodation address or geographical location on the interactive map.
2. **[REQ-02] [Date Range Selection]:** The system MUST filter events based on user-specified check-in and check-out stay dates.
3. **[REQ-04] [Search Radius Selector]:** The system MUST filter events located within a user-defined distance radius in kilometers from the accommodation.
4. **[REQ-05] [Interactive Map Visualization]:** The system MUST render an interactive web map displaying markers for all filtered events.
5. **[REQ-06] [Map Marker Interaction]:** The system MUST allow users to interact with map markers to view quick event summary pop-ups.
6. **[REQ-07] [Event Preview Card]:** The system MUST display a preview summary card (title, date, category, distance) when a map marker is selected.
7. **[REQ-08] [Event Proximity Sorting]:** The system MUST display a list view of events sorted by physical proximity distance to the accommodation or start date.
8. **[REQ-09] [Detailed Event View]:** The system MUST present complete event details, including venue, schedule, price, full description, and organizer info.
9. **[REQ-03] [Category Filtering]:** The system MUST filter events according to user-selected cultural and leisure categories.
10. **[REQ-13] [External API Synchronization]:** The system MUST periodically fetch and ingest event data from external APIs (e.g., Ticketmaster, Eventbrite).

---

### Complete List of 27 Functional Requirements (MoSCoW Framework)

#### 🔴 MUST HAVE (Essential Core Requirements for MVP)
* **[REQ-01] [Accommodation Location Input]:** The system MUST capture the user's accommodation address or geographical location on the interactive map.
* **[REQ-02] [Date Range Selection]:** The system MUST filter events based on user-specified check-in and check-out stay dates.
* **[REQ-03] [Category Filtering]:** The system MUST filter events according to user-selected cultural and leisure categories.
* **[REQ-04] [Search Radius Selector]:** The system MUST filter events located within a user-defined distance radius in kilometers from the accommodation.
* **[REQ-05] [Interactive Map Visualization]:** The system MUST render an interactive web map displaying markers for all filtered events.
* **[REQ-06] [Map Marker Interaction]:** The system MUST allow users to interact with map markers to view quick event summary pop-ups.
* **[REQ-07] [Event Preview Card]:** The system MUST display a preview summary card (title, date, category, distance) when a map marker is selected.
* **[REQ-08] [Event Proximity Sorting]:** The system MUST display a list view of events sorted by physical proximity distance to the accommodation or start date.
* **[REQ-09] [Detailed Event View]:** The system MUST present complete event details, including venue, schedule, price, full description, and organizer info.
* **[REQ-10] [External Navigation Link]:** The system MUST provide a direct link to open event coordinates in external web mapping tools.
* **[REQ-13] [External API Synchronization]:** The system MUST periodically fetch and ingest event data from external APIs (e.g., Ticketmaster, Eventbrite).
* **[REQ-21] [External Ticketing Link]:** The system MUST display direct web links to official external ticketing platforms for purchasing admission.

#### 🟡 SHOULD HAVE (Important Requirements for Complete User Experience)
* **[REQ-11] [Event Bookmarking]:** The system MUST allow users to save events into a temporary session-based favorites list.
* **[REQ-12] [Saved Favorites Section]:** The system MUST provide a dedicated interface panel to view and manage saved favorite events.
* **[REQ-15] [Event URL Sharing]:** The system MUST enable users to copy direct web URLs of specific event detail pages to the clipboard.
* **[REQ-16] [Keyword Event Search]:** The system MUST allow users to search events using text keywords matched against titles and descriptions.
* **[REQ-18] [Filter Reset Control]:** The system MUST provide a single control action to clear all applied search filters and restore default parameters.
* **[REQ-19] [Transit Distance & Duration Calculation]:** The system MUST calculate and display estimated transit distance and walking/driving duration from accommodation to event.
* **[REQ-25] [Geographical Boundary Validation]:** The system MUST validate that input accommodation addresses fall within supported city service boundaries.

#### 🟢 COULD HAVE (Desirable Features & Enhancements)
* **[REQ-14] [Administrative Event Creation]:** The system MUST provide an administrative web interface to manually create custom local events.
* **[REQ-17] [Free Admission Filter]:** The system MUST allow filtering events to display exclusively free-entry activities.
* **[REQ-20] [Administrative Event Management]:** The system MUST allow administrators to edit or delete existing events from the system database.
* **[REQ-22] [Real-Time Event Badges]:** The system MUST display visual badge indicators for real-time status such as "Happening Today" or "Free Entry".
* **[REQ-23] [Community Event Submission]:** The system MUST provide a public web form allowing local cultural managers to submit event proposals.
* **[REQ-24] [Admin Submission Moderation]:** The system MUST provide administrative workflows to approve or reject community-submitted events.
* **[REQ-27] [Layout View Switcher]:** The system MUST allow users to toggle UI layout modes between a split map/list view and a full-screen map view.

#### ⚪ WON'T HAVE (Out of Scope for Release 1.0)
* **[REQ-26] [Calendar File Export]:** The system MUST NOT require `.ics` calendar file exports in Release 1.0; this feature is deferred for future releases.