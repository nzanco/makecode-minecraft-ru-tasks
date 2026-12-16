### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Стена между двумя углами

## Стена между двумя углами

Посмотри на оба угла. Скажи, что появится после команды **wall**.

#### ~ tutorialhint

Сравни X, Y и Z в двух углах.

```template
player.onChat("wall", function () {
    blocks.fill(PLANKS_OAK, world(14, 4, 5), world(18, 6, 5), FillOperation.Replace)
})
```

```ghost
player.onChat("wall", function () {
    blocks.fill(PLANKS_OAK, world(14, 4, 5), world(18, 6, 5), FillOperation.Replace)
})
```
