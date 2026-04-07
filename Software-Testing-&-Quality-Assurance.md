# Test Plan & Strategy 

## Unit Testing 

For unit tests, the tool that will be used is JUnit 5. The tests will focus on logical methods and will run instantly without an emulator.  

## Integration Testing 

For integration tests, the tools that will be used are Espresso and Firebase. The tests will focus on the interactions between the Java classes and the Firestore/Firebased database and the role-based implementation. The following are examples of the main components to be tested. 

- Database write upon registration 
- Database read upon information fetch  
- Role-based Integration 

## Functional Testing  

For Functional testing, the tool that will be used is Espresso. The tests will focus on ensuring that the application meets the functional requirements previously defined.  

## Acceptance Testing  

For acceptance testing, the tools that will be used are GitHub and manual QA testing. All acceptance criteria will be documented in the GitHub issues of the functional requirements and verified through manual usability tests. 

 
# Test Case Documentation 

## Unit Testing 

### Test Suite: Login Logic – LoginActivityTest.java 

This suite verifies the security and logic of the authentication gateway. It starts with unit testing of the isInputValid method to ensure that the application prevents empty or null submission attempts. The suite also verified the system’s ability to correctly identify the user by either email or phone number (matchUser). Finally, it simulates a database with Mockito to verify that the application correctly targets the “users” collection when a login is initiated. 

 
### Test Suite: Registration Logic – RegistrationActivityTest.java 

This suite verifies data integrity and the successful creation of a new user profile. It tests the input validation rules which enforce specific formatting requirements (“@” symbol and minimum digit length for phone numbers). It also uses Mockito to verify that the method document().set() is called with the correct new User object parameters. Finally, it also ensures that the application checks existing users in the database before attempting to create a new unique ID.  
 

### Test Suite: Event Filtering Logic – EventListActivityFilterTest.java 

This suite verified the search and filter functional requirements to ensure that the logic responsible for narrowing the event catalog is accurate. This suite uses a controlled set of sample events to perform unit testing. It validates the system’s ability to handle single parameter searched and confirms the “AND” logic. It also tests edge cases such as ensuring an empty list is returned when no matches and that the catalog is preserved when no filters are applied.  