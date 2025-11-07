Welcome to the IW2BR wiki!

## What is this project about?

IW-2-BR is an app that allows you to create an environment that represents a study subject you are trying to master. 

## Backend Features:
#### Users

- [x] Users can register, log in, update their account, and delete their account (with proper authorization).

- [x] User can request a password reset-email and reset their password.

- [x] Users can register via the /register endpoint, which returns a JWT token and a Refresh Token. 

- [x] User Receives a welcome email after registration.

- [x] Users can log in with their credentials via the /login endpoint, which also returns a JWT token and a Refresh Token.

- [x] Users can update their profile via /update.

- [x] Users can delete their account via /delete. Only the user themselves or an admin can perform this action.

- [x] Users can log out via /logout.

#### Environments

- [x] A user can create, manage, and delete multiple environments. Each environment can be linked to notes, flashcards, exams, tags, and statistics.

- [x] Create Environment: A new environment can be created via the /environments endpoint.

- [x] Get Environment: You can fetch the details of a specific environment using the GET request at /environments/{id}.

- [x] Update Environment: Environments can be updated via PATCH requests at /environments/{id}.

- [x] Delete Environment: Environments can be deleted via /environments/{id}.

#### Flashcards & Flashcard Decks

- [x] Within each environment, flashcard decks can be created and managed. Flashcards can be added, updated, and removed within these decks.

- [x] Create Decks: New flashcard decks can be created via /environments/{environmentId}/flashcard_decks.

- [x] Create Flashcards: Flashcards can be added to a specific deck using /environments/{environmentId}/flashcard_decks/{flashcardDeckId}/flashcards.

- [x] Manage Flashcards: Flashcards can also be updated and deleted via their respective endpoints.

#### Exams & Exam Attempts

- [x] Users can create exams and track their progress by submitting attempts (exam attempts).

- [x] Create Exams: Exams can be created via /environments/{environmentId}/exams.

- [x] Get Exam: Details of a specific exam can be retrieved via /environments/{environmentId}/exams/{id}.

- [x] Update & Delete Exam: Exams can be updated or deleted via their respective PATCH and DELETE methods.

- [x] Create Exam Attempts: Exam attempts can be recorded via /environments/{environmentId}/exams/{examId}/attempts.

- [x] Submit Attempt: Attempts can be submitted via /environments/{environmentId}/exams/{examId}/attempts/{attemptId}/submit.

#### Notes & Note Collections

- [x] Within each environment, users can add notes to collections, allowing them to organize their study materials.

- [x] Create Note Collections: Note collections can be created via /environments/{environmentId}/note_collections.

- [x] Add Notes: Notes can be added within a collection via /environments/{environmentId}/note_collections/{noteCollectionId}/notes.

- [x] Manage Notes: Notes can be updated or deleted via their respective PATCH and DELETE methods.

#### Tags

- [x] Users can create tags to label subjects and link them together, allowing them to identify weak points and see correlations.

- [x] Create Tags: Tags can be created via /environments/{environmentId}/tags.

- [x] Manage Tags: Tags can be updated or deleted via their respective PATCH and DELETE methods.

#### Statistics

- [ ] Within an environment, statistics can be gathered to track user progress and performance.

- [ ] Get Statistics: Users can retrieve their own statistics via /environments/{environmentId}/statistics. Admins can access statistics for all users.

## Frontend Features:
### Demo

<sub>(work in progress)</sub>

<img src="https://github.com/lvanrooijen/IW2BR/blob/main/resources/images_gifs/demo.gif?raw=true" alt="demo" width="400"/>
