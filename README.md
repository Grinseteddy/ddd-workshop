# Kein Code ohne Kontext – Workshop-Skills

Skills für den Workshop **„Kein Code ohne Kontext: wie Collaborative Modeling LLMs domänenfähig macht“**
(IT-Tage 2026, Frankfurt, Dr. Annegret Junker).

## Installation

### Claude App (Web oder Desktop)
1. Links in der Seitenleiste **Customize** bzw. **Plugins** öffnen.
2. **Add → Add marketplace → Add from a repository**.
3. `Grinseteddy/ddd-workshop` eingeben und hinzufügen.
4. Das Plugin **ddd-workshop-skills** installieren.

### Claude Code
```
/plugin marketplace add Grinseteddy/ddd-workshop
/plugin install ddd-workshop-skills@ddd-workshop
```

### Fallback: einzelne Skills hochladen
Falls Plugins in eurem Account gesperrt sind: im Ordner `zips/` liegt jeder Skill als ZIP.
In Claude unter **Customize → Skills → + → Create skill → Upload a skill** hochladen.

### Ohne Claude
Jede `SKILL.md` ist reines Markdown. Ihr könnt sie bei einem anderen LLM als Datei anhängen
oder als Anweisung einfügen. Skills mit Skripten funktionieren dann nur eingeschränkt.

## Enthaltene Skills

| Phase | Skill | Wofür |
|---|---|---|
| Domain Storytelling | `domain-story-critic` | Domain Story kritisch prüfen (Devil's Advocate) |
| | `domain-story-interpreter` | Domain Story in ein Prototyp-Briefing übersetzen |
| Visual Glossary | `visual-glossary-interpreter` | Visual Glossary lesen und in ein Domänenmodell übersetzen |
| | `domain-story-glossary-consistency` | Domain Stories gegen das Glossar prüfen |
| Prototyp | `prototype-from-domain-story-and-glossary` | Klickbaren Prototyp aus Story + Glossar bauen |
| | `webapp-style-extractor` | Styling aus einem Screenshot übernehmen (optional) |
| EventStorming | `domain-story-event-seeder` | Domain Events aus Domain Stories vorschlagen |
| | `event-storming-seeder` | Domain Events aus einer Prozessbeschreibung vorschlagen |
| | `event-storming-interpreter` | EventStorming-Board (Foto) auswerten |
| Schnittstelle | `openapi-spec-author` | OpenAPI-Spezifikation aus den Modellen ableiten |

In Claude Code werden die Skills mit Präfix aufgerufen, z. B. `/ddd-workshop-skills:domain-story-critic`.
In der Claude App reicht es meist, einfach zu beschreiben, was ihr tun wollt.
