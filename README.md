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

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/gargipr04-svg/StayEase-Hotel-Booking-Portal.git
```

Navigate to the project directory:

```bash
cd StayEase-Hotel-Booking-Portal
```

### 2. Database Setup

1. Start MySQL Server.
2. Open MySQL Workbench.
3. Create the database:

```sql
CREATE DATABASE stayease_db;
```

4. Import the provided database SQL script from the `database` folder, if included.
5. Configure the database connection in the backend's `application.properties` file.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/stayease_db
spring.datasource.username=root
spring.datasource.password=${DB_PASSWORD}
```

Set the `DB_PASSWORD` environment variable to your local MySQL password. Do not commit database passwords or other secrets to GitHub.

### 3. Start the Backend

Open the backend folder in IntelliJ IDEA.

Run the main Spring Boot application class.

The backend server runs at:

```text
http://localhost:8080
```

### 4. Start the Frontend

Open a new terminal and navigate to the frontend directory:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the Angular development server:

```bash
ng serve --open
```

Open the local URL displayed in the terminal. By default:

```text
http://localhost:4200/
```

If port 4200 is already in use, Angular may select another available port.

**Note:** Both the Spring Boot backend and Angular frontend must be running for the complete application to work.

## REST API Endpoints

The backend provides the following REST API endpoints:

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/hotels` | Retrieve all hotels |
| GET | `/api/hotels/{hotelId}` | Retrieve hotel details |
| GET | `/api/hotels/search` | Search hotels |
| GET | `/api/hotels/locations` | Retrieve available locations |
| GET | `/api/hotels/{hotelId}/availability` | Check room availability |
| GET | `/api/hotels/{hotelId}/meal-packages` | Retrieve meal packages |
| POST | `/api/hotels/smart-match` | Find matching hotels |
| POST | `/api/bookings` | Create a booking |
| GET | `/api/bookings/{reference}?email={email}` | Retrieve booking details |
| PATCH | `/api/bookings/{reference}/cancel` | Cancel a booking |

## Booking Calculation

The total booking amount consists of room charges and meal charges.

**Room Charges**

Room charges are calculated using:

Room Price × Number of Rooms × Number of Nights

**Meal Charges**

Meal charges are calculated according to the selected meal package and the applicable guest age categories.

- Adults: 100% of the meal package price.
- Children aged 5–11: 50% of the meal package price.
- Children below 5: Free.

**Final Amount**

Total Amount = Room Charges + Meal Charges

## Validation and Error Handling

The application includes validations for:

- Required guest information.
- Valid email addresses.
- Check-in and check-out dates.
- Guest occupancy limits.
- Room availability.
- Valid booking information.
- Booking retrieval and cancellation requests.

Backend exception handling provides appropriate error responses for invalid requests and application errors.

## Testing

The application has been checked through development and API testing, including:

- Hotel listing and hotel details retrieval.
- Meal package retrieval.
- Room availability checks.
- Booking creation and price calculations.
- Guest occupancy validation.
- Booking reference generation.
- Room availability after booking.

Further end-to-end and automated testing can be performed to validate all application workflows.

## Future Enhancements

- User authentication and personalized accounts.
- Online payment gateway integration.
- Hotel reviews and ratings.
- Advanced filters and sorting.
- Admin dashboard for hotel and booking management.
- Email notifications for booking confirmations and cancellations.

## Author

**Gargi Pradeep Revandkar**

FY-MCA Project – StayEase Hotel Booking Portal

GitHub: https://github.com/gargipr04-svg

---

Thank you for exploring StayEase!