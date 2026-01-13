# Hotel & Restaurant Booking Management System

## Project Overview

The **Hotel & Restaurant Booking Management System** is a Spring Boot–based backend application designed to manage hotel room bookings, restaurant table reservations, food orders, and online payments in a centralized and secure manner.

The system handles the complete lifecycle of a booking—from availability checking and confirmation to payment processing and completion—while ensuring data consistency, security, and scalability. It follows a layered architecture with JWT-based authentication and webhook-driven payment verification.

## High-Level Functionality

* **User & Security Management**: JWT authentication, role-based access, secured APIs
* **Booking & Reservation Management**: Room bookings and table reservations with date/time availability checks and overlap prevention
* **Order Management (Restaurant)**: Food orders with items, quantity, pricing, and total calculation
* **Payment Management**: Razorpay integration, webhook-based payment confirmation, secure status updates
* **Document Handling**: Upload and fetch booking/order-related documents
* **Automation**: Cron jobs for automatic checkout and status updates
* **API Documentation**: Swagger/OpenAPI with secured access


## Features

*  **Authentication & Authorization**

  * JWT-based login and role-based access control
  * Secure APIs using Spring Security

*  **Customer Management**

  * Create, update, view customers
  * Fetch customer details along with related data

*  **Booking / Order Management**

  * Create bookings/orders with categories (e.g. ROOM, WEDDING, FOOD)
  * Date-based availability and overlap checks
  * Status flow: CREATED → CONFIRMED → COMPLETED 

* **Payment Integration (Razorpay)**

  * Create Razorpay orders / payment links
  * Store `razorpayOrderId` / `paymentLinkId` in database
  * Payment confirmation **only via Razorpay Webhooks**
  * Signature verification for secure payment updates
  * Payment status updates: PENDING → PAID / FAILED

* 📎 **Document Upload**

  * Upload and store files on disk
  * File metadata stored in database
  * Fetch entity details along with attachments

* **Scheduled Jobs (Cron)**

  * Automatic checkout or status updates based on date/time

*  **API Documentation**

  * Swagger / OpenAPI integration
  * Protected Swagger UI with username & password







