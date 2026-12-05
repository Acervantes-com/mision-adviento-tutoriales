# Dia 10: los bastones

### @flyoutOnly true
### @hideIteration true

## Dia 10: los bastones @showdialog

Los 5 BASTONES de caramelo estan en escalera. Chispi tiene que hacer zigzag.

## Mira el codigo

Mira los dos bloques **girar** que hay dentro de **repetir**.

## Arreglalo

Ponte detras de Chispi y sigue la escalera. Hacia que lado gira en cada giro? Cambialo y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 5; index++) {
    agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
    agent.move(FORWARD, 1)
    agent.turn(LEFT_TURN)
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
