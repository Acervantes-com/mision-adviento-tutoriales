# El Lago: la bufanda

### @flyoutOnly true
### @hideIteration true

## El Lago: la bufanda @showdialog

Haz un puente de RAYAS: rojo, blanco, rojo, blanco... hasta la isla.

## Mira el codigo

Mira **dentro del repetir**: Chispi elige una ranura... y luego?

## Arreglalo

Antes del segundo bloque, Chispi tiene que **cambiar de ranura**. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 3; index++) {
    agent.setSlot(1)
    agent.move(FORWARD, 1)
    agent.place(DOWN)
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
```
