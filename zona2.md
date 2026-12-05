# El Establo: los cascabeles

### @flyoutOnly true
### @hideIteration true

## El Establo: los cascabeles @showdialog

Hay 8 CASCABELES en el pasillo. Chispi tiene que quitarlos todos.

## Mira el codigo

El bucle **repetir** se repite pocas veces.

## Arreglalo

Cuenta los cascabeles y cambia el numero. Pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 4; index++) {
    agent.destroy(FORWARD)
    agent.move(FORWARD, 2)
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
```
