# Functional Requirements 

For this project, we have identified a total of 6 user functional requirements and 3 admin functional requirements. All these requirements are separated as user stories as they each implement a feature of the application. Their acceptance criteria are documented in their GitHub issue for consistency.  

## User Functional Requirements  

User Story | Requirement | Description | Justification 
-- | -- | -- | -- 

https://github.com/Soukay55/SOEN345/issues/1  | Account Registration | Users must be able to register using an email or phone number. | Essential for identifying users and managing their individual bookings. 

https://github.com/Soukay55/SOEN345/issues/2  | List of Available Events | Users must be able to view a list of available events. | Allows users to view the availabilities left for bookings. 

https://github.com/Soukay55/SOEN345/issues/3  | Search and Filter Events | Users can reserve tickets and cancel reservations. | Improves user experience by helping users find specific events quickly. 

https://github.com/Soukay55/SOEN345/issues/6  | Ticket Reservation | Users can reserve tickets for events. | Essential for the application as it is the core feature. 

https://github.com/Soukay55/SOEN345/issues/7  | Cancel Reservation  | Users can cancel reservations they have previously booked. | Completes the transactional process of the reservation management system by allowing for cancellation.  

https://github.com/Soukay55/SOEN345/issues/8  | Receive Confirmation  | Users receive confirmation via email or SMS. | Provides proof of purchase and essential event details to the user. 

## Admin Functional Requirements  

User Story | Requirement | Description | Justification
-- | -- | -- | --
https://github.com/Soukay55/SOEN345/issues/14 | Create Event | Admin can create a new event and input its information. | Essential admin task for event management and giving new opportunities to users.
https://github.com/Soukay55/SOEN345/issues/15 | Delete Event | Admin can delete an existing event. | Essential admin task for event management and deleting old events.
https://github.com/Soukay55/SOEN345/issues/16 | Edit Event | Admin can make changes to the information of an existing event. | Essential admin task for event management and adjusting details in case of changes.

# Non-Functional Requirements  

For this project, we have identified a total of 4 non-functional requirements. Their implementation and testing are documented in GitHub issues for consistency.  


Requirement | Description | Justification | Implementation/ Testing 
--|--|--|--
High Availability  | The application must be cloud-based by including Google Firebase/Firestore Realtime Database. | Essential to ensure accessibility at all times.  
Scalability & Concurrency  | The system should support multiple concurrent users without performance degradation.  | Essential as multiple users will be booking the same events at the same time. 
Usability | The UI must be simple and user-friendly. | Essential to accommodate various user types. 
Reliability |The system must use version control and CI/CD.  | Essential to ensure stable versions and deployments. 

