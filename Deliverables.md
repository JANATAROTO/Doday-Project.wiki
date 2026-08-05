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
| REQ-01 |  Location Input | The system MUST capture the user's accommodation address or geographical location on the interactive map. |
| REQ-02 | Date Range Selection | The system MUST filter events based on user-specified check-in and check-out stay dates. |
| REQ-04 | Search Radius Selector | The system MUST filter events located within a user-defined distance radius in kilometers from the accommodation. |
| REQ-05 | Interactive Map Visualization | The system MUST render an interactive web map displaying markers for all filtered events. |
| REQ-06 | Map Marker Interaction | The system MUST allow users to interact with map markers to view quick event summary pop-ups. |
| REQ-07 | Event Preview Card | The system MUST display a preview summary card (title, date, category, distance) when a map marker is selected. |
| REQ-08 | Event Proximity Sorting | The system MUST display a list view of events sorted by physical proximity distance to the accommodation or start date. |
| REQ-09 | Detailed Event View | The system MUST present complete event details, including venue, schedule, price, full description, and organizer info. |
| REQ-03 | Category Filtering | The system MUST filter events according to user-selected cultural and leisure categories. |
| REQ-13 | External API Synchronization | The system MUST periodically fetch and ingest event data from external APIs (e.g., Ticketmaster, Eventbrite). |

---
### Complete List of 27 Functional Requirements (MoSCoW Framework)
### Must Have

| Requirement ID | Requirement | Priority |
|---|---|---|
| REQ-01 | The system must capture the user's accommodation location on the map. | Must |
| REQ-02 | The system must filter events by check-in and check-out dates. | Must |
| REQ-03 | The system must filter events by category. | Must |
| REQ-04 | The system must filter events within a user-defined radius. | Must |
| REQ-05 | The system must render an interactive map displaying event markers. | Must |
| REQ-06 | The system must enable marker interaction to show event summary pop-ups. | Must |
| REQ-07 | The system must display a preview card for the selected marker. | Must |
| REQ-08 | The system must sort the event list by proximity. | Must |
| REQ-09 | The system must present complete event details. | Must |
| REQ-10 | The system must provide a direct link to external navigation tools. | Must |
| REQ-13 | The system must sync event data from external APIs. | Must |
| REQ-21 | The system must display direct links to external ticketing platforms. | Must |

### Should Have

| Requirement ID | Requirement | Priority |
|---|---|---|
| REQ-11 | The system should save events to a session-based favorites list. | Should |
| REQ-12 | The system should provide a panel to manage saved favorite events. | Should |
| REQ-15 | The system should share event URLs via clipboard. | Should |
| REQ-16 | The system should search events by keyword. | Should |
| REQ-18 | The system should clear all applied search filters. | Should |
| REQ-19 | The system should calculate transit distance and duration to events. | Should |
| REQ-25 | The system should validate accommodation addresses within service boundaries. | Should |

### Could Have

| Requirement ID | Requirement | Priority |
|---|---|---|
| REQ-14 | The system could provide an admin interface to create events. | Could |
| REQ-17 | The system could filter free-admission events. | Could |
| REQ-20 | The system could manage existing events through edit or delete actions. | Could |
| REQ-22 | The system could display real-time status badges for events. | Could |
| REQ-23 | The system could provide a form for community event submissions. | Could |
| REQ-24 | The system could moderate community-submitted events. | Could |
| REQ-27 | The system could switch between split map/list and full-screen map views. | Could |

### Won't Have (this time)

| Requirement ID | Requirement | Priority |
|---|---|---|
| REQ-26 | The system won't support calendar file (.ics) exports in Release 1.0. | Won't |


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