### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Блок и Агент в точке

## Станция 1 — Колышки
1. Углы участка: **12, 3, 8**; **18, 3, 8**; **12, 3, 13** и **18, 3, 13**. Скажи, где встанут два колышка из программы **pegs**, и запусти **pegs** в чате.
2. Один колышек повис в воздухе. Сравни его числа с углом: X, Y, Z по порядку. Поменяй два числа местами.
3. Добавь две команды ``||blocks:разместить||`` для двух других углов. Скажи, где встанет каждый колышек.
4. Нажми каменную кнопку и запусти **pegs** ещё раз.

#### ~ tutorialhint
Колышек — в земле, у земли Y 3. Второе число — высота.

```template
player.onChat("pegs", function () {
    blocks.place(REDSTONE_BLOCK, world(12, 3, 8))
    blocks.place(REDSTONE_BLOCK, world(18, 13, 3))
})
```

```ghost
player.onChat("pegs", function () {
    blocks.place(REDSTONE_BLOCK, world(0, 0, 0))
})
```
