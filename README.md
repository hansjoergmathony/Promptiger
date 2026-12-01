PrompTiger Studio

PrompTiger Studio ist ein strukturierter Prompt-Builder, Format-Encoder und Prompt-Linter für präzisere Ergebnisse mit großen Sprachmodellen (LLMs). Die Anwendung läuft direkt im Browser (ohne Pflicht-Login und ohne eigenen Server-Backend) und eignet sich für die Veröffentlichung als einzelne index.html über GitHub Pages.
Features im Überblick
Vier bewährte Prompt-Frameworks:
- RTF (Role · Task · Format) – für schnelle Alltagsaufgaben und klare Arbeitsanweisungen.
- CO-STAR (Context · Objective · Style · Tone · Audience · Response) – für zielgruppengerechte Texte, Marketing und Kommunikation.
- CRISPE (Capacity · Insight · Statement · Personality · Experiment) – für kreative Brainstormings, Strategien und Varianten.
- Chain-of-Thought (CoT) (Problem · Constraints · Step-by-Step Reasoning) – für Analyse, Architektur, Logik und Programmierung.

Praxisbeispiele & Quick-Chips: Jedes Framework bringt fertige Beispieltexte und klickbare Textbausteine mit.

Qualitäts- & Leitplanken-Modifikatoren: Zuschaltbare Regeln wie Rückfragen erlauben, Anti-Halluzination, Direkter Start und Selbstkritik-Check.

Fünf Ausgabeformate / Kodierungen:
- Fließtext
- Markdown
- XML-Tags (besonders geeignet für strukturierte System-/Claude-Prompts)
- JSON
- Base64 / Share-Link (kodiert den aktuellen Prompt-Zustand in der URL)

Echtzeit Prompt-Linter: Bewertet den aktuellen Entwurf (0–100) und weist auf fehlende Bausteine oder vage Formulierungen hin.
Lokale Prompt Lib: Speichert eigene Vorlagen lokal im localStorage des Browsers inkl. Suche, Framework-Filter und JSON-Backup-Export.

Bring Your Own Key (BYOK): Optionale KI-Funktionen (Magic Expand, KI-Framework-Finder und Live-Test) funktionieren mit deinem eigenen API-Key (Google Gemini, OpenAI oder Anthropic Claude). Alle lokalen Funktionen laufen auch komplett ohne API-Key.

Datenschutz & Speicherung
Kein Backend / Kein Pflicht-Account: PrompTiger Studio speichert deine Prompts (Prompt Lib) sowie optional deinen BYOK-API-Key ausschließlich lokal im localStorage deines Browsers.
Hinweis zu API-Keys: Nutze die lokale Speicherung von API-Keys nur auf vertrauenswürdigen, privaten Geräten – nicht auf öffentlichen oder fremden Computern. Bei API-Nutzung gelten die jeweiligen Nutzungs- und Preisbedingungen des gewählten Anbieters.
Veröffentlichung auf GitHub & GitHub Pages (index.html)
Erstelle ein neues Repository auf GitHub (z. B. promptiger-studio) und setze es auf Public.
Lade deine index.html (sowie optional diese README.md) in das Root-Verzeichnis des Repositories hoch.
Öffne im Repository Settings → Pages.
Wähle unter Branch main und den Ordner / (root) und klicke auf Save.
Nach kurzer Zeit ist die App unter https://<dein-benutzername>.github.io/<repository-name>/ erreichbar.
Lokaler Start (ohne Build-Schritt)
Da die Standalone-index.html React, Tailwind CSS und Babel über öffentliche CDNs lädt, kannst du die Datei lokal in einem modernen Browser öffnen oder über einen kleinen lokalen Webserver starten, z. B.:
npx serve .

