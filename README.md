# Scrambl. Skills Intelligence

Der Schweizer Arbeitsmarkt als Grundlage für Ihre Entscheide im HR. Dieses Plugin verbindet Claude mit den Daten von Scrambl. und bringt ihm bei, daraus das zu machen, was Sie im Alltag brauchen: einen Überblick für die Geschäftsleitung, ein realistisches Anforderungsprofil, ein Briefing vor dem Kundentermin oder eine begründete Auswahl passender Stellen.

Die Daten stammen aus Stelleninseraten von den Websites der Firmen in der Schweiz. Scrambl. ordnet jedes Inserat Berufen, Skills, Sprachen, Ausbildungen und Orten zu. Auswertungen reichen bis Mai 2022 zurück.

*[English version below](#english)*

## Was Sie damit tun können

Fragen Sie einfach. Claude wählt den passenden Ablauf selbst.

| Sie möchten … | Zum Beispiel | Skill |
| --- | --- | --- |
| der Geschäftsleitung den Markt zeigen | «Gib mir einen Überblick über den Arbeitsmarkt für Pflegefachpersonen im Kanton Zürich.» | `arbeitsmarkt-ueberblick` |
| wissen, was sich verändert hat | «Wie hat sich die Nachfrage nach Pflegefachpersonen seit 2022 entwickelt?» | `nachfrage-entwicklung` |
| mit der Linie ein Profil festlegen | «Was verlangen Firmen von einem Data Engineer? Was ist Pflicht, was ein Plus?» | `anforderungsprofil` |
| die Konkurrenz kennen | «Wir suchen Elektroinstallateur:innen im Raum Bern. Wer sucht auch, und womit werben sie?» | `recruiting-konkurrenz` |
| ein Inserat verbessern | «Ist dieses Inserat marktgerecht? Verlangen wir zu viel?» | `inserat-schaerfen` |
| ein Kundengespräch vorbereiten | «Ich habe morgen einen Termin bei den SBB. Welche Kompetenzen suchen sie gerade?» | `firmen-briefing` |
| jemanden bei der Laufbahn begleiten | «Ein Automechaniker kann nicht mehr schwer heben. Welche Berufe kommen in Frage?» | `laufbahn-begleitung` |
| passende Stellen finden | «Welche offenen Stellen im Raum Luzern passen zu einer Sachbearbeiterin mit 60 %?» | `stellensuche` |
| eine Stelle genau verstehen | «Was steckt hinter diesem Inserat, und wie hebe ich mich ab?» | `stellen-briefing` |
| etwas anderes wissen | «In welchen Kantonen wird am häufigsten Homeoffice genannt?» | `arbeitsmarkt-fragen` |

In Claude Code rufen Sie eine Skill auch direkt auf, zum Beispiel mit `/scrambl-skills-intelligence:firmen-briefing SBB`.

## Einrichten

1. Öffnen Sie in Claude im Browser oder in der Desktop-App «Anpassen» › «Plugins», klicken Sie auf «Hinzufügen» und wählen Sie «Marketplace hinzufügen» und «Aus einem Repository hinzufügen». Geben Sie `scramblorg/skills-intelligence-plugin` ein. Fügen Sie danach unter «Entdecken» das Plugin «Scrambl. Skills Intelligence» hinzu.
2. Öffnen Sie die Seite des Plugins und verbinden Sie unter «Konnektoren» Scrambl. Skills Intelligence. Beim ersten Mal erstellen Sie dabei mit Ihrer E-Mail-Adresse ein kostenloses Konto.
3. Stellen Sie Ihre erste Frage. Fragt Claude, ob es auf Scrambl. zugreifen darf, stimmen Sie zu.

Haben Sie den Konnektor «Scrambl. Skills Intelligence» schon verbunden, verwendet das Plugin dieselbe Adresse und dasselbe Konto.

Das kostenlose Konto enthält 30 Abfragen pro Tag. Eine Frage braucht meistens drei bis zehn davon. Eine Mitgliedschaft hebt das Tageslimit auf. Alle Angaben dazu finden Sie auf [scrambl.org/skills-intelligence](https://scrambl.org/skills-intelligence/).

In Claude Code installieren Sie das Plugin mit diesem Befehl:

```
/plugin install scrambl-skills-intelligence --marketplace scramblorg/skills-intelligence-plugin
```

## Was Sie über die Daten wissen sollten

- Ein Inserat zeigt, was eine Firma schreibt. Nennt es kein Homeoffice, kann es trotzdem möglich sein.
- Löhne sind nicht enthalten.
- «Offen seit» ist der Tag, an dem Scrambl. das Inserat zuerst gesehen hat. Die Firma kann es früher veröffentlicht haben.
- Massgebend ist immer das Original. Claude verlinkt einzelne Stellen deshalb mit der Website der Firma.

## Welche Daten das Plugin überträgt

Das Plugin besteht aus Anleitungen in Textform (den Skills) und der Verbindung zu einem einzigen Server: `https://si.mcp.scrambl.org`, betrieben von der Scrambl. AG. Es führt keine Programme auf Ihrem Gerät aus und sendet nichts an andere Dienste.

- **An Scrambl. gehen** die Abfragen, die Claude für Ihre Frage stellt, also Suchbegriffe wie Beruf, Skill, Ort oder Firma, und die Angaben Ihres Kontos bei der Anmeldung.
- **Nicht übertragen werden** Ihr Gespräch mit Claude und Dokumente, die Sie einfügen. Die Skills weisen Claude an, keine Namen und keine Angaben zur Gesundheit in Abfragen zu schreiben.
- **Feedback ist freiwillig.** Möchten Sie einen Fehler melden, zeigt Ihnen Claude zuerst den genauen Text und sendet ihn erst, wenn Sie zustimmen.

Wie Scrambl. mit Ihren Daten umgeht, steht in der [Datenschutzerklärung](https://www.scrambl.org/datenschutz.php) im Abschnitt «KI-Services». Für die Nutzung gelten die [AGB der KI-Services](https://scrambl.org/skills-intelligence/agb-ki-services.pdf).

## Hilfe

Antworten auf häufige Fragen finden Sie auf der [Hilfeseite](https://scrambl.org/skills-intelligence/hilfe/). Für alles andere schreiben Sie an [support@scrambl.org](mailto:support@scrambl.org).

---

## English

Swiss job market data for HR, right inside Claude. The plugin connects Claude to Scrambl. Skills Intelligence and adds ten skills that turn job ads from Swiss company websites into something you can use: a market overview for management, a realistic requirements profile, a briefing before a client meeting, or a short list of matching positions. Statistics go back to May 2022.

The skills are written in German because the plugin is made for the Swiss market. Claude answers in the language you write in.

**What you can ask**

- "Give me an overview of the job market for nurses in the canton of Zurich." (`arbeitsmarkt-ueberblick`)
- "How has demand for nurses developed since 2022?" (`nachfrage-entwicklung`)
- "What do Swiss companies ask of a data engineer? Separate must-haves from nice-to-haves." (`anforderungsprofil`)
- "We are recruiting electricians around Bern. Who else is looking, and what do they offer?" (`recruiting-konkurrenz`)
- "Is this job ad in line with the market?" (`inserat-schaerfen`)
- "I am meeting SBB tomorrow. Which skills are they looking for?" (`firmen-briefing`)
- "A car mechanic can no longer lift heavy loads. Which occupations could work?" (`laufbahn-begleitung`)
- "Which open positions around Lucerne suit an office clerk at 60%?" (`stellensuche`)
- "What is really behind this job ad?" (`stellen-briefing`)
- "Which cantons mention working from home most often?" (`arbeitsmarkt-fragen`)

**Setup.** In Claude on the web or in the desktop app, go to "Customize" > "Plugins", select "Add" > "Add marketplace" > "Add from a repository" and enter `scramblorg/skills-intelligence-plugin`. Then add the plugin under "Discover", open its page and connect Scrambl. Skills Intelligence under "Connectors". You create a free account with your email address the first time. It includes 30 queries per day, and a question usually takes three to ten. A membership removes the daily limit.

**Data the plugin sends.** The plugin consists of written instructions and a connection to one server, `https://si.mcp.scrambl.org`, run by Scrambl. AG. It runs no programs on your device and contacts no other service. Scrambl. receives the queries Claude makes for your question (search terms such as occupation, skill, place or company) and your account details when you sign in. Your conversation and the documents you paste are not sent. Feedback is optional and only sent after you have seen the exact text and agreed. See the [privacy policy](https://www.scrambl.org/datenschutz.php).

**Support.** [support@scrambl.org](mailto:support@scrambl.org)

## Lizenz

Der Inhalt dieses Repositorys steht unter der [MIT-Lizenz](LICENSE). Sie gilt für das Plugin und nicht für die Daten und Dienste von Scrambl. The MIT licence covers this plugin, not the data and services of Scrambl.
