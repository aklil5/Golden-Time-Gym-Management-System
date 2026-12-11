# Functional Requirements

## User Access

| ID | Requirement |
|----|-------------|
| FR-01 | The system shall require login and give each role (administrator, cashier, trainer) its own permissions. |
| FR-02 | The system shall allow the administrator to create, disable, and assign roles to user accounts. |

## Members

| ID | Requirement |
|----|-------------|
| FR-03 | The system shall register a member (name, age, phone, photo, health information, start date, plan) and generate a unique member ID. |
| FR-04 | The system shall validate the registration form and reject missing, invalid, or duplicate entries with a message. |
| FR-05 | The system shall search, update, and deactivate member records. |
| FR-06 | The system shall record the reissue of a lost member ID. |

## Membership

| ID | Requirement |
|----|-------------|
| FR-07 | The system shall let staff choose a 1-, 3-, or 6-month plan and calculate the start and due dates. |
| FR-08 | The system shall show each member's status (active, due, overdue, inactive) and list members due or overdue. |
| FR-09 | The system shall record meal-plan entitlement for 3- and 6-month plans. |

## Payments

| ID | Requirement |
|----|-------------|
| FR-10 | The system shall record payments (amount, date, method, months covered) by cash, bank transfer, Telebirr, or CBE Birr. |
| FR-11 | The system shall store the reference number and the receipt screenshot for bank and mobile payments. |
| FR-12 | The system shall calculate the late fee automatically (BR-03) and show it with the amount due. |
| FR-13 | The system shall generate a PDF receipt and keep each member's payment history. |
| FR-14 | The system shall void a wrong payment with a recorded reason instead of deleting it. |

## Attendance

| ID | Requirement |
|----|-------------|
| FR-15 | The system shall record a member's check-in using the member ID and show a warning if the membership is overdue. |
| FR-16 | The system shall show attendance history per member and per day. |

## Trainers and Workout Plans

| ID | Requirement |
|----|-------------|
| FR-17 | The system shall maintain trainer records. |
| FR-18 | The system shall assign a trainer randomly at registration and allow the administrator to change it. |
| FR-19 | The system shall let a trainer view assigned members. |
| FR-20 | The system shall let a trainer create, update, and print a workout plan for an assigned member. |

## Reports and Data

| ID | Requirement |
|----|-------------|
| FR-21 | The system shall generate daily and monthly income reports by payment method. |
| FR-22 | The system shall generate membership, overdue, and attendance reports and export them to PDF. |
| FR-23 | The system shall back up and restore the database. |