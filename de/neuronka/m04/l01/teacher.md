### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Eine Wand zwischen zwei Ecken

## Eine Wand zwischen zwei Ecken

Sieh dir beide Ecken an. Sage, was nach dem Befehl **wall** gebaut wird.

#### ~ tutorialhint

Vergleiche X, Y und Z der beiden Ecken.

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
