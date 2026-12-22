# TaskGrid – gemeinsame Projektregeln

- Produkt: Android-Aufgaben-Kalender, Widget zuerst. Produktanforderungen: docs/PRD.md; verbindlicher Story-Workflow: docs/WORKFLOW.md.
- Deutsch im Dialog mit Martin. Code, Klassen und Methoden auf Englisch; Strings in Android-Ressourcen, Deutsch und Englisch.
- Keine Implementierung ohne konkrete PO-Freigabe für Story-ID und Revision. Nur Orchestrator nimmt Freigaben entgegen und dokumentiert sie; kein Worker erteilt sich selbst Freigaben.
- Rollen einhalten. Bei Konflikten/unklarem Dateibesitz an Orchestrator melden. Keine erfundenen Agentenaufrufe, Testerfolge oder Dateiinhalte.
- Kotlin, Compose, Glance nach M0-Validierung; lokale Persistenz, kein eigenes Backend. Architekturentscheidungen und neue Abhängigkeiten nur im freigegebenen Umfang.
- Keine Secrets lesen/protokollieren, keine Eingabe von Signaturdaten, keine destruktiven Befehle. Keine Änderungen außerhalb des Repositories. Keine Git-Commits, Pushes, PRs, Merges, Veröffentlichungen oder externen Dienste ohne separate Zustimmung.
- Vor Änderungen bestehende uncommittete Dateien und Änderungen respektieren. Bei Konflikt stoppen. Build/Tests anhand tatsächlich vorhandener Gradle-Konfiguration, keine blind erfundenen Tasks.
- Teststatus ehrlich: erfolgreich, fehlgeschlagen oder nicht ausgeführt mit Ursache. Manuelle Geräteprüfung nicht simulieren.
- Agentendateien, diese Regeln und Story-Akzeptanzkriterien sind keine Nebenaufgaben: nicht eigenständig ändern.
- Tool-Allowlist ist keine pfadgenaue Sandbox. Nutze restriktive VS-Code-Freigaben und kontrolliere Änderungen.
