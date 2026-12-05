# Dia 12: los polvorones

### @flyoutOnly true
### @hideIteration true

## Dia 12: los polvorones @showdialog

Mini-jefe! Lleva a Chispi a la ESQUINA de la bandeja y rompe los 8 POLVORONES.

## Mira el codigo

Mira los bloques que hay **antes** del bucle: a donde llevan a Chispi?

## Arreglalo

Sigue el camino amarillo con el dedo y cuenta las baldosas. Cambia lo que no coincida y pulsa **Ejecutar**.

## Si falla

Pulsa el **boton del barril** y prueba otra vez.

```template
agent.move(FORWARD, 2)
agent.turn(LEFT_TURN)
agent.move(FORWARD, 2)
agent.turn(RIGHT_TURN)
for (let index = 0; index < 4; index++) {
    for (let index2 = 0; index2 < 2; index2++) {
        agent.move(FORWARD, 2)
        agent.destroy(DOWN)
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
