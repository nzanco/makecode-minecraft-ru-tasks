### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Блок и Агент в точке

## Станция 2 — С колышка на колышек
1. Программа **go** ставит Агента на колышек **32, 3, 8** и ведёт вперёд. Сейчас он смотрит на запад.
2. Соседний колышек — **37, 3, 8**. Какое число растёт? Выбери ориентацию и число шагов. Скажи, где Агент остановится, и запусти **go**.
3. Теперь колышек на другой стороне — **32, 3, 14**. Выбери ориентацию и шаги и запусти **go**.

#### ~ tutorialhint
Восток — X растёт, юг — Z растёт.

```template
player.onChat("go", function () {
    agent.teleport(world(32, 4, 8), WEST)
    agent.move(FORWARD, 5)
})
```

```ghost
player.onChat("go", function () {
    agent.teleport(world(0, 0, 0), WEST)
    agent.move(FORWARD, 1)
})
```
