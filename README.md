# ParkEase

ParkEase is a full-stack parking management system that models real-world parking workflows across users and administrators. It enables vehicle management, parking allocation, booking lifecycle handling, and administrative control within a unified platform.

## Overview

ParkEase is designed as an operational system rather than a simple CRUD application. It manages the complete lifecycle of parking from user registration and vehicle management to booking, cancellation, and administrative oversight—while maintaining consistent data relationships across users, vehicles, parking lots, and bookings.

## Key Features

* Multi-vehicle support per user with relational data modeling
* Parking spot booking, cancellation, and lifecycle tracking
* User profile and vehicle management
* Administrative control over users, parking lots, and bookings
* System-level analytics including booking statistics and revenue tracking
* Session-based authentication and protected routes
* Template-driven frontend with reusable UI components

## Tech Stack

**Backend:** Flask (Python)
**Database:** SQLite
**Frontend:** HTML, CSS, JavaScript
**Authentication:** Session-based login system

## System Architecture

The application separates responsibilities across core components:

* `app.py` – request handling and route definitions
* `functions.py` – business logic and database operations
* `database.py` – schema definition and initialization
* `templates/` – UI layer using Jinja templates
* `static/` – styling and frontend assets

```text
parking-system/
├── app.py
├── functions.py
├── database.py
├── migrate_vehicles.py
├── static/
└── templates/
```

## Core Functionality

### User

* Register and manage account
* Add and manage multiple vehicles
* Search parking availability
* Book, cancel, and manage parking spots
* View booking history and statistics

### Administrator

* Manage users and vehicles
* Create and maintain parking lots
* Monitor bookings and occupancy
* Access system-wide analytics and reports

## Data Model

The system uses a relational SQLite database with key entities:

* Users and Vehicles (one-to-many relationship)
* Parking Lots and Parking Spots (hierarchical structure)
* Bookings linking users, vehicles, and parking spots

A migration script (`migrate_vehicles.py`) demonstrates schema evolution from a single-vehicle model to a scalable multi-vehicle design.

## Design Approach

ParkEase is structured to separate request handling from business logic, ensuring maintainability as the system grows. The introduction of a dedicated vehicles table and migration script reflects an iterative approach to schema design, allowing the system to evolve from a simple model to a more scalable multi-entity structure.

The system emphasizes consistency in data relationships and state management, particularly in booking workflows where parking spots transition between available and occupied states.

## Getting Started

### 1. Install dependencies

```
pip install flask
```

### 2. Initialize database

```
python database.py
```

### 3. Run the application

```
python app.py
```

Access the application at:

```
http://localhost:5000
```

## What This Project Demonstrates

* Design of a relational system with evolving schema and real-world data relationships
* Implementation of booking lifecycle management and state transitions
* Separation of routing and business logic in a Flask application
* Practical handling of real-world workflows beyond basic CRUD
* Template-based UI design with reusable components
* System-level thinking including admin workflows and analytics

## Future Improvements

* Replace session-based authentication with token-based authentication
* Improve password security using adaptive hashing (bcrypt/Argon2)
* Add automated testing
* Introduce database migrations and versioning
* Enhance admin controls and role management

## License

This project is intended for academic and demonstration purposes.
