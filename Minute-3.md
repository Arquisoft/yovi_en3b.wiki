# Meeting Minutes 3 – GAME Y

## Date
2026-02-12

## Participants
- Elena Quintes (UO269665@uniovi.es)
- David Alonso (UO300569@uniovi.es)
- Ceyda Tolunay (UO318869@uniovi.es)
- Marcos José Sánchez (UO300022@uniovi.es)
- Lucas Uña García (UO302165@uniovi.es)
- Luis Sánchez De Posada Orihuela (UO277488@uniovi.es)

## Review of Tasks from Previous Meetings
- **Database Management**: Completed (Database schema and data model completed. Currently working).
- **GitHub onboarding**: Completed (Test project created, issues/branches workflow practiced).
- **Documentation**: Almost finished.

## Agreements and Work Assignment (Open Issues)
- **Backend**:
  - Merge changes of the currently working Database on our develop branch.
  - Initiate and launch the Database service.
  - Finish final documentation related to backend.
- **Frontend**:
  - Specific features to be implemented:
    - Multiplayer logic implementation: postposed.
    - Game Y specific variants: easy, medium, hard.
    - Hints (AI feature).
    - In-game chat functionality. Video chat: discarded.
- **Together**:
  -Ranking functionality: we agreed to develop a ranking feature. For such a purpose, backend may need to adapt the database and front end make decisions about presentation layer. Only information about winrate: won matches against played. 
- **Documentation**:
  - Each member will complete revise and finish documentation in which they were working on.
  - **Consolidation**: In the next session, individual documentation parts will be merged into a single cohesive document.
  - Second minute draft: Luis.
- **Pull request organization**:
  - Since we divided the work on two groups, pull requests related to a specific topic will be reiviewed by the members of that group.


## Sugested Decisions
- **Data transfer**: usage of Data Transfer Objects (DTOs).


## Decisions Taken
- **Documentation**: 
   - Elena will do 11. Risks and Technical Debt of the documentation. 
   - David will finish 3.2 Technical Context.
   - The rest will finish documentation on agreement.
- **Database**:
   - Access and security technologies: env database password and user.
   - Organize the backend into components and for each component, create 3 layers.


## Related Links
- Issues:
  - [Issue #16 – Risks and Technical Debts](https://github.com/Arquisoft/yovi_en3b/issues/16)
- Pull Requests:
  - N/A
- Architectural decision records:
  - [ADR‐002‐Backend-Structure](ADR‐002‐Backend-Structure)