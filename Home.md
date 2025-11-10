Welcome to the IW2BR wiki!

## What is this project about?

IW-2-BR is an app that allows you to create an environment that represents a study subject you are trying to master. 

## Backend Features:

#### Security Setup:

<sub>Login with access & refresh tokens</sub>

- [x] An access token will be returned to the client.
- [x] A refresh token will be stored in HTTP only cookie.
- [x] The refresh token can be used to refresh the access token when it is expired.
- [x] On logout current access token will be blacklisted.
- [x] During authentication the filter checks if token is black-listed, if so access is denied.
- [ ] Password reset: request reset -> receive email -> reset password -> confirmation email.


#### Users

<sub>Users can register, log in, update their account, and delete their account</sub>

- [ ] User can request a password reset-email and reset their password.

- [x] Users can register, which returns a JWT token and a Refresh Token. 

- [x] User Receives a welcome email after registration.

- [x] Users can log in, which returns a JWT token and a Refresh Token.

- [x] Users can fetch their own profile, admin can fetch all profiles.

- [x] Users can update their profile.

- [x] Users can delete their account via /delete. Only the user themselves or an admin can perform this action.

- [x] Users can log out, JWT token will be blacklisted.

###### User Test classes

- [ ] AuthenticationController Tests.

- [ ] AuthenticationService Tests.

- [ ] User related DTO Tests

#### Environments

<sub>A user can create, manage, and delete multiple environments. Each environment can be linked to notes, flashcards, exams, tags, and statistics. </sub>

- [x] User can create environment.

- [x] User can fetch the details of a specific environment.

- [x] User can update their own environment, admin can update all environments.

- [x] User can delete their own environment, admin can delete all environments.

###### Environments Tests

- [x] Environment Controller Tests.

- [x] Environment Service Tests.

- [x] Environment Helper Methods Tests.

- [x] Environment related DTO Tests

#### Flashcard Decks

<sub>Flashcards Decks can be added, updated, and deleted.</sub>

- [x] User can create a Flashcard Deck.

- [x] User can fetch a Flashcard Deck.

- [x] User can update a Flashcard Deck (i.e. adjust name, description, add and remoce flashcards).

- [x] User can delete their own Flashcard Deck, Admin can delete all Flashcard Decks.

- [x] User can fetch all their own Flashcard Decks, Admin can fetch all Flashcard Decks.

###### Flashcard Deck Tests

- [ ] Flashcard DeckController Tests.

- [ ] FlashcardDeck Service Tests.

- [ ] FlashcardDeck related DTO Tests

#### Flashcards 

- [x] User can create Flashcard, connected to e specific Flashcard Deck.

- [x] User can fetch their own Flashcards, Admin can fetch all Flashcards.

- [x] User can update their own Flashcard, Admin can update all Flashcards.

- [x] User can delete their own Flashcards, Admin can delete all Flashcards.

- [x] Flashcard can be labeled as seen and tagged with a positive or negative flag.

###### Flashcard Tests

- [ ] Flashcard Controller Tests.

- [ ] Flashcard Service Tests.

- [ ] Flashcard related DTO Tests


#### Exams & Exam Attempts

<sub>Users can create exams</sub>

- [x] Users can create an exam, and finalize it. <sup>The exam can only be taken once it is finalized, and can't be edited once it has been finalized.</sup>
- [x] User can create an Exam.

- [x] User can create an Exam Question and Answer.

- [x] User can fetch their own exam, Admin can get all exams.

- [x] User can update their own exam, Admin can update alle exams.

- [x] User can delete their own exam, Admin can delete all exams.

######  Tests

- [ ] Exam Controller Tests.

- [ ] Exam and Exam related Service Tests.

- [ ] Exam related DTO Tests

#### Exam Attemps

- [x] User can start an exam attempt.

- [x] User can complete/submit an exam attempt <sup>via a PATCH request</sup>.

- [x] User can fetch the details of an exam attempt.

- [x] User can delete an exam attempt.

###### Exam Attempt Tests

- [ ] Exam Attempt Controller Tests.

- [ ] Exam Attempt Service Tests.

- [ ] Exam Attempt related DTO Tests


#### Note Collections

<sub>Note Collections can be created, fetched, updated and deleted.</sub>

- [x] User can create a Note Collection.

- [x] User can fetch their own Note Collections, Admin can fetch all.

- [x] User can update their own Note Collections, Admin can update all.

- [x] User can delete their own Note Collections, Admin can delete all.


###### Note Collection Tests

- [ ] Note Collection Controller Tests.

- [ ] Note Collection Service Tests.

- [ ] Note Collection related DTO Tests

#### Notes
<sub>Notes can be created, fetched, updated and deleted.</sub>

- [x] User can create a Note.

- [x] User can fetch their own Notes, Admin can fetch all.

- [x] User can update their own Notes, Admin can update all.

- [x] User can delete their own Notes, Admin can delete all.


###### Note Tests

- [ ] Note Controller Tests.

- [ ] Note Service Tests.

- [ ] Note related DTO Tests

#### Tags

<sub>Users can create tags to label subjects and link them together, allowing them to identify strong and/or weak points.</sub>

- [x] User can create a Tag.

- [x] User can fetch their own Tags, Admin can fetch all.

- [x] User can update their own Tags, Admin can update all.

- [x] User can delete their own Tags, Admin can delete all.

- [x] Tags can be linked to:
- Notes.
- Flashcards.
- Exam Questions.


###### Tag Tests

- [ ] Tag Controller Tests.

- [ ] Tag Service Tests.

- [ ] Tag related DTO Tests

#### Statistics
<sub>Environment statistics can be viewed and reset.</sub>

- [ ] User can get fetch their statistics

- [ ] User can reset their statistics


###### Statistics Tests

- [ ] Statistics Controller Tests.

- [ ] Statistics Service Tests.

- [ ] Statistics related DTO Tests

## Frontend Features:
### Demo

<sub>(work in progress)</sub>

<img src="https://github.com/lvanrooijen/IW2BR/blob/main/resources/images_gifs/demo.gif?raw=true" alt="demo" width="400"/>
