# Dia 7: las Mantas

### @flyoutOnly true
### @hideIteration true

## Dia 7: las Mantas @showdialog

Chispi tiene que poner una **manta roja** en el suelo de cada cuadra.

## Mira el codigo

Mira el bloque **colocar**: hacia donde pone la manta?

## Arreglalo

Haz que la manta vaya donde tiene que ir y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 6; index++) {
    agent.move(FORWARD, 1)
    agent.place(FORWARD)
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
```
