LearnTwoMath is a online-platform in which users can share resources about mathematical concepts or learn from the resources posted on our platform. While there are plenty of resources online to learn about these concepts, we put together all relevant information regarding a specific mathematical concept for our users to have a complete learning experience. Users will be able to track how they do on the tests and have access to additional study tools.

## Backend: Node, Express, MongoDB, AWS Simple Cloud Storage (S3)
- We will have a collect for users, lessons, flashcards, and tests, each containing documents representing instances of its respective collection
- Upon creating users, lessons, flashcards, and tests, we will have to store the information in our backend

## Technical Challenges
- Storing different types of files in AWS S3 upon successfully creating a lesson
- Understanding how we want to structure our data and making sure all our lessons are structured identically
- Coming up with seed data

## Frontend: React-Redux, Node.js, Quill.js
- The lessons will all have its parts shown when clicking on a specific lesson
- Forms to create lessons, tests, flashcards, and users
- Index and show pages for lessons, tests, and flashcards
- Ability to delete if the current user is the owner of the lesson/test/flashcards
- Quill will be used as the text editor to create new lessons

## Technical Challenges
- UI design with a many of modals
- Fetching specific lessons based on user input and implementing effective search 
- Fetching all data for a specific lesson to display
- Hiding other users' scores if the current user has not taken the test