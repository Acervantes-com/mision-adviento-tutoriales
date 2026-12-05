# Dia 16: la guirnalda

### @flyoutOnly true
### @hideIteration true

## Dia 16: la guirnalda @showdialog

Mini-jefe! Enciende las 5 LUCES de la guirnalda: solo encima del ORO.

## Mira el codigo

El sendero tiene dos tramos y el programa tiene dos bucles. Mira que hay **entre** los dos bucles.

## Arreglalo

Sigue el sendero con el dedo. Que hace Chispi en la esquina? Cambialo y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 6; index++) {
    agent.move(FORWARD, 1)
    if (agent.inspect(AgentInspection.Block, DOWN) == GOLD_BLOCK) {
        agent.place(UP)
    }
}
for (let index = 0; index < 5; index++) {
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
```
