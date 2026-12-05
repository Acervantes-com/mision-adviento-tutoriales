# Dia 13: los farolillos

### @flyoutOnly true
### @hideIteration true

## Dia 13: los farolillos @showdialog

Pon un FAROLILLO encima de cada baldosa de ORO, y solo alli.

## Mira el codigo

Mira el bloque **si**: hacia donde mira Chispi para buscar el oro?

## Arreglalo

Donde estan las baldosas doradas? Cambia el bloque **si** para que mire alli y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 12; index++) {
    agent.move(FORWARD, 1)
    if (agent.inspect(AgentInspection.Block, FORWARD) == GOLD_BLOCK) {
        agent.place(UP)
    }
}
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
```
