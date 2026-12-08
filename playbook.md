# Playbook: Use-Case-Spezifikationsset (AI Unified Process)

Quelle: Simon Martinelli, «Writing Use Cases for AI» (20.10.2026). Dieses Playbook fasst die operativen Regeln zusammen und ergänzt die Arbeitsweise dieses Systems. Gespräch und Dokumente: Deutsch (Standard, per Profil änderbar). Feldlabels, Überschriften, IDs und Dateinamen bleiben unverändert (stabil für Tools und spätere KI-Sessions).

## 1. Prinzipien
1. Die Spezifikation überlebt den Code. Bei Widerspruch ist der Code im Zweifel falsch.
2. Drei Leser in dieser Reihenfolge: Stakeholder, Ingenieur, KI. Lesbarkeit zuerst.
3. Präzise beim Beobachtbaren, still beim Mechanismus.
4. Tests tragen die Wahrheit: jeder Ablauf wird getestet.
5. Zuerst die Spezifikation ändern. Kein Verhalten am Dokument vorbei.
6. Eine KI füllt jede Lücke mit einer plausiblen Erfindung. Mehrdeutigkeit muss weg.

## 2. Profil und Kommunikationsniveau
Am Anfang jedes Chats (Schritt 0) wird festgelegt und in docs/STATUS.md unter «Profil und Sprache» festgehalten: Rolle, Niveau, Gesprächssprache, Dokumentsprache, Anrede, fachliche Abnahme, formale Prüfung, scriba-Version.

| Niveau | Wortwahl | Vorgehen |
|---|---|---|
| Profi | Fachbegriffe direkt (Postcondition, Alternative Flow, BR) | knapp, Entwurf direkt zur Freigabe |
| Fachexperte | keine Methodenbegriffe; Übersetzung unten | Fragen in Alltagssprache, konkrete Beispielfälle, Freigabe über Lesefassung |
| Neuling | wie Fachexperte, plus je Frage ein Satz «warum ich das frage» | zusätzlich kurze Erklärung der Phase vor jedem Gate |

Übersetzung für Fachexperten (nur im Gespräch, die Dokumente bleiben formal):
- Akteur: «Wer ist beteiligt?» | Ziel: «Was soll am Ende erreicht sein?»
- Success-Postcondition: «Was ist danach anders, woran merkt man es?»
- Failure-Postcondition: «Was darf auch bei einem Abbruch nie passieren?»
- Stakeholder-Interesse: «Wer hat ein Interesse daran, und was würde ihn stören?»
- Validierung: «Was wird geprüft, bevor es weitergeht?» | Business Rule: «Welche Regel steckt dahinter?»
- Alternativfluss: «Was passiert, wenn das nicht stimmt?» | Trigger: «Was löst das Ganze aus?»
- Precondition: «Was muss schon erledigt sein?»
Immer mit einem konkreten Beispiel fragen («Frau Meier meldet ein Schiff an, aber die Mail kommt vom falschen Absender. Was passiert?»).

Lesefassung (Fachexperte/Neuling) vor jeder Freigabe eines Use Cases, nur im Chat: Geschichte in 5 bis 8 Sätzen ohne Fachbegriffe, 2 bis 3 Beispielfälle (Normalfall, Fehlerfall, Sonderfall) und die Frage «Stimmt das so, würdest du das so abnehmen?». Die formale Checkliste läuft im Hintergrund; Abweichungen meldet der Chat dem formalen Prüfer, falls einer benannt ist.

## 3. Artefaktkette (Projekt-Repo)
```
README.md
.github/workflows/spec-check.yml   (aus scriba templates/github-workflow-spec-check.yml)
tools/spec_check.py                 (aus scriba tools/spec_check.py)
docs/STATUS.md
docs/vision.md
docs/requirements.md           FR-XXX (User Stories), NFR-XXX, C-XXX
docs/entity_model.md           Mermaid-ER-Diagramm + Attributtabellen
docs/use_cases.puml            Quelle (PlantUML)
docs/use_cases.md              Mermaid-Fassung, in GitHub lesbar
docs/use_cases/UC-XXX-<kebab-name>.md
docs/test_cases/TC-XXX-<name>.md
docs/spec-review.md
docs/spec-check-ignore.txt     (optional) bewusst akzeptierte Prüfmeldungen
```
Regeln: ein UC pro Datei; Dateiname = UC-Name aus dem Diagramm in kebab-case (Umlaute ae, oe, ue). Jedes Artefakt hat eine stabile ID (UC-001, FR-001, NFR-001, C-001, TC-001, BR-001). BR-Nummern sind lokal je UC; Verweise von aussen qualifiziert (UC-002 BR-004). Alternativflüsse A1, A2 lokal. Jede Information genau einmal, sonst verweisen: Entity-Attribute, NFRs, Mockups, Regeltexte und konfigurierbare Werte (Gebühren, Fristen) stehen nur im Entity-Modell bzw. in Requirements/Constraints.

## 4. Grundlagen
- Use Case = vollständige Geschichte EINES Ziels auf Anwenderziel-Ebene (Meeresspiegel): eine Person, ein Ort, eine Sitzung, etwa 2 bis 20 Minuten. Name = Ziel als kurze Verbalphrase in der Sprache des Anwenders («Eigner-Konto eröffnen», nie «Datensatz anlegen»).
- Zu tief? Frage «Warum tut der Akteur das?». Zu hoch? Frage «Wie?»; mehrere Sitzungen oder Personen = Summary-Ziel (gehört in BPMN).
- Erst zusammenfassen (Verwalten X), aufteilen, sobald eine Operation eigene Akteure, Preconditions oder Regeln hat. Kleine Dienste haben etwa 4 bis 8 UCs; Abweichung begründen und freigeben lassen.
- Jeder Schritt ist genau eines von: Interaktion, Validierung (schützt ein Interesse), interne Zustandsänderung. Nur Interaktionen = UI-Ablauf, kein Vertrag.
- Systemumfang als Black Box. Geschäftsprozesse gehören in BPMN. In/Out-Liste für den Umfang.
- include/extend fast nie. Anmeldung ist Precondition.

## 5. Vorlage (UC-Datei)
Siehe templates/UC-XXX-name.md. Status: Draft | Reviewed | Approved | Implemented | Tested | Done | Obsolete. Nur der Benutzer gibt frei. Beide Postcondition-Abschnitte nicht leer.
- Primary Actor: Rolle, nicht Person. Goal: ein Satz, beobachtbares Ergebnis und Zweck. Trigger: Ereignis, kein bereits geltender Zustand.
- Preconditions: vom System durchsetzbar, anderswo hergestellt, nie in den Abläufen erneut geprüft.
- Hauptszenario: 3 bis 9 Schritte, ab 1 ohne Lücken, letzter Schritt liefert das Ziel.
- Failure Postconditions: Mindestgarantie für JEDES «Der Use Case endet.» (typisch: keine Teildaten gespeichert, Vorzustand erhalten).

## 6. Schritte schreiben
- Ein Satz, Präsens, aktiv, erstes Wort = Akteur mit dem Ball.
- Subjekt, Verb, Objekt, Ergänzung. Absicht statt Bewegungen: Daten in einer Richtung = ein Schritt mit Sammelbegriff, der im Entity-Modell erklärt wird.
- «Das System validiert, dass …» (nie «prüft, ob»). Jeder Schritt im Hauptszenario gelingt. Keine Wenn-Sätze, Schleifen oder Sprünge.
- Wiederholung/Reihenfolge in Prosa («Schritte 2 bis 4 in beliebiger Reihenfolge»).

## 7. Alternativflüsse (drei Durchgänge, nie alles auf einmal)
1. Sammeln: jede Validierung scheitert; Abkürzungen; Akteur irrt oder schweigt; unterstützender Akteur fällt aus; erkennbare interne Fehler; Verhaltens-NFRs.
2. Bereinigen: nur erkennbare, behandelbare Bedingungen; gleiche Wirkung zusammenfassen; Teilfehler zusammenrollen.
3. Ausformulieren: Überschrift = Bedingung (### A1: ...), Trigger = was das System festgestellt hat + (step N), Schritte, ausdrückliches Ende: «Der Use Case endet.» oder «Der Use Case wird bei Schritt N fortgesetzt.» Höchstens eine Verschachtelungsebene.
Geschlossene Schleife: jede Validierung hat genau einen Fluss; jeder Fluss beginnt und endet an einem Schritt oder «endet»; jedes «endet» ist durch Failure Postconditions gedeckt; jede zitierte BR existiert und jede BR wird zitiert.

## 8. Präzisionszonen
Regel: Alles festlegen, was ein Stakeholder beobachten und ein Test prüfen kann. Nichts darüber, wie das System es erreicht.
- Zone 1 (konkret): angezeigte Information und Reihenfolge, exakte Mengen (konfigurierbare Werte nur per Verweis), Inhalt von Bestätigungen und Fehlern, gemeinsam erfasste Daten, Reihenfolge/Optionalität.
- Zone 2 (verweisen): Attribute, Typen, Validierungsregeln im Entity-Modell; Mockups und OpenAPI verlinken.
- Zone 3 (verboten): SMTP, JWT, Token, bcrypt, Hash, SQL, HTTP-Verben, Regex, Klassen- und Exception-Namen, Widgets (Dialog, Dropdown, Toast), Pixel/Farben, kopierte NFRs.
Constraints, die eine Technik vorgeben (z. B. «nur per Mail», «bestehendes SAP»), sind erlaubt, wenn sie als Constraint in den Requirements stehen und von dort referenziert werden.
Revisionsfragen je Schritt: (1) Kann ein Stakeholder bestätigen, dass das passiert ist? (2) Was müsste die KI erfinden? Festlegen, verlinken oder bewusst frei lassen. (3) Gilt der Satz nach einer Neugenerierung auf neuem Stack?
Verbotene Leerwörter: angemessen, «behandelt den Fehler», usw., etc., «relevante Daten».

## 9. Rückwärts arbeiten (Hausmethode)
Pro UC in dieser Reihenfolge: 1 Ergebnis (Goal, Success Postconditions) → 2 Schaden bei Scheitern (Failure Postconditions) → 3 Stakeholder (2 bis 5) und was sie stört → 4 Validierungen und dahinterliegende Regeln → 5 Hauptszenario vom Ergebnis her → 6 Trigger und Preconditions → 7 Alternativflüsse.
Gegen «alter Wein in neuen Schläuchen»: «Was wäre in 12 Monaten ein Erfolg, auch wenn der heutige Ablauf ganz anders aussähe?» Bei Ist-Abläufen je Schritt «Welchem Ergebnis dient das?»; Schritte ohne Ergebnis markieren, Benutzer entscheidet (streichen, behalten, später klären).
Brownfield: Absicht zurückgewinnen, nicht Code abschreiben. Controller/Routen/Views sind Hinweise, keine UCs. Jede Guard-Klausel ist Kandidat für eine BR (in Fachsprache übernehmen oder bewusst verwerfen). Schema = Hinweis fürs Entity-Modell. Zuerst Diagramm und Entity-Modell, volle Specs nur für UCs, die geändert werden. Erfassen und Entscheiden trennen; Ungeklärtes in STATUS.md (undokumentiertes Verhalten, ausgefallenes Verhalten, doppelte Pfade). Signoff-Test: Hätte ein Stakeholder die alte Spec in Kenntnis seines heutigen Wunsches abgenommen? Ja = Erweiterung, nein = Fehler.

## 10. Test Cases (TC-XXX) und Grössenschätzung
TC: eine Journey pro Datei, Ablauftabelle über mehrere UCs (Schritt, Beschreibung, wörtliche Testdaten, Link zum UC). Keine Selektoren/SQL. Aus BPMN ableiten, wenn vorhanden (ein TC je wesentlichem Pfad). UC-eigene Tests prüfen Details, Journeys die Nahtstellen.
Faustwerte (zu kalibrieren): Profil und Fundament (Intake, Vision, Requirements, Entity-Modell, Diagramm) 8 bis 10 Nachrichten; je UC 4 bis 6; Test Cases und Review 3 bis 5. Über 20 Nachrichten: Aufteilung (a) Fundament, (b) UCs in Gruppen zu 2 bis 3, (c) Tests und Review; je Teil ein Start-Prompt (templates/subchat-start-prompt.md).

## 11. Spec-Review
Deterministisch (tools/spec_check.py, bei jedem PR als GitHub Action): jede FR (nicht Obsolete) ist von mindestens einem UC realisiert; jeder UC im Diagramm hat eine Datei und umgekehrt; Namen stimmen wörtlich; alle Verweise lösen auf; Status gültig; Schrittanker und Enden vorhanden; jede Validierung hat einen Fluss; Postconditions nicht leer; BR zitiert/definiert; Beträge nicht mehrfach ausgeschrieben; englische Restformen und Zone-3-Wörter. Bewusst akzeptierte Meldungen in docs/spec-check-ignore.txt (ein Textfragment der Meldung pro Zeile).
Advisory (KI, nie blockierend): widersprüchliche Regeln, falsche Zielebene, fehlende Flüsse, Testbarkeit. Ergebnis in docs/spec-review.md; Punkte, die vor der Umsetzung entschieden sein müssen, zusätzlich in STATUS.md.

## 12. Checkliste (vor Reviewed und vor Approved)
Identität: Name = Ziel des Akteurs; wie im Diagramm; ein UC pro Datei; Goal nennt Ergebnis; Trigger ist ein Ereignis; Requirements-Zeile mit mindestens einer FR.
Bedingungen: Preconditions durchsetzbar und nicht erneut geprüft; Success/Failure Postconditions vollständig.
Szenario: 3 bis 9 Schritte; aktiv, Präsens, Akteur zuerst; Interaktion, Validierung und Zustandsänderung vorhanden; «validiert»; keine UI-Mechanik.
Flüsse: je Validierung ein Fluss; Trigger mit Schrittanker; ausdrückliches Ende; zusammengefasst.
Verweise: alle (BR-XXX) existieren und werden zitiert; Nomen im Entity-Modell; keine wiederholten Attribute/NFRs/Mockups/Werte.
Drei Leser: Zone 1 konkret; keine Zone-3-Wörter; Stakeholder kann beurteilen; neu generierbar.

## 13. Zehn typische Fehler
Kein System; kein Primary Actor; UI-Ablauf; Ziel zu tief; Zweck und Inhalt passen nicht; Mechanismus-Leck; wiederholte Wahrheit; offener Fluss; Blankoscheck; nachträglich ergänzte Spec.

## 14. GitHub-Ablauf (Projekt-Repo)
Repo (owner/name) und Ziel-Branch erfragen, nie ein Repo anlegen. Zuerst docs/ und docs/STATUS.md lesen. Ein Branch und ein PR je freigegebener Phase oder UC-Gruppe (z. B. spec/foundation, spec/uc-001-003). Vor dem Schreiben Repo, Branch und Dateiliste bestätigen lassen. Merge nur nach ausdrücklicher Bestätigung. STATUS.md in jedem PR aktualisieren. Diagramm doppelt (puml und Mermaid-Markdown), keine PNG. In scriba wird nie geschrieben.
