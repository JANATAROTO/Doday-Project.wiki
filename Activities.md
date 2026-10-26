# Activities

## 1 Working Team

| Name | GitHub Username | Role |
|---|---|---|
| Samuel Aguilar | @JANATAROTO |Scrum Master|
| Sebastian Martinez | @tinez2232 |Developer |
| Juan Felipe Martinez | @jfelipem2 |Developer |

## 2 Product Vision Board

![Product Vision Board]
<img width="1215" height="821" alt="image" src="https://github.com/user-attachments/assets/d5e96b1d-ee88-4ba5-a465-cd932bdb978d" />



## 3 Requirements Prioritisation (MoSCoW)

### Must Have

| Requirement ID | Characteristics | Priority |
|---|---|---|
| REQ-01 | Location Input | Must |
| REQ-02 | Information of Events | Must |
| REQ-03 | Routes to the Event | Must |
| REQ-07 | Date Range Filtering | Must |
| REQ-08 | Search Radius Selector | Must |
| REQ-09 | Interactive Map Visualization | Must |
| REQ-10 | Map Marker Interaction & Preview | Must |
| REQ-11 | Category Filtering | Must |
| REQ-13 | External API Synchronization | Must |
| REQ-14 | Event Proximity Sorting | Must |
| REQ-15 | External Navigation Link | Must |
| REQ-21 | External Ticketing Link | Must |

### Should Have

| Requirement ID | Characteristics | Priority |
|---|---|---|
| REQ-12 | Create an Account | Should |
| REQ-16 | Save Event Favorites | Should |
| REQ-17 | View Saved Favorites | Should |
| REQ-18 | Share Event Link | Should |
| REQ-19 | Keyword Event Search | Should |
| REQ-20 | Reset Search Filters | Should |
| REQ-26 | Geographical Boundary Validation | Should |

### Could Have

| Requirement ID | Characteristics | Priority |
|---|---|---|
| REQ-04 | Create Events | Could |
| REQ-05 | Edit Events | Could |
| REQ-06 | Delete Events | Could |
| REQ-22 | Free Admission Filter | Could |
| REQ-23 | Real-Time Event Badges | Could |
| REQ-24 | Community Event Submission | Could |
| REQ-25 | Admin Submission Moderation | Could |
| REQ-27 | Layout View Switcher | Could |
| REQ-29 | UI standardization | Could|
## 4 Requirements Specification (Using template)

### Must Have

| Requirement ID | Requirement | Priority |
|---|---|---|
| REQ-01 | The system MUST capture the user's accommodation address or geographic location on the interactive map. | Must |
| REQ-02 | The system MUST present detailed event information, including title, venue, schedule, price, full description, and organizer data. | Must |
| REQ-03 | The system MUST calculate and display estimated transit distance and travel time from the accommodation to the selected event. | Must |
| REQ-07 | The system MUST filter events based on user-specified check-in and check-out stay dates. | Must |
| REQ-08 | The system MUST filter events located within a user-defined distance radius in kilometers from the accommodation. | Must |
| REQ-09 | The system MUST render an interactive web map displaying markers for all filtered events. | Must |
| REQ-10 | The system MUST allow users to interact with map markers to view quick event summary pop-up cards. | Must |
| REQ-11 | The system MUST filter events according to user-selected cultural and leisure categories. | Must |
| REQ-13 | The system MUST periodically fetch and ingest event data from external APIs (e.g., Ticketmaster, Eventbrite). | Must |
| REQ-14 | The system MUST display a list view of events sorted by physical proximity distance to the accommodation or start date. | Must |
| REQ-15 | The system MUST provide a direct link to open event coordinates in external web mapping tools. | Must |
| REQ-21 | The system MUST display direct web links to official external ticketing platforms for purchasing admission. | Must |

### Should Have

| Requirement ID | Requirement | Priority |
|---|---|---|
| REQ-12 | The system SHOULD allow users and cultural managers to register and create a personal account. | Should |
| REQ-16 | The system SHOULD allow authenticated or guest users to bookmark events into a temporary favorites list. | Should |
| REQ-17 | The system SHOULD provide a dedicated interface panel to view and manage saved favorite events. | Should |
| REQ-18 | The system SHOULD enable users to copy direct web URLs of specific event detail pages to share externally. | Should |
| REQ-19 | The system SHOULD allow users to search events using text keywords matched against titles and descriptions. | Should |
| REQ-20 | The system SHOULD provide a single control action to clear all active search filters and restore default parameters. | Should |
| REQ-26 | The system SHOULD validate that input accommodation addresses fall within supported city service boundaries. | Should |

### Could Have

| Requirement ID | Requirement | Priority |
|---|---|---|
| REQ-04 | The system COULD provide an administrative web interface to manually create custom local events. | Could |
| REQ-05 | The system COULD allow authorized administrators to modify existing event details in the database. | Could |
| REQ-06 | The system COULD allow authorized administrators to remove existing events from the system database. | Could |
| REQ-22 | The system COULD allow filtering events to display exclusively free-entry activities. | Could |
| REQ-23 | The system COULD display visual badge indicators for real-time status such as "Happening Today" or "Free Entry". | Could |
| REQ-24 | The system COULD provide a public web form allowing local cultural managers to submit event proposals. | Could |
| REQ-25 | The system COULD provide administrative workflows to approve or reject community-submitted events. | Could |
| REQ-27 | The system COULD allow users to toggle UI layout modes between a split map/list view and a full-screen map view. | Could |
| REQ-29 | The system could allow users to view the information present in each tab in a more organized way. | Could|
# 🎙️ Pitch de Presentación - Doday

---

## 1. Presentación e Impacto

> **"¿Quién de los que está aquí se sabe al menos tres eventos culturales que estén pasando este viernes en Medellín?"**

La gran mayoría se queda en blanco. Y por eso creamos **Doday**, la página web que redefine la manera en que locales, residentes y viajeros descubren la cultura en la ciudad.

---

## 2. Problema, Oportunidad y Necesidad

Si un residente o un turista en Medellín quiere hacer algo diferente a las 6:00 p.m., el proceso es frustrante:

* Revisar decenas de cuentas de Instagram.
* Buscar en sitios web dispersos.
* Terminar cayendo en los mismos lugares de siempre.

Medellín tiene una oferta cultural increíble, pero está **fragmentada**. Quienes están en la ciudad no carecen de interés; carecen de tiempo y de un canal directo.

---

## 3. Solución y Valor Agregado

Para resolver esta fricción creamos **Doday**. A diferencia de las guías tradicionales o las tiqueteras masivas que solo promocionan eventos comerciales, Doday funciona como un **radar cultural personalizado** para tu día a día.

En lugar de abrumarte con miles de opciones para que las busques tú mismo, **Doday detecta lo que está sucediendo ahora mismo muy cerca de ti**. Así convertimos a Medellín en una cartelera viva, conectando también a los pequeños gestores culturales con la gente que tienen al lado.

---

## 4. Estado del Proyecto y Cierre

Actualmente nos encontramos en la **fase de desarrollo inicial de nuestro MVP** *(Producto Mínimo Viable)*, trabajando en la arquitectura del sistema y la integración de las primeras APIs de mapas y eventos.

Estamos afinando el motor que garantizará que nadie en Medellín vuelva a decir: **"¿qué hay pa' hacer?"**.

*¡Muchas gracias!*

## COMPONENT DIAGRAM 

<img width="1403" height="712" alt="UML-Doday" src="https://github.com/user-attachments/assets/54a2961c-e5d5-480b-a7dd-0db4a178ca88" />


## DATA DIAGRAM
<img width="1076" height="900" alt="{83226A2A-C43F-4F72-B6FA-71B3FECA3FC7}" src="https://github.com/user-attachments/assets/aa75b0b0-df79-43c8-b40e-6dc313873851" />

## Deployment

<img width="1489" height="699" alt="Diagrama Despliegue jpg" src="https://github.com/user-attachments/assets/44cc8e3e-55af-4e37-896f-f28979263154" />





