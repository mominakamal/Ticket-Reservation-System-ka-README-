# Dynamic Ticket Reservation System

A high-performance desktop-based ticket booking application 
built in Java using optimized data structures.

## Overview

Manages seat reservations and cancellations for venues 
like cinemas, stadiums, and concerts with 500+ seats 
across VIP, Premium, and Economy categories.

## Data Structures Used

- AVL Tree — O(log n) category management
- HashMap — O(1) seat lookup
- Stack — Undo booking/cancellation history

## Features

- Book and cancel seats by category
- Undo last booking or cancellation
- Group booking support
- Auto-expiry for time-bound bookings (5 min)
- Role-based access (Admin/User)
- File persistence using CSV
- Real-time GUI response

## Performance

- Booking/lookup time: under 1ms average
- Expiry check across 500+ seats: under 10ms

## Dataset

- VIP: 50 seats (V101–V150)
- Premium: 100 seats (P101–P200)
- Economy: 350 seats (E101–E450)

## Technologies Used

- Java 17
- Java Swing (GUI)
- JUnit 4 (Testing)
- Maven
- CSV file storage

## How to Run

1. Open project in IntelliJ IDEA
2. Run Maven build:
mvn clean install
3. Run MainGUI.java

## Project Structure

ticket-system/
├── src/
│   ├── MainGUI.java
│   ├── model/
│   └── test/
├── ticket_dataset.csv
├── ticket_data_out.csv
└── pom.xml
