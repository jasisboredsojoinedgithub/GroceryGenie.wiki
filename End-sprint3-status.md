Project Status Update

End of Sprint 3
Date:  04/08/2025
## Major Project Feature Summary:

**Major Project Feature % completed to date**

| Feature | Status | Completion Percentage |
| -- | -- | -- |
| Image Upload (detect items) | :yellow_circle: | 70% |
| Manual addition & deletion of grocery items | :yellow_circle: | 80% |
| Database for grocery tracking | :yellow_circle: | 70% |
| Recipe recommendations based on fridge contents| :yellow_circle: | 50% |
| CI/CD Pipeline (GitHub Actions for automated deployment) | :yellow_circle: | 10% |
| Security (authentication & data protection) | :yellow_circle: | 50% |


## Current Project Status: Green

One of the key functionalities completed during this sprint was the successful integration of the Flask application with Microsoft Azure. This involved configuring the app to securely connect with Azure Blob Storage for handling media files. Specifically, we implemented the feature that allows users to upload and store their profile images directly into Azure containers. The integration ensures scalability and secure file handling, and the upload process has been optimized for reliability and speed. This enhancement not only improves the user experience but also aligns with our goal of leveraging cloud-native services for efficient data storage and management.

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


## Team activities:

Sprint Review Meeting (04/06/2025) – Reviewed completed features, assessed pending tasks, and planned upcoming sprint goals (All members attended).

## Team Project Decisions:

In the upcoming sprint, the primary goal is to extend the Azure integration by implementing functionality to retrieve user-uploaded images from Azure Blob Storage.
Extract textual data such as ingredient names. Once extracted, the ingredient data will be saved to a separate Azure container designated for processed inputs. 
This data will then serve as input for the AI-based recipe generation engine, which will generate personalized meal suggestions based on both the identified ingredients and the user’s existing inventory. 
This sprint aims to bridge cloud storage, image processing, and AI-driven logic into a seamless feature that enhances the overall functionality of the application.

## Other Comments:
No other comments