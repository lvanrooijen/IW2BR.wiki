# Backend
```
src/
├── main/
│   ├── java/
│   │   └── com/
│   │       └── bella/
│   │           └── IW2BR/
│   │               ├── domain/
│   │               │   ├── environment/
│   │               │   │   ├── dto/
│   │               │   │   │   ├── EnvironmentConstraintsGlobal.java
│   │               │   │   │   ├── EnvironmentMapper.java
│   │               │   │   │   ├── GetEnvironment.java
│   │               │   │   │   ├── PatchEnvironment.java
│   │               │   │   │   └── PostEnvironment.java
│   │               │   │   ├── Environment.java
│   │               │   │   ├── EnvironmentController.java
│   │               │   │   ├── EnvironmentControllerDocs.java
│   │               │   │   ├── EnvironmentHelperMethods.java
│   │               │   │   ├── EnvironmentRepository.java
│   │               │   │   └── EnvironmentService.java
│   │               │   ├── exam/
│   │               │   │   ├── exam/
│   │               │   │   │   ├── dto/
│   │               │   │   │   │   ├── ExamMapper.java
│   │               │   │   │   │   ├── GetExam.java
│   │               │   │   │   │   ├── PatchExam.java
│   │               │   │   │   │   └── PostExam.java
│   │               │   │   │   ├── Exam.java
│   │               │   │   │   ├── ExamController.java
│   │               │   │   │   ├── ExamRepository.java
│   │               │   │   │   └── ExamService.java
│   │               │   │   └── question/
│   │               │   │       └── Question.java
│   │               │   ├── flashcarddeck/
│   │               │   │   ├── deck/
│   │               │   │   │   ├── dto/
│   │               │   │   │   │   ├── FlashcardDeckConstraints.java
│   │               │   │   │   │   ├── FlashcardDeckMapper.java
│   │               │   │   │   │   ├── GetFlashcardDeck.java
│   │               │   │   │   │   ├── PatchFlashcardDeck.java
│   │               │   │   │   │   └── PostFlashcardDeck.java
│   │               │   │   │   ├── FlashcardDeck.java
│   │               │   │   │   ├── FlashcardDeckController.java
│   │               │   │   │   ├── FlashcardDeckRepository.java
│   │               │   │   │   ├── FlashcardDeckService.java
│   │               │   │   │   └── FlashcardDeckSwaggerDocs.java
│   │               │   │   └── flashcard/
│   │               │   │       ├── dto/
│   │               │   │       │   ├── FlashcardConstraints.java
│   │               │   │       │   ├── FlashcardMapper.java
│   │               │   │       │   ├── GetFlashcard.java
│   │               │   │       │   ├── PatchFlashcard.java
│   │               │   │       │   ├── PostFlashcard.java
│   │               │   │       │   └── UpdateFlashcardFlag.java
│   │               │   │       ├── Flashcard.java
│   │               │   │       ├── FlashcardController.java
│   │               │   │       ├── FlashcardFlag.java
│   │               │   │       ├── FlashcardRepository.java
│   │               │   │       ├── FlashcardService.java
│   │               │   │       └── FlashcardSwaggerDocs.java
│   │               │   ├── notecollection/
│   │               │   │   ├── collection/
│   │               │   │   │   ├── dto/
│   │               │   │   │   │   ├── GetNoteCollection.java
│   │               │   │   │   │   ├── NoteCollectionConstraints.java
│   │               │   │   │   │   ├── NoteCollectionMapper.java
│   │               │   │   │   │   ├── PatchNoteCollection.java
│   │               │   │   │   │   └── PostNoteCollection.java
│   │               │   │   │   ├── NoteCollection.java
│   │               │   │   │   ├── NoteCollectionController.java
│   │               │   │   │   ├── NoteCollectionControllerDocs.java
│   │               │   │   │   ├── NoteCollectionRepository.java
│   │               │   │   │   └── NoteCollectionService.java
│   │               │   │   └── note/
│   │               │   │       ├── dto/
│   │               │   │       │   ├── GetNote.java
│   │               │   │       │   ├── NoteConstraints.java
│   │               │   │       │   ├── NoteMapper.java
│   │               │   │       │   ├── PatchNote.java
│   │               │   │       │   └── PostNote.java
│   │               │   │       ├── Note.java
│   │               │   │       ├── NoteController.java
│   │               │   │       ├── NoteControllerSwaggerDocs.java
│   │               │   │       ├── NoteRepository.java
│   │               │   │       └── NoteService.java
│   │               │   ├── tag/
│   │               │   │   ├── dto/
│   │               │   │   │   ├── GetTag.java
│   │               │   │   │   ├── PatchTag.java
│   │               │   │   │   ├── PostTag.java
│   │               │   │   │   ├── TagConstraints.java
│   │               │   │   │   └── TagMapper.java
│   │               │   │   ├── Tag.java
│   │               │   │   ├── TagController.java
│   │               │   │   ├── TagControllerDocs.java
│   │               │   │   ├── TagRepository.java
│   │               │   │   └── TagService.java
│   │               │   └── user/
│   │               │       ├── dto/
│   │               │       │   ├── GetUser.java
│   │               │       │   ├── GetUserWithJwtToken.java
│   │               │       │   ├── LoginUser.java
│   │               │       │   ├── PatchUser.java
│   │               │       │   ├── PostUser.java
│   │               │       │   ├── UserConstraints.java
│   │               │       │   └── UserMapper.java
│   │               │       ├── Role.java
│   │               │       ├── User.java
│   │               │       └── UserRepository.java
│   │               ├── email/
│   │               │   ├── EmailConfiguration.java
│   │               │   └── EmailService.java
│   │               ├── events/
│   │               │   ├── config/
│   │               │   │   └── AsyncEventConfig.java
│   │               │   └── userregistration/
│   │               │       ├── UserRegistrationEvent.java
│   │               │       ├── UserRegistrationEventListener.java
│   │               │       └── UserRegistrationPublisher.java
│   │               ├── exceptions/
│   │               │   ├── authentication/
│   │               │   │   └── InvalidRefreshTokenException.java
│   │               │   ├── base/
│   │               │   │   ├── BaseBadRequestException.java
│   │               │   │   ├── BaseForbiddenException.java
│   │               │   │   └── BaseNotFoundException.java
│   │               │   ├── environment/
│   │               │   │   ├── FlashcardDeckMismatchException.java
│   │               │   │   └── NoteNotInCollectionException.java
│   │               │   ├── generic/
│   │               │   │   ├── IllegalActionException.java
│   │               │   │   ├── ItemNotFoundException.java
│   │               │   │   └── ResourceNotInEnvironmentException.java
│   │               │   ├── GlobalExceptionHandler.java
│   │               │   └── user/
│   │               │       ├── AccessDeniedException.java
│   │               │       ├── FailedLoginAttemptException.java
│   │               │       ├── InvalidUserRoleException.java
│   │               │       ├── UserAlreadyRegisteredException.java
│   │               │       └── UserNotFoundException.java
│   │               ├── Iw2BrApplication.java
│   │               ├── security/
│   │               │   ├── AuthenticationController.java
│   │               │   ├── AuthenticationControllerDocs.java
│   │               │   ├── AuthenticationService.java
│   │               │   ├── AuthHelperService.java
│   │               │   ├── config/
│   │               │   │   ├── CorsConfig.java
│   │               │   │   ├── CustomSecurityFilterChain.java
│   │               │   │   └── SecurityConfig.java
│   │               │   ├── jwt/
│   │               │   │   ├── dto/
│   │               │   │   │   └── JwtTokenDetails.java
│   │               │   │   ├── JwtAuthFilter.java
│   │               │   │   ├── JwtService.java
│   │               │   │   └── UnAuthorizedEntryPoint.java
│   │               │   └── refreshtoken/
│   │               │       ├── RefreshToken.java
│   │               │       └── RefreshTokenRepository.java
│   │               ├── Seeder.java
│   │               ├── teapot/
│   │               │   └── TeaPotController.java
│   │               └── utils/
│   │                   ├── config/
│   │                   │   └── IW2BRBanner.java
│   │                   ├── constants/
│   │                   │   ├── GlobalValidationConstraints.java
│   │                   │   ├── routes/
│   │                   │   │   ├── Endpoints.java
│   │                   │   │   └── SecurityRoutes.java
│   │                   │   └── security/
│   │                   │       └── JwtConstants.java
│   │                   ├── customvalidators/
│   │                   │   └── password/
│   │                   │       ├── Password.java
│   │                   │       └── PasswordValidator.java
│   │                   └── seederdata/
│   │                       └── SeederData.java
│   └── resources/
│       ├── application.properties
│       └── templates/
│           ├── BasicEmail.html
│           └── UserRegistration.html
├── src/
└── test/
    └── java/
        └── com/
            └── bella/
                └── IW2BR/
                    └── Iw2BrApplicationTests.java

```
# Frontend
```
frontend/src/
├── App.css
├── App.tsx
├── assets/
│   └── icons/
│       └── profile_icon_green.png
├── components/
│   ├── form/
│   │   ├── FormFrame.tsx
│   │   └── FormInputField.tsx
│   ├── navigation/
│   │   ├── NavBar.tsx
│   │   ├── NavBarActionButton.tsx
│   │   └── NavBarLink.tsx
│   └── page/
│       └── BasicPage.tsx
├── frontend/
│   └── src/
├── index.css
├── interfaces/
│   └── ApiServiceInterfaces.tsx
├── main.tsx
├── pages/
│   ├── AuthPage.tsx
│   └── Home.tsx
├── util/
│   ├── context/
│   │   └── AuthContext.tsx
│   └── services/
│       ├── ApiService.tsx
│       └── AxiosInstance.tsx
└── vite-env.d.ts
```

Generated by [Project Tree Generator](https://project-tree-generator.netlify.app/)