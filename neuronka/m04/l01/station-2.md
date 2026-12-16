### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Пол в один слой

## Пол в один слой

1. На чертеже пол в один слой. Запусти **floor** и сравни.
2. Скажи, что получилось и какое число задаёт высоту.
3. Нажми кнопку сброса, поменяй одно число и снова запусти **floor**.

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
