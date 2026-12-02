### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Блок и Агент в точке

## Станция 3 — Стена на участке
1. Программа **plot** ставит четыре колышка и строит стену. Колышки и стену не меняй.
2. Агент должен встать **на** угловой колышек **52, 3, 8** и смотреть на восток. Поставь числа и ориентацию в блоке телепорта.
3. Скажи, где стена начнётся и где кончится, и запусти **plot**.
4. Нажми каменную кнопку. Построй стену вдоль западной стороны — на юг.

#### ~ tutorialhint
Агент стоит на колышке — на один блок выше земли.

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
