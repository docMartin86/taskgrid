# Ablauf einer Story

DRAFT -> REFINEMENT -> WAITING_FOR_PO -> READY_FOR_DEVELOPMENT -> IN_DEVELOPMENT -> IN_REVIEW -> WAITING_FOR_ACCEPTANCE -> DONE

BLOCKED ist aus jeder Phase möglich. CHANGES_REQUESTED führt zurück zu IN_DEVELOPMENT. Änderungen an Anforderungen oder Schnittstellen, die die genehmigte Story ändern, erfordern eine neue Revision und PO-Freigabe.

## Delegation
Orchestrator ruft User Story Agent und Repository Agent auf und reicht deren Ergebnisse gegenseitig weiter. Copilot-Subagents haben einen eigenen Kontext und kommunizieren über den Orchestrator; keine direkte Peer-to-Peer-Kommunikation voraussetzen. Alle fünf Experten sind eigenständige Custom Agents, aber nur Orchestrator ist im normalen Agenten-Picker sichtbar.

## Definition of Ready
- Story, Revision, PO-Entscheidungen und nicht enthaltene Funktionen sind festgelegt.
- Gherkin-Kriterien mit IDs AC01...; relevante Sonderfälle.
- Konkreter Vertrag, Dateibesitz, Tests und Risiken.
- Martin hat ausdrücklich die konkrete Revision freigegeben.

## Definition of Done
- Alle MUST-Kriterien nachgewiesen; Build und relevante automatisierte Tests erfolgreich.
- Unabhängiger Review APPROVED; erforderliche manuelle Geräteprüfung durch PO durchgeführt oder ausdrücklich als nicht freigegebener Rest dokumentiert (dann noch nicht DONE).
- Martin hat Story ausdrücklich abgenommen. Keine automatische Veröffentlichung.

## Sichere Ausführung
Standard: Test-first seriell, außer initiales Gerüst muss vorangehen. Parallelisierung nur nach Vertrag und disjunkten Pfaden; im gemeinsamen Worktree keine parallelen Builds. Maximal zwei Refinement-Runden ohne PO-Interaktion und drei Korrekturrunden nach Review. Es wird keine bezahlte Schnittstelle oder Cloud-Ressource angelegt.
Die Gates sind Prompt- und Prozessregeln, keine technisch unüberwindbaren Zugriffsgrenzen. Im Zweifel Toolaufrufe prüfen und Änderungen manuell genehmigen.
