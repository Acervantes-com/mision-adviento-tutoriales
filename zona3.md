# La Cocina: la receta

### @flyoutOnly true
### @hideIteration true

## La Cocina: la receta @showdialog

Los 4 trozos de la receta estan en las 4 ESQUINAS blancas.

## Mira el codigo

Chispi avanza y rompe la esquina... pero **no gira**.

## Arreglalo

Anade un **girar a la izquierda** dentro del bucle. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 4; index++) {
    agent.move(FORWARD, 5)
    agent.destroy(DOWN)
}
```

```ghost
agent.teleportToPlayer()
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
for (let index = 0; index < 4; index++) {
}
agent.destroy(DOWN)
```
