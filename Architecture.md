# Architecture of CourseMate
![arch](https://github.com/user-attachments/assets/380565cb-85dd-4f3f-a132-f1492da32d40)


### Frontend Architecture
- Flutter flow to easily create the UI and connect to the backend, make API calls, and update state

### Backend Architecture
- Firebase with DB
    - User Schema holds information about each user like their username, ID, phone, email and more!
    - Item Schema holds information about each item a user has uploaded, like name, type, location, professor, class
    - Holds the chat messages between users who have items

- Firebase Auth
    - We use Email/Password authentication built into firebase to handle our login and authentication

- Cloud Functions
    - Does some data manipulation (like filtering and searching), and handles some operations that we couldn't do with just flutter flow

- Firebase Storage
    - Holds profile pictures for each user
