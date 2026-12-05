# El Taller: la llave

### @flyoutOnly true
### @hideIteration true

## El Taller: la llave @showdialog

Chispi tiene que llegar hasta la LLAVE dorada, paso a paso.

## Mira el codigo

Este programa tiene **un error**: un giro va al reves.

## Arreglalo

Cambia el giro que esta mal y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 5)
agent.turn(RIGHT_TURN)
agent.move(FORWARD, 6)
agent.turn(RIGHT_TURN)
agent.move(FORWARD, 3)
agent.destroy(FORWARD)
agent.move(FORWARD, 1)
```

```ghost
agent.teleportToPlayer()
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
```
