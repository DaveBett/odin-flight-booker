# Flight Booker

[![Language: Ruby](https://img.shields.io/badge/Language-Ruby-red.svg)](#tech-stack--tools)
[![Framework: Rails](https://img.shields.io/badge/Framework-Ruby%20on%20Rails-CC0000.svg)](#tech-stack--tools)
[![License: MIT](https://img.shields.io/badge/License-MIT-gray.svg)](LICENSE)

**Flight Booker** is a relational booking engine built to fulfill the Ruby on Rails curriculum requirements of [The Odin Project](https://www.theodinproject.com/).

The application models a realistic flight reservation flow: searching flights across airports, selecting itineraries, dynamically generating passenger fields within nested forms, and processing transactional bookings with email confirmations.

---

```text
# Booking Flow:
[Search: Origin / Destination / Date / Passengers]
  ↓ (Active Record Query Filters)
[Select Available Flight]
  ↓ (GET /bookings/new with params)
[Enter Passenger Details (Nested Form)]
  ↓ (POST /bookings - Transactional Creation)
[Booking Confirmation Page + Trigger Action Mailer]
```
---

 ## Technical Objectives
 * **Relational Schema Modeling:** Designed normalized relationships between Airport (origin/destination foreign keys), Flight, Booking, and Passenger.
 * **Advanced Query Filtering:** Built search queries that filter available departures using departure/arrival airport codes and specific date ranges.
 * **Nested Form Architecture:** Utilized accepts_nested_attributes_for to dynamically build and persist multiple Passenger records inside a single Booking form submission.
 * **Transactional Integrity:** Ensured flight reservations and related passenger assignments save atomically to avoid orphan database records.
 * **Asynchronous Notifications:** Configured Action Mailer workflows to dispatch booking confirmation summaries upon successful transaction commits.

## Tech Stack & Tools
* **Core:** Ruby (>= 3.x)
* **Framework:** Ruby on Rails (>= 7.x)
* **Database:** SQLite3 (development) / PostgreSQL-compatible schema
* **Templating:** ERB, HTML5, CSS
* **Workflow:** Git, Bundler, Action Mailer
    
## Architecture & Implementation Notes
* **Dual Foreign Key Association:** The Flight model links to the Airport table twice using custom foreign keys (departure_airport_id and arrival_airport_id), referencing the same underlying resource via distinct alias associations.
* **Parameterized Query Security:** Avoided raw SQL interpolation during search filtering by leveraging Active Record's parameterized query hashes to mitigate SQL injection risks.

Running Locally
### 1. Clone the repository
```bash
git clone [https://github.com/DaveBett/flight-booker.git](https://github.com/DaveBett/flight-booker.git)
cd flight-booker
```

### 2. Install dependencies
```bash
bundle install
```

### 3. Database setup and seed
```bash
rails db:create
rails db:migrate
rails db:seed
```
### 4. Start local development server
```bash
rails s
```

Built following the open-source curriculum at [The Odin Project](https://www.theodinproject.com/lessons/ruby-on-rails-flight-booker).
