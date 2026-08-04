# :eyes: Deliverable 1: Project definition and software requeriments specification 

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