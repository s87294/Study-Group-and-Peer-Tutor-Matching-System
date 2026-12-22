

# UMT Campus Study Buddy, Navigation & Past Year Repository System

![Project](https://img.shields.io/badge/Project-Apex%20Code-blue)
![Course](https://img.shields.io/badge/Course-CSF3143-green)
![Status](https://img.shields.io/badge/Status-System%20Design-orange)
![University](https://img.shields.io/badge/University-UMT-purple)

**Team:** Apex Code  
**Course:** CSF3143 – Basics of Software Engineering  
**University:** Universiti Malaysia Terengganu (UMT)  
**Academic Session:** 2026/2027 (Semester 1)  
**Course Lecturer:** Dr. Wiwied Virgiyanti

---

## Project Overview

The **UMT Campus Study Buddy, Navigation & Past Year Repository System** is a proposed integrated academic support platform designed primarily for FSKM students at Universiti Malaysia Terengganu (UMT).

The system combines four essential academic support modules into a centralized platform to enhance student collaboration, academic organization, campus navigation and accessibility to examination resources.

> **Project Status:** Requirements Analysis and System Design.  
> The system interfaces represent proposed functionality rather than a fully implemented application.

---

## Problem Statement

FSKM students may encounter several challenges during their academic studies:

- Difficulty finding suitable study partners with similar academic interests.
- Inefficient management of study schedules and academic progress.
- Difficulty locating lecture halls, laboratories and study spaces.
- Past year examination papers scattered across different platforms.
- Missing examination papers and incomplete document information.

The proposed system aims to address these challenges through a centralized academic support platform.

---

## Project Objectives

1. Provide smart peer matching based on academic interests and study preferences.
2. Support study scheduling, activity tracking and academic progress monitoring.
3. Improve campus navigation through interactive mapping and location guidance.
4. Establish a structured and searchable past year examination paper repository.
5. Design a responsive, secure and user-friendly academic support platform.

---

## System Modules

| Module | Description |
|--------|-------------|
| Smart Match Notification Alerts | Matches compatible students and provides notifications based on academic interests and preferences. |
| Campus Mapping and Location | Enables campus location searches, location pins, route guidance and optional location sharing. |
| Study and Activity Tracking | Supports study sessions, group meetups, activity logging and academic progress monitoring. |
| Past Year Paper Repository | Supports searching, filtering, previewing, downloading, uploading and verification of examination papers. |

---

## Target Users

### Primary Stakeholders

- FSKM undergraduate students.
- Student peers and study group members.

### Supporting Stakeholders

- Peer Assisted Learning (PAL) / Study Facilitators.
- Course Lecturers.
- Academic Advisors.

The exact authorization and verification roles remain subject to confirmation due to differences between the written use case specifications and the UML diagram in Milestone 2.

---

## Requirements Gathering

Requirements were gathered through a Google Forms questionnaire involving **20 respondents who identified themselves as FSKM students**.

### Survey Findings

| Survey Finding | Respondents | Percentage |
|----------------|-------------|------------|
| Sometimes look for study partners | 11/20 | 55% |
| Prefer matching by study topic or past examination paper | 12/20 | 60% |
| Rated instant match alerts 4 or 5 out of 5 | 17/20 | 85% |
| Would use group meetup check-in | 15/20 | 75% |
| Sometimes or often experience campus navigation difficulties | 16/20 | 80% |
| Comfortable with optional location sharing | 17/20 | 85% |
| Reported missing recent examination semesters | 9/20 | 45% |
| Preferred PDF preview functionality | 8/20 | 40% |

### Survey Limitations

The findings reflect the opinions of the 20 participating respondents and may not represent the entire FSKM or UMT student population.

---

## SWOT Analysis

| Strengths | Weaknesses |
|-----------|------------|
| Integrates four academic support modules into one platform. | Requires accurate and regularly updated information. |
| Supports student collaboration and academic organization. | Limited initial survey sample. |
| Provides centralized academic resources. | Depends on reliable campus and repository data. |

| Opportunities | Threats |
|---------------|---------|
| Improve collaboration among FSKM students. | Location privacy concerns. |
| Enhance accessibility to academic resources. | Outdated or inaccurate repository files. |
| Support more organized study activities. | Potential security and data protection risks. |

---

## Functional Requirements

The following requirements follow the updated Milestone 1 numbering provisionally.

| ID | Functional Requirement |
|----|------------------------|
| FR-01 | The system shall allow students to register and log in using their account credentials. |
| FR-02 | The system shall allow students to create and manage their academic profiles. |
| FR-03 | The system shall provide campus mapping and location-sharing functionality. |
| FR-04 | The system shall match students based on relevant academic interests and study preferences. |
| FR-05 | The system shall allow students to record and monitor their study activities. |
| FR-06 | The system shall provide a past year paper repository with uploading, searching and verification functionality. |
---

## Non-Functional Requirements

| ID | Attribute | Updated Requirement |
|----|-----------|---------------------|
| NFR-01 | Usability | The system should provide a simple and user-friendly interface. |
| NFR-02 | Performance | The system should respond to user requests within a reasonable time. |
| NFR-03 | Security | The system should protect users' personal information and account credentials. |
| NFR-04 | Reliability | The system should provide consistent access to its main functionalities. |

### Proposed Measurable Targets

The original Milestone 1 included the following measurable targets, which remain subject to confirmation:

- Responsive interfaces for mobile phones and laptops.
- Match notifications delivered within 3 seconds.
- Campus map tiles loaded within 2 seconds.
- Opt-in location sharing and protected authentication data.
- 99.5% uptime target for the repository and tracking services.

These targets have not yet been verified through implementation or testing.

---

## System Architecture

The proposed system adopts a layered architecture.

```mermaid
flowchart TD
    A[FSKM Students] --> B[Presentation Layer]
    B --> C[Application Service Layer]
    C --> D[Smart Match Notification Alerts]
    C --> E[Campus Mapping and Location]
    C --> F[Study and Activity Tracking]
    C --> G[Past Year Paper Repository]
    D --> H[Data Layer]
    E --> H
    F --> H
    G --> H
```

### Architecture Layers

- **Presentation Layer:** Responsive student-facing interfaces.
- **Application Service Layer:** Authentication, validation, notifications and processing.
- **Module Layer:** Four main academic support modules.
- **Data Layer:** Student profiles, study activity records, campus information and examination paper metadata.

The implementation technology stack has not yet been finalized.

---

## System Design

The updated Milestone 2 contains seven use cases and five user interface designs.

### Use Case Specifications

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

---

## Software Development Approach

The proposed system follows an **Iterative and Incremental Development Model**.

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


## Team Members

**Team Name: Apex Code**

| Name | Role | Assigned Module |
|------|------|-----------------|
| Sabrina Balqis Binti Muhammad Danial Guna | Team Leader | Smart Match Notification Alerts |
| Amierah Humairah Binti Mohd Zairy | Member | Campus Mapping and Location |
| Diwashri A/P Jayabalan | Member | Study and Activity Tracking |
| Siti Nursyifa Humaira Binti Huzeir | Member | Past Year Paper Repository |

---

## Project Documentation

| Document | Description | File |
|----------|-------------|------|
| Updated Milestone 1 | Project background, stakeholder analysis, survey findings, SWOT analysis and requirements. | [View PDF](./Milestone%201-Apex%20Code%20.pdf) |
| Updated Milestone 2 | Use case diagram, specifications and interface designs. | [View PDF](./Milestone%202-Apex%20Code%20.pdf) |
| System Design | Five original user interface wireframes. | [View ZIP](./System%20Design%20%28Study%20Buddy%29.zip) |
| Survey Evidence | Google Forms questionnaire and survey analysis. | Survey summary provided above. |
| Final Report | Consolidated project documentation and supporting evidence. | Working revision. |

---

## Repository Structure

Current repository organization:

```text
Study-Group-and-Peer-Tutor-Matching-System/
│
├── README.md
├── Milestone 1-Apex Code .pdf
├── Milestone 2-Apex Code .pdf
├── System Design (Study Buddy).zip
└── UMT Campus Study Buddy, Navigation & Past Year Repository Survey (CSF3143) - Google Forms.pdf
```

## Expected Benefits

The proposed system aims to deliver the following benefits:

- Improved academic collaboration among FSKM students.
- Easier identification of compatible study partners.
- More organized study schedules and activities.
- Improved accessibility to campus facilities.
- Convenient access to past year examination papers.
- Centralized academic support services.
- Improved academic resource management.

These are intended outcomes and have not yet been validated through implementation or testing.

---

## Acknowledgement

The Apex Code team would like to express its appreciation to Dr. Wiwied Virgiyanti, survey respondents and team members for their guidance, valuable feedback and contributions throughout this project.



