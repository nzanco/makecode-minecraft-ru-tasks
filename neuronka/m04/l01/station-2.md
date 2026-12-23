### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Пол в один слой

## Пол в один слой

1. На чертеже пол в один слой, оба угла на высоте Y = 4. Запусти **floor** и посчитай слои.
2. Скажи, сколько слоёв получилось. Сравни высоту Y в двух углах.
3. Нажми кнопку сброса. Поменяй одно число, чтобы у всего пола стало Y = 4. Снова запусти **floor**.

#### ~ tutorialhint

Сравни второе число в двух углах. На полу оба угла на одной высоте.

```template
player.onChat("floor", function () {
    blocks.fill(PLANKS_OAK, world(33, 4, 14), world(37, 5, 17), FillOperation.Replace)
})
```

```ghost
player.onChat("floor", function () {
    blocks.fill(PLANKS_OAK, world(33, 4, 14), world(37, 4, 17), FillOperation.Replace)
})
```
