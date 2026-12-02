### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Block und Agent am Punkt

## Station 3 — Eine Mauer auf dem Grundstück
1. Das Programm **plot** setzt vier Pflöcke und baut eine Mauer. Pflöcke und Mauer nicht ändern.
2. Der Agent soll **auf** dem Eckpflock **52, 3, 8** stehen und nach Osten schauen. Setze Zahlen und Richtung im Teleport-Block.
3. Sag, wo die Mauer anfängt und wo sie endet, und starte **plot**.
4. Drücke den Steinknopf. Baue die Mauer an der Westseite — nach Süden.

#### ~ tutorialhint
Der Agent steht auf dem Pflock — einen Block über dem Boden.

```template
agent.setItem(PLANKS_OAK, 64, 1)
player.onChat("plot", function () {
    blocks.place(REDSTONE_BLOCK, world(52, 3, 8))
    blocks.place(REDSTONE_BLOCK, world(56, 3, 8))
    blocks.place(REDSTONE_BLOCK, world(52, 3, 12))
    blocks.place(REDSTONE_BLOCK, world(56, 3, 12))
    agent.teleport(world(55, 4, 16), WEST)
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
    agent.teleport(world(0, 0, 0), WEST)
})
```
