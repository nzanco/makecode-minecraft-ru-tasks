### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Ряд короче на один блок

## Ряд короче на один блок

1. Скажи, сколько блоков будет в ряду. Запусти **row** и посчитай.
2. Нажми кнопку сброса. Укороти ряд на один блок, поменяв одно число.
3. Снова запусти **row** и сравни с первым рядом.

#### ~ tutorialhint

Сдвинь второй угол на одну клетку ближе к первому.

```template
player.onChat("row", function () {
    blocks.fill(PLANKS_OAK, world(14, 4, 15), world(18, 4, 15), FillOperation.Replace)
})
```

```ghost
player.onChat("row", function () {
    blocks.fill(PLANKS_OAK, world(14, 4, 15), world(17, 4, 15), FillOperation.Replace)
})
```
