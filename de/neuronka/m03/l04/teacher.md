### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Das eigene Grundstück nach Koordinaten

## Grundstück der Lehrkraft
1. **plot** setzt Pflöcke auf X 82 und 87, Z 13 und 18 und baut die Mauer nach Osten.
2. Für die Vorführung nach Süden „Osten" auf „Süden" stellen und den Steinknopf drücken.

```template
agent.setItem(PLANKS_OAK, 64, 1)
player.onChat("plot", function () {
    blocks.place(REDSTONE_BLOCK, world(82, 3, 13))
    blocks.place(REDSTONE_BLOCK, world(87, 3, 13))
    blocks.place(REDSTONE_BLOCK, world(82, 3, 18))
    blocks.place(REDSTONE_BLOCK, world(87, 3, 18))
    agent.teleport(world(82, 4, 13), EAST)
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
    blocks.place(REDSTONE_BLOCK, world(82, 3, 13))
    blocks.place(REDSTONE_BLOCK, world(87, 3, 13))
    blocks.place(REDSTONE_BLOCK, world(82, 3, 18))
    blocks.place(REDSTONE_BLOCK, world(87, 3, 18))
    agent.teleport(world(82, 4, 13), EAST)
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
