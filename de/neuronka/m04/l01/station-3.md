### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1

# Der Boden für das Haus

## Der Boden für das Haus

1. Suche im Raum das gelbe und das grüne Feld. Das sind die Ecken des Bodens: **52, 4, 13** und **58, 4, 19**.
2. Füge in **house** den Block zum Füllen ein. Wähle Eichenholzbretter und setze für beide Ecken je eine Weltposition ein. Trage die Zahlen aus dem Plan ein.
3. Sage, wie lang und breit der Boden sein wird. Starte **house** und vergleiche das Ergebnis mit dem Plan.

#### ~ tutorialhint

Beide Ecken liegen auf Y = 4. Zähle die beiden Eckfelder mit.

```template
player.onChat("house", function () {
})
```

```ghost
player.onChat("house", function () {
    blocks.fill(PLANKS_OAK, world(52, 4, 13), world(58, 4, 19), FillOperation.Replace)
})
```
