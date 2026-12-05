# Dia 14: las bellotas

### @flyoutOnly true
### @hideIteration true

## Dia 14: las bellotas @showdialog

Recoge las 4 BELLOTAS de PLATA del sendero. Las demas baldosas no se tocan.

## Mira el codigo

Mira que bloques estan **dentro** del **si** y cuales fuera.

## Arreglalo

Que tiene que hacer Chispi SIEMPRE y que solo cuando hay plata? Colocalo donde toca y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 10; index++) {
    if (agent.inspect(AgentInspection.Block, DOWN) == IRON_BLOCK) {
        agent.destroy(DOWN)
        agent.move(FORWARD, 1)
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
