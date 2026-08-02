# reveal.js-cycle

Kreisläufe und Regelkreise für [reveal.js](https://revealjs.com) – das runde Gegenstück zu
[reveal.js-sequence](https://github.com/FlorianLoyns/reveal.js-sequence).

[![Screenshot](screenshot.svg)](https://florianloyns.github.io/reveal.js-cycle/demo.html)

Wo die Sequenz einen Ablauf von Anfang bis Ende zeigt, zeigt Cycle einen geschlossenen
Kreis. Der Unterschied ist keine Layout-Laune, sondern eine andere Aussage: Der Kreis
kehrt zurück und hört nicht auf – Pflegeprozess, Herz-Kreislauf, Regelkreise,
Teufelskreise, PDCA. Aus wenigen Zeilen Markup wird ein sauberer, animierbarer Ring,
der überall gleich aussieht und mit dem Finger am Smartboard bedienbar ist.

## Markup

```html
<div class="cycle" data-label="Der Pflegeprozess"
     data-sub="sechs Phasen · ein Kreis"
     data-loop="ein erreichtes Ziel wird zur Ressource">
  <div class="step"><div class="t">Informationen sammeln</div><div class="d">Was ist?</div></div>
  <div class="step"><div class="t">Probleme &amp; Ressourcen</div><div class="d">Was trägt?</div></div>
  <div class="step"><div class="t">Pflegeziele festlegen</div><div class="d">Wohin?</div></div>
  <div class="step"><div class="t">Maßnahmen planen</div><div class="d">Wer, was, wie?</div></div>
  <div class="step"><div class="t">Durchführen</div><div class="d">So, wie geplant</div></div>
  <div class="step"><div class="t">Evaluieren</div><div class="d">Hat es gewirkt?</div></div>
</div>
```

Dieselben Konventionen wie in reveal.js-sequence: Titel als `.t` (oder `h3`–`h5` oder
`data-title`), die Leitfrage/der Text als `.d` (oder alles Übrige). Drei bis acht
Stationen; das Plugin ordnet sie selbst auf dem Ring an und zeichnet die Pfeile.

## Attribute am Container

| Attribut     | Wirkung                                                              |
|--------------|---------------------------------------------------------------------|
| `data-label` | Text in der Nabe (Mitte). Lange Wörter mit `&shy;` weich trennen.    |
| `data-kick`  | kleiner Vorspann über dem Label (z. B. „der")                        |
| `data-sub`   | kleiner Zusatz unter dem Label                                       |
| `data-loop`  | Hinweis unter dem Kreis – die Rückführung von der letzten Station    |
| `data-mode`  | `fokus` (Vorgabe) · `aufbau` · `statisch` (siehe unten)             |
| `data-start` | Winkel, bei dem Station 1 sitzt (Vorgabe: `-90`, also oben)          |

## Modi

- **fokus** (Vorgabe) – der ganze Kreis steht sofort da (das ist die Aussage: „es ist
  ein Kreis"), ein Klick hebt die jeweils nächste Station hervor, die anderen ruhen.
  Zum schrittweisen Durchsprechen.
- **aufbau** – die Stationen erscheinen eine nach der anderen, die Pfeile wachsen mit.
  Für Spannungsaufbau und für Regelkreise.
- **statisch** – alles sofort da, kein Weiterschalten. Für Übersicht und Handout.

Weitergeschaltet wird über native reveal-Fragmente – ein Klick, eine Station. Damit
funktionieren Fernbedienung, Referentenansicht und URL wie gewohnt. Im Druck steht der
Kreis immer vollständig da.

## Registrieren

```js
Reveal.initialize({ plugins: [ RevealCycle ] });
```

Optional die Farben an das eigene Theme anpassen:

```js
Reveal.initialize({
  cycle: {
    accent: '#2C4A6E', tief: '#1E3452', muted: '#6B7B7B',
    line: '#C7D2E0', hub: '#EEF2F7', flow: '#5B7FA3'
  }
});
```

## Hinweise

- Naben-Labels kurz halten (`Pflegeprozess`, `PDCA`, `Baroreflex`). Sehr lange Wörter
  verkleinert das Plugin automatisch, bis sie hineinpassen – schöner ist ein knappes
  Label mit `&shy;` an der gewünschten Trennstelle.
- Die Stationstitel dürfen zweizeilig sein; die Leitfrage (`.d`) trägt den Rest.

Markenfrei, ohne Abhängigkeiten. Eigenes CSS wird mitgebracht – kein Theme nötig.
