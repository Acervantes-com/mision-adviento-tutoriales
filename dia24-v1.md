# La Torre: la estrella

### @flyoutOnly true
### @hideIteration true

## La Torre: la estrella @showdialog

Escalera de 4, GIRA, busca el PEDESTAL sin contar y pon la ESTRELLA encima.

## Mira el codigo

Revisa el programa **por trozos**: escalones, giro, buscar el pedestal, colocar.

## Arreglalo

La Estrella esta en la **ranura 2**. Que ranura elige Chispi? Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 4; index++) {
    agent.move(UP, 1)
    agent.move(FORWARD, 1)
    agent.place(DOWN)
}
agent.turn(LEFT_TURN)
while (!(agent.detect(AgentDetection.Block, FORWARD))) {
    agent.move(FORWARD, 1)
}
agent.setSlot(1)
agent.move(UP, 1)
agent.place(FORWARD)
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
agent.place(FORWARD)
```
