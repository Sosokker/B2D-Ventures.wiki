# Use Cases and Diagram
## Table of Contents
- [Brief Use Cases](https://github.com/Sosokker/B2D-Ventures/wiki/Use-Cases-and-Diagram#brief-use-cases)
- [Casual Use Cases](https://github.com/Sosokker/B2D-Ventures/wiki/Use-Cases-and-Diagram#casual-use-cases)
- [Fully Dressed Use Cases](https://github.com/Sosokker/B2D-Ventures/wiki/Use-Cases-and-Diagram#fully-dressed-use-cases)

---

<img alt="b2dusedcase" src="https://github.com/user-attachments/assets/68f713e9-e3b1-4651-bdc9-604ad9381786" width="600">

---
## Brief Use Cases


* **Log in and Register**: Investor can create an account and access the system.
* **Follow businesses**: Investor can subscribe to updates from specific businesses.
* **View Business Projects**: Investor can see details of projects posted by businesses.
* **Search up projects or businesses**: Investor can find specific projects or businesses.
* **Access Dataroom**: Investor can view confidential business documents.
* **Contact Support**: Investor can reach out for assistance.
* **View portfolio**: Investor can see an overview of their investments.
* **Get notify when something is updated**:Investor receives alerts on business changes.
* **Invest in business**: Investor can fund a business project.
* **Get investment info in email**: Investor receives investment details via email.
* **View Brief Financial Detail**: Investor can see summarized financial information.
* **Setup meeting with business**: Investor can arrange meetings with business owners.
* **Filter the businesses and projects**: Investor can refine search results.
* **Specify free time for meeting**: Investor can indicate availability for meetings.
* **Submit project to site**: Business can post new project opportunities.
* **Verify the project**: Admin can review and approve submitted projects.
* **Upload project info**: Business can provide details about their project.
* **Track funding**: Business can monitor investment progress.
* **Prepare Dataroom**: Business can set up secure document sharing.
* **Give access to specific user**: Business can control who views their confidential data.

## Casual Use Cases

### Investor Use Cases

| Step | Main Scenario Description |
|------|---------------------------|
| 1    | Investor navigates to the registration page. |
| 2    | Investor fills out the required registration information. |
| 3    | Investor submits the form. |
| 4    | The platform creates an account for the investor and confirms registration. |
| 5    | Investor logs into their newly created account. |

| Step  | Alternative Scenario Description |
|-------|----------------------------------|
| 3a    | Investor submits the form but encounters an error due to missing or incorrect information. |
| 3b    | The platform displays an error message indicating the specific fields that need correction. |
| 3c    | Investor corrects the information and resubmits the form. |
| 4a    | If the email is already registered, the platform prompts the investor to log in or reset their password. |


---

#### Follow Businesses
| Step | Main Scenario Description |
|------|---------------------------|
| 1    | Investor browses the available businesses on the platform. |
| 2    | Investor selects a business they are interested in. |
| 3    | Investor clicks the "Follow" button to subscribe to updates from the business. |
| 4    | The platform sends updates to the investor when there are new changes. |

| Step  | Alternative Scenario Description |
|-------|----------------------------------|
| 3a    | Investor clicks the "Follow" button but encounters a network error. |
| 3b    | The platform displays a message indicating the error and suggests retrying. |
| 3c    | Investor retries and successfully follows the business. |

---

#### View Businesses
| Step | Main Scenario Description |
|------|---------------------------|
| 1    | Investor navigates to the "Businesses" section. |
| 2    | The platform displays a list of active projects posted by businesses. |
| 3    | Investor selects a business to view more detailed information. |
| 4    | The platform displays the project details including goals, funding, and key metrics. |

| Step  | Alternative Scenario Description |
|-------|----------------------------------|
| 2a    | The platform is temporarily unable to load the list of businesses due to server issues. |
| 2b    | The platform displays a message indicating the issue and suggests trying again later. |
| 3a    | Investor uses search filters to find specific types of businesses or projects. |

---

#### Invest in Business
| Step | Main Scenario Description |
|------|---------------------------|
| 1    | Investor views a business project they are interested in funding. |
| 2    | Investor clicks the "Invest" button. |
| 3    | The platform shows the investment options and terms. |
| 4    | Investor completes the investment process. |
| 5    | The platform confirms the investment and updates the portfolio. |

| Step  | Alternative Scenario Description |
|-------|----------------------------------|
| 2a    | Investor clicks the "Invest" button but decides to review the terms later. |
| 3a    | Investor saves the project to a "Favorites" list for future consideration. |
| 4a    | Investor encounters an issue with payment processing and contacts support for assistance. |


---

### Business Use Cases

#### Submit Project to Site
| Step | Main Scenario Description |
|------|---------------------------|
| 1    | Business logs into the platform. |
| 2    | Business navigates to the "Submit Project" section. |
| 3    | Business fills out project details, including title, description, and funding goals. |
| 4    | The platform reviews and verifies the project submission. |
| 5    | The project is posted live on the platform for investors to view. |

| Step  | Alternative Scenario Description |
|-------|----------------------------------|
| 3a    | Business submits incomplete project details. |
| 4a    | The platform requests additional information or corrections before proceeding with the review. |
| 4b    | Business updates the project details and resubmits for review. |


---

### Admin Use Cases

#### Arrange Meeting Between Business and Investor
| Step | Main Scenario Description |
|------|---------------------------|
| 1    | Admin receives a request from an investor to set up a meeting with a business. |
| 2    | Admin verifies the investor’s request and checks the business’s availability. |
| 3    | Admin coordinates with both parties to finalize a meeting time. |
| 4    | Admin schedules the meeting on the platform and sends invitations to both the investor and the business. |
| 5    | The platform sends reminders to both the investor and the business ahead of the meeting. |

| Step  | Alternative Scenario Description |
|-------|----------------------------------|
| 2a    | Admin finds that the business is unavailable at the requested time. |
| 3a    | Admin proposes alternative meeting times to the investor. |
| 4a    | Investor and business agree on a new time, and the admin schedules the meeting. |


---

#### Verify the Project
| Step | Main Scenario Description |
|------|---------------------------|
| 1    | Admin receives a notification of a newly submitted project. |
| 2    | Admin reviews the project details, checking for accuracy and compliance. |
| 3    | Admin either approves the project or requests changes. |
| 4    | If approved, the project goes live on the platform. |

| Step  | Alternative Scenario Description |
|-------|----------------------------------|
| 2a    | Admin finds discrepancies or missing information in the project details. |
| 3a    | Admin requests additional information or corrections from the business. |
| 3b    | Business provides the necessary updates, and the admin re-evaluates the project. |
| 3c    | If the project is not approved, the admin provides feedback and suggestions for resubmission. |


## Fully Dressed Use Cases

### Investors Use Case

####  Registration and Authentication

| Aspect             | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| **Use Case Name**   | User Registration and Authentication                                                            |
| **Primary Actor**   | Investor/Startup/Platform Administrator                                                         |
| **Stakeholders**    | Legal Team, Platform Administrator                                                              |
| **Precondition**    | The user must not have an account on the platform or must be logged out.                        |
| **Main Success Scenario** | 1. The user navigates to the registration page. <br> 2. The user fills out the registration form with valid information. <br> 3. The user agrees to the platform's terms and conditions. <br> 4. The user submits the form. <br> 5. The system verifies the details and creates an account for the user. <br> 6. The system sends a confirmation email to the user. <br> 7. The user confirms the email, completing the registration. |
| **Alternative Flows** | 1. Invalid form submission due to missing or incorrect data. <br> 2. The user does not confirm the email, leading to account inactivity. |
| **Postcondition**   | The user is registered and authenticated on the platform.                                       |

#### Startup Deal Browsing and Filtering

| Aspect             | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| **Use Case Name**   | Startup Deal Browsing and Filtering                                                             |
| **Primary Actor**   | Investor                                                                                        |
| **Stakeholders**    | Startups, Platform Administrator                                                                |
| **Precondition**    | Investor must be logged in to the platform.                                                     |
| **Main Success Scenario** | 1. Investor navigates to the deal browsing page. <br> 2. Investor selects filters such as industry, stage of investment, or location. <br> 3. The system returns a list of startups that meet the investor's criteria. <br> 4. The investor clicks on a startup profile to view more details. |
| **Alternative Flows** | 1. No results meet the filter criteria, and the system displays a message. <br> 2. Investor clears filters to reset results. |
| **Postcondition**   | The investor has a filtered list of startups and can view detailed profiles.                    |

#### Access Private Data Rooms

| Aspect             | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| **Use Case Name**   | Access Private Data Rooms                                                                       |
| **Primary Actor**   | Investor                                                                                        |
| **Stakeholders**    | Startups, Legal Team, Platform Administrator                                                    |
| **Precondition**    | Investor must have permission to access a specific startup's private data room.                 |
| **Main Success Scenario** | 1. Investor clicks on a startup’s private data room link. <br> 2. The system checks the investor's permissions. <br> 3. If permitted, the system grants access to view confidential documents. <br> 4. Investor reviews the materials available in the data room. |
| **Alternative Flows** | 1. Investor is not granted access and sees an error message. <br> 2. Investor contacts startup for access permissions. |
| **Postcondition**   | The investor has accessed and reviewed confidential documents.                                  |

#### Investment Processing

| Aspect             | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| **Use Case Name**   | Investment Processing                                                                           |
| **Primary Actor**   | Investor                                                                                        |
| **Stakeholders**    | Startups, Legal Team, Platform Administrator                                                    |
| **Precondition**    | Investor must have completed due diligence and decided to invest in a startup.                  |
| **Main Success Scenario** | 1. Investor clicks on the "Invest" button on a startup profile. <br> 2. The system presents a summary of the investment. <br> 3. Investor confirms the investment amount. <br> 4. The system processes the transaction and records the investment. <br> 5. Investor receives confirmation of the investment. |
| **Alternative Flows** | 1. Insufficient funds prevent the transaction. <br> 2. Transaction fails due to legal or regulatory issues. |
| **Postcondition**   | The investment is successfully processed and recorded.                                          |

### Admin Use Case
#### Approve Changes 

| Aspect             | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| **Use Case Name**   | Approve Changes                                                                                 |
| **Primary Actor**   | Platform Administrator                                                                          |
| **Stakeholders**    | Startups, Investors, Legal Team                                                                 |
| **Precondition**    | Change requests are pending in the system (e.g., startup profiles, legal documents).            |
| **Main Success Scenario** | 1. The administrator logs into the dashboard. <br> 2. The system shows a list of pending change requests. <br> 3. The administrator reviews each request. <br> 4. The administrator approves or denies each request. <br> 5. Approved changes are reflected on the platform. |
| **Alternative Flows** | 1. The administrator rejects a change, and the system notifies the relevant party. |
| **Postcondition**   | Changes are approved and reflected on the platform.                                             |

#### Meeting Scheduler

| Aspect             | Description                                                                                     |
|--------------------|-------------------------------------------------------------------------------------------------|
| **Use Case Name**   | Meeting Scheduler                                                                               |
| **Primary Actor**   | Investor/Startup                                                                                |
| **Stakeholders**    | Platform Administrator                                                                          |
| **Precondition**    | Both the investor and startup must be logged in and interested in scheduling a meeting.         |
| **Main Success Scenario** | 1. Investor or startup navigates to the meeting scheduler. <br> 2. They select a date and time from available options. <br> 3. The system sends a request to the other party. <br> 4. The other party confirms or reschedules the meeting. <br> 5. The system logs the meeting and notifies both parties. |
| **Alternative Flows** | 1. The other party declines the meeting request. |
| **Postcondition**   | A meeting is scheduled between the investor and the startup.                                    |

### Business Use Case
#### Submit Project to Site

| Aspect              | Description                                                                                     |
|---------------------|-------------------------------------------------------------------------------------------------|
| **Use Case Name**    | Submit Project to Site                                                                          |
| **Primary Actor**    | Business (Startup)                                                                              |
| **Stakeholders**     | Investors, Platform Administrator, Legal Team                                                   |
| **Precondition**     | Business must have an account and be logged in.                                                 |
| **Postcondition**    | The project is successfully submitted, verified, and posted on the platform for investors to view. |
| **Main Success Scenario** | 1. The business logs into the platform. <br> 2. The business navigates to the "Submit Project" section. <br> 3. The business fills out all required project details, including title, description, funding goals, and supporting documents. <br> 4. The business submits the project for review. <br> 5. The platform reviews the project submission, ensuring compliance with platform guidelines and legal requirements. <br> 6. The platform notifies the business of the successful verification. <br> 7. The project is posted live on the platform for investors to view and interact with. |
| **Alternative Flows** | 1. The business submits incomplete or incorrect details, and the platform prompts for corrections. <br> 2. The project fails the review process due to regulatory or platform guideline violations. The business is notified and given a chance to resubmit. ||
