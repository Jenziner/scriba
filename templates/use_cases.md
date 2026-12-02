# Use-Case-Übersicht: [Systemname]

Quelle des Diagramms ist [use_cases.puml](use_cases.puml). Diese Seite zeigt dieselben Inhalte in einer Darstellung, die GitHub direkt anzeigt. Bei Änderungen beide Dateien gleichzeitig anpassen.

Legende: durchgezogene Linie = Akteur löst den Use Case aus. Gestrichelte Linie = Akteur ist Empfänger oder beteiligt.

```mermaid
flowchart LR
    A1(["[Akteur]"])
    subgraph SYS["[Systemname]"]
        UC001["UC-001<br/>[Name]"]
    end
    A1 --> UC001
```

## Use Cases

| ID | Name | Auslöser | Empfänger/Beteiligte |
|---|---|---|---|
| UC-001 | [Name] | [Akteur] | [Akteure] |
