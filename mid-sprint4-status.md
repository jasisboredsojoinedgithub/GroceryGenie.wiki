Project Status Update

Mid of Sprint 4
Date:  04/16/2025
## Major Project Feature Summary:

**Major Project Feature % completed to date**

| Feature | Status | Completion Percentage |
| -- | -- | -- |
| Image Upload (detect items) | :green_circle: | 90% |
| Manual addition & deletion of grocery items | :yellow_circle: | 80% |
| Database for grocery tracking | :yellow_circle: | 70% |
| Recipe recommendations based on fridge contents| :green_circle: | 100% |
| CI/CD Pipeline (GitHub Actions for automated deployment) | :green_circle: | 90% |
| Security (authentication & data protection) | :yellow_circle: | 50% |


## Current Project Status: Green

Image Upload Integration: Users can now upload images through the frontend, which are stored in Azure Blob Storage. A public URL is generated and returned for further processing.

Recipe Generation Endpoint: The /analyze endpoint has been developed to generate recipe suggestions using OpenAI, based on the user's current fridge inventory. Suggestions are now displayed on the frontend.

Image Analysis Function: The backend now supports analyzing uploaded images to detect grocery items using the OpenAI Vision API. Detected items are saved (in Azure Blob or MongoDB) and sent to the frontend for confirmation or editing.

## Team Goals for the upcoming week: 

Fix Recipe Display on Suggestion Page: styled recipe cards to enhance readability and align with the site’s UI.

Implement Global Navigation Bar: Add a consistent navigation bar across all pages (Home, Inventory, Suggestion) to improve accessibility and user experience.

Resolve Inventory Duplication: Prevent multiple entries of the same item; instead, update the quantity field when duplicates are detected.

Comprehensive Testing
Our goal is to finish testing. This includes implementing unit tests, integration tests, and end-to-end testing. We'll prioritize covering all core functionalities to catch edge cases early and improve code reliability across modules.

CI/CD Pipeline Integration
We aim to finalize and automate the Continuous Integration and Continuous Deployment (CI/CD) process. This includes configuring pipelines using GitHub Actions (or relevant tools) to automate testing, linting, builds, and deployment. The goal is to ensure a smooth and reliable flow from development to production environments.

## Individual Team Member Status:
**Dimpal**  
-  Implemented the dynamic functionality that automatically fetch the url of user uploaded image from azure blob storage and pass it to AI api.
-  Working on User Role functionality

**Monitha**
- I’m organizing and creating individual GitHub tickets for each team member. This involves breaking down our project goals into actionable items, assigning responsibilities based on each team member’s strengths, and setting priorities and deadlines.

- Also as UX designer contributing to the UI/UX improvements, I’m providing design feedback, aligning the visual direction with our project goals, and making sure our user-centric approach is maintained.

**Niharika**
- Completed the UI components for login, registration, and user profile to support smooth user onboarding and profile management.
- Currently coordinating with the team to merge UI changes with the main project branch.
- Will begin working on the project presentation (PPT) next week as part of the final sprint deliverables.

**Rishika**
- Set up the CI/CD pipeline using GitHub Actions to automatically build, test, and deploy the Flask backend to Azure App Service on push to the main branch.
- Integrated unit testing into the deployment workflow, added a sample backend test, and verified successful deployments via GitHub Actions and Azure logs.
Currently working on securely connecting MongoDB through GitHub Secrets and verifying live database integration.

**Abhishek**
- Currently testing the backend features for image analysis, image URL retrieval, and recipe generation, focusing on response accuracy and integration with the UI.
- Coordinating with the team to track progress and ensure all functionalities are working as expected.

## Team activities:

Sprint Review Meeting (04/10/2025) – In the meeting we discussed, breaking down the issues left and moving the Sprint 3 issue to Sprint 4. Discussed testing and deployment part under Sprint 4.

Sprint Review Meeting (04/15/2025) – Reviewed completed tasks, tracked on pending tasks, and planned upcoming weak goal (All members attended).

## Team Project Decisions:

As discussed in the meeting, the following key functionalities have been successfully completed and marked Ready For Testing
For the upcoming week, we’ve aligned on the following tasks under Sprint 4 in dashboard
With core features nearing completion, we will begin preparing for the final project presentation, focusing on polish, testing, and clear documentation.


## Other Comments:
No other comments