# Meeting Minutes 8 – GAME Y

## Date
2026‑03‑19

## Participants
- Elena Quintes (UO269665@uniovi.es)
- David Alonso (UO300569@uniovi.es)
- Ceyda Tolunay (UO318869@uniovi.es)
- Marcos José Hernández (UO300022@uniovi.es)
- Lucas Uña García (UO302165@uniovi.es)
- Luis Sánchez De Posada (UO277488@uniovi.es) 

---

### General
- Few progress has been made on the project documentation, still working on it.
- The initial bot integration and game-saving functionality are complete and in the testing phase.
- The win/loss condition has been established, making the game fully playable.

### Backend
- Implementation of game saving is finished.
- Pending connection issues with the frontend have been resolved.
- Basic functionality for changing password, nickname, and avatar has been implemented.

### Frontend
- Bot functionality has been integrated, and progress has been made on the pre-game configuration menu.
- The internationalization system is mostly complete, with minor details left to polish.
- Design work has begun on the ranking and settings screens.

---

### General
- The pending task for everyone is the **final review of the documentation and the `README.md`** to ensure they reflect the current state of the project.

---

### Backend
- **DTOs**:
  - Implement `InputUser` (or a similar DTO for user data input).
  - Implement `InputRanking` for managing ranking data.
- **Bot/AI**:
  - Develop and integrate the **Minimax** algorithm.
- **User Functionality**:
  - Implement the functionality to **change the user's nickname**.
- **Code and API**:
  - **Update the API documentation** to reflect the latest changes.
  - **Extract the database queries** into a separate file (assigned to **[Lucas](UO302165@uniovi.es)**).
- **Testing**:
  - Develop the necessary **integration tests** (assigned to **[Ceyda](UO318869@uniovi.es)**).

---

### Frontend

#### UI/UX
- **Fix the display** and other pending visual issues.
- **Settings Menu**: Implement the settings screen.
- **User Profile**: Display actual user information on the profile instead of hardcoded data.

#### Functionality
- **Internationalization**: Finalize the translation of all components.
- **History and Ranking (WL-Rate)**:
  - Create the **match history page**.
  - Implement the **ranking screen**.
- **Chat**:
  - Implement **chat** functionality for games against both bots and other players.
- **Bots**:
  - Create a **bot endpoint** that allows passing parameters (e.g., to make it play against another bot).

---

## Testing
- **Backend integration tests** → **Ceyda**
- **Frontend tests** (general) → **Elena, Luis, and David** (shared responsibility).
- The goal is to ensure the stability of new features like ranking, chat, and nickname changes.

---

## IMPORTANT – For next week
- Documentation and `README.md` fully reviewed and updated.
- Nickname change functionality implemented and working.
- Ranking and match history screens visible and integrated.
- Minimax algorithm implemented in the backend.
- Backend integration tests with acceptable coverage.
- Significant progress on the chat implementation.
- Fix presentation problems with relative units.

---

## Additional Tasks (if time allows)
- Research UI/UX improvements for the main menu and the profile screen.
- Implementing optional features for the game Y
- Adapt the code to the specification
- Ensure the i18 internationalization and add Asturian and Turkish