# Automated Intake Flow – Google Forms → Email / WhatsApp

## Overview

This project demonstrates an end-to-end automation flow designed for a non-profit use case. The system handles incoming requests submitted via a Google Form and routes them automatically based on the type of request.

The goal of the project is to showcase:

* Clean automation design
* Conditional routing logic
* Multi-channel communication (Email & WhatsApp)
* Practical, real-world integration using no-code tools

The automation is implemented using **Make (Integromat)**.

---

## User Flow Summary

1. A user submits a Google Form
2. The form includes a **Request Type** selection:

   * Volunteer request
   * Assistance request
3. The automation evaluates the request type
4. The system sends a response through the appropriate channel:

   * Email for volunteer requests
   * WhatsApp for assistance requests

---

## Flow Diagram

```mermaid
flowchart TD
    A[Google Form Submitted] --> B{Request Type}

    B -->|Volunteer| C[Send Confirmation Email]
    B -->|Assistance| D[Send WhatsApp Message]
```

---

## Detailed Flow Description

### 1. Google Forms – Trigger

The flow is triggered when a new Google Form response is submitted.

Collected data includes:

* Name
* Contact details (email / phone)
* Request type (Volunteer / Assistance)

---

### 2. Router – Conditional Logic

A router is used to branch the flow based on the selected request type.

#### Route 1: Volunteer Request

**Condition:**

* Request Type equals `Volunteer`

**Action:**

* Send a confirmation email to the user
* Email content confirms receipt of the volunteer request and explains the next steps

---

#### Route 2: Assistance Request (Fallback)

**Condition:**

* Any request that is not classified as `Volunteer`

**Action:**

* Send a WhatsApp confirmation message to the user
* Message informs the user that a representative from the organization will contact them

WhatsApp messages are sent using **Green API**.

---

## Technologies Used

* **Make (Integromat)** – Automation platform
* **Google Forms** – User input and trigger source
* **Email (SMTP / Gmail)** – Volunteer confirmation emails
* **Green API** – WhatsApp message delivery

---

## Design Decisions

* Router-based logic for clarity and maintainability
* Separation of communication channels by request urgency
* Minimal flow complexity to ensure reliability
* Human-readable message templates to reduce automation detection risks

---

## Limitations

* WhatsApp integration uses a third-party API (Green API), not the official Meta Cloud API
* Designed for low-volume usage (not suitable for bulk messaging)
* No persistent database layer beyond Google Forms

---

## Potential Enhancements

* Log all requests to Google Sheets or a database
* Add request status tracking
* Introduce admin notifications
* Replace Green API with official WhatsApp Cloud API for scale
* Add error handling and retries

---

## Portfolio Notes

This project was built as part of a personal portfolio to demonstrate:

* Practical automation design
* Conditional routing
* Integration between multiple external services
* Real-world problem solving for non-profit workflows

The focus is on clarity, correctness, and production-style logic rather than experimentation.
