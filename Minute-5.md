# Meeting Minutes 5 – GAME Y

## Date
2026-02-26

## Participants
- Elena Quintes (UO269665@uniovi.es)
- David Alonso (UO300569@uniovi.es)
- Ceyda Tolunay (UO318869@uniovi.es)
- Marcos José Sánchez (UO300022@uniovi.es)
- Lucas Uña García (UO302165@uniovi.es)
- Luis Sánchez De Posada (UO277488@uniovi.es)

## Review of Tasks from Previous Meetings
- **Documentation:** Refined according to the feedback.
- **Game:** Design of the main page is done, this includes: the standarization of the icons, connection with the database service, creation of a menu to select the difficulty and refinement of the game options.
- **Database:** The tests of the database are already done and a new table Matches has been created with its corresponding services.

## Agreements and Work Assignment (Open Issues)
- **Backend**:
  - Ranking: We have to create a new table in the database to save the points of each user, so later on we could create a ranking table. We also have to create the corresponding repository, service and controller.
  - Create a field photo in the users table.
- **Frontend**:
  - User profile panel with its photo, name, ... .
  - Initiate the implementation of the game board, so for the next class we will have something visual.

## Sugested Decisions
- We are thinking in using the library FormKit AutoAnimate to have fancy transitions in the order of the ranking table.
## Decisions Taken
- For the backend we will use the functional paradigm.

## Related Links
- Issues:
  - [Issue #59 – Global ranking screen](https://github.com/Arquisoft/yovi_en3b/issues/59)
  - [Issue #58 - User profile pannel](https://github.com/Arquisoft/yovi_en3b/issues/58)
  - [Issue #57 - Main menu screen](https://github.com/Arquisoft/yovi_en3b/issues/57)
  - [Issue #56 - Game screen](https://github.com/Arquisoft/yovi_en3b/issues/56)
- Pull Requests:
  - N/A
- Architecture Decision Records:
  - [ADR-005 – Backend programming paradigm](ADR‐005‐Backend-programming-paradigm)
