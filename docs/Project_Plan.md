Vehicle Repair Shop Management System — Complete Project Plan
Inspired by ALLDATA workflow, with modular expansion for custom features

Module Dependency Diagram (Plain Text):

             +------------------+
             | Authentication   |
             +------------------+
                      |
                      v
             +------------------+
             | Customer Module  |
             +------------------+
                      |
                      v
             +------------------+
             | Vehicle Module   |
             +------------------+
                      |
                      v
             +------------------+
             | Estimate Module  |
             +------------------+
             /        |         \
            v         v          v
+----------------+ +-------------+ +-------------+
| Repair Order   | | Inventory   | | Labor Data  |
+----------------+ +-------------+ +-------------+
            | 
            v
     +----------------+
     | Invoice Module |
     +----------------+
            |
            v
     +----------------+
     | Reports/Dash   |
     +----------------+


Project Overview

Goal:
Build a modular web-based management system for an auto repair shop. Handles vehicles, customers, labor, estimates, repair orders, parts, inventory, invoicing, and reporting — ALLDATA-style workflow with extra custom functionality including deposits, warranty, alerts, and configurable tax.

Objectives:

Centralized customer & vehicle history

Streamlined workflow from estimate → deposit → repair → invoice

Track labor, parts, mechanics, and warranty

Inventory & supplier management

Configurable tax, deposits, warranty handling

Reports and dashboards for shop analytics

Scalable, mobile/tablet-friendly, built with open-source tools

System Modules & Features

Module: Authentication & Roles

User login/logout

Password hashing (bcrypt)

Roles: Admin, Service Advisor, Mechanic, Cashier

Permissions mapped per role

Module: Customer & Vehicle Management

Add/Edit/Delete customer and vehicle records

Vehicle VIN can be nullable

Customer may have no email, but phone is mandatory

Link multiple vehicles to one customer

Search customers by name, phone, or vehicle VIN

View repair history

Module: Service Library (Labor Data)

Add/edit operations per category

Standard labor hours

Track which labor operations have warranty

Module: Estimate Module

Build estimate with labor + parts

Tax calculation configurable, default 6%, applied only to parts

Track which parts/labor have warranty

Save as Draft, Approve, Convert to Repair Order

Partial payment/deposit handling when parts unavailable

Approval can be via email, phone, or in-person

Invoice generated for deposit if parts not available

Generate final invoice for remaining balance after repair

Sample data:
Customer: John Doe
Vehicle: 2012 Lincoln MKZ
Labor: Oil Change – 1 hr @ $80/hr
Part: Oil Filter – $15
Tax 6% → Total $100.70

Python modules: /models/estimate.py, /models/estimate_items.py, /routes/estimate_routes.py

Module: Repair Order Module

Generated only after customer approval of estimate

Assign mechanic: automatically (skill & availability), manually by manager, or self-assigned

Mechanic receives alert/pop-up upon assignment

Track tasks, log hours, mark completion

Warranty info: parts only, labor only, or both

Status tracking: Draft → In Progress → Completed → Ready for Invoice

Python modules: /models/repair_order.py, /models/repair_tasks.py, /routes/repair_routes.py

Module: Inventory & Parts Module

Add/update parts and suppliers

Track stock, reorder level, stock movements

Link parts to estimates & repair orders

Python modules: /models/part.py, /models/supplier.py, /models/stock_movements.py, /routes/inventory_routes.py

Module: Invoicing Module

Two types of invoices:

Deposit/Partial Payment Invoice: shows deposit amount and remaining balance

Final Invoice: shows total repair cost, taxes, warranty info, and remaining balance if deposit was paid

Record payments (cash/card)

Print/email invoice

Python modules: /models/invoice.py, /models/payment.py, /routes/invoice_routes.py

Module: Reports & Dashboard

Revenue by day/week/month

Top jobs/customers

Mechanic performance

Parts usage

Export CSV/PDF

Python modules: /routes/reports_routes.py

Functional Specifications (Detailed)

Authentication & Roles

Users log in with username & password

Passwords hashed via bcrypt

Roles: Admin, Advisor, Mechanic, Cashier

Permissions mapped per role

Customer & Vehicle Management

Customer: name, phone (mandatory), email (optional), address

Vehicle: VIN (nullable), make, model, year, license plate, mileage

Link multiple vehicles to one customer

Search & filter customers/vehicles

Python modules: /models/customer.py, /models/vehicle.py, /routes/customer_routes.py

Service Library (Labor Data)

Add/edit operations per category

Track standard labor hours

Warranty can be assigned per labor

Python modules: /models/labor.py, /routes/labor_routes.py

Estimate Module

Create estimate: labor + parts

Tax configurable (default 6%) applied to parts only

Warranty info per part/labor

Approval via email/phone/in-person triggers Repair Order generation

If parts unavailable: deposit invoice generated, repair order created only after full payment/parts availability

Sample data entry included

Python modules: /models/estimate.py, /models/estimate_items.py, /routes/estimate_routes.py

Repair Order Module

Generated after estimate approval

Mechanic assignment: auto (availability & skill), manual, or self-assignment

Alert/pop-up for assigned mechanics

Track task completion, hours, status

Warranty application: parts only, labor only, or both

Python modules: /models/repair_order.py, /models/repair_tasks.py, /routes/repair_routes.py

Inventory & Parts Module

Track stock & reorder alerts

Link parts to estimates & repair orders

Python modules: /models/part.py, /models/supplier.py, /models/stock_movements.py, /routes/inventory_routes.py

Invoicing Module

Two invoice types: deposit & final

Shows deposit paid, remaining balance, warranty info, and expiration date

Payment record: cash/card

Python modules: /models/invoice.py, /models/payment.py, /routes/invoice_routes.py

Reports & Dashboard

Revenue analytics

Top jobs/customers

Mechanic performance

Parts usage

Export CSV/PDF

Python modules: /routes/reports_routes.py

Step-by-Step Workflows

Estimate → Repair → Invoice with Deposit

Create estimate for repair

System checks part availability

If parts available → generate Repair Order directly

If parts unavailable → generate deposit invoice for partial payment

Customer approves estimate (email/phone/in-person)

After approval & part availability → Repair Order generated

Mechanic assignment (auto/manual/self)

Mechanic receives alert/pop-up

Mechanic completes tasks → system logs hours

Generate final invoice → record remaining payment

Warranty Handling

Warranty per part/labor or both

Deductible applied for warranty repair

Invoice shows warranty details and expiration

Database Schema & ERD

VIN nullable

Customer email optional, phone required

Tax stored in config table (default 6%)

Warranty info per part/labor

Deposit/partial payment tracked separately

ERD: same as previous plan, updated with deposit/payment and warranty tables

Folder Structure

/docs/project_plan.md ← updated plan

/models /routes /templates /static remain the same

Technology Stack

Python + Flask, SQLAlchemy, SQLite/PostgreSQL, Flask-Login

Frontend: HTML + Bootstrap (responsive for mobile/tablet), optional React later

Free/Open Source tools preferred

Development Milestones

Core modules + Auth

Customer & Vehicle module

Estimate module with deposit + warranty handling

Repair Order module with alerts & assignment logic

Inventory & Parts module

Invoicing module with deposit/final invoices

Reports & Dashboard

Testing, optimization, integration

Risk & Revision Plan

Schema updates for deposit, warranty, and nullable VIN

Security gaps: auth & payment

Scope creep: prioritize deposit & warranty first

Test auto-assignment & alert logic

Documentation & Notes

README.md updated

ERD diagrams maintained

Wireframes/sketches for each module

Changelog: v1.5 — Added deposit handling, configurable tax, advanced warranty, mechanic alerts

Next Steps

Review plan

Initialize Flask app in VS Code

Build core DB models (users, customers, vehicles, tax, warranty, deposit)

Implement Authentication

Implement Estimate module with deposit & warranty

Continue module-by-module following milestones

Author: Abyot
Date: 2025-11-08
Version: 1.0 (Complete Planning Draft with Deposit, Warranty, Mechanic Alerts, Tax Config)