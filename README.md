# Food Safety Management System

A Salesforce-based Food Safety Management System designed to streamline restaurant inspections, monitor food safety compliance, and automate corrective action management.

## Project Overview

The Food Safety Management System provides a centralized platform for managing restaurant information, recording food safety inspections, identifying non-compliant restaurants, and tracking corrective actions through automated workflows and interactive dashboards.

## Objectives

- Centralize restaurant and food safety inspection records.
- Automatically evaluate inspection results.
- Monitor restaurant compliance status.
- Generate corrective actions for failed inspections.
- Provide real-time insights through reports and dashboards.
- Maintain data accuracy using validation rules.

## Technologies Used

- Salesforce Lightning Experience
- Salesforce Developer Edition
- Salesforce Flow Builder
- Salesforce Object Manager
- Salesforce Reports and Dashboards
- Salesforce Metadata API
- Salesforce CLI
- Visual Studio Code
- Git and GitHub

## Data Model

| Custom Object | Description |
|---|---|
| Restaurant | Stores restaurant details and compliance status. |
| Food Safety Inspection | Maintains inspection scores, dates, results and observations. |
| Corrective Action | Tracks violations, priorities, deadlines and resolution details. |

### Object Relationships

- One Restaurant can have multiple Food Safety Inspections.
- One Food Safety Inspection can have multiple Corrective Actions.

## Key Features

### Restaurant Management

- Restaurant registration and information management.
- Manager contact information.
- Automated compliance status updates.

### Food Safety Inspection

- Inspection score recording.
- Automatic pass or fail evaluation.
- Inspection observations and scheduling.
- Inspection history management.

### Corrective Action Management

- Automatic corrective action creation for failed inspections.
- Priority and status tracking.
- Corrective action deadlines.
- Resolution notes management.

## Workflow Automation

A record-triggered Salesforce Flow automatically executes when a new food safety inspection is created.

| Condition | Inspection Result | Restaurant Status | Corrective Action |
|---|---|---|---|
| Score >= 80 | Passed | Compliant | Not created |
| Score < 80 | Failed | Non-Compliant | Automatically created |

For failed inspections, the system generates a corrective action with:

- Priority: High
- Status: Pending
- Due Date: Inspection Date + 7 days

## Validation Rules

1. Validate Inspection Score — ensures scores remain within the valid range.
2. Validate Next Inspection Date — ensures valid inspection scheduling.
3. Validate Action Due Date — ensures valid corrective action deadlines.
4. Require Resolution Notes — ensures resolution information is recorded when required.

## Reports and Analytics

The application includes three reports:

- Restaurant Compliance Report
- Food Safety Inspection Report
- Corrective Action Report

The Food Safety Management Dashboard provides six visual components for monitoring restaurant compliance, inspection outcomes, corrective action status and total record counts.

## Testing Results

| Test Scenario | Expected Result |
|---|---|
| Inspection score of 95 | Passed |
| Inspection score of 80 | Passed |
| Inspection score of 65 | Failed |
| Inspection score of 45 | Failed |
| Failed inspection | Corrective action created |
| Inspection score of 110 | Validation error |

### Sample Dashboard Results

| Metric | Result |
|---|---:|
| Total Restaurants | 5 |
| Total Inspections | 5 |
| Passed Inspections | 3 |
| Failed Inspections | 2 |
| Compliant Restaurants | 3 |
| Non-Compliant Restaurants | 2 |
| Pending Corrective Actions | 2 |
| Compliance Rate | 60% |

## Project Structure

```text
Food-Safety-Management/
├── force-app/main/default/
│   ├── applications/
│   ├── objects/
│   ├── flows/
│   ├── layouts/
│   ├── tabs/
│   ├── reports/
│   └── dashboards/
├── screenshots/
├── config/
├── .gitignore
├── sfdx-project.json
└── README.md
```

## Deployment Instructions

Prerequisites:

- Salesforce Developer Edition account
- Salesforce CLI
- Git
- Visual Studio Code

Clone the repository and open the project directory.

Authenticate with the Salesforce organization:

```bash
sf org login web --alias FoodSafetyOrg --set-default
```

Deploy the project metadata:

```bash
sf project deploy start --source-dir force-app --target-org FoodSafetyOrg
```

After deployment, configure the required user permissions, verify Flow activation, check dashboard settings and create sample records.

Note: Deployment into a separate Salesforce organization has not been independently tested. Sample records are not included in the metadata export.

## Future Enhancements

- Automated email notifications for failed inspections.
- Scheduled inspection reminders.
- Restaurant risk classification.
- Mobile inspection support.
- Historical compliance trend analysis.

## Conclusion

The Food Safety Management System demonstrates how Salesforce low-code capabilities can automate inspection workflows, improve compliance monitoring, reduce manual effort and support data-driven decision-making.