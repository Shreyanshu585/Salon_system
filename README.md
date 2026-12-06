# Salon & Spa Booking System

A full-stack salon and spa booking application built using Java Spring Boot Microservices and React.

Customers can explore salons, browse services, select available time slots and book appointments online. Salon owners can manage their salons, handle bookings, track earnings and communicate with customers through notifications.

## 🚀 Technologies Used

**Backend**
- Java 17
- Spring Boot 3
- Spring Data JPA
- Spring Cloud OpenFeign
- Spring Cloud Gateway
- Netflix Eureka
- Keycloak & JWT Authentication
- MySQL
- RabbitMQ

**Frontend**
- React 19
- Vite
- Tailwind CSS
- TanStack Query
- React Hook Form
- Zod

**Payment Integration**
- Razorpay
- Stripe

## ✨ Features

### Customer Features

- Register and log in securely.
- Browse and search available salons.
- View salon services, prices and reviews.
- Select services and available appointment slots.
- Prevent booking past or already occupied time slots.
- Pay online using Razorpay or Stripe.
- Track booking status.
- Receive notifications when the salon confirms or declines a booking.

### Salon Owner Features

- Create and manage salon profiles.
- Manage salon categories and services.
- Upload service and salon images.
- Receive notifications when customers complete payments.
- Confirm or decline customer bookings.
- View dashboard statistics, including bookings, earnings and cancellations.

## 🏗️ Microservices Architecture

The application uses Spring Cloud Gateway for API routing, Eureka for service discovery and Keycloak for authentication and authorization.

```text
                  React Frontend
                        |
                        v
                API Gateway (8090)
                        |
        +---------------+---------------+
        |               |               |
    User Service   Salon Service   Booking Service
        |               |               |
    Category       Service Offering  Payment Service
        |               |               |
        +---------------+---------------+
                        |
              Review & Notification
                        |
                   MySQL DBs

       Eureka Server (8070)
       Keycloak (8080)

 Payment Service
        |
     RabbitMQ
        |
   Booking Service
        |
 Notification Service
```

RabbitMQ enables asynchronous communication between payment, booking and notification services.

## 📦 Backend Microservices

| Service | Port | Database | Responsibility |
|---|---:|---|---|
| Eureka Service | 8070 | — | Service discovery |
| Gateway Service | 8090 | — | API routing and token validation |
| User Service | 8062 | userdb | User registration and profiles |
| Salon Service | 8065 | salondb | Salon management |
| Category Service | 8063 | categorydb | Salon categories |
| Service Offering | 8066 | servicesdb | Services, prices and duration |
| Booking Service | 8061 | bookingdb | Bookings and available slots |
| Payment Service | 8064 | paymentdb | Razorpay and Stripe payments |
| Review Service | 8068 | reviewdb | Customer reviews |
| Notification Service | 8067 | notificationdb | Customer and owner notifications |

Each microservice maintains its own MySQL database.

## 🔄 Booking Workflow

1. Customer selects a salon, services, appointment date and time.
2. Customer chooses a payment method and clicks Book.
3. Booking Service creates a pending booking.
4. Payment Service processes the payment through Razorpay or Stripe.
5. The backend verifies the payment status.
6. After successful payment, RabbitMQ sends an event to Booking Service and Notification Service.
7. The booking is marked as paid, and the salon owner receives a notification.
8. The salon owner confirms or declines the booking.
9. The customer receives a notification about the booking decision.

**Important:** Unpaid bookings hold their selected time slot for 15 minutes only.

## ⚙️ How to Run the Project

### Prerequisites

Install the following:

- Java 17
- Maven
- Node.js 20
- MySQL
- RabbitMQ
- Keycloak

### 1. Start Required Services

Start MySQL, RabbitMQ and Keycloak.

### 2. Configure Keycloak

In the `master` realm:

- Create a public client named `salon-booking-client`.
- Enable Direct Access Grants.
- Create the following client roles:
  - `CUSTOMER`
  - `SALON_OWNER`
  - `ADMIN`

### 3. Configure Payment Credentials

Set the following environment variables for Payment Service:

```env
RAZORPAY_API_KEY=your_razorpay_key
RAZORPAY_API_SECRET=your_razorpay_secret
STRIPE_API_KEY=your_stripe_key
```

Use test credentials for development.

### 4. Start Backend Services

Start services in the following order:

1. Eureka Service
2. User, Salon, Category, Service Offering, Booking, Payment, Review and Notification Services
3. Gateway Service

### 5. Start Frontend

Open a terminal inside the `salon-frontend` directory:

```bash
npm install
npm run dev
```

Open the application:

http://localhost:3000

Configure the API Gateway URL in the frontend `.env` file:

```env
VITE_API_GATEWAY=http://localhost:8090
```

### 6. Verify Eureka

Open the Eureka dashboard:

http://localhost:8070

Check that all backend services are registered successfully.

## 📁 Project Structure

```text
salon-system/
│
├── eureka-service/
├── gateway-service/
├── user-service/
├── salon-service/
├── category-service/
├── service-offering/
├── booking-service/
├── payment-service/
├── review/
├── notification/
│
└── salon-frontend/
    ├── src/
    │   ├── api/
    │   ├── pages/
    │   └── components/
    ├── public/
    └── package.json
```

## 📝 Important Notes

- Razorpay test accounts have a limit of 30 payment links.
- Stripe or another test account can be used when the limit is reached.
- Declining a booking does not automatically refund the payment yet.
- Never commit passwords, API keys or other sensitive credentials.
- Keep credentials in environment variables or local `.env` files.

## 👨‍💻 Author

**Shreyanshu Shendre**

- GitHub: [Shreyanshu585](https://github.com/Shreyanshu585)

---

*Built using Java Spring Boot Microservices and React to simplify salon appointment booking and management.*
