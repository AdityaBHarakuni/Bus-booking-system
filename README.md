 # Bus Booking System

## Project Overview

The **Bus Booking System** is a web-based application developed using Java, Spring Boot, and MySQL. It provides an easy and efficient platform for searching buses, checking seat availability, selecting seats, booking tickets, and managing passenger bookings.

The system simplifies the bus reservation process by providing route-based bus searching, seat selection, booking management, and report generation through a user-friendly interface.

## Key Features

- Search buses based on source, destination, and travel date.
- View available buses and routes.
- Display bus details, departure time, arrival time, and ticket fare.
- Check real-time seat availability within the application.
- Filter buses by AC / Non-AC and sleeper / seater.
- Sort buses based on departure time and ticket price.
- View the bus seat layout.
- Select preferred seats.
- Book bus tickets.
- View all booking details.
- Update existing bookings.
- Cancel bookings.
- Search bookings by passenger details.
- Generate booking reports.
- Filter bookings by route and travel date.
- Prevent duplicate seat bookings for the same bus and travel date.
- Validate passenger and booking details.
- Responsive and user-friendly interface.

## Technologies Used

### Frontend
- HTML
- CSS
- JavaScript
- Bootstrap 5

### Backend
- Java 17
- Spring Boot 3.2.5
- Spring MVC
- Spring Data JPA

### Database
- MySQL

### Development Tools
- Eclipse IDE
- Maven
- MySQL Workbench
- Git
- GitHub

## Database & Environment Setup

### Step 1: Install Requirements

Install the following software:

- JDK 17
- MySQL Server
- MySQL Workbench
- Eclipse IDE
- Git

### Step 2: Create Database

1. Open MySQL Workbench.
2. Connect to your MySQL server.
3. Open the `database/schema.sql` file from the project.
4. Execute the SQL script.
5. The database `bus_booking_db` and its required tables will be created.

### Step 3: Configure Database Connection

Open:

`src/main/resources/application.properties`

Configure your MySQL connection details.

Example:

```properties
spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/bus_booking_db}
spring.datasource.username=${DB_USER:root}
spring.datasource.password=${DB_PASS}
```

Set the following environment variables:

- `DB_URL` – MySQL database connection URL.
- `DB_USER` – MySQL username.
- `DB_PASS` – MySQL password.

**Important:** Never upload your actual database password or other sensitive credentials to GitHub.

## How to Run the Project

### Step 1: Clone Repository

Open Git Bash and execute:

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open Project

1. Open Eclipse IDE.
2. Select File → Import.
3. Choose Maven → Existing Maven Projects.
4. Select the downloaded project folder.
5. Click Finish.

### Step 3: Configure Database

1. Start MySQL Server.
2. Execute the database SQL script.
3. Configure the database username and password.
4. Make sure the database connection is working.

### Step 4: Run Application

1. Open `BusBookingApplication.java`.
2. Right-click the file.
3. Select Run As → Java Application.
4. Wait for the Spring Boot application to start.

### Step 5: Open Application

Open your web browser and visit:

`http://localhost:8080`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/v1/routes` | Get all available routes |
| GET | `/api/v1/buses/search` | Search available buses |
| GET | `/api/v1/buses/{busNumber}/seats` | View bus seat details |
| POST | `/api/v1/bus-bookings` | Create a new booking |
| POST | `/api/v1/bus-bookings/batch` | Create multiple bookings |
| GET | `/api/v1/bus-bookings` | Get all bookings |
| GET | `/api/v1/bus-bookings/{id}` | Get booking by ID |
| PUT | `/api/v1/bus-bookings/{id}` | Update booking details |
| DELETE | `/api/v1/bus-bookings/{id}` | Cancel a booking |
| GET | `/api/v1/bus-bookings/reports/route` | Filter bookings by route |
| GET | `/api/v1/bus-bookings/reports/date` | Filter bookings by date |
| GET | `/api/v1/bus-bookings/reports/passenger` | Filter bookings by passenger |

## Core Modules

1. **Bus Search Module:** Searches buses based on source, destination, and travel date.
2. **Route Management Module:** Manages available bus routes.
3. **Seat Selection Module:** Displays seat layouts and available seats.
4. **Booking Module:** Handles ticket booking and booking details.
5. **Booking Management Module:** Allows users to view, update, and cancel bookings.
6. **Report Module:** Generates booking reports based on different search criteria.
7. **Validation Module:** Checks booking information and prevents duplicate seat reservations.

## Validation Rules

- Source and destination must be different.
- Travel date must be today or a future date.
- Seat number must be between 1 and 50.
- The same seat cannot be booked twice on the same bus for the same travel date.
- The selected bus must operate on the chosen route.
- A bus that has already departed cannot be booked for the current day.
- Required booking details must be provided.
- Multiple-seat booking transactions are processed together.

## Application Screenshots

The following screenshots demonstrate the main functionalities of the Bus Booking System.

Create a folder named `screenshots` in your GitHub repository and add your application screenshots.

### 1. Home Page

![Home Page](screenshots/home-page.png)

### 2. Bus Search Page

![Bus Search](screenshots/bus-search.png)

### 3. Seat Selection Page

![Seat Selection](screenshots/seat-selection.png)

### 4. Ticket Booking Page

![Ticket Booking](screenshots/ticket-booking.png)

### 5. Booking Details Page

![Booking Details](screenshots/booking-details.png)

### 6. Booking Reports Page

![Booking Reports](screenshots/booking-reports.png)

*Replace these image paths with your actual screenshots. Do not leave placeholder images in the final submission.*

## Live Demo

**Application URL:** Not deployed yet.

If the application is deployed, add its public URL here.

## GitHub Repository

**Project Name:** Bus Booking System

**Repository Visibility:** Public

**Documentation:** README.md

## .gitignore

The project should include a `.gitignore` file to prevent unnecessary files from being uploaded.

Example:

```gitignore
target/
bin/
build/
*.class
*.jar
*.war
.settings/
.project
.classpath
.idea/
.vscode/
*.iml
.DS_Store
.env
application-local.properties
```

Do not commit database passwords, private credentials, or unnecessary generated files.
