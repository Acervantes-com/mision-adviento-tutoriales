# Dia 6: las Herraduras

### @flyoutOnly true
### @hideIteration true

## Dia 6: las Herraduras @showdialog

Chispi tiene que quitar las **herraduras**. Entre una y otra hay un hueco.

## Mira el codigo

Mira que bloques estan **dentro** de repetir y cuales **fuera**.

## Arreglalo

Cuenta los pasos de una herradura a la siguiente, coloca bien los bloques y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 5; index++) {
    agent.destroy(FORWARD)
}
agent.move(FORWARD, 2)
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
