# Garage Management System Using Salesforce

A cloud-based Garage Management System (GMS) built on the Salesforce CRM platform to manage the operational lifecycle of an automobile service center, from customer registration and appointment scheduling to service tracking, billing, feedback, and management reporting.

## Project Overview

Traditional garage operations often depend on paper records and disconnected spreadsheets. This project brings customer, appointment, service, and billing information into a centralized Salesforce application. It uses Salesforce configuration and automation features alongside Apex to support service workflows, improve data consistency, and provide managers with operational visibility.

The application was developed using a Salesforce Developer Edition organization as an academic project.

## Key Features

- **Customer management:** Maintain customer names, addresses, cities, email addresses, and phone numbers.
- **Appointment management:** Create service appointments, record appointment date and time, select required services, capture vehicle registration numbers, and associate appointments with customers.
- **Service tracking:** Track service records, service dates, job status, and quality-check outcomes.
- **Billing and feedback:** Record payment method, amount paid, payment status, customer service ratings, and comments.
- **Automated service pricing:** Calculate the service amount based on the selected combination of maintenance, repairs, and replacement-parts services.
- **Workflow automation:** Automate appointment confirmations, service-status notifications, quality-check alerts, billing notifications, payment reminders, and appointment reminders.
- **Role-based access:** Provide separate Manager and Salesperson profiles with different object and field permissions.
- **Reports and dashboards:** Give managers visibility into service status, quality checks, payments, customer ratings, and billing trends.

## Screenshots

| | |
|---|---|
| ![Dashboard](screenshots/dashboard.png) | ![Reports](screenshots/reports.png) |
| ![Customer details](screenshots/customer-details.png) | ![Data model](screenshots/data-model.png) |

## Salesforce Data Model

The project uses four custom objects and two standard Salesforce objects.

| Object | Type | Purpose |
|---|---|---|
| Customer Details | Custom | Stores customer contact and address information |
| Appointments | Custom | Manages service bookings, selected services, vehicle details, and calculated service amount |
| Service Records | Custom | Tracks service progress and quality checks |
| Billing Details and Feedback | Custom | Stores payment information and customer ratings/comments |
| Accounts | Standard | Represents business accounts, including corporate clients and fleet operators |
| Tasks | Standard | Tracks staff follow-ups, reminders, and related activities |

### Object Relationships

- **Customer Details → Appointments:** A customer can have multiple appointments.
- **Appointments → Service Records:** An appointment is associated with a service record.
- **Service Records → Billing Details and Feedback:** A service record is associated with its billing and feedback record.
- **Accounts and Tasks:** Standard Salesforce relationships are used to associate business accounts and follow-up activities.

## Automation and Business Logic

### Apex Service Amount Calculation

The `AmountDistribution` Apex trigger runs before appointment insert and update events. It delegates the service-pricing calculation to a handler class. The amount is determined by the selected service checkboxes:

| Selected services | Service amount |
|---|---|
| Maintenance only | ₹2,000 |
| Repairs only | ₹3,000 |
| Replacement parts only | ₹5,000 |
| Maintenance + Repairs | ₹5,000 |
| Maintenance + Replacement Parts | ₹8,000 |
| Repairs + Replacement Parts | ₹7,000 |
| All three services | ₹10,000 |

The handler processes the trigger records in a loop and sets the service amount before the record is saved.

### Salesforce Flow Automation

Six record-triggered or scheduled flows are configured:

| Flow | Trigger / condition | Automated action |
|---|---|---|
| Appointment Confirmation Flow | Appointment record created | Sends appointment details to the customer by email |
| Service Status Update Flow | Service status changes | Sends a service-status notification |
| Quality Check Alert Flow | Quality check status is Failed | Creates a task for the Manager |
| Billing Created Flow | Billing record created | Sends a billing summary email |
| Payment Overdue Flow | Payment is Pending and due date has passed | Sends a reminder and creates a Salesperson follow-up task |
| Appointment Reminder Flow | 24 hours before appointment | Sends an appointment reminder email |

## Data Validation and Security

### Validation Rules

The system includes validation rules to help prevent invalid records, including:

- Customer phone number must contain exactly 10 numeric digits.
- Customer email is required for new customer records.
- Appointment date must be today or a future date.
- Service amount must be greater than zero.
- Vehicle registration number is required.
- Service date is required when a service is marked Completed.
- Payment amount must be greater than or equal to zero.
- Service rating must be between 1 and 5.

### User Profiles

Two profiles are configured:

- **Manager:** Full access to the system's records, reports, dashboards, and administrative configuration.
- **Salesperson:** Access focused on daily customer, appointment, service, and follow-up activities, with restrictions on sensitive billing information and management reports.

Field-Level Security is used to restrict access to sensitive fields such as service amount, amount paid, and service rating for the Salesperson profile.

## Reports and Dashboard

Five Salesforce reports are stored in the **Garage Management Folder**:

| Report | What it shows |
|---|---|
| New Service Information Report | Payment status against the customer's service rating |
| Monthly Revenue Trend | Billing records over time, by created date |
| Total Active Jobs | Service jobs grouped by quality-check status |
| Jobs by Status | Service jobs by status: Started, In Progress, Pending, Completed |
| Revenue by Service Type | Appointments split by whether maintenance service was selected |

The **Garage Management Dashboard** combines these reports into five components: a payment-status line chart, a billing trend chart, a jobs-by-status bar chart, a quality-check chart, and a service-type donut chart.

## Technology Stack

- Salesforce CRM
- Salesforce Lightning Experience
- Salesforce Custom Objects and Fields
- Apex Trigger and Apex Class
- Salesforce Flow Builder
- Salesforce Validation Rules
- Salesforce Profiles and Field-Level Security
- Salesforce Reports and Dashboards
- Salesforce Object Query Language (SOQL)
- Salesforce Developer Edition

Development tools used in the project environment: Visual Studio Code with the Salesforce Extension Pack, Salesforce CLI, and Git.

## Architecture

The application follows a three-tier Salesforce cloud architecture:

- **Presentation layer:** Salesforce Lightning Experience, app navigation, and page layouts.
- **Business logic layer:** Apex trigger, Apex handler logic, Flow automation, and validation rules.
- **Data layer:** Salesforce custom and standard objects, fields, relationships, and validation constraints.

## Testing and Results

Three testing levels were used:

- **Unit testing:** Tested the Apex trigger and handler logic.
- **Integration testing:** Checked workflows across appointments, service records, billing, and notifications.
- **User Acceptance Testing (UAT):** Simulated Manager and Salesperson activities through the Salesforce interface.

Results:

- All 14 documented test cases passed.
- Apex code coverage was 91.9%.
- A bulk appointment insert of 200 records was tested.
- Dashboard values were cross-checked against report totals.

## Development Environment

- Salesforce Developer Edition organization
- Salesforce Lightning Experience
- Visual Studio Code with Salesforce Extension Pack
- Salesforce CLI (SF CLI v2.x)
- Git

## Reproducing the Project

This README documents the project design and implementation. To reproduce the application, configure the Salesforce components in a Developer Edition org:

1. Set up a Salesforce Developer Edition organization and enable Lightning Experience.
2. Create the Garage Management application and configure its navigation.
3. Create the custom objects, fields, tabs, and lookup relationships listed in the Salesforce Data Model section.
4. Configure the Manager and Salesperson profiles, page layouts, and field-level security.
5. Add the validation rules described above.
6. Implement the Apex trigger and handler logic for service amount calculation.
7. Configure the six Salesforce flows.
8. Create the reports and the Garage Management Dashboard.
9. Test the application using Manager and Salesperson user scenarios.

> **Note:** The project report describes the Salesforce configuration and implementation, but this repository does not include a ready-to-install Salesforce metadata package or source-code repository. The steps above are a high-level reproduction guide; exact metadata files and deployment commands are not included here.

## Future Enhancements

- Payment gateway integration
- WhatsApp Business notifications
- Customer self-service portal using Salesforce Experience Cloud
- Predictive maintenance using Salesforce Einstein AI
- Mobile workflow support for technicians
- Spare-parts inventory management
- Multi-branch garage support

## Project Context

- **Project:** Garage Management System Using Salesforce
- **Platform:** Salesforce CRM
- **Project type:** Academic / team project
- **Institution:** International School of Technology and Science for Women
- **Academic period:** 2022-2026
