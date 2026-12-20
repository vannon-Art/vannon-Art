<picture>
  <source media="(max-width: 800px) and (prefers-color-scheme: light)" srcset="assets/banner-mobile-light.svg">
  <source media="(max-width: 800px)" srcset="assets/banner-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img src="assets/banner.svg" width="100%" alt="Vannon — Agenten prüfen, Szenen als Bild und Stimme. Eine Fertig-Behauptung mit rotem Stempel: Null Belege.">
</picture>

**Ich bin Vannon, Solo-Entwickler.** Ich baue nachts an Sachen, die
mich tagsüber genervt haben. Meistens war es ein KI-Agent, der sehr
sicher behauptet hat, etwas sei fertig. War es nicht. Ich habe es
nur erst Stunden später gemerkt, weil die Zusammenfassung ordentlich
aussah und ich müde war. Seitdem baue ich die Prüfung gleich mit
ein. Manchmal sagt die automatische Prüfung trotzdem nein, und dann
ist sie rot.

**Kurz:** Die [Agent-Factory](https://github.com/vannon-Art/agent-factory)
soll Agentenarbeit gegenprüfen, die [Webkit-Factory](https://github.com/vannon-Art/Webkit-Factory)
macht aus Szenen Panels und Stimmen. Beides experimentell, beides
unten mit Stand.

Daneben schreibe ich Szenen. Die kommen bei mir schon mit Stimme
an; ich will hören, ob sie außerhalb meines Kopfs noch
funktionieren.

## Projekte

### Agent-Factory

**Start hier: [Agent-Factory](https://github.com/vannon-Art/agent-factory)**
— ein Programm, das Agentenarbeit gegenprüfen soll, statt
Zusammenfassungen zu glauben. Experimentell, kein Release, nichts
davon gehört in Produktion. Die Prüfung ist aktuell rot, Stand
20.12.2026: [Issue #15](https://github.com/vannon-Art/agent-factory/issues/15).
Zuschauen geht, per Issue widersprechen auch.

[![Automatische Prüfung auf dem Branch sammel](https://github.com/vannon-Art/agent-factory/actions/workflows/ci.yml/badge.svg?branch=sammel)](https://github.com/vannon-Art/agent-factory/actions/workflows/ci.yml)

Es läuft lokal auf meiner Maschine, Node, kein gehosteter Dienst,
keine Anmeldung. Maßstab ist der Branch `sammel`, nicht `main`.

### Webkit-Factory

**[Webkit-Factory](https://github.com/vannon-Art/Webkit-Factory)**
— Szenen als Webtoon-Panels und Hörstimmen. Panel-Entwürfe und
Szenentexte liegen da, im
[`audio`-Ordner](https://github.com/vannon-Art/Webkit-Factory/tree/aca56a713b22275b239c1ef12863d9544c5f347d/audio)
Code, der aus denselben Szenen Stimmen machen soll. Ein Kapitel,
das man ohne Vorrede lesen kann, fehlt noch (Stand 20.12.2026). Aus dem
[Beispielskript](https://github.com/vannon-Art/Webkit-Factory/blob/aca56a713b22275b239c1ef12863d9544c5f347d/audio/examples/kapitel-eins-skript.txt):

> „Zwei Uhr siebzehn. […] das Terminal in Vannons Werkstatt ist
> bereits an, obwohl niemand eine Sitzung angefordert hat.“
>
> „Ich habe nichts gestartet. Ich bin nur wach, weil Luna den Napf
> umgeworfen hat und Nala meinen Stuhl besitzt.“

Im Skript spricht die Figur Shinon die erste und die letzte Zeile,
zwölf weitere Figuren sprechen dazwischen.

[`factory-assets`](https://github.com/vannon-Art/factory-assets)
ist die Ablage daneben: Hintergründe und Figurenzeug, kein
Programm, zum Beispiel diese
[Werkstatt bei Nacht](https://github.com/vannon-Art/factory-assets/blob/db98fde99e261436586bef9d036fe4aca7204cfc/backgrounds/room-workshop-night.jpg).

Der Name Vannon war zuerst da. Die Langform musste sich ihren Platz erst
verdienen.

<picture>
  <source media="(max-width: 800px) and (prefers-color-scheme: light)" srcset="assets/acronym-mobile-light.svg">
  <source media="(max-width: 800px)" srcset="assets/acronym-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/acronym-light.svg">
  <img src="assets/acronym.svg" width="100%" alt="VANNON: Vorläufig alles. Noch nichts ohne Nachweis. Englische Wunschversion, durchgestrichen: Verifies Agents, Never Nods, Objects Nonstop. Roter Stempel: Nachweis ausstehend.">
</picture>

## Wie ich arbeite

Fast alles bekommt eine Gegenstimme. Agenten klingen halt auch
dann sicher, wenn sie falsch liegen. Ob die Gegenstimme je was
gefangen hat, muss im Repo stehen; hier behaupte ich es nur.
Stack-Details stehen in den Repos. Verworfene Ansätze habe ich
nicht sauber aufgeschrieben. Was schon
funktioniert: Die Prüfung läuft und sagt nein, statt grün zu
lügen.

<picture>
  <source media="(max-width: 800px) and (prefers-color-scheme: light)" srcset="assets/divider-mobile-light.svg">
  <source media="(max-width: 800px)" srcset="assets/divider-mobile.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/divider-light.svg">
  <img src="assets/divider.svg" width="100%" alt="Zwei Pfoten: eine schwarz mit weißen Zehen, eine schwarz-weiß">
</picture>

## Bis 31.01.2027

Widersprich mir gern, aber als Issue — da bleibt es auffindbar:
[Agent-Factory](https://github.com/vannon-Art/agent-factory/issues) ·
[Webkit-Factory](https://github.com/vannon-Art/Webkit-Factory/issues).

Um 4 Uhr nachts entscheide ich manchmal aus Trotz. Vorläufig
bleibt es trotzdem nur bis zum 31.01.2027, selbstgesetzte Frist.
Was dann nicht erfüllt ist, bleibt als nicht erfüllt stehen, mit
Grund und neuem Datum.

- [ ] Grüner Gate-Lauf auf `sammel`
- [ ] Kapitel eins liegt als lesbare Datei im Repo, nicht nur als
  Skript-Entwurf
- [ ] Drei weitere Akronyme ohne Repo: Repos da oder Namen
  gelöscht

<sub>Luna ist schwarz mit weißen Pfoten, Nala schwarz-weiß. Text
und Grafiken hier sind mit Modellen gebaut, Stand 20.12.2026.</sub>
