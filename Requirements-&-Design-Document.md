## Introduction

### General System Description
The IE Bank Corb web application is an online platform where users are able to manage their bank accounts. An addition functionality has been added to the system where the users are now able to add a country field every time they create a new bank account. The reason behind this update is to improve account management and expand the range of information collected during the account creation process.

The new functionality includes:
* Displaying a home page when a user accesses the root URL.
* Allowing users to add a new "country" field while creating a bank account.

The primary objectives of this project are:
* To enhance account management functionality by adding a "country" field.
* To improve the test coverage of the backend API by writing unit and functional tests.
* To introduce monitoring capabilities through Azure Application Insights.
* To establish a UAT environment for pre-production testing.


### System Context

The IE bank account management system is basically a web-based application, it will run a client-server architecture, the system will consist of a front-end interface (website) and a back-end API that will connect to a PostgreSQL data base where the user’s data will be managed. 

The users can access the system in order to view their bank account details and the expected amount of users when the system is launched would be around 1000 concurrent users. The system should be ready and scalable enough to support growth over the next couple of years. 

Relevant software components:
* Front-end: HTML, CSS, JavaScript
* Back-end: Node.js or a similar server-side technology
* Database: PostgreSQL for storing user data 
Its important that the system integrates monitoring services (Azure Application) in order to track the system’s performance and error handling. 

### Assumptions

* Availability of hardware & software platform: The infrastructure will be hosted in a cloud environment  (Microsoft Azure) with resources (CPU, memory, and storage) to make sure the system can handle the expected user load. 
* Availability of workers: It is assumed that a team of developers, testers, and DevOps engineers will be available to complete and test the system by the deadlines. 
* Availability of equipment: Development and testing operations will be done using already existing cloud services and suitable environments. 
* Country field data: It is assumed that the country names list valid for account creation is standardized and previously provided by a predefined list 
* Third-party integration: Assumes that Azure Application Insights will operate smoothly and will be integrated with no compatibility issues.

### Contraints

* Standards: there are certain safety standards that the system must abide with. Data encryption is essential for sensitive user information as well as following certain authentication protocols. 
* Schedule: The system needs to be completed and deployed in the UAT environment within 3-4 months.
* Budget: Development should be done using open-source tools as much as possible. The use of Azure Insights helps stay within the budget limits of deployments. 
* Preferred Software Programming Language(s): JavaScript (Node.js) will be used for the back-end and HTML/CSS/JavaScript will be used for coding the front-end of the system.
* Required Development Tools: GitHub flow will be implemented because the branch-based workflow will be used as a strategy. When it comes to monitoring and hosting the application, azure must be used. 
* Security Requirements: All user data must be encrypted using HTTPS, its important that the system must comply with general data protection regulations.
* Policy and Regulation: The system must adhere with general local and international banking regulations and data privacy laws. this is because the system is dealing with sensitive client data and privacy is very important.


## Software Requirements
### Functional requirements

<!-- TODO: describe 20 functional requirements. These requirements should describe high-level business functions performed by the system. Each requirement should be uniquely numbered and identified for traceability.  
- Describe engineering algorithms and business rules to be used in general terms  
- Describe sources of inputs (manual data entry, read files, etc.) 
- Describe the range of validity of input and validation  
- Describe any processing requirements: such as validity checks, sequence of operations, error handling, or responses to abnormal situations and degraded operations  
- Describe the outputs required: such as report formats, plotting, etc. 
- Requirements Traceability Matrix: A Requirements Traceability Matrix (RTM) helps track the requirements and features of the software throughout the software process.
-->

### Non-functional requirements

#### Security

<!-- TODO: describe 5 non functional requirements for application system security controls applied for each environment;

Reference links:
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview-security
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/concepts-security
-->

#### Availability and reliability

<!-- TODO: describe 5 non functional requirements for system availability, which is the time when the application must be available for use and times that are most acceptable for maintenance; and for system reliability, which is the probability that the system will operate without failure over a specified time period. Reliability aims to minimize system failures and downtime, while availability aims to maximize operational time.

Reference links:
- Service Level Agreements (SLA) for Azure Services: https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1
- Product availability: https://azure.microsoft.com/en-us/explore/global-infrastructure/products-by-region/
- Azure reliability documentation: https://learn.microsoft.com/en-us/azure/reliability/overview
- Reliability guides by service: https://learn.microsoft.com/en-us/azure/reliability/overview-reliability-guidance
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server

-->

#### Recoverability

<!-- TODO: describe 5 non functional requirements for system recoverability, which is the ability to restore the system to a specified operational level after a disaster or other failure. Recoverability aims to minimize the time and data lost during a system failure.

Reference links:
- Disaster recovery overview: https://learn.microsoft.com/en-us/azure/reliability/disaster-recovery-overview
- Azure App Service: https://learn.microsoft.com/en-us/azure/reliability/reliability-app-service?tabs=cli#availability-zone-support
- PostgreSQL: https://learn.microsoft.com/en-us/azure/reliability/reliability-postgresql-flexible-server
-->

#### Business Continuity

<!-- TODO: describe 5 non functional requirements for business continuity, which is the ability of an organization to maintain essential functions during, as well as after, a disaster has occurred. Business continuity aims to minimize the impact of a disaster on the organization.

Reference links:
- Business Continuity Management Program: https://learn.microsoft.com/en-us/azure/reliability/business-continuity-management-program
-->

#### Cost management

<!-- TODO: describe 5 non functional requirements for cost management, which is the process of planning and controlling the budget of a project or business. Cost management aims to minimize the cost of the project or business.

Reference links:
- Gets started: Manage cloud costs: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/get-started/manage-costs
- Azure App Service: https://azure.microsoft.com/en-us/pricing/details/app-service/linux
- PostgreSQL: https://azure.microsoft.com/en-us/pricing/details/postgresql/flexible-server/
-->

#### System maintenance and support

<!-- TODO: describe 5 non functional requirements for system maintenance and support, which is the process of maintaining and supporting the system for end users in production. System maintenance and support aims to minimize the time and effort required to maintain and support the system.

Reference links:
- Azure Monitor overview: https://learn.microsoft.com/en-us/azure/azure-monitor/overview
- Azure Application Insights overview: https://learn.microsoft.com/en-us/azure/azure-monitor/app/app-insights-overview
- Overview of Log Analytics in Azure Monitor: https://learn.microsoft.com/en-us/azure/azure-monitor/logs/log-analytics-overview
- Apply design principles and advanced operations: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/design-principles
- Workload operations in cloud management: https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/manage/considerations/workload

-->

## Software modelling

### Use Case and Sequential model

<!-- TODO: Add at least 3 use case and sequence diagram/s and explain each use case. This sample table can be useful to qualify each use case.

| Use Case Name | Register User |
| --- | --- |
| Summary | In order to get personalized or restricted information, place orders or do other specialized transactions a new user must register a username and password.
| Basic Flow |  <ol><li> The use case start when a user indicates that he wants to register.</li><li>The system requests a username and password.</li><li>The user enters a username and password.</li><li>The system checks that the username does not duplicate any existing registered usernames.</li><li>The system requests a name (*), street, city, state, zipcode(*), phone and email address. Items marked by (*) are required.</li><li>The user enters the information.</li><li>The system determines the user's location and access level and stores all user information.</li><li>The system executes use case Register Preferences.</li><li>The system starts a login session and displays a welcome message based on the user's preferences.</li></ol>
| Alternative Flows | <ul><li>Step 4: If the username duplicates an existing username the system displays a message and the use case goes back to step 2.</li><li>Step 5: If the user does not enter a required field, a message is displayed and the use case repeats step 4.
| Extension Points | Register Preferences
| Preconditions | none |
| Postconditions | The user can now obtain data and perform functions according to his registered access level.
| Business Rules | <ul><li>A registered user's location is the SBE location nearest his zip code.</li><li>Access levels are</li><ul><li>0: A user can access only data classification 0</li><li>1: The user can access data classification <= 1</li><li>2: The user can access data classification <= 2</li></ul></li></ul><br/>The default access level is 0

Reference links:
- Visual paradigm: https://online.visual-paradigm.com/app/diagrams/

-->

### Entity relationship diagram

<!-- TODO: Add an entity relationship diagram that represents the data model of the system. -->

### Data flow diagram

<!-- TODO: Add a data flow diagram that represents the data flow of the system. -->

## Design

### Infrastructure Architecture design

<!-- TODO: Draw a diagram that depicts the infrastructure architecture design of the system for each environment. Below, provide a description of all the necessary components, include a description of the configuration that will be enabled for each infrastructure component.

Reference links:
- Basic web application: https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app
- Scalable web and mobile applications using Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/scalable-web-and-mobile-applications-using-azure-database-for-postgresql
- Azure Well-Architected Framework perspective on Azure App Service (Web Apps): https://learn.microsoft.com/en-us/azure/well-architected/service-guides/app-service-web-apps
- Azure Well-Architected Framework review - Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/well-architected/service-guides/postgresql
- Azure App Service: https://learn.microsoft.com/en-us/azure/app-service/overview
- Azure Database for PostgreSQL: https://learn.microsoft.com/en-us/azure/postgresql/flexible-server/service-overview
-->

### GUI mockups
<!-- TODO: Provide sketches of how the User Interface would be structured, along with any styling details(fonts, color palette, etc).

There should be a mockup for every different view in the application
-->

### Environments design

<!-- TODO: Describe the environments the proposed system requires: local development environment, cloud  development environment and user acceptance test environment.

Describe the purpose of each environments and the components they are made of.
-->

### Release strategy

<!-- TODO: Describe how you have designed your release strategy. Include a description of the elements you need in order to deploy your code and infrastructure to each of the environments you have defined.
-->

## Software Quality Assurance (SQA)

### Test plan

<!-- TODO: The following Test Plan sections contain a project-specific description of testing for this project.
- Testing Approach: A general overview of the plan for testing the entire system is given here. Included are how each major group of software features will be tested, major testing activities, techniques, and testing tools to be used.
- Tests to be Performed: This describe a detailed explanation of the tests that have been planned for the product.

Given the limited time and resources available for testing in this assignment, limit the scope to the tests to be performed on the backend API
-->