---
title: "Simulator für API-Antworten"
date: 2026-11-28
layout: post
categories:
  - Entwicklung
tags:
  - Chrome
  - API
  - Frontend
  - Testen
excerpt: "Eine Chrome-Erweiterung mit ihrem Quellcode auf GitHub, die im Browser simulierte API-Antworten liefert, damit Sie ohne den echten Server entwickeln, testen oder demonstrieren können."
lang: de
source_url: /2026/11/28/api-mock-interceptor/
permalink: /de/2026/11/28/api-mock-interceptor/
---

Ich habe den API Response Simulator gebaut, um HTTP-Anfragen (`fetch` und `XMLHttpRequest`) im Browser abzufangen und simulierte Antworten zurückzugeben — ohne dass der echte Server jemals aufgerufen wird. Ich stelle ihn zur Verfügung, damit andere während der Entwicklung, beim Testen oder in Demos eine API mocken können.

## Herunterladen und installieren

Die gebaute Erweiterung ist der [`dist`-Ordner auf `main`](https://github.com/SlobodanBogdanovic/APIResponseSimulator/tree/main/dist). Sie brauchen weder Node.js noch npm.

1. Laden Sie das Repository herunter: [APIResponseSimulator-main.zip](https://github.com/SlobodanBogdanovic/APIResponseSimulator/archive/refs/heads/main.zip)
2. Entpacken Sie es und öffnen Sie darin den Ordner `dist` (`APIResponseSimulator-main/dist`)
3. Öffnen Sie Chrome und rufen Sie `chrome://extensions` auf
4. Aktivieren Sie **Developer mode** (Schalter oben rechts)
5. Klicken Sie auf **Load unpacked**
6. Wählen Sie diesen Ordner **`dist`** aus

Direkt zum Ordner: https://github.com/SlobodanBogdanovic/APIResponseSimulator/tree/main/dist

Nach einem späteren Download klicken Sie auf das **refresh icon** auf der Erweiterungskarte in `chrome://extensions`, damit Chrome das aktualisierte `dist` übernimmt.

## Was es tut

- Fängt `fetch`- und `XMLHttpRequest`-Anfragen ab, die zu Ihren Regeln passen
- Liefert den von Ihnen konfigurierten Statuscode und den Antwort-Body
- Funktioniert auf jeder Seite, einschließlich `localhost`
- Regeln lassen sich sofort ein- und ausschalten — die Seite muss nicht neu geladen werden
- Kein Netzwerkverkehr für abgefangene Anfragen (sie verlassen den Browser nie)

Abgefangen werden nur `fetch`- und `XMLHttpRequest`-Aufrufe aus dem JavaScript der Seite. Anfragen anderer Erweiterungen, des Browsers selbst, nativer Apps oder von Service Workers innerhalb der Seite werden nicht abgefangen. Die Regeln werden in diesem Browserprofil über `chrome.storage.local` gespeichert. Sie gelten für jeden Tab, solange die Erweiterung aktiviert ist.

## Schnellstart

### 1. Die Erweiterung anheften

Klicken Sie nach dem Laden auf das Puzzle-Symbol in der Symbolleiste von Chrome und heften Sie **API Response Simulator** an.

### 2. Einstellungen öffnen

Klicken Sie auf das Symbol der Erweiterung und dann auf **Open settings**.

![Options-Seite ohne Regeln](https://github.com/user-attachments/assets/c2eb3de5-6dce-4870-a0e9-795e6250c0a0)

### 3. Eine Regel hinzufügen

Klicken Sie auf **Add rule** und füllen Sie das Formular aus:

| Feld | Beispiel | Hinweise |
|---|---|---|
| Name | `List users` | Eine Bezeichnung für Sie selbst |
| URL pattern | `localhost:3000/api/v1/users` | Host und Port sind ein Beispiel. Siehe Mustersyntax unten. |
| Method | `GET` | Oder `ANY`, damit alle Methoden passen |
| Status code | `200` | Jeder HTTP-Status 100–599 |
| Response body | `[{"id": 1, "name": "Ada"}]` | Beliebiger Text oder JSON-String |
| Response headers | `x-debug: true` | `Content-Type: application/json` ist immer enthalten |
| Delay ms | `0` | Bei Bedarf künstliche Latenz hinzufügen |

Klicken Sie auf **Save rule**.

![Options-Seite mit eingeschalteter Regel List users](https://github.com/user-attachments/assets/6105bc4f-0148-4c58-bed3-f88c1c59c8fd)

### 4. Den Tab Ihrer Anwendung neu laden

Gehen Sie zur Seite Ihrer Anwendung und laden Sie sie neu. Passende Anfragen werden jetzt abgefangen.

Das Popup in der Symbolleiste verwendet dieselben Schalter. Der Schalter in der Kopfzeile schaltet das Abfangen für alle Regeln ein oder aus. Jede Regel hat einen eigenen Schalter.

![Popup mit eingeschalteter Erweiterung und eingeschalteter Regel](https://github.com/user-attachments/assets/81e5ffd1-c121-4532-a893-64f445730a25)

Eine Seite, die `fetch('https://jsonplaceholder.typicode.com/users')` aufruft, erhält den Body der Regel statt der echten API:

![Seite mit dem simulierten Users-JSON](https://github.com/user-attachments/assets/13a04dea-44ef-49c1-9bce-2a3bc32db24a)

## URL-Mustersyntax

Muster werden sowohl mit der vollständigen URL als auch mit der URL ohne Protokoll abgeglichen, sodass Sie `http://` weglassen können.

| Muster | Passt auf |
|---|---|
| `localhost:8080/api/v1/users` | Genaue URL, beliebiges Protokoll |
| `localhost:8080/api/*` | Jeder Pfad unter `/api/` |
| `localhost:8080/api/v*/users` | `/api/v1/users`, `/api/v2/users` und so weiter |
| `*/api/users` | Beliebiger Host, Pfad `/api/users` |
| `localhost:8080/*` | Alle Anfragen an localhost:8080 |

- `*` trifft eine beliebige Zeichenfolge (einschließlich `/`)
- `?` trifft genau ein beliebiges Zeichen
- Beim Vergleich spielt die Groß- und Kleinschreibung keine Rolle
- Das Protokoll (`http://` / `https://`) ist im Muster optional

## Regeln verwalten

**Eine Regel aktivieren oder deaktivieren.** Legen Sie den Schalter auf der Regelkarte in Settings um, oder nutzen Sie den Schalter der einzelnen Regel im Popup.

**Das gesamte Abfangen aktivieren oder deaktivieren.** Klicken Sie auf das Symbol der Erweiterung und nutzen Sie dann den Schalter in der Kopfzeile. Ist er aus, gehen alle Anfragen durch, unabhängig von den Regeln.

**Eine Regel bearbeiten.** Klicken Sie auf der Regelkarte auf **Edit**. Alle Felder können geändert werden. Klicken Sie auf **Save rule**.

**Eine Regel löschen.** Klicken Sie auf der Regelkarte auf **Delete** und danach auf **Confirm**. Es werden keine Browserdialoge verwendet.

**Import und Export.** **Export** lädt die aktuellen Regeln als `api-response-simulator-rules-YYYY-MM-DD.json` herunter. **Import** hängt Regeln aus einer JSON-Datei an. Bestehende Regeln werden weder verändert noch entfernt.
