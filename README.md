<div align="center">

# Delivery Management System

Desktop application for shipments, payments and delivery tracking, with a separate workspace for each role

<img alt="C#" src="https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white"> <img alt="WinForms" src="https://img.shields.io/badge/Windows_Forms-0078D4?style=flat-square"> <img alt="SQL Server" src="https://img.shields.io/badge/SQL_Server-A91D22?style=flat-square"> <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-2EA44F?style=flat-square">

</div>

<div align="center">
<img src="https://github.com/user-attachments/assets/90780cf6-9310-45be-8dd7-cd2f306b3eec" alt="Login page" width="720">
</div>

## Overview

The system connects sellers, customers, carriers, employees and an administrator through one SQL Server database. A seller creates a shipment, an employee checks the payment and assigns a carrier, the carrier updates the delivery status, and the customer follows it.

## What each role can do

| Role | Create | View | Update | Delete |
|---|---|---|---|---|
| **Admin** | Employees, carriers, routes | All records | Payment, tracking, assignments | Employees, carriers, shipments |
| **Employee** | Shipments, carriers | All shipments | Payment, route, carrier assignment | Shipments |
| **Carrier** | | Assigned shipments | Tracking, own profile | |
| **Seller** | Shipments | Own shipments | Own profile | Own account |
| **Customer** | | Linked shipments | Own profile | Own account |

## Screens

<details open>
<summary><b>Seller and customer</b></summary>
<br>

<img src="https://github.com/user-attachments/assets/bcb63eba-a4a3-48e3-9bcb-90c0fbe4b4c7" alt="Client dashboard" width="720">

<img src="https://github.com/user-attachments/assets/991f52ad-8092-4d94-b8ef-c6f1e72fba9a" alt="Client shipments" width="720">

<img src="https://github.com/user-attachments/assets/8a64b593-2ffb-4036-ae65-5683a0b76cac" alt="Client tracking" width="720">

<img src="https://github.com/user-attachments/assets/5f633439-a871-46bd-93b2-3785bb099a5e" alt="Sign-up page" width="720">

</details>

<details>
<summary><b>Employee and payments</b></summary>
<br>

<img src="https://github.com/user-attachments/assets/02759bf6-4772-461d-9d72-dc3b51e515a9" alt="Employee dashboard" width="720">

<img src="https://github.com/user-attachments/assets/5432cc32-15c3-4dae-947b-bb70eaf97033" alt="Employee form" width="720">

<img src="https://github.com/user-attachments/assets/48a4bf5f-5e5a-4d94-aae7-ea1fb6307573" alt="Payment management" width="720">

</details>

<details>
<summary><b>Carrier</b></summary>
<br>

<img src="https://github.com/user-attachments/assets/2b0d9fef-6ffa-406e-b983-ddb30cdab321" alt="Carrier panel" width="720">

<img src="https://github.com/user-attachments/assets/f288dfe1-5c5d-4020-80e5-9108fa10f316" alt="Carrier shipments" width="720">

</details>

<details>
<summary><b>Admin and routes</b></summary>
<br>

<img src="https://github.com/user-attachments/assets/a23d8ea1-e803-4048-8c27-fb72d700c985" alt="Admin panel" width="720">

<img src="https://github.com/user-attachments/assets/ec6e2d54-14b2-4742-ab18-198c1d00b6b0" alt="Route management" width="720">

</details>

## Database

<div align="center">
<img src="https://github.com/user-attachments/assets/fb12cc6b-4c40-4cc4-b77b-a5f2207f3d06" alt="Entity relationship diagram" width="720">
</div>

| Table | Keys | Stores |
|---|---|---|
| **SignUp** | ClientID (PK) | Sellers and customers |
| **Login** | UserID (PK) | Admin, employee and carrier accounts |
| **Shipment** | ShipmentID (PK), ClientID, CarrierID, RouteID (FK) | Shipments |
| **Route** | RouteID (PK) | Pickup and destination |
| **Payment** | PaymentID (PK), ShipmentID (FK) | Payments |
| **Carrier** | CarrierID (PK), UserID (FK) | Carrier details |
| **Employee** | EmployeeID (PK), UserID (FK) | Employee details |

## Run it

1. Clone the repository and open `SMS_system_cSHARP-PROJECT/LOGIN.sln` in Visual Studio.
2. Restore `smsSystem.bak` in SQL Server ([video guide](https://www.youtube.com/watch?v=btePFK-5gpM)).
3. Set the connection string in `Dbhelper.cs`.
4. Run the project. The login form opens first.

The sample database has demo accounts for testing:

| Role | Email | Password |
|---|---|---|
| Admin | sumaiya@gmail.com | 1234 |
| Employee | siam@gmail.com | 1234@ |
| Carrier | david@gmail.com | 12345 |

For a client account, use the sign-up page.

This is a course project. Passwords are stored as plain text and queries are built from strings, so do not use it with real data.

## Team

Mohammad Ali Masud, Md. Mahabubur Rahaman Siam and Sumaiya Naeem Mohammed (Group 05), supervised by Mehedi Sayed.

CSC2210 Object Oriented Programming 2, American International University-Bangladesh (AIUB), Summer 2024-25. The [project report](./ProjectReport.pdf) has the full design and queries.

---

<div align="center">

<a href="https://github.com/siam1234-Brand">Md. Mahabubur Rahaman Siam</a> | <a href="https://www.linkedin.com/in/md-mahabubur-rahaman-siam-47a283380">LinkedIn</a>

</div>
