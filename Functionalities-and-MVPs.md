
# Description

Learn2Math is a fun and interactive web application where teachers can post their math lessons, along with an exam to help students study a specific topic. The student can browse through various lessons of the same or different topic posted by various teachers, take the exam, and leave questions under the lesson for the teacher to answer. By doing so, the student has easy access to many different sources of the same materials to help them solidify their understanding of a topic rather than spending time browsing different sites to do so.

## Functionalities and MVP
* ### User Authentication
  * Users can sign up an account
  * Users can login their account or use a demo account
  * Users can log out of their account
* ### Create Lesson Plans
  * Users can choose a category from a list of subjects to create their lesson plan on.
  * The lesson plan can be created from a form component. Images and Videos will be allowed to be added as well.
  * Only the user who created the lesson can edit and delete the lesson.
  * Other users can view the lessons but must be logged in to leave a question. The question can be answered by both the creator of the lesson and other 
    users.
* ### Create Exams
  * The user who created their lesson can optionally add an exam to help students solidify their understanding.
  * The exam can only be created, updated, and deleted by the lesson creator.
  * The exam will be in a format of multiple choice with standard four answer choices.
  * The question format of the exam will be decided by the instructor that created the lesson, however, the numbers will be randomly generated.
  * The instructor will have freedom to add as many questions as they please, but the score will be divided evenly
* ### Create Flashcards
  * Students will have the option to create flashcards with a title on one side and the contents on the other.
  * The flashcard will flip when clicked on.
  * The flashcards can be organized into categories by the student 
  * Students can edit and delete their own flashcards.
* ### Search Bar
  * A search bar function will be implemented to query topics based on the search
  * Results will be shown as the user types for easier navigation
* ### User Profile
  * Users can view the lessons they had asked a question on
  * Users can view the categories of flashcards they created
  * Users can view the exams they took and their most recent score.
  * Users can also view other users profile, however the test scores will be hidden
* ### Deploying to Heroku and Production ReadMe
  * The app will be live on Heroku
  * A production readme page will be created to explain how the app works
  * A link to the live site will be provided
  * Lists functional features and future features

* ### Bonus MVPs
  * Accounts will be split into instructor accounts and student accounts.
  * The search function will be able to query both topics and users depending on the searched content
  * Allowing the creation of more categories rather than the predetermined ones.