### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Das eigene Grundstück nach Koordinaten

## Station 3 — Ein Pflock am falschen Platz
1. Die Ecken des Grundstücks: X 63 und 68, Z 13 und 18. Starte **plot**.
2. Ein Pflock steht nicht an der Ecke. Finde seinen Befehl.
3. Sag, welche Zahl falsch ist und wie sie sein muss. Ändere eine Zahl.
4. Drück den Steinknopf und starte **plot** noch einmal.

#### ~ tutorialhint
Vergleiche die Zahlen des Befehls mit den Zahlen der Ecke der Reihe nach: X, Y, Z.

```template
agent.setItem(PLANKS_OAK, 64, 1)
player.onChat("plot", function () {
    blocks.place(REDSTONE_BLOCK, world(63, 3, 13))
    blocks.place(REDSTONE_BLOCK, world(68, 3, 13))
    blocks.place(REDSTONE_BLOCK, world(63, 3, 18))
    blocks.place(REDSTONE_BLOCK, world(68, 3, 16))
    agent.teleport(world(63, 4, 13), EAST)
    agent.move(FORWARD, 1)
    for (let index = 0; index < 4; index++) {
        for (let index2 = 0; index2 < 2; index2++) {
            agent.move(UP, 1)
            agent.place(DOWN)
        }
        agent.move(FORWARD, 1)
        agent.move(DOWN, 2)
    }
})
```

```ghost
player.onChat("plot", function () {
    blocks.place(REDSTONE_BLOCK, world(0, 0, 0))
})
```
