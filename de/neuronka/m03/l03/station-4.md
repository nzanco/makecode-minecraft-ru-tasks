### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Block und Agent am Punkt

## Station 4 — Lampen am Tor
1. Der Befehl **lamps** soll Lampen am Tor setzen: **X 74, Y 4, Z 12** und **X 78, Y 4, Z 12**.
2. Starte **lamps** vom ersten Goldblock aus, dann vom zweiten. Was stimmt nicht?
3. Tausche in den Befehlen die Positionsblöcke: Wo brauchst du ``||positions:Welt||``, wo ``||positions:~ ~ ~||``? Setze die Zahlen ein und starte von beiden Goldblöcken aus.

#### ~ tutorialhint
Das Tor steht immer am selben Platz.

```template
player.onChat("lamps", function () {
    blocks.place(GLOWSTONE, pos(2, 0, 4))
    blocks.place(GLOWSTONE, pos(6, 0, 4))
})
```

```ghost
player.onChat("lamps", function () {
    blocks.place(GLOWSTONE, world(0, 0, 0))
    blocks.place(GLOWSTONE, pos(0, 0, 0))
})
```
