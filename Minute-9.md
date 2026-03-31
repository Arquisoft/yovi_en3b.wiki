# Meeting Minutes 9 – GAME Y

## Date
2026‑03‑26

## Participants
- Elena Quintes (UO269665@uniovi.es)
- David Alonso (UO300569@uniovi.es)
- Ceyda Tolunay (UO318869@uniovi.es)
- Marcos José Hernández (UO300022@uniovi.es)
- Lucas Uña García (UO302165@uniovi.es)
- Luis Sánchez De Posada (UO277488@uniovi.es)

---

### General
- Progress made in backend architecture with the implementation of Match DTOs during class.
- Documentation has moved forward significantly. Sections 8 (Cross-cutting Concepts) and 9 (Architecture Decisions) have been completed, and the building block diagram has been updated (assigned to Ceyda).
- Focus is now shifting toward finalizing frontend-database integration and extensive testing.
- Minute 9 written by Marcos José

### Backend
- Architecture Refactoring:
- Refactor the Ranking module: Move business logic out of the repository layer and into the service layer, adhering to proper architectural patterns discussed in class.
- Data Transfer Objects:
- Match DTOs have been successfully implemented.

### Frontend

#### UI/UX & Flow
- Post-Game Flow: Modify the "Play Again" behavior. When a user wins or loses and clicks "Play Again", it should redirect to the preview screen keeping the same configuration as the previous match.

#### Screens:
- Ranking Screen: Complete the full implementation and UI.
- History Screen: Update the view to display only the total number of matches played.
- Data Integration: Connect all frontend components to the database to ensure all screens reflect actual, real-time data instead of hardcoded placeholders.

#### Functionality
##### Game Features:
- Implement Hints functionality.
- Implement Undo functionality.

##### Bots:
- Integrate Bots fully into the frontend interface.

##### Chat:
- Finalize the implementation of the in-game chat.

##### User Management:
- Verify and finalize the password functionality (assigned to David).

##### Internationalization (i18n):
- Add the Turkish translation (assigned to Luis - strictly optional).

---

### Testing:
- Develop comprehensive [integration tests](https://github.com/Arquisoft/yovi_en3b/issues/135) for the entire program, covering as much logic as possible.

---

### Documentation
- Complete Section 10 (Quality Requirements).
- Complete Section 12 (Glossary).

---

## IMPORTANT – For next week
- Frontend fully connected to the database displaying real data.
- Bot integration completely functional in the UI.
- Ranking and History screens finished.
- Backend repositories cleaned of business logic (moved to services).
- Documentation entirely finished (Sections 10 and 12).


## Additional Tasks (if time allows)
- Add sound effects and other multimedia details to improve the game's feel.
- Complete the Turkish internationalization.