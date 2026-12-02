### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Блок и Агент в точке

## Станция 4 — Фонари у ворот
1. Команда **lamps** должна ставить фонари у ворот: **X 74, Y 4, Z 12** и **X 78, Y 4, Z 12**.
2. Запусти **lamps** с первого золотого блока, потом со второго. Что не так?
3. Поменяй в командах блоки положения: где нужен ``||positions:мир||``, а где ``||positions:~ ~ ~||``? Поставь числа и запусти с двух золотых блоков.

#### ~ tutorialhint
Ворота всегда на одном месте.

```template
player.onChat("lamps", function () {
    blocks.place(GLOWSTONE, pos(2, 0, 4))
    blocks.place(GLOWSTONE, pos(6, 0, 4))
})
```

```ghost
player.onChat("lamps", function () {
    blocks.place(GLOWSTONE, world(0, 0, 0))
    blocks.place(GLOWSTONE, pos(0, 0, 0))
})
```
