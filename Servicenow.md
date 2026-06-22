# Readme.md
# ServiceNow Incident Management Lab

## Overview

This lab demonstrates the complete lifecycle of an IT incident using **ServiceNow**, from incident creation through resolution. The exercise follows standard IT Help Desk workflows by documenting a user's issue, assigning the incident, updating work notes, and successfully resolving the ticket.

This project showcases familiarity with ServiceNow's Incident Management module and reinforces IT Service Management (ITSM) best practices used in enterprise environments.

---

## Objectives

* Create a new ServiceNow incident
* Document user-reported issues
* Assign incidents to the appropriate support group
* Update incident status throughout the troubleshooting process
* Record technician work notes
* Document the final resolution
* Resolve and close the incident following ITSM best practices

---

## Technologies Used

* ServiceNow Developer Instance
* Incident Management Module
* IT Service Management (ITSM)

---

## Lab Scenario

**Issue Reported:**

> User cannot access Microsoft Outlook due to a "Cannot Connect to Server" error.

The incident is logged, assigned to the Service Desk, documented with troubleshooting notes, and resolved after the issue is corrected.

---

# Workflow

```text
User Reports Issue
        │
        ▼
Create Incident
        │
        ▼
Enter User & Issue Details
        │
        ▼
Set Priority and Assignment Group
        │
        ▼
Submit Incident
        │
        ▼
Change Status to In Progress
        │
        ▼
Document Work Notes
        │
        ▼
Troubleshoot & Resolve Issue
        │
        ▼
Enter Resolution Information
        │
        ▼
Change Status to Resolved
        │
        ▼
Update Incident
```

---

## Step-by-Step Process

### 1. Create a New Incident

* Navigate to **ServiceNow**
* Select **Incident → Create New**
* Enter the affected user
* Fill out the incident details

---

### 2. Document the Issue

Example Information:

| Field             | Value                                                                |
| ----------------- | -------------------------------------------------------------------- |
| Category          | Software                                                             |
| Subcategory       | Email                                                                |
| Short Description | User Cannot Access Outlook                                           |
| Description       | User receives "Cannot Connect to Server" error when opening Outlook. |

---

### 3. Set Priority

Configure the incident appropriately.

* **Urgency:** High
* **Impact:** Moderate
* **Assignment Group:** Service Desk

Submit the incident.

---

### 4. Begin Investigation

Update the ticket by changing the incident status to:

**In Progress**

Document troubleshooting activities using **Work Notes**.

Example:

```text
Contacted user.
Confirmed Outlook connectivity issue.
Investigating mailbox connectivity.
User instructed to use Outlook Web Access while troubleshooting.
```

---

### 5. Resolve the Incident

After successfully fixing the issue:

Complete the **Resolution Information** section.

Example:

```text
Rebuilt Outlook profile.
Removed and re-added Exchange account.
Verified successful Outlook connectivity.
User confirmed issue resolved.
```

---

### 6. Close the Ticket

Update the incident:

* State → Resolved
* Verify all work notes are complete
* Save the incident

---

## Skills Demonstrated

* ServiceNow Incident Management
* IT Help Desk Ticket Documentation
* Incident Lifecycle Management
* Work Note Documentation
* Resolution Documentation
* Ticket Prioritization
* Assignment Group Management
* ITSM Best Practices
* Professional Technical Communication

---

## Key Takeaways

This lab demonstrates the importance of accurate documentation throughout an incident's lifecycle. Every stage—from initial ticket creation to final resolution—provides critical information that supports collaboration, improves troubleshooting efficiency, and maintains a reliable service history.

Although this walkthrough focuses on the ServiceNow workflow, in a production environment the incident would only be resolved after the underlying technical issue has been fully diagnosed, corrected, and verified with the end user.

---

## Repository Structure

```text
ServiceNow-Incident-Management-Lab/
│
├── README.md
├── screenshots/
│   ├── create-incident.png
│   ├── incident-details.png
│   ├── work-notes.png
│   ├── resolution-information.png
│   └── resolved-ticket.png
└── documentation/
    └── incident-workflow.pdf
```

---

## Screenshots

Include screenshots demonstrating:

* Creating a new incident
* Completing incident details
* Setting urgency and assignment group
* Updating work notes
* Entering resolution information
* Resolved incident

---

## Resume-Relevant Skills

* ServiceNow
* IT Service Management (ITSM)
* Help Desk Operations
* Incident Management
* Technical Documentation
* Outlook Troubleshooting
* Ticket Lifecycle Management
* Customer Support
* Enterprise IT Workflows
* Professional Communication

---

## Author

**Levi Adams**

Aspiring IT Support | Cybersecurity | Cloud Computing

This repository is part of my hands-on IT portfolio demonstrating practical experience with enterprise support tools, ticket management, and industry-standard workflows.
