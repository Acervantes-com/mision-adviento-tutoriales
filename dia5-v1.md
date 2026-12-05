# Dia 5: los Cascabeles

### @flyoutOnly true
### @hideIteration true

## Dia 5: los Cascabeles @showdialog

Chispi tiene que quitar los **cascabeles** del pasillo con **repetir**.

## Mira el codigo

Cuenta los **cascabeles** del pasillo y mira el numero de **repetir**.

## Arreglalo

Cambia el numero si no coincide y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 5; index++) {
    agent.destroy(FORWARD)
    agent.move(FORWARD, 1)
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
