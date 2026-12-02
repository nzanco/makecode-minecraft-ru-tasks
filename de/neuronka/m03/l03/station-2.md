### @hideIteration true
### @flyoutOnly 1
### @explicitHints 1


# Block und Agent am Punkt

## Station 2 — Von Pflock zu Pflock
1. Das Programm **go** setzt den Agenten auf den Pflock **32, 3, 8** und lässt ihn vorwärts gehen. Jetzt schaut er nach Westen.
2. Der nächste Pflock ist **37, 3, 8**. Welche Zahl wächst? Wähle die Richtung und die Schritte. Sag, wo der Agent stehen bleibt, und starte **go**.
3. Jetzt der Pflock auf der anderen Seite — **32, 3, 14**. Wähle Richtung und Schritte und starte **go**.

#### ~ tutorialhint
Osten — X wächst, Süden — Z wächst.

```template
player.onChat("go", function () {
    agent.teleport(world(32, 4, 8), WEST)
    agent.move(FORWARD, 5)
})
```

```ghost
player.onChat("go", function () {
    agent.teleport(world(0, 0, 0), WEST)
    agent.move(FORWARD, 1)
})
```
