# Vehicle Repair Shop Management System - Software Requirements

**Version:** 1.0  
**Date:** 2025-11-08

## 1. Introduction

This document outlines the functional and non-functional requirements for the Vehicle Repair Shop Management System. The system is designed to streamline shop operations, from customer intake and vehicle repair to invoicing and reporting, inspired by the ALLDATA workflow.

---

## 2. Functional Requirements

### 2.1. Authentication and Role-Based Access Control (AUTH)

- **AUTH-001:** The system shall provide a user login and logout mechanism.
- **AUTH-002:** User passwords must be securely hashed using a strong algorithm (e.g., bcrypt).
- **AUTH-003:** The system shall support the following user roles:
  - Admin
  - Service Advisor
  - Mechanic
  - Cashier
- **AUTH-004:** The system shall enforce role-based permissions to restrict access to modules and features.
- **AUTH-005:** An Admin user shall be able to create, read, update, and delete system user accounts.
- **AUTH-006:** When creating or updating a user with the "Mechanic" role, the Admin must be able to provide the following additional information:
  - Skill Level (e.g., Master, A-Level, B-Level, Trainee)
  - Hire Date
  - Base Experience (the mechanic's total experience in years and months at the time of hiring)
  - Certificate Number (optional)
- **AUTH-007:** The system shall automatically calculate and display a mechanic's current total experience by adding the time elapsed since their "Hire Date" to their "Base Experience".
- **AUTH-008:** All authenticated users must have the ability to change their own password.

### 2.2. Customer and Vehicle Management (CVM)

- **CVM-001:** Users shall be able to create, read, update, and delete customer records.
- **CVM-002:** A customer record must contain a name and a mandatory phone number. The system must validate the phone number format. If an email address is provided, its format must also be validated.
- **CVM-003:** Users shall be able to create, read, update, and delete vehicle records.
- **CVM-004:** A vehicle record must contain make, model, year, license plate, and mileage. The VIN field is optional (nullable).
- **CVM-005:** The system must allow linking multiple vehicles to a single customer.
- **CVM-006:** Users must be able to search for customers by name, phone number, or associated vehicle VIN.
- **CVM-007:** The system shall maintain and display a complete repair history for each vehicle.
- **CVM-008:** The system shall provide an option to populate vehicle details (year, make, model) by decoding a VIN through an external API.

### 2.3. Service Library (Labor Data) (SL)

- **SL-001:** Users shall be able to add, edit, and categorize labor operations (e.g., "Brake Services", "Engine Repair").
- **SL-002:** For each labor operation, the system shall allow defining standard labor times specific to vehicle make, model, and year ranges.
- **SL-003:** When adding a labor item to an estimate, the system shall use the vehicle-specific time if available; otherwise, it shall use the default time for that operation. The user must be able to manually override this time on the estimate.
- **SL-004:** The system shall allow users to flag specific labor operations as eligible for warranty.

### 2.4. Inventory and Parts Management (INV)

- **INV-001:** Users shall be able to add, update, and manage parts in the inventory.
- **INV-002:** Each part must be linkable to a supplier.
- **INV-003:** The system shall track stock levels, reorder points, and all stock movements.
- **INV-004:** When adding a part to an estimate, the system shall check for its availability in the inventory. If the part is not in stock, the user can still add it to the estimate, and the system shall flag it as requiring an order.

### 2.5. Electronic Parts Ordering (EPO)

- **EPO-001:** The system shall provide an interface to integrate with external parts supplier APIs (e.g., AutoZone, NAPA, Worldpac).
- **EPO-002:** If a supplier API has been configured by an Admin, a button or option to search that external supplier shall automatically become visible to users on the estimate creation page.
- **EPO-003:** When an external search is performed, the system shall display the results from the supplier, including part name, part number, price, and availability.
- **EPO-004:** A user shall be able to select a part from the external search results and add it directly to the estimate as a line item.
- **EPO-005:** The system shall provide a configuration area for Admins to enter API credentials for each parts supplier.

---

### 2.6. Estimate Module (EST)

- **EST-001:** Each estimate must be associated with a specific customer vehicle. A single vehicle can have multiple estimates over time, creating a historical record.
- **EST-002:** An estimate shall be organized into one or more distinct "Jobs". Each job shall be based on a specific customer concern (e.g., "Job 1: Brake Noise", "Job 2: Engine Misfire").
- **EST-003:** For each job, the system must provide fields to record the customer's concern and the mechanic's diagnosis notes.
- **EST-004:** Users shall add labor and parts line items directly to a specific job within the estimate.
- **EST-005:** The system must calculate and display subtotals for each job, as well as a grand total for the entire estimate.
- **EST-006:** For off-vehicle services, users shall create a single job on the estimate and assign it to the generic "Shop / Counter Service" vehicle.
- **EST-007:** Based on the diagnosis, users shall be able to build a job by adding items from the service library and parts inventory. If a required part or labor operation is not in the system, the user must be able to manually add it as a custom line item.
- **EST-008:** When adding a part that is not in stock, the user must be able to flag it as a "Special Order" (e.g., from eBay/Amazon) to indicate a long lead time.
- **EST-009:** The system shall apply tax to parts only. The globally configured tax rate will be used by default, but a user must be able to override this rate on an individual estimate.
- **EST-010:** To handle customer-supplied parts, the user must be able to add a part line item with a price of $0.00 to the relevant job.
- **EST-010:** Users must be able to specify warranty coverage for individual parts and labor line items within each job.
- **EST-011:** Estimates can be saved with a "Draft" status.
- **EST-012:** Users shall be able to search for, view, and print existing estimates, with all jobs clearly delineated.
- **EST-013:** Users shall be able to update an estimate (including adding/removing jobs or items) while it is in a "Draft" status.
- **EST-014:** Users shall be able to delete or void an estimate, provided it has not been converted into a Repair Order.
- **EST-015:** The system must allow the customer to approve or decline each job on an estimate independently.
- **EST-016:** Upon approval, the system shall generate a Repair Order containing only the jobs and their associated line items that were approved by the customer.
- **EST-017:** Upon approval of an estimate containing "Special Order" parts, the system must prompt the user to create a Deposit Invoice.

### 2.7. Repair Order Module (RO)

- **RO-001:** A Repair Order shall only be generated from an approved estimate.
- **RO-002:** The system must allow one or more mechanics to be assigned to each individual job. When multiple mechanics are assigned, one shall be designated as the "lead mechanic". Assignment can be done through:
  - **Automatic Assignment:** The system can automatically assign a lead mechanic based on skill and availability.
  - **Manual Assignment:** A manager/advisor can manually assign the lead mechanic and any additional assisting mechanics.
  - **Self-Assignment:** A mechanic can self-assign to an unassigned job, becoming the lead mechanic.
- **RO-003:** The system must generate an alert or pop-up notification to all assigned mechanics upon being assigned to a new job.
- **RO-004:** For each assigned job, a mechanic shall have access to a "punch clock" system to start, pause, and resume a timer, which tracks their active labor time.
- **RO-005:** When pausing the timer, the mechanic must select a reason from a configurable list (e.g., "Lunch Break," "Awaiting Parts," "Reassigned to urgent job," "Awaiting Authorization," "Other").
- **RO-006:** When a mechanic marks a job as complete, the system must provide a field for them to enter completion notes (e.g., findings, steps taken, recommendations).
- **RO-007:** The actual labor time tracked by the punch clock is for internal performance analysis and is independent of the estimated labor time billed to the customer.
- **RO-008:** The system must allow a service advisor to add a new "supplemental" job to an in-progress Repair Order for unforeseen repairs discovered by a mechanic.
- **RO-009:** A supplemental job must go through its own approval cycle. The customer must be able to approve or decline the supplemental job independently of the original work.
- **RO-010:** A declined supplemental job must be recorded as such for liability and historical purposes.
- **RO-011:** The system shall track the status of each individual job (e.g., Pending Approval, Approved, Declined, In Progress, Completed) as well as the overall status of the Repair Order.
- **RO-012:** Warranty information for parts and/or labor must be carried over from the estimate to the Repair Order.

### 2.8. Invoicing and Payments Module (INVC)

- **INVC-001:** The system shall support two types of invoices:
  - **Deposit Invoice:** Generated for "Special Order" parts, allowing the customer to pay a deposit before the parts are ordered.
  - **Final Invoice:** Generated after work is complete, showing total cost, taxes, warranty details, any deposit paid, and the final remaining balance.
- **INVC-002:** A Repair Order generated from an estimate with "Special Order" parts shall enter an "Awaiting Parts" status after the deposit is paid. The status can be manually changed to "In Progress" when the customer returns with the vehicle.
- **INVC-003:** Users shall be able to record payments against an invoice, specifying the payment method (cash/card).
- **INVC-004:** The system must provide functionality to print or email invoices to the customer.
- **INVC-005:** Final invoices must clearly state warranty information and its expiration date.
- **INVC-006:** The system shall provide a permission-controlled function to void a fully paid invoice. Voiding an invoice must record a full refund transaction, change the invoice status to "Void", and exclude it from revenue reports.
- **INVC-007:** The system shall provide a permission-controlled function to issue a partial refund against a paid invoice by creating a "Credit Memo".
- **INVC-008:** A Credit Memo must be linked to an original invoice and allow for specific line items or amounts to be refunded.
- **INVC-009:** Issuing a Credit Memo must record a partial refund transaction. Credit Memos must be included in financial reports to accurately adjust total revenue.

### 2.9. Reports and Dashboard (RPT)

- **RPT-001:** The system shall provide a dashboard with key performance indicators.
- **RPT-002:** The system shall generate reports on:
  - Revenue (by day, week, month).
  - Top services/jobs performed.
  - Top customers by revenue.
  - Mechanic performance, including a comparison of actual labor time vs. estimated (billed) labor time per job.
  - Warranty work analysis, including frequency of claims per part/service and total cost of warranty repairs.
  - Parts usage and inventory analytics.
- **RPT-003:** Users shall be able to export reports to CSV and PDF formats.

---

### 2.10. Warranty Claim Module (WCM)

- **WCM-001:** When viewing a vehicle's repair history, a user must be able to initiate a warranty claim from a previous invoice.
- **WCM-002:** Initiating a claim shall create a new estimate/job flagged as "Warranty". This new job must be linked to the original invoice for tracking.
- **WCM-003:** On a warranty job, the user shall be able to add the warrantied parts and labor with a sale price of $0.00.
- **WCM-004:** The system shall allow the user to add a "Deductible" line item to the warranty job, which will be the amount charged to the customer.
- **WCM-005:** The actual cost of parts and the actual labor time from mechanics must still be tracked against the warranty job for internal reporting, even if the sale price is zero.
- **WCM-006:** The final invoice for a warranty job must clearly state it is a warranty repair, reference the original invoice number, and show a final balance equal to the deductible.

---

### 2.11. Vehicle Data Management (VDM)

- **VDM-001:** The system shall provide a user interface, accessible only to Admin users, for managing the vehicle lookup database.
- **VDM-002:** Admins shall be able to create, read, update, and delete vehicle makes.
- **VDM-003:** Admins shall be able to create, read, update, and delete vehicle models associated with a specific make.
- **VDM-004:** Admins shall be able to add or remove individual years for a specific model.
- **VDM-005:** Admins shall be able to perform a bulk import of vehicle data by uploading a formatted CSV file.
- **VDM-006:** The system shall allow an Admin to configure settings for the external VIN decoding API (e.g., API endpoint, API key).

---

### 2.12. Canned Notes Management (CNM)

- **CNM-001:** The system shall provide an interface for Admin users to create, edit, and delete a library of pre-written notes and phrases ("canned notes").
- **CNM-002:** Canned notes can be organized by category (e.g., "Customer Concerns," "Diagnosis Notes," "Invoice Footers") to make them easy to find and use.
- **CNM-003:** Users shall be able to quickly search and insert these canned notes into relevant text fields throughout the application.

---

### 2.13. User Dashboards (DASH)

- **DASH-001:** The system shall provide a dedicated dashboard tailored to each user role upon login.
- **DASH-002:** The Mechanic Dashboard shall be the primary interface for a mechanic's daily tasks and must include, at a minimum:
  - A list of jobs currently assigned to them ("My Jobs").
  - A list of unassigned jobs available for self-assignment ("Available Jobs").
  - A "punch clock" interface to start, pause, and complete work on a selected job.
  - Quick access to view job details (customer concern, diagnosis) and add completion notes.

---

### 2.14. Customer Communication Module (CRM)

- **CRM-001:** The system shall be able to send automated SMS and email notifications to customers.
- **CRM-002:** Automated notifications shall include, at a minimum: appointment reminders, repair status updates (e.g., "Ready for Pickup"), and service reminders (e.g., "Oil Change Due").
- **CRM-003:** An Admin user must be able to enable/disable specific automated notifications and edit their message templates.

---

### 2.15. Document and Photo Management (DOC)

- **DOC-001:** Users shall be able to upload and attach photos or documents (e.g., PDF, JPG) to a specific job within a repair order.
- **DOC-002:** Attached documents and photos must be easily viewable and downloadable from the job details page, providing a visual record of the repair (e.g., showing a broken part).

---

### 2.16. Template Management (TPL)

- **TPL-001:** An Admin user must be able to customize the appearance of printed and emailed estimates and invoices.
- **TPL-002:** Customization shall include the ability to upload a shop logo and edit the text in the document header and footer.

---

### 2.17. Scheduling and Appointment Module (SCH)

- **SCH-001:** The system shall provide a calendar interface with day, week, and month views to manage shop appointments.
- **SCH-002:** Users (e.g., Service Advisors) shall be able to create, view, update, and cancel appointments.
- **SCH-003:** An appointment must be linked to a customer and a specific vehicle. The system should allow for the quick creation of a new customer/vehicle if they do not exist.
- **SCH-004:** Each appointment must record the scheduled date/time, estimated duration, and the customer's reason for the visit.
- **SCH-005:** The system shall manage shop resource availability (e.g., number of available mechanic bays). Creating an appointment should reserve a resource for its estimated duration.
- **SCH-006:** The calendar shall visually indicate periods of high and full booking to prevent over-scheduling.
- **SCH-007:** Appointments shall have a status (e.g., "Scheduled," "Confirmed," "Checked-In," "Completed," "No-Show").
- **SCH-008:** When a customer arrives for their appointment, a user must be able to change the status to "Checked-In" and, with a single action, convert the appointment into a new Estimate, pre-populating all known information.

---

## 3. Non-Functional Requirements

### 3.1. Usability

- **NFR-001:** The user interface shall be responsive and accessible on desktops, tablets, and mobile devices.
- **NFR-002:** The system workflow shall be intuitive, guiding users logically from estimate creation to final invoicing.
- **NFR-003:** The system shall provide a global search bar, always visible, allowing users to quickly find customers, vehicles, estimates, or invoices from anywhere in the application.
- **NFR-004:** The user interface shall provide contextual actions (e.g., a "New Estimate" button on the customer's page) to minimize clicks and streamline common workflows.
- **NFR-005:** The system shall support keyboard shortcuts for common actions (e.g., saving, printing) to improve efficiency for power users.
- **NFR-006:** The system shall offer a "Dark Mode" theme option to reduce eye strain in various lighting conditions.
- **NFR-007:** The UI shall use clear visual cues, such as color-coding and icons, to indicate status at a glance (e.g., red for declined jobs, green for paid invoices).

### 3.2. Performance

- **NFR-003:** System response time for common operations (e.g., customer search, creating an estimate) should be reasonably fast.
- **NFR-004:** The system should handle concurrent use by multiple roles (e.g., advisor creating an estimate while a mechanic logs hours).

### 3.3. Security

- **NFR-005:** All user authentication and session management must be secure.
- **NFR-006:** The system must prevent unauthorized access to data based on user roles.
- **NFR-007:** Sensitive data, such as passwords, must be stored securely and not in plain text.

### 3.4. Scalability

- **NFR-008:** The system architecture should be scalable to accommodate future growth in data and user load.

### 3.5. Configurability

- **NFR-009:** The sales tax rate must be configurable by an Admin user.

### 3.6. Technology Stack

- **NFR-010:** The backend shall be built using Python and the Flask framework.
- **NFR-011:** The system shall use SQLAlchemy for database interaction.
- **NFR-012:** The database can be SQLite (for development) or PostgreSQL (for production).
- **NFR-013:** The frontend shall be built with HTML, Bootstrap, and JavaScript.

---

## 4. Data Requirements

- **DATA-001:** The system shall use the provided `VEHICLE_DATA` for populating vehicle make/model/year dropdowns to ensure data consistency.
- **DATA-001:** The system's vehicle make/model/year dropdowns shall be populated from the database. The database will be initially populated using the `populate_vehicle_db.py` script.

---

## 5. Development and Maintenance Standards

This section outlines the tools, formats, and standards to be used during the development of the project to ensure code quality, consistency, and long-term maintainability.

### 5.1. Code Quality and Formatting

- **DEV-001:** All Python code must be formatted using the **Black** code formatter to ensure a consistent style across the project.
- **DEV-002:** All Python code must be linted with **Flake8** to identify potential errors and enforce style guidelines.
- **DEV-003:** All Python import statements must be automatically sorted and grouped using **isort**.

### 5.2. Dependency Management

- **DEV-004:** All Python project dependencies must be explicitly listed and version-pinned in a `requirements.txt` file to ensure reproducible environments.

### 5.3. Database Schema Management

- **DEV-005:** All changes to the database schema must be managed through migration scripts generated and applied by **Flask-Migrate** (Alembic).

### 5.4. Configuration and Secrets Management

- **DEV-006:** Environment-specific configurations and secrets (e.g., database URLs, API keys) must be managed using an untracked `.env` file and loaded via the Flask instance folder. Secrets must not be committed to version control.

### 5.5. Version Control

- **DEV-007:** The entire project codebase and its history must be tracked using the **Git** version control system.