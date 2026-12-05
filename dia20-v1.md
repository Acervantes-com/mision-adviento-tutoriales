# El Lago: los patines

### @flyoutOnly true
### @hideIteration true

## El Lago: los patines @showdialog

Haz un puente con CURVA hasta la isla escondida de los Patines.

## Mira el codigo

El puente tiene **dos tramos**. Mira el numero de **cada repetir**.

## Arreglalo

Cuenta el agua de cada tramo por separado y corrige el que falla. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 4; index++) {
    agent.move(FORWARD, 1)
    agent.place(DOWN)
}
agent.turn(LEFT_TURN)
for (let index = 0; index < 2; index++) {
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
agent.setSlot(2)
agent.move(UP, 1)
```
