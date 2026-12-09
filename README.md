# Wasel | AI Passenger Assistant

## Project Overview

Wasel is a digital AI assistant designed to handle passenger inquiries for the fictional transportation authority "Darb" in both Arabic and English.

It helps passengers check trip statuses, understand fare and refund policies, and submit complaints through an interactive conversational experience.

## Problem Statement

Passengers often need to contact customer support to obtain information about their trips, understand fare and refund policies, or report issues.

Handling these inquiries manually can increase response times and create additional workload for customer support teams.

Wasel aims to simplify this process by providing automated, accessible, and consistent responses.

## Business and User Value

Wasel provides value to both passengers and the transportation authority:

- Improves passenger experience through faster responses.
- Reduces repetitive inquiries handled by customer support.
- Provides consistent information based on documented policies.
- Supports both Arabic and English.
- Simplifies the complaint registration process.
## Service Scope

Wasel supports the following services:

- Trip status inquiries.
- Fare policy explanations.
- Refund policy explanations.
- Complaint ticket creation.
- Requesting missing information when necessary.
- Directing passengers to the appropriate support channel when information cannot be verified.

## How Does Wasel Work?

Wasel follows a conversational workflow:

1. The passenger submits a question in Arabic or English.
2. The assistant identifies the passenger's intent.
3. It retrieves relevant information from the available synthetic trip data or policy documents.
4. It processes the request and generates an appropriate response.
5. If a complaint is requested, it checks whether the required information is available before creating a ticket.
6. If information is missing or a policy cannot be verified, it asks for clarification or directs the passenger to the appropriate support channel.

## Example Passenger Journey

**Scenario: Checking Trip Status**

1. A passenger asks about their trip status.
2. Wasel requests the trip ID if it is missing.
3. The passenger provides the trip ID.
4. Wasel retrieves the relevant trip information.
5. The assistant provides the trip status.

**Scenario: Submitting a Complaint**

1. A passenger reports a problem.
2. Wasel identifies the complaint request.
3. It collects the required information.
4. It creates a complaint ticket if all required information is available.
5. It confirms the registration to the passenger.
## Project Development Phases

The project is developed over four days as part of the "Building AI Agent Systems" course, based on the AE-203 course labs.

The development process follows the course labs and progressively builds the assistant's capabilities.

## Technologies & Tools

- Python
- Google Colab
- GitHub


## Key Results

- Developed a bilingual AI assistant supporting Arabic and English.
- Enabled automated trip status inquiries using synthetic trip data.
- Provided fare and refund policy explanations based on documented policies.
- Implemented complaint ticket creation in a training environment.
- Added missing information handling to ensure reliable responses.
- Built a runnable software service that can be tested locally.

## Final Deliverables

- An AI-powered conversational assistant.
- Arabic and English interaction support.
- Integration with synthetic trip and policy data.
- Complaint ticket registration functionality.
- A runnable software service for local testing.

## How Is Project Success Measured?

Project success can be evaluated using the following criteria:

- Accuracy of trip status responses.
- Correct interpretation of fare and refund policies.
- Successful complaint ticket creation when requirements are met.
- Proper handling of missing or insufficient information.
- Consistent responses in Arabic and English.
- Successful execution and testing of the software service.


## Repository Structure

```text
Wasel/
│
├── README.md
│
├── Day1.ipynb
├── Day2.ipynb
├── Day3.ipynb
└── Day4.ipynb
```


## Training Program Attribution

This project was developed as part of a five-day, on-site training program (24 training hours) for developers, delivered by SDAIA Academy through Athka.

**Session:** December 2026

**Training Provider:** SDAIA Academy

**Training Provider:** [@SDAIA Academy](https://github.com/SDAIA)

