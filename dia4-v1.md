# Dia 4: la Llave

### @flyoutOnly true
### @hideIteration true

## Dia 4: la Llave @showdialog

Chispi tiene que **tapar el hueco**, cruzar y romper la caja de la **llave**.

## Mira el codigo

Sigue el camino con el dedo y compara con el programa. Que pasa justo **antes de cruzar el hueco**?

## Arreglalo

Usa el bloque **colocar abajo** donde haga falta y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 4)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 3)
agent.move(FORWARD, 3)
agent.destroy(FORWARD)
```

```ghost
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
agent.place(DOWN)
```
