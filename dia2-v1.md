# Dia 2: la Cometa

### @flyoutOnly true
### @hideIteration true

## Dia 2: la Cometa @showdialog

Chispi tiene que llegar a la **cometa**. El camino tiene **dos esquinas**.

## Mira el codigo

Mira los bloques **girar**. Ponte detras de Chispi, mirando hacia donde mira el.

## Arreglalo

Comprueba hacia que lado gira en cada esquina y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 3)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 4)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 4)
agent.destroy(FORWARD)
```

```ghost
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
```
