### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Блок и Агент в точке

## Показ учителя
1. **peg** и **post** — колышек и блок на траве, **four** — четыре угла.
2. **east** и **south** — Агент с одной точки на восток и на юг.

```template
player.onChat("peg", function () {
    blocks.place(REDSTONE_BLOCK, world(94, 3, 13))
})
player.onChat("post", function () {
    blocks.place(REDSTONE_BLOCK, world(94, 4, 13))
})
player.onChat("four", function () {
    blocks.place(REDSTONE_BLOCK, world(92, 3, 6))
    blocks.place(REDSTONE_BLOCK, world(97, 3, 6))
    blocks.place(REDSTONE_BLOCK, world(92, 3, 10))
    blocks.place(REDSTONE_BLOCK, world(97, 3, 10))
})
player.onChat("east", function () {
    agent.teleport(world(92, 4, 16), EAST)
    agent.move(FORWARD, 3)
})
player.onChat("south", function () {
    agent.teleport(world(92, 4, 16), SOUTH)
    agent.move(FORWARD, 3)
})
```

```ghost
player.onChat("peg", function () {
    blocks.place(REDSTONE_BLOCK, world(94, 3, 13))
})
player.onChat("post", function () {
    blocks.place(REDSTONE_BLOCK, world(94, 4, 13))
})
player.onChat("four", function () {
    blocks.place(REDSTONE_BLOCK, world(92, 3, 6))
    blocks.place(REDSTONE_BLOCK, world(97, 3, 6))
    blocks.place(REDSTONE_BLOCK, world(92, 3, 10))
    blocks.place(REDSTONE_BLOCK, world(97, 3, 10))
})
player.onChat("east", function () {
    agent.teleport(world(92, 4, 16), EAST)
    agent.move(FORWARD, 3)
})
player.onChat("south", function () {
    agent.teleport(world(92, 4, 16), SOUTH)
    agent.move(FORWARD, 3)
})
```
