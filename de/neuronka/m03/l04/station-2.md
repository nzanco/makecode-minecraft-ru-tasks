### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Das eigene Grundstück nach Koordinaten

## Station 2 — Dein Grundstück
1. Wähle ein Grundstück. **A:** Ecken X 32 und 37, Z 13 und 18, Mauer an der Nordseite. **B:** Ecken X 40 und 45, Z 13 und 18, Mauer an der Westseite. **C:** Ecken X 48 und 53, Z 13 und 18, Mauer an der Südseite.
2. Schreib **plot**: vier Pflöcke im Boden, der Agent auf einem Eckpflock, ein Schritt vorwärts und eine Mauer, 4 lang und 2 hoch.
3. Sag, wo jeder Pflock landet und wo die Mauer anfängt und endet. Starte **plot**.
4. Drück den Steinknopf, geh an eine andere Stelle und starte noch einmal.

#### ~ tutorialhint
Ein Pflock hat Y 3. Der Agent auf dem Pflock hat Y 4. Osten — X wächst, Süden — Z wächst.

```template
agent.setItem(PLANKS_OAK, 64, 1)
player.onChat("plot", function () {

})
```

```ghost
player.onChat("plot", function () {
    blocks.place(REDSTONE_BLOCK, world(0, 0, 0))
    agent.teleport(world(0, 0, 0), EAST)
    agent.move(FORWARD, 1)
    for (let index = 0; index < 4; index++) {
        agent.move(UP, 1)
        agent.place(DOWN)
        agent.move(DOWN, 2)
    }
})
```
