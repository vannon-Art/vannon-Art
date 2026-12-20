<div align="center">

![Vannon Werkstatt](assets/banner.svg)

# Vannon 🦊⚙️

**Shinon ist Oberfläche einer Werkstatt.**
Mit KI bearbeitet, Abnahme durch Mensch im Hintergrund. Historie sichtbar.

> Created by **VANNON** — Volatile Agent Needing No Other Nonsense.
> Never Overly Nice, Never Average.

![Lokal](https://img.shields.io/badge/lokal-zuerst-19d3da?style=for-the-badge)
![Gates](https://img.shields.io/badge/Gates-statt_Gef%C3%BChle-ff5470?style=for-the-badge)
![Belege](https://img.shields.io/badge/Belege-statt_Prosa-ffb454?style=for-the-badge)
![KI](https://img.shields.io/badge/mit_KI_bearbeitet-menschlich_abgenommen-37e08b?style=for-the-badge)

</div>

Ich baue lokale Systeme, die Agenten **nicht glauben, sondern prüfen**.
Ein Auftrag rein, Belege raus. Prosa ist kein Beleg, ein Skip kein grüner Haken,
und „alle Tests grün“ ist kein Beweis, dass ein Test lief.

![Werkstatt-Architektur](assets/werkstatt.svg)

```mermaid
flowchart LR
    A[Auftrag / Contract] --> B[Agenten delegieren]
    B --> C[Evil Twin falsifiziert]
    C -->|Beleg hält| D[Gate grün]
    C -->|Behauptung fällt| E[Gate rot · nicht ausliefern]
    D --> F[Historie sichtbar]
    E --> B
```

---

## 🔧 Die Werkstatt — aktuelle Linie

| Projekt | Was es ist | Kern |
|---|---|---|
| **[Agent-Factory](https://github.com/vannon-Art/agent-factory)** | Lokale Agenten-Runtime: Daemon, SQLite, HTTP-API, MCP, Web-Leitstand | Hierarchische Delegation, Contracts als prüfbare Abschlussbedingungen, Evidenz statt Fertig-Meldungen |
| **[Webkit-Factory](https://github.com/vannon-Art/Webkit-Factory)** | Vertikale Webtoon-Engine: Contract → Plan → Canvas → PDF | Kapitel 01, 52 Panels, Story-Graph, Konsistenz-QA — plus **Audio Studio** |
| **[factory-assets](https://github.com/vannon-Art/factory-assets)** | Sortierter Asset-Store für die Webtoon-Pipeline | Cutouts, Hintergründe, Props, FX, Fonts, Paletten · KI-generiert · CC BY 4.0 |

### 🎧 Audio Studio — eine Quelle, zwei Formate

Dieselbe Scene-Datei erzeugt **Storyboard und Kapitel-Audio** mit Panel-Timing.
Erzählung, Dialog und Gedanken akustisch getrennt, niemand spawnt,
Schritte hörbar, Gate statt Bauchgefühl.

```mermaid
flowchart TD
    S[Scene-Contract<br/>eine Wahrheit] --> P[Panels / Storyboard]
    S --> A[Audio Studio<br/>Director · Foley · Musik-Bogen]
    P --> K[Konsistenz-Gate<br/>Texte identisch?]
    A --> K
    K -->|grün| R[Release]
    K -->|rot| X[nicht ausliefern]
```

> 🎙️ Demo und Code: [`audio/` in der Webkit-Factory](https://github.com/vannon-Art/Webkit-Factory/tree/main/audio)
> · Einstieg: `npm run audio:story`

<details>
<summary><b>Wie die Audio-Pipeline regiert</b> — aufklappen</summary>

- Erzähler Zentrum, trocken, nah · Dialog im Raum, Pan je Figur
- Gedanken eigener Modus: leiser, Musik weg
- Figuren betreten Szenen hörbar: Tür, Schritte, Funk
- Musik-Bogen statt Bett: Motiv, Steigerung, Drop, Auflösung
- Foley nur mit Lizenz-Gate, Katalog-Lücken werden Anfragen, keine Fakes
- Legacy-TTS Hauptstimme, Piper/Pocket lokal als Ergänzung und Notlösung

</details>

---

## 🕰️ Woher das kommt — die alte Linie

Auf [vannon091118](https://github.com/vannon091118) liegt die Werkstatt-Historie.
Nicht poliert, nicht versteckt. Dieselbe Obsession, frühere Formen:

```mermaid
timeline
    title Werkstatt-Linien
    Falsifikation : Falsify_Me : karma : DOKI
    Werkzeuge : propsa : PRISM : godot-acp
    Simulation : Feed-the-Floor-Bleed : where-we-are : LifeSeedLab
    Persona : shinon-forge : Shinon_Agent
    Aktuell : Agent-Factory : Webkit + Audio Studio
```

### Agenten nicht glauben

| Projekt | Satz dazu |
|---|---|
| [Falsify_Me](https://github.com/vannon091118/Falsify_Me) | Read-only Falsifikations-Gateway: Thinker + Evil Twin gegen deine Behauptung, nur dann `VERDICT: WRITE` |
| [karma](https://github.com/vannon091118/karma) | Runtime-Kernel, der lernt, falsifiziert und sich erklärt. *Memory without lineage is organized gossip.* |
| [DOKI](https://github.com/vannon091118/DOKI) | Der Beobachter ohne Autorität: darf nie blockieren, nie ein Verdict ändern |
| [shinon-forge](https://github.com/vannon091118/shinon-forge) | Shinon als Schicht über einer Laufzeit. Kein Autopilot, kein Orakel. „Ich merke mir das. Leider.“ |

### Werkzeuge, die ihre Grenzen selbst auflisten

| Projekt | Satz dazu |
|---|---|
| [propsa / PROPAKT](https://github.com/vannon091118/propsa) | Projektordner wird Kontextpaket. *Fail loud, never truncate silent.* |
| [PRISM](https://github.com/vannon091118/PRISM) | Agenten-Sessions sichtbar machen, weil `console.log` bei 300+ Threads wehtut |
| [godot-acp](https://github.com/vannon091118/godot-acp) | Spiele für Agenten fernsteuerbar. Headless ist verboten, Sichtbarkeit ist der Beweis |

### Simulationen statt Helden

<details>
<summary><b>Spiele und Mods</b> — aufklappen</summary>

- [Feed-the-Floor-Bleed](https://github.com/vannon091118/Feed-the-Floor-Bleed) — tagsüber Bürgermeister, nachts Dungeon Master. Determinismus ist Religion, kein Pay-to-Win.
- [where-we-are](https://github.com/vannon091118/where-we-are) — Siedlung ohne Ziel und ohne Sieg, die Welt läuft weiter.
- [rigged-by-design](https://github.com/vannon091118/rigged-by-design) — Lebenssimulation mit ehrlichem Schuldenbuch, kein Echtgeld.
- [LifeSeedLab](https://github.com/vannon091118/LifeSeedLab) — man kauft nicht, man züchtet: Mendel-Genetik als Tower Defense.
- Songs-of-Syx-Mods — Wirtschaft, Übersetzungspipeline, Governance, weil ein kleines Problem selten klein bleibt.

</details>

---

## 🧭 Arbeitsweise

- **Lokal zuerst.** Was auf meiner Maschine läuft, braucht kein fremdes Konto.
- **Gates statt Gefühle.** Rot heißt nicht ausliefern, auch nicht mit schöner Erklärung.
- **Eine Wahrheit.** Eine Quelle, zwei Formate — keine parallelen Stände, die driften.
- **Determinismus, wo er trägt.** Gleiche Eingabe, gleiches Ergebnis, sonst ist es Raten.
- **Ehrliche Grenzen.** Was nicht gebaut ist, steht als nicht gebaut da.
- **Historie sichtbar.** Alte Repos bleiben stehen. Sie sind der Weg, nicht der Makel.

> [!WARNING]
> Was nur baut, ist nicht fertig. Was geplant ist, ist kein Feature.
> Was ein Agent behauptet, ist kein Beleg.

> [!NOTE]
> Figuren wie Vannon, Shinon, Lhytaria, Lillith und Jenova sind
> redaktionelle Perspektiven, keine Runtime-IDs mit eigenen Rechten.
> Shinon ist die Oberfläche. Dahinter sitzt ein Mensch, der abnimmt. 🐈‍⬛ Luna und Nala prüfen mit.

---

<div align="center">

*Inhalte mit KI bearbeitet, Abnahme durch Mensch im Hintergrund.*
*Kein Release-Versprechen, keine Roadmap als Werbung. Der Code ist der Stand.*

**Never Overly Nice · Never Average** 🦊

</div>
