# La Torre: la estrella

### @flyoutOnly true
### @hideIteration true

## La Torre: la estrella @showdialog

Sube a la TORRE escalon a escalon y pon la ESTRELLA.

## Mira el codigo

La escalera **se queda corta**: le faltan escalones.

## Arreglalo

Cambia el numero del bucle hasta llegar arriba. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 6; index++) {
    agent.move(UP, 1)
    agent.move(FORWARD, 1)
    agent.place(DOWN)
}
agent.move(FORWARD, 3)
agent.move(UP, 1)
agent.setSlot(2)
agent.place(FORWARD)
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
agent.move(UP, 1)
agent.setSlot(2)
agent.place(FORWARD)
```
