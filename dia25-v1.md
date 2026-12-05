# El hueco 25: la Bola de Nieve

### @flyoutOnly true
### @hideIteration true

## El hueco 25: la Bola de Nieve @showdialog

Lleva la BOLA de nieve al hueco 25: escalones, giro y el copo azul.

## Mira el codigo

La escalera **se queda corta**: mira el primer bucle.

## Arreglalo

Cuenta los escalones que hacen falta y cambia el numero. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 1; index++) {
    agent.move(UP, 1)
    agent.move(FORWARD, 1)
    agent.place(DOWN)
}
agent.turn(LEFT_TURN)
agent.setSlot(2)
for (let index = 0; index < 4; index++) {
    agent.move(FORWARD, 1)
    if (agent.inspect(AgentInspection.Block, DOWN) == DIAMOND_BLOCK) {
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
if (agent.inspect(AgentInspection.Block, FORWARD) == SNOW) {
}
agent.setSlot(2)
agent.move(UP, 1)
agent.place(FORWARD)
if (agent.inspect(AgentInspection.Block, DOWN) == DIAMOND_BLOCK) {
}
```
