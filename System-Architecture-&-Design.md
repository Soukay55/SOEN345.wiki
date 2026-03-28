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

<img width="4000" height="1120" alt="image" src="https://github.com/user-attachments/assets/3a74eb9a-49a6-418f-950c-52e61c851e64" />
<img width="2092" height="999" alt="image" src="https://github.com/user-attachments/assets/8880f596-0a86-4289-aa46-ff4fea389dce" />
<img width="2082" height="791" alt="image" src="https://github.com/user-attachments/assets/8cbd2db0-eb12-4ffc-aa49-b2a7e47d41bf" />
<img width="2078" height="845" alt="image" src="https://github.com/user-attachments/assets/ec66b5fe-b4ef-47a0-9246-0c665390271b" />


