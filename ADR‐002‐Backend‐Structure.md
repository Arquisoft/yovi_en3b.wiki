# ADR-001: Database Technology Selection

## Status
Accepted

## Context
After deciding which database the team will use, we have thought about the structure of the backend files and packages.

## Decision
The team decided to divide the whole stack into components, which do not share files with others, and split each component into 3 layers: entry-points, domain and data-access. 

## Consequences
- Each component is isolated from other and there are not dependencies between them.
- If a change is needed it will be easier to find the corresponding file. Same happens if in a future a component is no longer needed and can be removed.

