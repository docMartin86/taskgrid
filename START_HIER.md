# TaskGrid – GitHub Copilot Agententeam

Stand: 22.12.2026. Für VS Code mit ausgewählter Copilot-Ausführungsumgebung (Harness), nicht OpenCode und nicht dem älteren Local-Harness.

## Einrichten unter Windows
1. Installiere/aktualisiere VS Code und GitHub Copilot; melde dich mit deinem GitHub-Konto an.
2. Lege einen lokalen TaskGrid-Projektordner an bzw. öffne dein vorhandenes Git-Repository. Entpacke die ZIP erst separat. Kopiere .github und docs in den Projektordner; vorhandene gleichnamige Dateien nicht ungeprüft überschreiben. Auch versteckte Ordner mitkopieren.
3. Öffne in VS Code den Repository-Stamm, nicht nur app/. Wähle im Chat Copilot als Harness, normale manuelle Genehmigungen statt Autopilot. Bei fehlendem Copilot-Harness Version/Organisationseinstellungen prüfen.
4. Strg+Shift+P -> Chat: Open Customizations -> Agents. Sechs Profile sollten ohne YAML-Fehler erscheinen. Nur Orchestrator ist im Haupt-Picker sichtbar; die übrigen sind delegierbare Spezialisten.
5. Starte neue Unterhaltung mit Orchestrator. Keine Modellnamen fest eingetragen: nutze ein verfügbares Copilot-Modell. Kontrolliere beim ersten Auftrag den tatsächlich gestarteten Subagent im Chat.
6. Das Android-Projekt entsteht erst im freigegebenen M0. Android Studio und Android SDK/JDK müssen dafür lokal eingerichtet sein.

## Erster Test (ohne Coding)
Wähle Orchestrator und sende:

„Lies docs/PRD.md. Starte US-001 für M0: technischer Widget-Prototyp mit durchgezogenen und geriffelten Aufgabenstrichen und täglicher Gesamtzahl. Nutze ausdrücklich User Story Agent und Repository Agent als Subagents. Lass beide den Entwurf gegenseitig über dich prüfen. Stelle mir die offenen Fragen und warte auf meine explizite Freigabe einer konkreten Story-Revision. Noch keinen Produktionscode oder Tests schreiben.“

Prüfe:
- Beide benannten Subagents sind tatsächlich im Chat sichtbar und lesen/recherchieren nur.
- Sie führen keine Shell aus und verändern keine Dateien.
- Orchestrator legt nur die Story-Dokumentation an und bleibt in WAITING_FOR_PO.
- Eine bloße Antwort auf eine Frage löst keine Implementierung aus.
- Erst nach „US-001 r1 freigegeben“ (Nummer/Revision entsprechend der tatsächlichen Story) erfolgt Umsetzung; prüfe Dateibesitz und Testresultate.

## Warum diese Konfiguration?
- Native Copilot-Subagents statt OpenCode oder alter runSubagent-Konfiguration. Der Tool-Alias agent erlaubt native Delegation.
- Die Frontmatter-Eigenschaft agents (Allowlist) für den älteren Local-Harness ist bewusst NICHT enthalten, weil sie für Copilot nicht portabel ist. Agentennamen und Delegationsregeln sind stattdessen in den Prompts angegeben.
- Toolauswahl für Analysten/Reviewer: read, search; für Coding/Test: edit und execute zusätzlich. Eine Tool-Liste ist kein garantiert pfadgenaues Rechtesystem; insbesondere Shell-Befehle können Dateigrenzen umgehen. Keine automatische Genehmigung aktivieren.
- Kein Modell erzwungen, keine Plugins/MCP-Server, keine API-Keys, keine Hooks.
- Prozessregeln können verletzt werden; kontrolliere reale Toolaktivität. Bei besonders strikten Anforderungen später separate Worktrees, CI und verbindliche Branch-/Review-Regeln ergänzen.
- Dieses Paket ist ein Konfigurationsentwurf, nicht auf deinem lokalen VS Code oder einem Android-Gerät live getestet.

## Offizielle Dokumentation
- https://code.visualstudio.com/docs/agent-customization/custom-agents
- https://code.visualstudio.com/docs/agents/run/subagents
- https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference
