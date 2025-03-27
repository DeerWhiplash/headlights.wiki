## Requirements

|                                    Functional Requirements                                     |
| ---------------------------------------------------------------------------------------------- |
| An end-user **must** be able to login with their credentials.                                  |
| An end-user **must** be able to upload a record.                                               |
| An end-user **must** be able to view the output of the model.                                  |
| The system **must** display different dashboards dependent on the user signed in.              |
| The system **should** be able prompt for feedback on the model from the end-user.              |
| AI engineers **should** be able to upload pretrained models.                                   |
| AI engineers **should** be able to access a database of all end-user interactions.             |
| Administrators **should** be able to see all activity on the system.                           |
| Finance teams **should** be able to generate billing and invoices based on end-user activity.  |
| The database **should** store logs of all interactions of the system.                          |
| Administrators **should** be able to manage users.                                             |
| Administrators **could** be able to monitor the level of activity on the MLAAS.                |
| The system **could** have the ability to connect to a billing service.                         |

-------------------------------------------------------------------------------------------------

|                                   Non-Functional Requirements                                  |
| ---------------------------------------------------------------------------------------------- |
| The system **must** authenticate users securely.                                               |
| The Admin page **must** only be accessible by admin authenticated users.                       |
| The upload model page **must** only be accessible by AI engineer authenticated users.          |
| The billing and invoices page **must** only be accessible by finance team authenticated users. |
| The data **should** be stored in accordance with GDPR legislations.                            |
| The front-end **should** be designed in accordance with WCAG 2.0.                              |
| The system **could** be responsive to a variety of screen sizes.                               |

## Use-Case

## Database
![Database Diagram](https://github.com/DeerWhiplash/headlights/blob/main/diagrams/DatabaseDiagram.png)

## Containerisation
![Project Containerisation Diagram](https://github.com/DeerWhiplash/headlights/blob/main/diagrams/docker.png)