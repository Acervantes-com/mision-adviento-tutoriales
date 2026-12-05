# Dia 1: la Peonza Roja

### @flyoutOnly true
### @hideIteration true

## Dia 1: la Peonza Roja @showdialog

Chispi tiene que llegar a la **peonza** y romper su caja.

## Mira el codigo

Cuenta las **rayas** del camino hasta la esquina y mira el numero del primer **avanzar**.

## Arreglalo

Cambia el numero que no coincide y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 3)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 5)
agent.destroy(FORWARD)
```

```ghost
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
```
