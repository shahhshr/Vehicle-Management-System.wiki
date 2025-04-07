# Vehicle Management Service

This project is a comprehensive desktop-based **Vehicle Management System** developed using **JavaFX (SceneBuilder)**, **Hibernate ORM**, and **MySQL**. It supports **CRUD operations** for managing customers, vehicles, appointments, services, mechanics, sales representatives, and payments.

---

## **Login**
- FXML-based UI created using SceneBuilder.
- Authenticates users before accessing the application.

---

## **Home**
- Main dashboard for navigating to different modules.
- Displays key insights *Uppcoming Appointments, QuickActions, Notification*

---

## **Customer Module**
- **Database**
  - Create a `Customer` table in SQL.
- **CRUD Operations**
  - Use stored procedures for Create, Read, Update, and Delete operations.
- **UI**
  - Design FXML UI using SceneBuilder.
- **Database Connection**
  - Connect via Hibernate.

---

## **Vehicle Module**
- **Database**
  - Create a `Vehicle` table in SQL.
- **CRUD Operations**
  - Use stored procedures for all operations.
- **Features**
  - Link vehicles to a selected customer.
- **UI**
  - Design with SceneBuilder.
- **Database Connection**
  - Integrate using Hibernate.

---

## **Appointment Module**
- **Database**
  - Create an `Appointment` table.
- **CRUD Operations**
  - Use stored procedures.
- **Features**
  - Select a customer to book an appointment.
- **UI**
  - Design FXML UI via SceneBuilder.
- **Database Connection**
  - Hibernate-based integration.

---

## **Service Module**
- **Database**
  - Create a `Service` table.
- **CRUD Operations**
  - Implement using procedures.
- **Features**
  - Book service for a specific customer.
  - Assign service to a particular appointment.
- **UI**
  - Create with SceneBuilder.
- **Database Connection**
  - Use Hibernate.

---

## **Mechanic Module**
- **Database**
  - Create a `Mechanic` table.
- **CRUD Operations**
  - Implement using procedures.
- **UI**
  - Develop using SceneBuilder.
- **Database Connection**
  - Hibernate-enabled.

---

## **Sales Representative Module**
- **Database**
  - Create a `SalesRepresentative` table.
- **CRUD Operations**
  - Use SQL procedures.
- **UI**
  - Design with SceneBuilder.
- **Database Connection**
  - Hibernate integration.

---

## **Payment Module**
- **Database**
  - *Create Payment Table*
- **Functionality**
  - Process and manage payments
    download process Invoice.
- **UI**
  - FXML with SceneBuilder.
- **Database Connection**
  - Hibernate-based.

---

## **View Reports**
- Generate reports based on:
  - Customer details
  - Appointments
  - Services
  - Payments
- Use JavaFX TableViews and download csv for display.
