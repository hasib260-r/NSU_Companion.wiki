# Software Requirements Specification (SRS)

## NSU Companion
### Smart Cafeteria & Pre-Ordering System

---

## Document Information

| Item | Details |
|------|---------|
| Project Name | NSU Companion |
| Project Type | Smart Cafeteria & Pre-Ordering System |
| Course | CSE327 – Software Engineering |
| Department | Department of Electrical & Computer Engineering |
| University | North South University |
| Version | 1.0 |
| Date | 07 July 2026 |

---

## Project Team

| Group | Name | ID |
|-------|------|------------|
| Group-07 | Faruque Hossain Rumi | 1931451042 |
| Group-07 | Mohammad Hasibur Rahman | 2132403642 |
| Group-07 | Mohammad Mansib Newaz | 1931842642 |

---

# Revision History

| Version | Date | Description | Author |
|----------|------------|---------------------------------------------|--------------|
| 0.1 | 29-Jun-2026 | Initial draft — problem statement and scope | Project Team |
| 0.5 | 02-Jul-2026 | Added functional & non-functional requirements | Project Team |
| 1.0 | 05-Jul-2026 | Finalized SRS with diagrams and user stories | Project Team |

---

# Table of Contents

1. Introduction
   - Purpose
   - Intended Audience
   - Intended Use
   - Product Scope
   - Definitions, Acronyms, and Abbreviations

2. Overall Description
   - Product Perspective
   - User Classes and Characteristics
   - User Needs
   - Operating Environment
   - Design and Implementation Constraints
   - Assumptions and Dependencies

3. Requirements
   - Functional Requirements
   - Non-Functional Requirements

4. Appendices
   - Glossary
   - References

---

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification (SRS) document describes the functional and non-functional requirements for **NSU Companion: Smart Cafeteria & Pre-Ordering System**, a mobile and web-based platform developed to digitize food ordering at the North South University (NSU) cafeteria.

This document serves as the primary reference for the design, development, testing, and evaluation of the system for the **CSE327 Software Engineering** course project.

The purpose of this system is to eliminate long physical queues during class-break periods by allowing students and faculty members to:

- Browse a real-time digital menu.
- Pre-order food items.
- Pay through a sandbox digital payment gateway.
- Collect food using a generated order token.
- Receive notifications when food is ready.

---

## 1.2 Intended Audience

This document is intended for:

- Course instructors and teaching assistants evaluating the CSE327 project.
- Student development team responsible for design and implementation.
- Future developers who may extend or maintain the system.
- Cafeteria administration and vendor stakeholders who may pilot the system.
- Quality assurance personnel responsible for verifying system behavior against these requirements.

---

## 1.3 Intended Use

This SRS serves as the contractual and technical baseline for the project.

It will guide:

1. System design, including database schema and API design.
2. Sprint planning and task breakdown using documented user stories.
3. Test-case creation for verifying functional and non-functional requirements.
4. Acceptance testing and grading against the defined scope.

---

## 1.4 Product Scope

NSU Companion is a role-based web/mobile application with three primary users:

- Student / Faculty
- Cafeteria Stall Vendor
- System Administrator

The product scope includes:

- Real-time digital menu displaying:
  - Food availability
  - Price
  - Estimated preparation time
- Food pre-ordering workflow.
- Live preparation countdown.
- Sandbox payment integration using SSLCommerz and/or bKash.
- Automatic order token generation.
- Push notifications using Firebase Cloud Messaging (FCM).

### Product Scope (Continued)

The system also provides:

- A vendor-facing dashboard for managing menus, incoming orders, and viewing sales analytics.
- An administrative panel for managing users, stalls, and system-wide configuration.

### Out of Scope

The following features are **not included** in the current version of the project:

- Real monetary transactions (only sandbox/mock payments are supported).
- Food delivery outside the university cafeteria.
- Integration with the official North South University ID card system.

---

## 1.5 Definitions, Acronyms, and Abbreviations

| Term | Definition |
|------|------------|
| **SRS** | Software Requirements Specification |
| **NSU** | North South University |
| **FCM** | Firebase Cloud Messaging — a service used to deliver push notifications |
| **Token** | A unique alphanumeric/numeric code issued to a user after successful order placement, used to collect food |
| **Stall** | An individual food counter within the cafeteria operated by a vendor |
| **Sandbox** | A test/mock environment provided by a payment gateway for simulating transactions without real money |
| **ETA** | Estimated Time of Arrival / preparation completion time for an order |
| **Admin** | System Administrator responsible for platform-wide configuration and oversight |
| **API** | Application Programming Interface |
| **UI/UX** | User Interface / User Experience |

---

## Summary

The **NSU Companion** project is designed to modernize the food ordering experience at North South University by providing:

- Digital Menu Management
- Food Pre-Ordering
- Sandbox Payment Integration
- Automatic Order Token Generation
- Live Preparation Countdown
- Firebase Push Notifications
- Vendor Dashboard
- Sales Analytics
- Administrative Management

The SRS serves as the official reference for designing, implementing, testing, and evaluating the project throughout its software development lifecycle.

# 2. Overall Description

## 2.1 Product Perspective

NSU Companion is a new, self-contained system that supports the daily operations of the North South University cafeteria. Rather than replacing an existing university system, it introduces a digital platform that simplifies food ordering and management.

The system consists of three role-based interfaces:

- Student/Faculty Application
- Vendor Dashboard
- Admin Panel

These interfaces communicate with a shared backend service through REST/WebSocket APIs.

### System Architecture

The system follows a **Layered Client–Server Architecture** consisting of:

- Client Layer
- Application Layer
- Data Layer
- External Services

The backend provides services for:

- Authentication
- Menu Management
- Order Management
- Payment Processing
- Push Notifications
- Sales Analytics

External services include:

- SSLCommerz / bKash Sandbox
- Firebase Cloud Messaging (FCM)

The application stores all system data inside a relational database while using caching for sessions and real-time order status.

> **Figure 1:** High-Level System Architecture of NSU Companion

*(Insert the Architecture Diagram image here.)*

---

# 2.2 User Classes and Characteristics

## 2.2.1 Student / Faculty User

The Student/Faculty user is the primary consumer of the system.

### Characteristics

- Frequently uses smartphones.
- Uses the application between classes.
- Wants to avoid long cafeteria queues.
- Technical knowledge is low to moderate.

### Main Goals

- View digital menu.
- Place food orders.
- Pay online.
- Receive order token.
- Track order status.

---

## 2.2.2 Cafeteria Stall Vendor

The Vendor manages an individual cafeteria stall.

### Responsibilities

- Manage digital menu.
- Add new food items.
- Remove unavailable items.
- Set preparation times.
- Process incoming orders.
- Update order status.
- View sales analytics.

### Technical Expertise

Low

The dashboard should be simple enough to use with minimal training on desktop or tablet devices.

---

## 2.2.3 System Administrator

The System Administrator manages the entire platform.

### Responsibilities

- Manage vendors.
- Configure stalls.
- Monitor platform activity.
- Resolve payment disputes.
- Monitor failed orders.
- Configure system settings.

### Technical Expertise

Moderate to High

---

# 2.3 User Needs

The following user stories define the major requirements of the system.

---

## User Story 1

### As a Student,

I want to view a real-time menu with live food availability so that I do not waste time waiting for unavailable food.

### Acceptance Criteria

- Menu updates within **5 seconds**.
- Sold-out items cannot be ordered.
- Unavailable items are clearly indicated.

---

## User Story 2

### As a Student,

I want to pre-order and pay before my class break so my food is ready when I arrive.

### Acceptance Criteria

- Checkout requires minimal steps.
- Orders are confirmed only after successful sandbox payment.

---

## User Story 3

### As a Student,

I want to receive a notification when my order is ready.

### Acceptance Criteria

- Notification arrives shortly after the vendor marks the order as **Ready**.
- Notification includes:
  - Order Token
  - Stall Name

---

## User Story 4

### As a Vendor,

I want to update menu availability in real time.

### Acceptance Criteria

- Menu updates immediately.
- Changes require minimal effort.

---

## User Story 5

### As a Vendor,

I want to view incoming orders in one dashboard.

### Acceptance Criteria

- Orders appear in chronological order.
- Countdown timers are displayed.
- Vendors can update order status:
  - Received
  - Preparing
  - Ready

---

## User Story 6

### As a Vendor,

I want to monitor daily and weekly sales.

### Acceptance Criteria

- Revenue is displayed.
- Item-wise sales are displayed.
- Reports can be exported.
- Sales charts are available.

---

## User Story 7

### As an Administrator,

I want to manage vendors and cafeteria stalls.

### Acceptance Criteria

- Create vendor accounts.
- Suspend vendor accounts.
- Remove vendor accounts.
- Configure stall information.

---

## User Story 8

### As an Administrator,

I want to monitor platform-wide orders and payments.

### Acceptance Criteria

- Searchable order logs.
- Payment history.
- Failed payments are automatically flagged.

---

# 2.4 Operating Environment

The system operates in the following environment.

## Client Applications

- Android Smartphones
- iOS Smartphones
- Desktop Browsers
- Tablet Browsers

## Backend

- Node.js
- Express.js
- PostgreSQL / MySQL

## Network

- Internet Connection Required
- Optimized for NSU Campus Wi-Fi

## External Services

- SSLCommerz Sandbox
- bKash Sandbox
- Firebase Cloud Messaging (FCM)

---

# 2.5 Design and Implementation Constraints

The project follows these constraints.

- Sandbox payment only.
- No real-money transactions.
- Student data privacy must be maintained.
- Push notifications depend on Firebase availability.
- Development is limited to one academic semester.
- Project scope is limited to an MVP.
- Application must support low-to-mid-range Android devices.

# 2.6 Assumptions and Dependencies

The following assumptions and external dependencies apply to the NSU Companion system.

## Assumptions

- Cafeteria stalls have access to at least one internet-connected device (desktop, tablet, or smartphone).
- Students and faculty members have access to the internet while using the application.
- Vendors will keep menu availability and preparation times updated.
- Users possess basic knowledge of using smartphones and web applications.
- The university permits the use of institutional email addresses or student IDs for account registration.

---

## Dependencies

The successful operation of the system depends on:

- SSLCommerz Sandbox
- bKash Sandbox
- Firebase Cloud Messaging (FCM)
- Stable Internet Connectivity
- PostgreSQL Database
- Node.js Runtime Environment

---

# 3. Requirements

This section describes the functional requirements of the NSU Companion system.

---

# 3.1 Functional Requirements

## 3.1.1 User Registration & Login

This module allows Students, Vendors, and Administrators to securely access the system according to their assigned roles.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-1.1 | The system shall allow a new Student/Faculty user to register using a university email address and password. | High |
| FR-1.2 | The system shall allow registered users to securely log in and log out using authentication tokens (JWT). | High |
| FR-1.3 | The system shall allow the Administrator to create Vendor accounts and assign them to specific cafeteria stalls. | High |
| FR-1.4 | The system shall support password recovery using a verification link sent to the registered email address. | Medium |
| FR-1.5 | The system shall enforce role-based access control so users can access only the features assigned to their role. | High |

---

## 3.1.2 Digital Menu Management

The system provides real-time digital menu management for vendors and menu browsing for students.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-2.1 | The system shall allow Vendors to add, edit, and delete menu items including name, price, category, preparation time, and image. | High |
| FR-2.2 | The system shall allow Vendors to update food availability in real time. | High |
| FR-2.3 | The system shall display the updated menu to users within five seconds after any vendor modification. | High |
| FR-2.4 | The system shall allow Students to search and filter menu items by category, stall, and price. | Medium |

---

## 3.1.3 Food Pre-Ordering

Students and faculty members can place orders before arriving at the cafeteria.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-3.1 | The system shall allow users to add one or more menu items to a shopping cart. | High |
| FR-3.2 | The system shall allow users to modify item quantities before checkout. | High |
| FR-3.3 | The system shall calculate and display the total payable amount before payment. | High |
| FR-3.4 | The system shall allow users to select a preferred pickup time based on vendor availability. | Medium |
| FR-3.5 | The system shall prevent checkout if any selected item becomes unavailable before payment confirmation. | High |

---

## Functional Requirement Summary

| Module | Description |
|---------|-------------|
| User Registration & Login | Secure authentication and role-based access control |
| Digital Menu Management | Real-time menu updates, search, and filtering |
| Food Pre-Ordering | Shopping cart, pickup scheduling, and order confirmation |

---

## Notes

The functional requirements described above represent the core features of the **Minimum Viable Product (MVP)** for the NSU Companion system. These requirements provide the foundation for subsequent modules, including payment integration, order token generation, preparation countdown, push notifications, vendor management, and administrative operations.

# 3.1 Functional Requirements (Continued)

## 3.1.4 Payment Integration (SSLCommerz / bKash Sandbox)

The system shall provide secure online payment using sandbox payment gateways during development and testing.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-4.1 | The system shall redirect users to the SSLCommerz or bKash sandbox payment gateway after order confirmation. | High |
| FR-4.2 | The system shall record the payment transaction ID and payment status returned by the gateway. | High |
| FR-4.3 | The system shall confirm an order only after successful payment verification. | High |
| FR-4.4 | The system shall notify users if payment fails and allow them to retry the transaction. | Medium |

---

## 3.1.5 Order Token Generation

After successful payment, the system shall generate a unique order token.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-5.1 | Generate a unique order token after successful payment. | High |
| FR-5.2 | Display the generated token on the confirmation page and in order history. | High |
| FR-5.3 | Allow vendors to search and verify orders using the generated token. | High |

---

## 3.1.6 Preparation Countdown

The system shall estimate food preparation time and display a live countdown.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-6.1 | Estimate preparation time using menu preparation time and current queue length. | High |
| FR-6.2 | Display a live countdown timer until the order is ready. | Medium |
| FR-6.3 | Allow vendors to adjust preparation time when delays occur. | Medium |

---

## 3.1.7 Push Notifications (Firebase Cloud Messaging)

The system shall notify users about important order events.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-7.1 | Send a push notification when the order status changes to **Ready**. | High |
| FR-7.2 | Notify users immediately after successful order placement. | Medium |
| FR-7.3 | Allow users to enable or disable non-essential notifications. | Low |

---

## 3.1.8 Vendor Dashboard & Sales Analytics

The vendor dashboard provides real-time order management and sales reporting.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-8.1 | Display incoming orders in chronological order. | High |
| FR-8.2 | Allow vendors to update order status (Received, Preparing, Ready, Completed). | High |
| FR-8.3 | Display sales reports by day, week, month, and popular items. | Medium |
| FR-8.4 | Export sales reports in CSV format. | Low |

---

## 3.1.9 Admin Management

The Administrator manages users, vendors, and overall system configuration.

| ID | Functional Requirement | Priority |
|----|------------------------|----------|
| FR-9.1 | Create, update, suspend, and remove vendor accounts. | High |
| FR-9.2 | Monitor all system orders and payment transactions. | Medium |
| FR-9.3 | Configure cafeteria stalls, operating hours, and service charges. | Medium |
| FR-9.4 | Review and investigate failed payment transactions. | Medium |

---

# 3.2 Non-Functional Requirements

## Performance

- Menu updates shall appear within **5 seconds**.
- The system shall support **500 concurrent users** during peak hours.
- API response time should remain under **2 seconds** under normal load.

---

## Security

- All communication shall use **HTTPS/TLS encryption**.
- Passwords shall be securely hashed using **bcrypt**.
- Payment information shall not be stored directly; only transaction references will be saved.
- The system shall enforce **Role-Based Access Control (RBAC)**.

---

## Reliability

- The system shall maintain consistent order status even if notification delivery fails.
- Failed payment attempts and notification errors shall be logged for future review.

---

## Usability

- New users should be able to complete an order without additional guidance.
- The application shall provide a consistent and mobile-friendly interface.
- Error messages shall be simple, informative, and actionable.

---

## Scalability

- The architecture shall support future horizontal scaling.
- New cafeteria stalls and menu categories shall be added without changing the database structure.

---

## Availability

- The application should achieve approximately **99% availability** during university operating hours.
- Planned maintenance should occur outside normal cafeteria hours.

---

# Appendix A – Glossary

| Term | Description |
|------|-------------|
| Student | User who browses menus and places food orders |
| Vendor | Cafeteria stall owner responsible for menu and order management |
| Administrator | User responsible for managing the entire platform |
| Token | Unique order pickup identifier |
| Countdown | Estimated remaining preparation time |
| Sandbox Payment | Simulated payment environment for testing |
| Push Notification | Notification sent through Firebase Cloud Messaging (FCM) |
| API | Application Programming Interface |
| JWT | JSON Web Token |
| HTTPS | HyperText Transfer Protocol Secure |

---

# References

The following resources were referenced during the preparation of this Software Requirements Specification.

1. IEEE Computer Society. *IEEE Std 29148-2018 — Systems and Software Engineering: Life Cycle Processes — Requirements Engineering.*
2. React Documentation — https://react.dev/
3. Node.js Documentation — https://nodejs.org/docs
4. Express.js Documentation — https://expressjs.com/
5. PostgreSQL Documentation — https://www.postgresql.org/docs/
6. Firebase Cloud Messaging Documentation — https://firebase.google.com/docs/cloud-messaging
7. SSLCommerz Developer Documentation — https://developer.sslcommerz.com/
8. bKash API Documentation — https://developer.bka.sh/
9. GitHub Documentation — https://docs.github.com/
10. Swagger (OpenAPI) Documentation — https://swagger.io/docs/

---

# Conclusion

The **NSU Companion** Software Requirements Specification defines the complete functional and non-functional requirements for the Smart Cafeteria & Pre-Ordering System. It serves as the primary reference for system design, implementation, testing, and maintenance throughout the software development lifecycle.

The document establishes a clear foundation for developing a secure, scalable, and user-friendly solution that improves cafeteria services for students, faculty members, vendors, and administrators at North South University.