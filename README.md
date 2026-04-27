# Emfuleni Municipality Service Request System
**Project Name:** EmfuleniServiceAppSectionBQ1
**Module:** SDT621 - Formative Assessment 1 (Section B Q1)

## Project Description
This console application is designed to assist the Emfuleni Municipality in managing resident service requests. The system captures resident details and calculates a priority-based urgency score for maintenance tasks like water leaks or power outages.

## Features
- **Object-Oriented Design**: Utilizes a `Resident` class for data storage and a `ServiceRequest` class for operational logic.
- **Urgency Calculation**: Implements a formula (`Priority * Severity`) to determine the critical nature of each request.
- **Validation**: Ensures that Priority (1-5) and Severity (1-10) inputs fall within the required municipal ranges.
- **Reporting**: Generates a structured summary displaying the resident's account details alongside their calculated urgency score.

## Technical Details
- **Learning Outcomes**: Covers LO5 (OO Classes), LO11 (Algorithmic Workflow), and LO12 (Defensive Programming).
- **Architecture**: Separates data entities from the main execution logic in `Program.cs`.
