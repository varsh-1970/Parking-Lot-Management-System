# Parking Lot Management System

## Overview
The Parking Lot Management System is a console-based Java application that simulates the core operations of a real-world parking lot. It provides functionality for vehicle entry, parking spot allocation, ticket generation, exit processing, parking duration calculation, and payment handling. The project is designed to demonstrate object-oriented programming principles and basic system design using Core Java.

---

## Why This Project Is Useful
Parking management is a common real-world problem in offices, malls, hospitals, and public spaces. This project demonstrates how such a problem can be modeled in software using a modular and object-oriented approach.

The system helps in:
- Understanding how real-world entities can be converted into software components
- Applying object-oriented concepts to solve practical problems
- Building a complete end-to-end console application
- Creating a strong foundation for scalable systems such as parking management platforms

---

## Features Implemented
- Vehicle entry with automatic generation of:
  - Vehicle number
  - Vehicle color
  - Vehicle type
- Allocation and tracking of parking spots
- Parking ticket generation for each parked vehicle
- Vehicle exit handling with:
  - Parking duration calculation
  - Parking fee computation based on time
- Display of all currently parked vehicles
- Menu-driven console-based interaction

---

## Technical Design
The application follows a modular design where each responsibility is handled by a dedicated class:
- `Car` manages vehicle-related details
- `ParkingSpot` handles parking space allocation and availability
- `ParkingTicket` generates and stores ticket information
- `ScanTicket` validates tickets during exit
- `TotalTime` calculates the total parking duration
- `Payment` computes the parking fee
- `RandomInfo` generates sample vehicle data for testing
- `ParkingLot` acts as the main controller and entry point

This design improves readability, maintainability, and extensibility.

---

## Tech Stack
- Programming Language: Java
- Java Version: Java 8 or higher
- Programming Paradigm: Object-Oriented Programming (OOP)
- Data Structures: Java Collections (ArrayList)
- Input/Output: Console-based input using Scanner
- Build & Run: Standard Java compiler (javac)

---
