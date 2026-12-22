
# UMT Campus Study Buddy, Navigation & Past Year Repository System

> **Apex Code** | CSF3143 – Basics of Software Engineering  
> Universiti Malaysia Terengganu (UMT)  
> Semester 1, Academic Session 2026/2027

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem Statement](#problem-statement)
- [Project Objectives](#project-objectives)
- [System Modules](#system-modules)
- [Target Users](#target-users)
- [Functional Requirements](#functional-requirements)
- [Non-Functional Requirements](#non-functional-requirements)
- [System Architecture](#system-architecture)
- [System Design](#system-design)
- [Requirements Gathering](#requirements-gathering)
- [Software Development Approach](#software-development-approach)
- [Team Members](#team-members)
- [Project Documentation](#project-documentation)
- [Repository Structure](#repository-structure)
- [Project Progress](#project-progress)
- [Expected Benefits](#expected-benefits)

---

## Project Overview

The **UMT Campus Study Buddy, Navigation & Past Year Repository System** is a proposed integrated academic support platform designed primarily for students of the Faculty of Computer Science and Mathematics (FSKM) at Universiti Malaysia Terengganu (UMT).

The system combines peer matching, study activity tracking, interactive campus navigation and access to past year examination papers into a centralized and responsive platform.

It aims to enhance academic collaboration, improve study management and provide convenient access to educational resources.

> **Project Status:** Requirements Analysis and System Design.

---

## Problem Statement

FSKM students may encounter several challenges throughout their academic studies:

- Difficulty finding suitable study partners.
- Inefficient management of study schedules and academic progress.
- Difficulty locating lecture halls, laboratories, libraries and study spaces.
- Difficulty accessing relevant past year examination papers.
- Academic resources scattered across multiple platforms.
- Missing or incomplete examination paper information.

The proposed system addresses these challenges by integrating essential academic support services into a single platform.

---

## Project Objectives

1. Develop a proposed smart peer-matching system based on students' academic interests and preferences.
2. Support the scheduling and tracking of study activities.
3. Provide interactive campus navigation and location guidance.
4. Establish a centralized past year examination paper repository.
5. Design a responsive, secure and user-friendly interface.

---

## System Modules

| Module | Description |
|--------|-------------|
| Smart Match Notification Alerts | Matches students based on shared courses and study topics and provides peer-match notifications. |
| Study and Activity Tracking | Supports study scheduling, group meetups, activity history and academic progress tracking. |
| Campus Mapping and Location | Provides campus facility searches, location pins, route guidance and optional location sharing. |
| Past Year Paper Repository | Supports searching, filtering, previewing, downloading and authorized uploading of examination papers. |

---

## Target Users

### Primary Users

- Faculty of Computer Science and Mathematics (FSKM) students.

### Supporting Stakeholders

- Peer Assisted Learning (PAL) / Study Facilitators.
- Course Lecturers.
- Academic Advisors.

The exact authorization and reviewer roles for examination paper verification remain subject to team confirmation due to differences between the written specifications and use case diagram in Milestone 2.

---

## Functional Requirements

| ID | Functional Requirement | Use Case | Interface |
|----|------------------------|----------|-----------|
| FR-01 | User authentication and academic profile setup. | UC-01 | UI-01 |
| FR-02 | Schedule, log and track study activities and academic progress. | UC-02 | UI-04 |
| FR-03 | Search, pin and view directions to campus facilities. | UC-03 | UI-03 |
| FR-04 | Match compatible students and provide notification alerts. | UC-04 | UI-02 |
| FR-05 | Search, filter, preview and download past year examination papers. | UC-05 | UI-05 |
| FR-06 | Support authorized paper uploading, metadata tagging and verification. | UC-06, UC-07 | UI-05 |

---

## Non-Functional Requirements

| ID | Attribute | Proposed Requirement |
|----|-----------|----------------------|
| NFR-01 | Performance | Match notifications within 3 seconds and campus map tiles loaded within 2 seconds. |
| NFR-02 | Security | Opt-in location sharing and encrypted authentication data. |
| NFR-03 | Reliability | 99.5% uptime target for the repository and tracking services. |
| NFR-04 | Usability | Responsive interfaces for mobile phones and laptops. |

These requirements represent proposed system targets rather than verified performance results.

---

## System Architecture

The proposed system adopts a layered architecture.

```mermaid
flowchart TD
    A[FSKM Students] --> B[Presentation Layer]
    B --> C[Application Service Layer]
    C --> D[Smart Match Notification]
    C --> E[Study and Activity Tracking]
    C --> F[Campus Mapping and Location]
    C --> G[Past Year Paper Repository]
    D --> H[Data Layer]
    E --> H
    F --> H
    G --> H
```

### Architecture Layers

- **Presentation Layer:** Responsive user interfaces.
- **Application Service Layer:** Authentication, processing, matching, notifications and validation.
- **Module Layer:** Four main academic support modules.
- **Data Layer:** Storage of student profiles, study records, campus information and examination paper metadata.

The implementation technology stack has not yet been established in the project documentation.

---

## System Design

The updated Milestone 2 contains seven use cases and five user interface designs.

### Use Cases

| ID | Use Case |
|----|----------|
| UC-01 | Login and Set Up Academic Profile |
| UC-02 | Log and Track Study Sessions |
| UC-03 | Navigate Interactive Campus Map |
| UC-04 | Receive Peer Match Alert |
| UC-05 | Search and Download Past Year Papers |
| UC-06 | Upload and Tag Past Year Papers |
| UC-07 | Verify Past Year Paper Metadata |

### User Interface Designs

| ID | Interface |
|----|-----------|
| UI-01 | Student Authentication and Academic Profile Setup |
| UI-02 | Smart Match Notification Alerts |
| UI-03 | Interactive Campus Mapping and Navigation |
| UI-04 | Study and Activity Tracking |
| UI-05 | Past Year Paper Repository |

The original wireframes are available in the System Design (Study Buddy) archive.

---

## Requirements Gathering

Requirements were gathered through a Google Forms questionnaire completed by 20 respondents who identified themselves as FSKM students.

### Survey Findings

| Survey Finding | Responses | Percentage |
|----------------|-----------|------------|
| Rated instant match alerts 4 or 5 out of 5 | 17/20 | 85% |
| Preferred matching by topic or past examination paper | 12/20 | 60% |
| Would use group meetup check-in | 15/20 | 75% |
| Sometimes or often experienced campus navigation difficulties | 16/20 | 80% |
| Would share location if disabled by default | 17/20 | 85% |
| Reported missing recent examination semesters | 9/20 | 45% |
| Preferred PDF preview before downloading | 8/20 | 40% |

The survey findings were used to support requirements identification and system design.

These results represent the survey sample and should not be generalized to the entire UMT student population.

---

## Software Development Approach

The proposed project follows an **Iterative and Incremental Development Model**.

```mermaid
flowchart LR
    A[Requirements Analysis] --> B[System Design]
    B --> C[Incremental Implementation]
    C --> D[Verification and Validation]
    D --> E[Evaluation and Refinement]
    E --> A
```

### Development Phases

1. Requirements Analysis
2. System and User Interface Design
3. Incremental Implementation
4. Verification and Validation
5. Evaluation and Refinement

GitHub is used as the intended collaboration platform for version control, documentation, issue tracking and recording individual contributions.

---

## Team Members

**Team Name: Apex Code**

| Name | Role | Module Responsibility |
|------|------|-----------------------|
| Sabrina Balqis Binti Muhammad Danial Guna | Team Leader | Smart Match Notification Alerts and Academic Profile Setup |
| Amierah Humairah Binti Mohd Zairy | Member | Campus Mapping and Location |
| Diwashri A/P Jayabalan | Member | Study and Activity Tracking |
| Siti Nursyifa Humaira Binti Huzeir | Member | Past Year Paper Repository |

---

## Project Documentation

| Document | Description |
|----------|-------------|
| Milestone 1 | Stakeholder identification, functional requirements, non-functional requirements and initial system analysis. |
| Milestone 2 | Updated use case diagram, use case specifications and interface designs. |
| Survey Evidence | Google Forms questionnaire and student requirements analysis. |
| System Design | Five original user interface wireframes. |
| Final Report | Consolidated project background, requirements, system design and supporting evidence. |

---

## Repository Structure

Suggested repository organization:

```text
Apex-Code/
│
├── README.md
│
├── docs/
│   ├── milestone-1/
│   ├── milestone-2/
│   └── final-report/
│
├── designs/
│   ├── use-case-diagram/
│   └── wireframes/
│
└── evidence/
    └── survey-summary/
```

---

## Project Progress

- [x] Project topic selection
- [x] Stakeholder identification
- [x] Requirements gathering
- [x] Functional requirements
- [x] Non-functional requirements
- [x] Milestone 1 submission
- [x] Milestone 2 submission
- [x] Updated system design
- [x] Survey data collection
- [x] User interface wireframes
- [ ] Resolve outstanding verification-role inconsistencies
- [ ] Final report review and submission
- [ ] Project presentation
- [ ] Future implementation and validation, if required

---

## Expected Benefits

The proposed system aims to provide the following benefits:

- Improved academic collaboration.
- Easier identification of suitable study partners.
- Better study planning and progress management.
- Improved campus navigation.
- Convenient access to past year examination papers.
- A centralized academic support platform for FSKM students.

These benefits are expected outcomes and have not yet been validated through implementation or testing.

---

## Acknowledgement

The Apex Code team would like to express its appreciation to the course lecturer, survey participants and team members for their guidance, feedback and contributions throughout the project.

---

**Developed and documented by Apex Code**

**CSF3143 – Basics of Software Engineering**

**Faculty of Computer Science and Mathematics**

**Universiti Malaysia Terengganu**

**Academic Session 2026/2027**

