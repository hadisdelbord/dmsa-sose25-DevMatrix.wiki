Welcome to the dmsa-sose25-DevMatrix wiki!

# Park and Charge Platform

## Summary

The *Park and Charge Platform* is a smart city mobility solution designed for electric vehicle (EV) users and private charging station owners. It allows owners to offer their stations for specific time slots and prices, while EV drivers can search, book, and pay for available stations. The system ensures real-time availability management and includes a statistical dashboard for usage insights.  
**Patterns and technologies used**: Microservice architecture, Domain-Driven Design (DDD), Spring Boot (Java), REST APIs, H2, Map integration (e.g., Leaflet).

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
- **Statistics**: Aggregated booking data for reporting.

#### Entity Highlights
- `User`: {userId, name, email, passwordHash, role}
- `ChargingStation`: {stationId, ownerId, location, status}
- `AvailabilitySlot`: {slotId, stationId, startTime, endTime, price, is_booked}
- `Booking`: {bookingId, stationId, userId, timeSlot, status}
- `Statistic`: {stat_id, station_id, total_booking, total_revenue, period_start, period_end}

## Architecture Design

### Microservice Design

We followed a **microservices architecture**, separating key domains:
- **User Service**: Manages user authentication and profiles.
- **Station Service**: Handles charging station data and availability.
- **Booking Service**: Manages search, booking, and cancellations.
- **Statistics Service**: Collects and presents usage data.
- **Map Service** (optional): Displays locations via a third-party API.

### Diagrams

- **Component Diagram**: Services communicate via REST APIs.
- **Class Diagram**: Detailed UML for domain entities.
- **Deployment Diagram**: Services run natively without Docker, using local Spring Boot configurations.

## Implementation

### Technologies

| Technology     | Purpose                                                                 |
|----------------|-------------------------------------------------------------------------|
| Java + Spring Boot | Core language and framework for microservice development           |
| H2 Database     | In-memory database for fast and lightweight development                |
| Vue.js         | Frontend framework for building reactive user interfaces                |
| REST APIs      | Communication between services                                          |
| Leaflet.js / Mapbox | Interactive map for station display                                |
| Spring Security| Authentication and role-based authorization                             |
| Maven          | Project build and dependency management                                 |

### Solution Architecture

- All services are implemented as **Spring Boot** applications.
- Services expose **REST APIs** for inter-service and frontend communication.
- **H2** is used per service (database-per-service pattern).
- - API Gateway (optional) routes requests to appropriate services.
- Interactive map connects to the Station Service to visualize available locations.


# ER Diagram of Park and Charge Platform

![Park and Charge ER Model](https://github.com/user-attachments/assets/26479304-ae02-4c5b-be35-c7cf2159b6a6)

