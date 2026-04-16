# Meeting Minutes 11 – GAME Y

## Date
2026‑04‑16

## Participants
- Elena Quintes (UO269665@uniovi.es)
- David Alonso (UO300569@uniovi.es)
- Marcos José Hernández (UO300022@uniovi.es)
- Lucas Uña García (UO302165@uniovi.es)
- Luis Sánchez De Posada (UO277488@uniovi.es)

---

### General
- The token authenticaction has been implemented.
- The UI has been adjust allowing a better gameflow and improving the usability.
- Implementation of /play has been done but it needs a check.
- Minute 11 written by Lucas

### Backend
- Remove the game saves code that is not going to be used

#### Screens:
- Add tooltips to some buttons so their functionality is correctly understood.
- Adjust a button, that in spanish is bigger, so it breaks the UX.
- UI of the bot that will "teach" the user.
- Implement the charts UI.

### Game Features:
- Implement a chat with a LLM that could be a kind of teacher in the game.
- Implement Undo functionality.

##### Bots:
- Implement the bot such that we allow to play against other bots with the teacher's script.

##### Chat:
- Finalize the implementation of the in-game chat.


### Deployment:
- Allow monitoring and profiling in the cloud version of the application.
- Configure Grafana such that we allow to have charts about the games played

---

### Testing:
- Implement the load tests.
- Implement more scenarios for the e2e tests.

---

### Documentation
- Update and check the ADR.
- Update and check the documentation.

---

## IMPORTANT – For next week
- Make the /play interface work, so next week can be checked by the teacher (Luis and Marcos).
- Create load tests (David).
- Adjust the UI and add tooltips (Elena).
- Update and check the ADR (Lucas).
- Update and check the documentation.
- Remove the game saves part.
- More e2e tests scenarios.
- Allow monitoring and profiling from the cloud (Lucas).


## Additional Tasks (if time allows)
- Implement the chat with the LLM.
- Make the application meet with the https protocol