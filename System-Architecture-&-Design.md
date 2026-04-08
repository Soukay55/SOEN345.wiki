## Architecture Diagram 

Our application follows a Model View Controller architecture as we have activities in our views (UI), our models are Java classes, and there are small utility classes on the side without a separate repository or service layer. 

<img width="794" height="553" alt="Screenshot 2026-03-25 at 3 33 07 PM (1)" src="https://github.com/user-attachments/assets/bdef7ce1-b528-4add-8376-db729f3fab5d" />

Here is an overview of the dataflow in our application:
1. EventListActivity -> open ReservationActivity with eventId.
2. ReservationActivity attaches addSnapshotListener to events/{eventId} for realtime display.
3. User submits ticket count -> local validation (positive, availability via ReservationValidator) then Firestore transaction:
- read event doc
- if enough remaining -> create reservations/{newId} and update events/{eventId}.remainingTickets -= requested
4. On success -> confirmation dialog and return to EventListActivity. EventListActivity currently reloads in onResume().

## Database Design 

Our application uses a NoSQL structure as we are using Firestore/Firebase Realtime Database. The following are our schemas. 

`Collection users 
uid: String 
email: String 
phoneNumber: String 
isAdmin: Boolean `

`Collection events 
id: String 
title: String
date: String (YYYY-MM-DD)
location: String 
category: String `


## Use Case Diagram 

 
<img width="514" height="624" alt="image" src="https://github.com/user-attachments/assets/fef6ad97-ab9d-4e9d-bcb8-bc1eb3fb2526" />


## Class Diagram 

 
<img width="770" height="487" alt="image" src="https://github.com/user-attachments/assets/cb687b0a-a5eb-420e-9b10-1f262d45c956" />


## Sequence Diagram  


<img width="1022" height="561" alt="image" src="https://github.com/user-attachments/assets/e85f19bd-f900-4c8b-a9c8-8c1f12f53656" />
<img width="1011" height="862" alt="image" src="https://github.com/user-attachments/assets/1f3f3e42-1e1d-4591-883a-e33686e5baf0" />
<img width="1023" height="669" alt="image" src="https://github.com/user-attachments/assets/da7384f5-652e-47a0-bb83-55a510f36bfa" />
<img width="1026" height="896" alt="image" src="https://github.com/user-attachments/assets/8b824fa6-0bb1-4dcc-8744-0b3ed46da7c0" />
<img width="1027" height="728" alt="image" src="https://github.com/user-attachments/assets/a3d0b563-526d-4ec1-a295-a9a091dc2288" />

