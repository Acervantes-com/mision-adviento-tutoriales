# Dia 8: las Zanahorias

### @flyoutOnly true
### @hideIteration true

## Dia 8: las Zanahorias @showdialog

Chispi tiene que romper las **8 balas de paja** de los dos pasillos.

## Mira el codigo

Hay dos pasillos y dos **repetir**. Mira que hay **entre** los dos bucles.

## Arreglalo

Piensa que necesita Chispi en la esquina y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
for (let index = 0; index < 4; index++) {
    agent.destroy(FORWARD)
    agent.move(FORWARD, 1)
}
for (let index = 0; index < 4; index++) {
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
