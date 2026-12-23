### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Eine Reihe mit einem Block weniger

## Eine Reihe mit einem Block weniger

1. Sage, wie viele Blöcke die Reihe haben wird. Starte **row** und zähle die Blöcke.
2. Drücke den Knopf zum Zurücksetzen. Ändere eine Zahl, damit die Reihe um einen Block kürzer wird.
3. Starte **row** noch einmal und vergleiche die Reihe mit der ersten.

#### ~ tutorialhint

Verschiebe die zweite Ecke um ein Feld näher an die erste.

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
