### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Пол для дома

## Пол для дома

1. Найди в комнате жёлтую и зелёную клетки. Это углы пола: **52, 4, 13** и **58, 4, 19**.
2. В команду **house** добавь «заполнить блоками». Выбери дубовые доски и вставь «мир» в оба поля для углов. Впиши числа с чертежа.
3. Назови длину и ширину пола, запусти **house** и сравни с чертежом.

#### ~ tutorialhint

У пола оба угла на высоте 4. При счёте включи обе угловые клетки.

```template
player.onChat("house", function () {
})
```

```ghost
player.onChat("house", function () {
    blocks.fill(PLANKS_OAK, world(52, 4, 13), world(58, 4, 19), FillOperation.Replace)
})
```
