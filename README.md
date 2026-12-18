# Nachklang

Scrollytelling-Geschichte über das Verschwinden der 190 Brutvogelarten Hessens, erzählt von einer Amsel.
Semesterprojekt im Kurs Informationsdesign (Thema Transformation), Wintersemester 2026/27.

## Aufbau

| Datei | Inhalt |
|---|---|
| `index.html` | Startseite mit Kapitelwahl, Anleitung, Zahlen, Szenario, Gründe, Quellen |
| `kapitel-1.html` | Kapitel 1: Wellen |
| `kapitel-2.html` | Kapitel 2: Schwärme |
| `kapitel-3.html` | Kapitel 3: noch offen (Platzhalter) |
| `audio/*.mp3` | 191 Vogelstimmen (xeno-canto, CC-Lizenzen, Nachweise auf der Startseite) |

Alles ist reines HTML, CSS und JavaScript ohne Build-Schritt. Einzige externe Abhängigkeit sind die Google Fonts (Inter, Newsreader).

## Lokal ansehen

Die Kapitel laden die Stimmen per `fetch()`. Das funktioniert nicht, wenn man die Datei per Doppelklick (`file://`) öffnet. Stattdessen im Projektordner einen kleinen Server starten:

```bash
python3 -m http.server 8000
```

und dann <http://localhost:8000> im Browser öffnen.

## Versionen

- **`main`** ist immer der aktuelle, funktionierende Stand.
- **Branches** für Experimente, z. B. `kapitel-3-linien` oder `farben-test`. Gefällt die Variante, wird sie in `main` übernommen, sonst bleibt sie einfach liegen.
- **Tags** für Meilensteine, die man später wiederfinden will, z. B. `v1-zwischenpraesentation` oder `v2-abgabe`.
- **GitHub Pages** zeigt jede Version direkt im Browser an, ohne lokalen Server.

## Herkunft

Ursprünglich als Claude-Artefakt entstanden (Stand 18.12.2026) und von dort übernommen. Code und Inhalte sind unverändert; die MP3s enthalten zusätzlich ein Herkunfts-Metadatenfeld (C2PA), am Klang ändert das nichts.
