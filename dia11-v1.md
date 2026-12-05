# Dia 11: el cortador

### @flyoutOnly true
### @hideIteration true

## Dia 11: el cortador @showdialog

Dibuja el BORDE de la galleta: 8 huecos alrededor del centro.

## Mira el codigo

Hay un bucle **dentro** de otro bucle. Mira el numero de cada uno.

## Arreglalo

Cuenta los pasos de un lado y cuenta los lados. Que numero va en cada bucle? Cambialo y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 1)
for (let index = 0; index < 2; index++) {
    for (let index2 = 0; index2 < 4; index2++) {
        agent.place(DOWN)
        agent.move(FORWARD, 1)
    }
    agent.turn(LEFT_TURN)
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
