# El Lago: el puente

### @flyoutOnly true
### @hideIteration true

## El Lago: el puente @showdialog

Haz un PUENTE hasta la isla del trineo.

## Mira el codigo

Chispi **coloca antes de avanzar**: el primer bloque cae en mal sitio.

## Arreglalo

Cambia el orden: primero **avanzar**, luego **colocar abajo**. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 9; index++) {
    agent.place(DOWN)
    agent.move(FORWARD, 1)
}
agent.move(FORWARD, 1)
```

```ghost
agent.teleportToPlayer()
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
for (let index = 0; index < 4; index++) {
}
agent.place(DOWN)
```
