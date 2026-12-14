# Vertriebs-Skill

Zwei Skills für Claude, als ein Plugin: vom ersten Lead bis zum unterschriebenen Angebot. Der **Lead-Finder** sucht in sozialen Medien nach Menschen, die gerade über genau das Problem reden, das du löst, und schreibt ihnen mit ihren eigenen Worten. Der **Vertriebs-Skill** übernimmt ab da: Er recherchiert Kunden vor dem Erstgespräch, macht aus Notizen ein Angebot mit drei Paketen, rechnet deinen Mindestpreis aus, fasst nach, ohne zu nerven, schreibt Kaltakquise-Nachrichten und sagt dir jeden Morgen, wen du heute anschreiben musst. Der Einwand-Trainer spielt deinen schwierigsten Kunden, im Chat oder als echter Anruf, und zeigt dir danach, wo du eingeknickt bist. Kostenlos, MIT-Lizenz.

| Modul | Was es macht |
| --- | --- |
| **Lead-Finder** (eigener Skill, `/lead-finder`) | Du gibst deine Website ein. Claude sucht auf Instagram, TikTok, LinkedIn, X, Facebook und Reddit nach passenden Leads, notiert Problem, Wunsch und Einwand in ihren exakten Worten, findet die Kontaktadresse und schreibt eine Nachricht, die mit ihrem Zitat beginnt. Auf dein Okay verschickt Claude sie. Die Leads landen danach im Pipeline-Sheet. |
| **Gesprächsvorbereitung** | Firmensteckbrief aus Website, Stellenanzeigen, News und Bewertungen, dazu die richtigen Fragen fürs Erstgespräch. |
| **Angebot** | Aus Gesprächsnotizen oder Sprachmemo wird ein Angebot mit drei Paketen, Ausgangslage in den Worten des Kunden und klarem nächsten Schritt. |
| **Preis-Kalkulator** | Aus Wunschgehalt, Kosten, Urlaub und Auslastung wird dein Mindest- und Zielstundensatz. Ein kleines Skript rechnet, nicht Claude im Kopf. |
| **Nachfassen** | Drei Nachrichten an Tag 3, 7 und 14, jede mit einem eigenen Anlass statt „wollte nur mal nachhaken“. |
| **Einwand-Trainer** | Claude spielt den Kunden: „zu teuer“, „ich muss noch überlegen“. Danach bekommst du eine Note, die Stelle, an der du eingeknickt bist, und bessere Antworten. |
| **Kaltakquise** | Für jede Firma auf deiner Liste ein echter Aufhänger und eine kurze Nachricht. Mit Hinweis, wo E-Mail-Werbung in Deutschland Grenzen hat. |
| **Einwand-Trainer am Telefon** | Derselbe Kunde als Sprachagent bei ElevenLabs. Ohne Telefonnummer im Browser oder mit Twilio-Nummer als echter Anruf auf dein Handy. Danach Auswertung mit Redeanteil. |
| **Pipeline-Briefing** | Deine Interessenten in einem Google Sheet. Jeden Morgen: wer heute dran ist, was überfällig ist, was eingeschlafen ist, mit fertigen Nachrichten. Ein Skript rechnet Fristen und Pipeline-Wert. |

## Installation

### Claude-App (Web, Desktop)

Am schnellsten: den Link in einen neuen Chat einfügen und Claude bitten, die Skills zu installieren:

```
https://github.com/Ultra-Smashed/vertriebs-skill

Installier beide Skills aus diesem Repo für mich.
```

Am besten als Plugin, dann bekommst du beide Skills auf einmal: **Customize → Plugins**, bei den persönlichen Plugins auf **+**, dann **Add from a repository** und `Ultra-Smashed/vertriebs-skill` eintragen.

Oder von Hand, je Skill eine ZIP:

1. [`vertrieb.zip`](https://github.com/Ultra-Smashed/vertriebs-skill/raw/main/vertrieb.zip) und [`lead-finder.zip`](https://github.com/Ultra-Smashed/vertriebs-skill/raw/main/lead-finder.zip) herunterladen (nicht entpacken).
2. In Claude unter **Settings → Capabilities** den Schalter **Code execution and file creation** einschalten. In der neueren Ansicht heißt er **Create and edit files**.
3. **Customize → Skills** öffnen, auf **+** klicken, dann **Create skill → Upload a skill** und die ZIP-Datei wählen. Für die zweite ZIP wiederholen.

Für den Versand des Lead-Finders in der App den **Gmail**- oder **Outlook**-Connector verbinden, für das Pipeline-Briefing **Google Drive**.

Die Menünamen stehen hier so, wie Anthropic sie in der Hilfe nennt. In der deutschen Oberfläche können sie übersetzt sein.

### Claude Code

Als Plugin:

```
/plugin marketplace add Ultra-Smashed/vertriebs-skill
/plugin install vertrieb@vertrieb
```

Oder die Ordner kopieren:

```bash
git clone https://github.com/Ultra-Smashed/vertriebs-skill.git
cp -r vertriebs-skill/skills/vertrieb vertriebs-skill/skills/lead-finder ~/.claude/skills/
```

Optional für den Lead-Finder, als Umgebungsvariablen oder in einer `.env` im Arbeitsordner: `APIFY_TOKEN` (Tausende Beiträge pro Lauf) und `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `FROM_EMAIL`, `FROM_NAME` (direkter Versand).

## Benutzen

Einfach schreiben, was du brauchst, zum Beispiel:

> /lead-finder meinewebsite.de

> Übernimm die besten Leads in meine Pipeline.

> Ich habe morgen ein Erstgespräch mit der Firma Holzbau Meier. Bereite mich vor.

> Hier sind meine Notizen vom Gespräch. Mach daraus ein Angebot mit drei Paketen.

> Spiel meinen schwierigsten Kunden. Ich verkaufe ein Website-Paket für 4.900 Euro.

> Richte meine Pipeline in Google Sheets ein und mach mir jeden Morgen ein Briefing.

> Bau den Einwand-Trainer als Sprachagent und lass ihn mich anrufen.

Der Skill erfindet keine Referenzen, Zahlen oder Kundenstimmen. Fehlt ein Beweis, lässt er eine markierte Lücke. Die füllst du mit etwas Echtem.

## Dateien

```
skills/vertrieb/SKILL.md            Ablauf, Module, Regeln
skills/vertrieb/modes/               eine Anleitung pro Modul
skills/vertrieb/scripts/             Hilfsskripte (Python 3, ohne Zusatzpakete)
skills/vertrieb/vorlagen/            Pipeline-Vorlage als CSV für Google Sheets
skills/lead-finder/                 zweiter Skill: SKILL.md, modes/, references/, scripts/
vertrieb.zip, lead-finder.zip       die Skill-Ordner als ZIP für die Claude-App
.claude-plugin/                     plugin.json, marketplace.json
```

Nach einer Änderung im Skill-Ordner die ZIP neu bauen: `cd skills && zip -r ../vertrieb.zip vertrieb && zip -r ../lead-finder.zip lead-finder`.

Anleitung: [thanisch.co/wissen/guides/vertriebs-skill-claude](https://thanisch.co/wissen/guides/vertriebs-skill-claude)

MIT-Lizenz, siehe [LICENSE](LICENSE). Von [Christopher Thanisch](https://thanisch.co).
