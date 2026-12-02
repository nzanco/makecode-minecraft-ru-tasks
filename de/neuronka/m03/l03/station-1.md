### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Block und Agent am Punkt

## Station 1 — Pflöcke
1. Die Ecken des Grundstücks: **12, 3, 8**; **18, 3, 8**; **12, 3, 13** und **18, 3, 13**. Sag, wo die zwei Pflöcke aus dem Programm **pegs** landen, und starte **pegs** im Chat.
2. Ein Pflock schwebt in der Luft. Vergleiche seine Zahlen mit der Ecke: X, Y, Z der Reihe nach. Tausche zwei Zahlen.
3. Füge zwei ``||blocks:platziere||``-Befehle für die anderen zwei Ecken hinzu. Sag, wo jeder Pflock landet.
4. Drücke den Steinknopf und starte **pegs** noch einmal.

#### ~ tutorialhint
Ein Pflock steckt im Boden, der Boden hat Y 3. Die zweite Zahl ist die Höhe.

```template
player.onChat("pegs", function () {
    blocks.place(REDSTONE_BLOCK, world(12, 3, 8))
    blocks.place(REDSTONE_BLOCK, world(18, 13, 3))
})
```

```ghost
player.onChat("pegs", function () {
    blocks.place(REDSTONE_BLOCK, world(0, 0, 0))
})
```
