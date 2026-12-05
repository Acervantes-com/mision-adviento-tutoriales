# Dia 3: el Tambor

### @flyoutOnly true
### @hideIteration true

## Dia 3: el Tambor @showdialog

Chispi tiene que romper las **2 cajas** y luego el **tambor**.

## Mira el codigo

Lee el programa en voz alta, de arriba abajo. Esta Chispi **delante** de la caja cuando la rompe?

## Arreglalo

Pon los bloques en el **orden** bueno y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.destroy(FORWARD)
agent.move(FORWARD, 2)
agent.move(FORWARD, 1)
agent.destroy(FORWARD)
agent.move(FORWARD, 3)
agent.destroy(FORWARD)
```

```ghost
agent.move(FORWARD, 1)
agent.turn(LEFT_TURN)
agent.turn(RIGHT_TURN)
agent.destroy(FORWARD)
```
