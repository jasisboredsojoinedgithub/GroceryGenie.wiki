Project Status Update

End of Sprint 3
Date:  04/08/2025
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

1) Successfully integrated the Flask application with Microsoft Azure Blob Storage for secure media file handling.

2) Implemented the feature to upload and store user profile images directly into Azure containers.

3) Ensured scalable and secure cloud-based storage, optimizing the upload process for speed and reliability.

4) Completed UI refinement across key application pages:

    Login Page

    Registration Page

    Home Page

    Dashboard

5) Enhanced user experience by aligning both frontend and backend functionalities with modern design and cloud-native infrastructure goals.

## Team Goals for the upcoming week: 

Comprehensive Testing
Our goal is to finish testing. This includes implementing unit tests, integration tests, and end-to-end testing. We'll prioritize covering all core functionalities to catch edge cases early and improve code reliability across modules.

CI/CD Pipeline Integration
We aim to finalize and automate the Continuous Integration and Continuous Deployment (CI/CD) process. This includes configuring pipelines using GitHub Actions (or relevant tools) to automate testing, linting, builds, and deployment. The goal is to ensure a smooth and reliable flow from development to production environments.

User Interface Refinement
We’ll enhance the user experience by refining UI components for responsiveness, accessibility, and consistency. Feedback from internal stakeholders or users will be incorporated to improve layout, navigation, and overall usability, ensuring the front-end aligns with modern design standards.

Deployment to Production
Focus on deploying the latest build, verifying configurations, and ensuring seamless operation post-deployment.


## Individual Team Member Status:
**Jiamin**  
-  Implemented the `/grocery_analyze` endpoint to extract grocery items from an uploaded image and update the dashboard with detected items.  
-  Implemented the `/analyze` endpoint to generate recipe suggestions using OpenAI based on the current fridge inventory, and display them on the suggestion page.

**Dimpal**  
-  Implemented a user profile management feature that allows users to view and update their personal information. Integrated Azure Blob Storage for 
   secure and scalable profile image uploads with fallback to a default image. 
-  Implementing image upload functionality that stores user-uploaded images in Azure Blob Storage and retrieves a public URL 

**Rishika**
-  Implemented a CI/CD pipeline using GitHub Actions for automatic deployment of the Flask app to Azure App Service.
-  Configured secure deployment using Azure publish profile and GitHub Secrets, and verified successful live deployment.
-  Enabled both automatic and manual deployment triggers with real-time status monitoring via GitHub Actions.

**Niharika**
- Finished enhancement of UI design For Login registration dashboard and home page
- Starting with the user profile and other remaining pages for the next sprint

**Sai Abhishek**
- Tested /grocery_analyze and /analyze endpoints for image recognition and recipe suggestions.
- Verified inventory updates and recipe accuracy across input scenarios.
- Created and managed Sprint 3 testing checklist for API, UI, and DB validation.

**Monitha Kothuru**
- contributed to the enhancement of UI design with niharika for the Login, Registration, Dashboard, and Home pages, ensuring consistency, usability, and alignment with the overall design system.

## Team activities:

Sprint Review Meeting (04/03/2025) – Discussed Functionalities that has to be completed by the week (All members attended).
Sprint Review Meeting (04/07/2025) – Reviewed completed features, assessed pending tasks, and planned upcoming sprint goals (All members attended).

## Team Project Decisions:

In the upcoming sprint, the primary goal is to extend the Azure integration by implementing functionality to retrieve user-uploaded images from Azure Blob Storage.
Extract textual data such as ingredient names. Once extracted, the ingredient data will be saved to a separate Azure container designated for processed inputs. 
This data will then serve as input for the AI-based recipe generation engine, which will generate personalized meal suggestions based on both the identified ingredients and the user’s existing inventory. 
This sprint aims to bridge cloud storage, image processing, and AI-driven logic into a seamless feature that enhances the overall functionality of the application.

## Other Comments:
No other comments