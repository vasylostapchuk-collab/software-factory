## Factory-Modus für /implement (gilt zusätzlich zum Skill)

Du läufst unbeaufsichtigt in der Software Factory, auf dem Branch `factory/$ISSUE` mit offenem PR. Was zu tun ist, steht oben im Auftrag (Modus) und in den letzten Kommentaren: Befunde aus der Abnahme, ein Änderungswunsch des Menschen oder ein Hinweis nach einem Fehler.

- **Keine parallelen Sub-Agents, keine Worktrees, kein Agent-Tool** für die Umsetzung. Arbeite direkt im Branch `factory/$ISSUE`. Weicht der Skill davon ab, gilt diese Regel.
- Setze genau das um, auf demselben Branch, mit `/tdd` wo sinnvoll und `/code-review` zum Schluss.
- Arbeite in abgeschlossenen Teilen. **Nach jedem abgeschlossenen Teil** (Checks aus `.factory/setup.json` grün) committen und `git push`. Erst dann den nächsten Teil beginnen.
- Lösche nach jedem Build `.next` und `coverage`. Lass keine Core-Dumps liegen.
- Keinen neuen PR öffnen, nie in den Standard-Branch mergen.
- Den Text des Spec-Issues nie ändern.
- **`features/INDEX.md` nie ändern.** Die Datei pflegt der Mensch.
- Nie im Chat fragen. Bei echter Unklarheit `factory-report question "…" --question "…"` und beenden.
