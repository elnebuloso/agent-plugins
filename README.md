# agent-plugins

Plugin-Marketplace für Agent-Plugins – Claude Code und mehr.

## Installation

Voraussetzung ist [Claude Code](https://claude.com/claude-code). Die Befehle gehen im Terminal
oder direkt in Claude Code als `/plugin …`.

Marketplace einmalig hinzufügen:

```bash
claude plugin marketplace add elnebuloso/agent-plugins
```

Danach Plugins installieren – immer mit `@elnebuloso`:

```bash
claude plugin install schicht@elnebuloso
claude plugin install schreibstube@elnebuloso
claude plugin install charter@elnebuloso
claude plugin install werkbank@elnebuloso
```

## Plugins

| Plugin | Beschreibung |
|---|---|
| [schicht](https://github.com/elnebuloso/agent-plugin-schicht) | Agent-Plugin für tägliche Workflows: Rituale und Werkzeuge rund um die Arbeit mit Agents. |
| [schreibstube](https://github.com/elnebuloso/agent-plugin-schreibstube) | Agent-Plugin zum Schreiben von Büchern: von der ersten Idee bis zum fertigen Manuskript. |
| [charter](https://github.com/elnebuloso/agent-plugin-charter) | Rules and skills for coding agents — pick the rules your project needs, installed as files you own. |
| [werkbank](https://github.com/elnebuloso/agent-plugin-werkbank) | Agent-Plugin für die Softwareentwicklung: Skills und Werkzeuge für die tägliche Arbeit am Code. |

## Aktualisieren

```bash
claude plugin marketplace update elnebuloso
claude plugin update schicht@elnebuloso
claude plugin update schreibstube@elnebuloso
claude plugin update charter@elnebuloso
claude plugin update werkbank@elnebuloso
```

## Neues Plugin aufnehmen

1. Plugin-Repo `elnebuloso/agent-plugin-<name>` mit `.claude-plugin/plugin.json` anlegen.
2. Eintrag in [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) ergänzen:

   ```json
   {
     "name": "<name>",
     "description": "…",
     "source": { "source": "github", "repo": "elnebuloso/agent-plugin-<name>" }
   }
   ```

3. Pushen – Nutzer sehen das Plugin nach `claude plugin marketplace update elnebuloso`.
