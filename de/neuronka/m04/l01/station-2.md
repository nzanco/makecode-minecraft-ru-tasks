### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Ein Boden aus einer Schicht

## Ein Boden aus einer Schicht

1. Auf dem Plan hat der Boden eine Schicht. Starte **floor** und vergleiche das Ergebnis mit dem Plan.
2. Sage, was du siehst und welche Zahl die Höhe angibt.
3. Drücke den Knopf zum Zurücksetzen, ändere eine Zahl und starte **floor** noch einmal.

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
