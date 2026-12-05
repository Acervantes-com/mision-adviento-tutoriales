# El Lago: la campana

### @flyoutOnly true
### @hideIteration true

## El Lago: la campana @showdialog

Haz un PUENTE de tablones hasta la isla de la Campana.

## Mira el codigo

El puente **se queda corto**: mira el numero del **repetir**.

## Arreglalo

Cuenta los bloques de **agua** hasta la isla y cambia el numero. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 4; index++) {
    agent.move(FORWARD, 1)
    agent.place(DOWN)
}
agent.move(FORWARD, 1)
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
```
