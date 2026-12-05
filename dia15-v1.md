# Dia 15: el trineo

### @flyoutOnly true
### @hideIteration true

## Dia 15: el trineo @showdialog

Quita los montones de NIEVE del sendero, pero NO rompas el TRINEO del final.

## Mira el codigo

Mira el bloque **si**: que bloque esta buscando Chispi delante?

## Arreglalo

Mira lo que hay de verdad en el sendero y cambia el bloque que busca el **si**. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 12; index++) {
    if (agent.inspect(AgentInspection.Block, FORWARD) == GOLD_BLOCK) {
        agent.destroy(FORWARD)
    }
    agent.move(FORWARD, 1)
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
