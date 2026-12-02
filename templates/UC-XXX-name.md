# Use Case: [Name des Use Case]

## Overview

**Use Case ID:** UC-XXX
**Use Case Name:** [Name, wörtlich wie im Diagramm]
**Primary Actor:** [Rolle]
**Secondary Actors:** [weglassen, wenn keine]
**Goal:** [Beobachtbares Ergebnis, das der Akteur erreicht, und wozu]
**Trigger:** [Ereignis, das den Use Case startet]
**Status:** Draft
**Requirements:** [FR-XXX, NFR-XXX, C-XXX](../requirements.md)

## Preconditions

- [Bedingung, die das System vor dem Start sicherstellt]

## Main Success Scenario

1. [Akteur] [Handlung].
2. Das System validiert, dass [Bedingung] (BR-001).
3. Das System [Zustandsänderung].
4. Das System bestätigt [Ergebnis] gegenüber [Akteur].

## Alternative Flows

### A1: [Name der Bedingung]

**Trigger:** Das System stellt fest, dass [Bedingung] (step 2)
**Flow:**

1. Das System informiert [Akteur], dass [Inhalt der Meldung].
2. Der Use Case endet.

## Postconditions

### Success Postconditions

- [Zustand nach Erfolg]

### Failure Postconditions

- Es werden keine Teildaten gespeichert, der Zustand vor dem Use Case bleibt erhalten.

## Business Rules

### BR-001: [Name der Regel]

[Beschreibung der Regel; konfigurierbare Werte nur per Verweis auf Requirements/Constraints.]
