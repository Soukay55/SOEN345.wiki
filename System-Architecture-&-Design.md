## Architecture Diagram 

Our application follows a Model View Controller architecture as we plan on having activities in our views (UI), our models are Java classes, and there are small utility classes on the side without a seperate repository or service layer. 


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

 

## Class Diagram 

 

## Sequence Diagram  