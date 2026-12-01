# StayEase – Hotel Booking Portal

A full-stack hotel booking web application that allows users to explore hotels, check room availability, compare stays, make reservations, retrieve booking details, and cancel bookings.

## Project Overview

StayEase is designed to simplify the hotel booking process by providing a user-friendly platform for discovering and booking accommodation across multiple destinations.

The application includes a hotel recommendation feature called **Smart Stay Match**, which helps users find suitable hotels based on their budget, preferred location, and required amenities.

## Key Features

### 1. Hotel Exploration
- Browse 80 hotels across 8 destinations.
- Explore hotels in Mumbai, Goa, Pune, Lonavala, Nashik, Jaipur, Udaipur, and Manali.
- View hotel descriptions, images, amenities, room prices, and other details.
- Search hotels based on location and travel dates.

### 2. Room Availability
- Check room availability for selected check-in and check-out dates.
- View available rooms before making a reservation.
- Availability is updated based on existing bookings and cancellations.

### 3. Hotel Booking
- Book one or multiple rooms.
- Enter guest details, including name and email.
- Specify the number of adults and children.
- Select available meal packages.
- View the booking cost before confirmation.
- Receive a unique booking reference.

### 4. Meal Packages and Pricing
- Choose from available meal packages.
- Adults aged 12 and above pay the full meal package price.
- Children aged 5–11 receive a 50% meal discount.
- Children below 5 receive meals free of charge.
- Meal charges are calculated separately from room charges.

### 5. My Bookings
- Retrieve booking details using the booking reference and email address.
- View reservation information.
- Cancel an existing booking.
- Cancelled bookings release the reserved room availability.

### 6. Smart Stay Match
An additional hotel recommendation feature that helps users discover suitable stays.

The recommendation system considers three factors:

| Factor | Weight |
|---|---:|
| Budget | 40% |
| Location | 30% |
| Amenities | 30% |

The system generates a match score and displays relevant recommendations with score breakdowns and matching reasons.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Angular 21, TypeScript, HTML, CSS |
| Backend | Java 21, Spring Boot |
| Database | MySQL 8 |
| ORM | Spring Data JPA / Hibernate |
| API | RESTful APIs |
| API Testing | Postman |
| Development IDE | IntelliJ IDEA, Visual Studio Code |
| Version Control | Git and GitHub |

## Project Structure

```text
StayEase/
│
├── backend/
│   └── src/
│       └── main/
│           ├── java/
│           │   └── com/stayease/backend/
│           │       ├── controller/
│           │       ├── service/
│           │       ├── repository/
│           │       ├── entity/
│           │       ├── dto/
│           │       └── config/
│           │
│           └── resources/
│               └── application.properties
│
├── frontend/
│   └── src/
│       └── app/
│           ├── pages/
│           ├── components/
│           └── services/
│
├── database/
│
├── README.md
└── DESIGN.md
```

*The structure above illustrates the main project organization.*

## System Requirements

- Java Development Kit (JDK) 21
- Node.js and npm
- Angular CLI 21
- MySQL Server 8
- IntelliJ IDEA or another Java IDE
- Visual Studio Code or another code editor
- Git


GitHub: https://github.com/gargipr04-svg/StayEase-Hotel-Booking-Portal.git 

---

Thank you for exploring StayEase!
