---
title: "Automatisiertes Testen: Das Werkzeug ist nicht die Strategie"
date: 2026-12-05
layout: post
categories:
  - Qualitätsengineering
tags:
  - Qualitätssicherung
  - Testen
  - Testautomatisierung
excerpt: "Eine Testsuite ist erfolgreich wegen einer Strategie dafür, was getestet wird und wer die Suite verantwortet, nicht wegen Cypress oder Playwright — und bei KI-generierten Tests steht mehr auf dem Spiel."
lang: de
source_url: /2026/12/05/automated-testing-the-tool-is-not-the/
permalink: /de/2026/12/05/automated-testing-the-tool-is-not-the/
---

**Das Werkzeug ist fast nie der Grund, warum Testautomatisierung gelingt.** Cypress oder Playwright spielt eine weit geringere Rolle als *was* Sie testen und *wie* Sie es testen. Das galt immer, und in der KI-gestützten Entwicklung fällt es noch stärker ins Gewicht.

---

## Der Rewrite-Zyklus

Ein Team hat eine Suite, der niemand vertraut: flaky Tests, langsame CI, keine klaren Verantwortlichen. Jemand sagt: „Das Framework ist das Problem. Fangen wir von vorn an.“

Also wählen sie ein glänzenderes Werkzeug und bauen neu auf. Die neue Suite sieht großartig aus. Achtzehn Monate später ist sie langsam und flaky und genießt kein Vertrauen, und das Team beginnt, auf das nächste Framework zu schielen.

## Warum der zweite Versuch oft funktioniert

Wenn ein Rewrite gelingt, bekommt das neue Werkzeug die Anerkennung. Meist hat sich aber nicht das Werkzeug geändert. Das Team schon. Es war bereits einmal gescheitert und weiß jetzt:

- was flaky Tests kosten, weshalb sie eine Richtlinie für diese Tests festlegen
- dass Testen nur über die UI nicht skaliert, weshalb sie weiter unten im Stack testen
- dass Testdaten echtes Design brauchen
- dass ein Test ohne Verantwortlichen ignoriert wird

Dieses Wissen hat die zweite Suite zum Laufen gebracht. Das Framework hat dieses Wissen nur enthalten.

Wenn Sie dem Werkzeug die Anerkennung geben, ziehen Sie die falsche Lehre daraus, und beim nächsten Mal, wenn die Suite verfällt, greifen Sie zu einer weiteren Migration, statt die Gewohnheiten dahinter in Ordnung zu bringen.

<img width="1195" height="896" alt="Automatisierung mit Playwright" src="https://github.com/user-attachments/assets/5721aa70-74f3-40de-a94c-de7f1defdccc" />

## Warum mit KI mehr auf dem Spiel steht

KI macht das Schreiben von Tests fast kostenlos, sodass die Menge nicht mehr das Problem ist. Das Urteilsvermögen ist es.

- Ein Assistent kann an einem Nachmittag Hunderte von brüchigen UI-Tests generieren. KI behebt eine schlechte Strategie nicht, sondern skaliert sie.
- KI-generierte Tests widerspiegeln oft, was der Code tut, und nicht, was er tun sollte. Zu entscheiden, was zählt, ist weiterhin eine menschliche Aufgabe.
- KI folgt dem Kontext, den Sie ihr geben. Eine schriftliche Teststrategie sorgt dafür, dass generierte Tests konsistent bleiben. Ohne eine solche Strategie erfindet jeder Test seine eigenen Regeln.
- Wenn sich der Code schneller ändert, brauchen Sie ein Sicherheitsnetz, dem Sie vertrauen können.

## Was zu tun ist

Bevor Sie das Werkzeug wechseln, schreiben Sie Ihre Strategie auf: was auf welcher Ebene getestet wird, wer was verantwortet, wie Flakiness und Testdaten behandelt werden. Dann wählen Sie das Werkzeug, das passt. Playwright ist für neue Projekte ein vernünftiger Standard, und eine bestehende, gesunde Cypress-Suite rechtfertigt selten eine Migration.

Sorgen Sie dafür, dass sich das Werkzeug mit wenig Aufwand wieder ablösen lässt: stabile Selektoren, Helper auf Anwendungsebene, Testdaten unabhängig vom Runner.

## Die Erkenntnis

Das Framework ist der Ort, an dem die Lektionen stecken. Es ist nicht der Ort, aus dem sie stammen. Und jetzt, da KI Tests schneller generieren kann, als irgendjemand sie prüfen kann, ist die Entscheidung, was und wie getestet wird, der Teil, der sich nicht generieren lässt.

**Und genau dafür ist das Review da.** Wenn KI die Tests schreibt, lautet die entscheidende Frage im Review nicht „Geht er durch?“, sondern „Was testet er tatsächlich?“ Ein grüner Test, der das Falsche prüft, ist schlimmer als kein Test, weil er falsche Sicherheit gibt. Fragen Sie bei jedem generierten Test:

- Deckt er ein echtes Risiko oder eine echte Anforderung ab?
- Liegt er auf der richtigen Ebene (Unit, API, UI)?
- Würde er fehlschlagen, wenn das Verhalten nicht mehr stimmt?

Wer prüft, was getestet wird, behält die Kontrolle über die Qualität, wenn das Schreiben automatisiert ist.
