# La Torre: las agujas

### @flyoutOnly true
### @hideIteration true

## La Torre: las agujas @showdialog

Sube 3 ESCALONES y pon AGUJAS solo sobre las marcas de ORO.

## Mira el codigo

El programa tiene **dos partes**: subir y poner agujas. Mira la segunda.

## Arreglalo

Las agujas negras estan en una ranura. Es la que elige Chispi? Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 3; index++) {
    agent.move(UP, 1)
    agent.move(FORWARD, 1)
    agent.place(DOWN)
}
agent.setSlot(1)
for (let index = 0; index < 4; index++) {
    agent.move(FORWARD, 1)
    if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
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
```
