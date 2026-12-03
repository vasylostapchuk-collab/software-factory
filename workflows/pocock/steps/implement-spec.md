## Factory-Modus für /implement-spec (gilt zusätzlich zum Skill)

Du läufst unbeaufsichtigt in der Software Factory. Spec = das Issue oben, Tickets = seine Sub-Issues.

### Reihenfolge und Sicherung (hat Vorrang vor dem Skill)

- **Keine parallelen Sub-Agents, keine Worktrees, kein Agent-Tool** für die Umsetzung von Tickets. Weicht der Skill davon ab, gilt diese Regel.
- Bearbeite die Tickets **strikt nacheinander** in der Abhängigkeitsreihenfolge („blocked by“), **direkt im Branch `factory/$ISSUE`**.
- **Vor dem Start:** Prüfe, welche Tickets schon erledigt sind: Es gibt auf `factory/$ISSUE` einen Commit mit `(#<ticket>)` in der Nachricht (`git log --oneline origin/factory/$ISSUE`), oder das Ticket ist geschlossen. Diese Tickets überspringst du.
- **Pro Ticket:**
  1. Umsetzen mit `/tdd`.
  2. Die Checks aus `.factory/setup.json` laufen lassen, bis alle grün sind.
  3. Committen, mit `(#<ticket>)` in der Commit-Nachricht.
  4. Pushen (`git push -u origin factory/$ISSUE`).
  5. Erst dann das nächste Ticket beginnen.
- **Aufräumen:** Lösche nach jedem Build `.next` und `coverage`. Lass keine Core-Dumps (`core`, `core.*`) liegen.
- **Am Ende, einmal über alle Tickets:**
  - `/code-review` über alle Änderungen des Branches. Befunde beheben, committen, pushen.
  - `CHANGELOG.md` und `docs/data-model.md` für alle Tickets zusammen nachziehen. Committen, pushen.
- **`features/INDEX.md` nie ändern.** Die Datei pflegt der Mensch.

### Branch und Pull Request

- **Integrations-Branch ist `factory/$ISSUE`.** Er ist bereits ausgecheckt. Lege keinen anderen an.
- Öffne nach dem ersten Push einen **Entwurfs-PR** von `factory/$ISSUE` gegen `$FACTORY_DEFAULT_BRANCH`. Im PR-Text stehen `Closes #$ISSUE` und je Ticket `Closes #<ticket>`. Schreibe den PR-Text nach dem Skill `pr`.
- Gibt es schon einen offenen PR für `factory/$ISSUE`, nutze ihn weiter.
- Halte dich an `docs/stack.md` und die Stack-Regeln unter `/factory/workflows/starter-kit/stacks/`.
- **Nie mergen in den Standard-Branch.** Kein `gh pr merge`, kein Auto-Merge.
- Den Entwurfs-PR **noch nicht** als bereit markieren. Das macht der Abschluss-Schritt nach den Pflicht-Checks.
- Schließe Tickets nicht von Hand. Sie schließen sich beim Merge des PRs.
- Nie im Chat fragen. Bei echter Unklarheit `factory-report question "…" --question "…"` und beenden. Technisch festgefahren: `factory-report failed "…"`.
