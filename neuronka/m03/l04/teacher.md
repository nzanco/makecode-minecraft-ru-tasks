### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Свой участок по координатам

## Участок учителя
1. **plot** ставит колышки на X 82 и 87, Z 13 и 18 и строит стену на восток.
2. Для показа на юг поменяй «восток» на «юг» и нажми каменную кнопку.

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
