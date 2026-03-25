## Architecture Diagram 

Our application follows a Mobile Backend as a Service (mBaaS) architecture as we don’t have a server and are communicating directly with the cloud database using the Firebase SDK.  

## Database Design 

Our application uses a NoSQL structure as we are using Firestore/Firebase Realtime Database. The following are our schemas. 

`Collection users `

`uid: String `

`email: String `

`phoneNumber: String `

`isAdmin: Boolean `

`Collection events `

`id: String `

`title: String `

`date: String (YYYY-MM-DD) `

`location: String `

`category: String `


## Use Case Diagram 

 

## Class Diagram 

 

## Sequence Diagram  