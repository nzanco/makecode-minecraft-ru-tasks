### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Das eigene Grundstück nach Koordinaten

## Station 1 — Der Pfosten am Tor
1. Starte **go**. Der Agent soll auf dem grünen Pfosten landen. Sag, wo er gelandet ist.
2. Von der gelben Markierung aus trifft das Programm den Pfosten. Von überall sonst nicht. Warum?
3. Ändere eine Sache, damit der Agent auf dem Pfosten **20, 4, 18** landet, egal wo du stehst.
4. Starte, geh an eine andere Stelle und starte noch einmal.

#### ~ tutorialhint
Der Pfosten steht fest. Ein Punkt mit ~ läuft dir nach.

```template
player.onChat("go", function () {
    agent.teleport(pos(4, 0, 3), EAST)
})
```

```ghost
player.onChat("go", function () {
    agent.teleport(world(0, 0, 0), EAST)
})
```
