### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Свой участок по координатам

## Станция 2 — Свой участок
1. Выбери участок. **A:** углы X 32 и 37, Z 13 и 18, стена вдоль северной стороны. **B:** углы X 40 и 45, Z 13 и 18, стена вдоль западной стороны. **C:** углы X 48 и 53, Z 13 и 18, стена вдоль южной стороны.
2. Напиши **plot**: четыре колышка в земле, Агент на угловом колышке, шаг вперёд и стена 4 в длину и 2 в высоту.
3. Скажи, где встанет каждый колышек и где начнётся и кончится стена. Запусти **plot**.
4. Нажми каменную кнопку, отойди в другое место и запусти ещё раз.

#### ~ tutorialhint
Колышек — Y 3. Агент на колышке — Y 4. Восток — X растёт, юг — Z растёт.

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
