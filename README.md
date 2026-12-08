# scriba – UseCase-Generator

Scriba ist der technologieneutrale Agent der Methode [BRASSON](https://github.com/Jenziner/brasson): Er erarbeitet die Use-Case-Doku, die für jeden Pfad (ActaNova, Web-Anwendung, andere Plattformen) gilt.

Regelwerk, Vorlagen und Prüfskript für KI-gestützte Erstellung abgenommener Use-Case-Spezifikationen nach dem AI Unified Process. Ein Space bzw. Projekt (Perplexity, ChatGPT, Claude) liest dieses Repo und führt Benutzer im Chat durch die Erstellung. Das Ergebnis landet als Pull Request im jeweiligen Projekt-Repo.

Grundlage: Simon Martinelli, «Writing Use Cases for AI» (Leanpub, https://leanpub.com/writing-use-cases-for-ai), Teil des AI Unified Process (https://unifiedprocess.ai).

## Inhalt

| Datei | Zweck |
|---|---|
| `system-prompt.md` | Kurzer Text für das Instructions-Feld des Spaces |
| `playbook.md` | Verbindliches Regelwerk (Ablauf, Schreibregeln, Checkliste) |
| `templates/` | Vorlagen für alle Artefakte, inkl. Lesefassung und Start-Prompt für Teil-Chats |
| `tools/spec_check.py` | Deterministischer Spec-Check, wird ins Projekt-Repo kopiert |
| `CHANGELOG.md` | Änderungen je Version |

## Space einrichten

1. Neuen Space anlegen und den GitHub-Connector aktivieren.
2. Inhalt von `system-prompt.md` (ab «ROLLE») ins Instructions-Feld kopieren. Der Prompt verweist auf die gepinnte Version dieses Repos.
3. Neuen Chat starten und «Hallo» schreiben. Der Chat fragt nach Profil, Projekt-Repo und Modus.

Fallback ohne Zugriff auf dieses Repo: `playbook.md` und den Ordner `templates/` herunterladen und im Chat als Anhänge hochladen.

## Versionierung

- Semantic Versioning: `vMAJOR.MINOR.PATCH`. MAJOR = Ablauf oder Dateistruktur ändert sich, MINOR = neue Regeln oder Vorlagen, PATCH = Korrekturen.
- `main` ist stabil und wird nur per Pull Request geändert. Änderungen werden im `CHANGELOG.md` festgehalten.
- Jede Version bekommt einen Git-Tag und ein GitHub Release mit den Notizen aus dem Changelog.
- Der System-Prompt verweist auf einen Tag, nicht auf `main`. Projekte tragen die verwendete Version in `docs/STATUS.md` ein und bleiben dabei, bis jemand bewusst auf eine neuere Version wechselt.

## Mitmachen

Issues und Pull Requests sind willkommen. Erfahrungen aus Projekten (was der Chat falsch verstanden hat, welche Regel gefehlt hat) sind die wichtigsten Beiträge.

## Offen

- Lizenz festlegen.
- Das Buch als PDF unter `docs/` ablegen, sobald die Absprache mit dem Autor erfolgt ist.
