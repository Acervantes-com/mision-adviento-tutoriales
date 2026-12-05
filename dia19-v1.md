# El Lago: el gorro

### @flyoutOnly true
### @hideIteration true

## El Lago: el gorro @showdialog

Chispi sube con una COLUMNA de nieve hasta el GORRO y lo coge.

## Mira el codigo

Mira los **dos bloques de dentro del repetir**. En que orden van?

## Arreglalo

Chispi tiene que **subir antes** de colocar abajo. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 1)
for (let index = 0; index < 3; index++) {
    agent.place(DOWN)
    agent.move(UP, 1)
}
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
