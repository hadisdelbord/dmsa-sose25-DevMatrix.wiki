Welcome to the dmsa-sose25-DevMatrix wiki!

# Park and Charge Platform

## Summary

The *Park and Charge Platform* is a smart city mobility solution designed for electric vehicle (EV) users and private charging station owners. It allows owners to offer their stations for specific time slots and prices, while EV drivers can search, book, and pay for available stations. The system ensures real-time availability management and includes a statistical dashboard for usage insights.  

**Patterns and technologies used**: Microservice architecture, Domain-Driven Design (DDD), Spring Boot (Java), REST APIs, H2 Database, Vue.js frontend, JWT authentication, Map integration (e.g., Leaflet).


## Functionality

### Functional Requirements

Implemented core functions based on scenario specifications:
- **User Management**: Registration, login, and role-based access.
- **Charging Station Management**: CRUD operations for stations by owners.
- **Availability Offering**: Define time intervals and pricing for each station.
- **Search and Booking**: EV users can search for available stations and book them.
- **Booking Exclusivity**: Once booked, a station becomes unavailable for others in the selected interval.
- **Usage Statistics**: Owners can view how often stations were booked and at what price.
- **Map Integration**: Free stations displayed visually on an interactive map.
- **Cancellation**: Owners can cancel ongoing bookings.

### Description of the Domain Concepts (Domain Model)

#### Domain Model Overview

We used **Domain-Driven Design (DDD)** principles to structure the platform into bounded contexts:
- **User**: Represents system users (EV driver or charging station owner).
- **ChargingStation**: A physical station that can be registered and made available.
- **AvailabilitySlot**: Represents offered time intervals with pricing.
- **Booking**: Represents a confirmed booking, linked to a user and a charging station.
- **Payment**: Represents the payment system for booking a charging station.
- **Statistics**: Aggregated booking data for reporting.

#### Entity Highlights
- `User`: {user_id, name, email, passwordHash, role}
- `ChargingStation`: {station_id, user_id, address_id, activity_status, power_output, name}
- `Offer_Slot`: {offer_id, station_id, time_slot, slot_date, slot_duration, price_per_slot, is_available}
- `Booking`: {booking_id, user_id, offer_id, booking_status}
- `Payment`: {payment_id, booking_id, payment_amount, payment_date, payment_method}
- `Address`: {address_id, street, city, postal_code, latitude, longitude}
## Architecture Design

### Microservice Design

We followed a **microservices architecture**, separating key domains:
- **User Service**: Manages user authentication and profiles.
- **Station Service**: Handles charging station data and availability.
- **Booking Service**: Manages search, booking, and cancellations.
- **Statistics Service**: Collects and presents usage data.
- **Payment Service**: Stores the payment data.
- **Map Service** : Displays locations via a third-party API.

### Diagrams

- **Entity Relationship Diagram**:



![Park and Charge ER](https://github.com/user-attachments/assets/28cae65a-58c6-48e3-9b9d-b5b08d406a90)

- **Bounded Context & Context Map**:

![Park   Charge - context map (1)](https://github.com/user-attachments/assets/e8a11f91-4018-4703-911d-0a59e31f349c)
Station management will get data from MapService, so, stationmanagementService will have ACL Layer and MapService has OHS .

- **Tactical Design: UML model of each bounded context**:


![Setara tactical design](https://github.com/user-attachments/assets/400af7ba-6abc-4902-b404-80235ae8aa64)
![user_management_tactical_design](https://github.com/user-attachments/assets/3c4985ef-448b-4cca-90f8-aed76f80182f)
<img width="544" alt="Hadis Tactical design" src="https://github.com/user-attachments/assets/f01ab247-baaf-4742-84a2-ada3f422539a" />
<img width="460" alt="Hafiz Tactical design" src="https://github.com/user-attachments/assets/f5398d93-a2cf-44e9-893a-f4bcf3fa7fda" />
<img width="910" alt="BoundedContex_Statistics" src="https://github.com/user-attachments/assets/e2b14504-202e-47cb-a06f-55c11f52194c" />
![Payment Tactical Design](https://github.com/user-attachments/assets/3922ed70-6886-4cc1-84a0-c14cbea12a62)


- **Tactical Design: Domain Storytelling**:

<img width="626" alt="station owner story" src="https://github.com/user-attachments/assets/25de89ee-f311-477f-a5c7-e9d4d4e9baf4" />

<img width="567" alt="driver story" src="https://github.com/user-attachments/assets/75df6f6b-dcfe-4e08-b0a5-42e7690e261a" />


<img width="596" alt="booking cancellation story" src="https://github.com/user-attachments/assets/25eb71d2-2d48-4794-94b1-be5b8effceb3" />






## Implementation

### Responsibilities

- Station Management Microervice: Nafiseh askari (7219308)
- Booking Microservice: Hafizullah Rezaie (7221772)
- User Management Microservice: Vida Bahrami (7221533)
- Map Microservice: Hadis Delbord (7222043)
- Statistics Microservice: Amir Hossein Pakdel (7221789)
- Payment Microservice: Samaneh Mashhadi (7223094)

### Technologies

| Technology           | Purpose                                                                                     |
|---------------------|---------------------------------------------------------------------------------------------|
| Java 21 + Spring Boot| Core language and framework for microservice development                                   |
| H2 Database          | In-memory database for fast and lightweight development                                    |
| Vue.js               | Frontend framework for building reactive user interfaces                                   |
| REST APIs            | Communication between microservices and frontend                                          |
| Leaflet.js / Mapbox  | Interactive map for displaying charging stations                                          |
| Spring Security      | Authentication and role-based authorization, including JWT support                         |
| Maven                | Project build and dependency management                                                   |
| Config Server        | Centralized configuration management                                                      |
| Eureka Server        | Service discovery for microservices                                                       |

### Solution Architecture

- All services are implemented as **Spring Boot** applications.
- Services expose **REST APIs** for inter-service and frontend communication.
- Each service uses an independent **H2** database (database-per-service pattern).
- **Config Server** manages centralized configuration for all microservices.
- **Eureka Server** provides service discovery and registration.
- **API Gateway** routes external requests to the appropriate microservices.
- Interactive map on frontend connects to the Station Service to visualize available charging station locations in real-time.
