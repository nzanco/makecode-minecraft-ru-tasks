### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Свой участок по координатам

## Станция 3 — Колышек не на месте
1. Углы участка: X 63 и 68, Z 13 и 18. Запусти **plot**.
2. Один колышек встал не на угол. Найди его команду.
3. Скажи, какое число неверное и каким должно быть. Поменяй одно число.
4. Нажми каменную кнопку и запусти **plot** ещё раз.

#### ~ tutorialhint
Сравни числа команды с числами угла по порядку: X, Y, Z.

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
