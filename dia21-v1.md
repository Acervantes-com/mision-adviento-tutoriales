# La Torre: la llave

### @flyoutOnly true
### @hideIteration true

## La Torre: la llave @showdialog

Construye 4 ESCALONES, sube al primer piso y coge la LLAVE.

## Mira el codigo

Mira los bloques de **un escalon**, dentro del **repetir**.

## Arreglalo

Fijate **donde** pone Chispi el tablon: delante o abajo? Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 4; index++) {
    agent.move(UP, 1)
    agent.move(FORWARD, 1)
    agent.place(FORWARD)
}
agent.move(FORWARD, 1)
agent.destroy(FORWARD)
```

```ghost
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
agent.place(DOWN)
for (let index = 0; index < 4; index++) {
}
agent.destroy(DOWN)
if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
}
agent.place(UP)
while (!(agent.detect(AgentDetection.Block, FORWARD))) {
}
if (agent.inspect(AgentInspection.Block, FORWARD) == SNOW) {
}
agent.setSlot(2)
agent.move(UP, 1)
```
