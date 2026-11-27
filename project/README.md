# Smart Hotel and Accommodation Management System

Course: Advanced Object-Oriented Programming (25CS2205E)  
Section: Section 2  
Author: M. Vignesh (2520030065)  

---

## Project Overview

The Smart Hotel and Accommodation Management System is a Java-based full-stack application designed to centralize and automate daily hotel operations into a single unified dashboard. Built using Java 17 and core Object-Oriented Programming (OOP) principles, the application unifies guest management, room inventory, reservation validation, dynamic pricing, payment processing, and housekeeping coordination.

By enforcing strict domain rules, design contracts, and automated exception handling in the backend, the system eliminates common operational issues such as double bookings, over-capacity reservations, invalid date ranges, and billing mistakes.

---

## Problem Statement and Solution

### Problem Statement
Manual hotel operations often rely on disconnected spreadsheets or paper registers. This fragmentation causes several recurring issues:
- Wrong or scattered guest records that are hard to find and update.
- Double room bookings caused by a lack of real-time availability checks.
- Pricing and payment calculation mistakes across different room categories.
- Delays in housekeeping due to unorganized task tracking.

### Solution
This system connects all hotel workflows into one cohesive platform:
- Single Source of Truth: Links guests, rooms, bookings, payments, and housekeeping tasks in one place.
- Pre-Confirmation Checks: Every booking request passes through automatic validation rules before confirmation.
- Extensible Design: Built with interfaces, inheritance, and polymorphism so new room types, pricing rules, or payment methods can be added easily without breaking existing code.

---

## Key Objectives

1. One Place for All: Provide hotel staff with a single dashboard to manage guests, rooms, reservations, payments, pricing, and housekeeping.
2. No Booking Clashes: Automatically verify room availability, guest capacity, and check-in/check-out dates to block overlapping or invalid bookings.
3. Payments and Pricing: Handle room categories, dynamic rate calculations, and multiple payment methods cleanly.
4. Organized Housekeeping: Schedule and track room cleaning tasks in strict First-In, First-Out (FIFO) order.
5. Reliable Software: Apply design contracts, custom exception handling, and JUnit 5 automated testing to ensure bug-free performance.

---

## System Architecture

The application separates the user interface from the backend business logic:

1. Hotel Staff interacts with the Web Frontend (built with HTML, CSS, and JavaScript).
2. The Web Frontend sends requests to the Java 17 Backend.
3. The Java Backend enforces business rules and OOP logic across five main domain classes:
   - Guest: Stores guest profiles and contact information.
   - Room: Tracks room numbers, categories, capacity, pricing, and availability status.
   - Booking: Links a guest to a room for valid check-in and check-out dates.
   - Payment: Manages billing totals and payment methods.
   - HousekeepingTask: Tracks room cleaning requests and task statuses.
4. Interfaces connect different payment and pricing options to the core booking logic.

---

## How a Booking is Checked

Whenever a booking request is submitted, the system runs a step-by-step check before saving:

1. Booking Request: Staff enters guest details, room selection, guest count, and dates.
2. Availability Check: Verifies whether the selected room is free for the requested dates.
3. Capacity Check: Verifies that the number of guests fits within the room's maximum capacity.
4. Date Validation: Verifies that check-in and check-out dates are valid and logical.
5. Confirmation or Error Handling:
   - If all checks pass, the booking is confirmed and saved.
   - If any check fails, exception handling blocks the invalid booking and displays a clear error message instead of saving bad data.

---

## OOP Concepts Used

- Classes and Objects: Models real-world entities including Guest, Room, Booking, Payment, and HousekeepingTask.
- Encapsulation: Protects internal fields using private access modifiers and controls how data is updated through validated methods.
- Inheritance and Polymorphism: Supports different room types, pricing strategies, and payment modes cleanly.
- Interfaces: Defines common operations across payment methods and hotel services.
- Exception Handling: Catches and reports invalid actions such as unavailable rooms, invalid dates, or guest counts exceeding room capacity.
- Collections (Map and Queue): Uses a Map to store and look up rooms quickly by room number, and a Queue to process housekeeping tasks in First-In, First-Out order.
- Contracts and Liskov Substitution Principle (LSP): Enforces method contracts and ensures subclasses behave reliably when substituted for parent types.
- JUnit 5 Testing: Automated test cases verify that booking rules, pricing calculations, and validations work accurately.

---

## Tools and Technologies

- Backend Language: Java 17
- Build and Dependency Management: Apache Maven
- Testing Framework: JUnit 5
- Frontend: HTML, CSS, JavaScript
- Development Environment: VS Code / Antigravity
- Version Control: Git and GitHub

---

## Installation and Setup Guide

### Prerequisites
- Java Development Kit (JDK) 17 or higher
- Apache Maven
- Git

### Steps to Run

1. Clone the repository:
   ```bash
   git clone [https://github.com/muppadivignesh-del/Y25_AOOP_Practical_Skill.git](https://github.com/muppadivignesh-del/Y25_AOOP_Practical_Skill.git)
   cd Y25_AOOP_Practical_Skill
