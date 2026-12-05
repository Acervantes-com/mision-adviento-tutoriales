# El Bosque: los farolillos

### @flyoutOnly true
### @hideIteration true

## El Bosque: los farolillos @showdialog

Pon un FAROLILLO solo donde hay ORO en el suelo.

## Mira el codigo

Chispi pone farolillos en **todas** las casillas. Asi no vale!

## Arreglalo

Mete **colocar arriba** dentro de un **si** que mire si hay **oro** debajo.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 12; index++) {
    agent.move(FORWARD, 1)
    agent.place(UP)
}
```

```ghost
agent.teleportToPlayer()
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
for (let index = 0; index < 4; index++) {
}
if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
}
agent.place(UP)
```
