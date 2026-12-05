# Dia 9: la receta

### @flyoutOnly true
### @hideIteration true

## Dia 9: la receta @showdialog

Los 4 trozos de la Receta Secreta estan en las 4 ESQUINAS blancas de la bandeja.

## Mira el codigo

Mira lo que hay **dentro** del bloque **repetir**: que hace Chispi en cada lado?

## Arreglalo

Sigue la bandeja con el dedo. Que le falta a Chispi al llegar a cada esquina? Cambialo y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 1)
for (let index = 0; index < 4; index++) {
    agent.move(FORWARD, 4)
    agent.destroy(DOWN)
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
```
