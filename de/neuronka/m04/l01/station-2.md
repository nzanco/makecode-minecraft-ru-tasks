### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Ein Boden aus einer Schicht

## Ein Boden aus einer Schicht

1. Auf dem Plan hat der Boden eine Schicht, beide Ecken liegen auf der Höhe Y = 4. Starte **floor** und zähle die Schichten.
2. Sage, wie viele Schichten du siehst. Vergleiche die Höhe Y in den beiden Ecken.
3. Drücke den Knopf zum Zurücksetzen. Ändere eine Zahl, damit der ganze Boden auf der Höhe 4 liegt. Starte **floor** noch einmal.

#### ~ tutorialhint

Vergleiche bei beiden Ecken die zweite Zahl. Die beiden Ecken liegen auf derselben Höhe.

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
