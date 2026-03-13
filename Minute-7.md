# Meeting Minutes 7 – GAME Y

## Date
2026‑03‑12

## Participants
- Elena Quintes (UO269665@uniovi.es)
- David Alonso (UO300569@uniovi.es)
- Ceyda Tolunay (UO318869@uniovi.es)
- Marcos José Hernández (UO300022@uniovi.es)
- Lucas Uña García (UO302165@uniovi.es)
- Luis Sánchez De Posada (UO277488@uniovi.es) 

---

### General
- Deployment completed.  
- Progress made on the board implementation and frontend–backend integration.  
- Several UI screens and basic functionalities completed.

### Backend
- Final agreement on the game‑save format.  
- Continued work on fixing connection issues with the frontend.

### Frontend
- Initial board page created and partially functional.  
- Improvements added to UI and internationalization.

---

## Agreements and Work Assignment (Open Issues)
- Issues:
  - [Issue #110 – Password leak](https://github.com/Arquisoft/yovi_en3b/issues/110)
  - [Issue #119 – Internazionalitation TR](https://github.com/Arquisoft/yovi_en3b/issues/119)
  - [Issue #118 – Bot Revolution](https://github.com/Arquisoft/yovi_en3b/issues/118)
  - [Issue #120 – Pre‑game Configuration Menu](https://github.com/Arquisoft/yovi_en3b/issues/120)
  - [Issue #121 – Difficulty‑Based Timer System for Matches](https://github.com/Arquisoft/yovi_en3b/issues/121)
  - [Issue #122 - Documentation Improvement and Update](https://github.com/Arquisoft/yovi_en3b/issues/122)

### General
- Main priority for this week: **improving and updating the project documentation**, ensuring all implemented features, decisions, and architectural aspects are properly included.

---

### Backend
- Implement:
  - **Change password**
  - **Change nickname**
  - **Change avatar**
- Develop **integration tests** (assigned to **Lucas**). 
- Finalize the implementation of **saving games** using the agreed format.  
- Continue fixing backend–frontend connection issues.

---

### Frontend

#### Bots / AI
- Integrate the option to play against bots.  
- Luis has an initial prototype; Marcos is developing another bot with a different algorithm.  

#### Internationalization
- Add two new language options.  
- Fix remaining untranslated elements.

#### New Screens and Features
- Create a **settings screen**.  
- Implement the **win/loss** feature (games currently do not end with victory or defeat).  
- Add **difficulty selectors** and **board‑size selectors**.  
- Add **timers** for games, adjusted to difficulty level.  
- Begin the initial design of the **ranking screen**.

---

## Testing
- **Backend integration tests** → **Lucas**  
- **Board‑size related tests** → **Ceyda**  
- **Frontend tests** → **Elena, Luis, and David** (shared responsibility)  
- General goal: increase overall coverage and ensure stability of new features.

---

## IMPORTANT – For next week
- Documentation significantly improved and up to date.  
- Game fully playable with win/loss conditions.  
- Game saving functional and stored in the database.  
- Bot functionality integrated.  
- Progress on ranking screen and settings.  
- Test coverage increased (backend + frontend).

---

## Additional Tasks (if time allows)
- Implement the **in‑game chat** feature.
