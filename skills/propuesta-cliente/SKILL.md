---
name: propuesta-cliente
description: Arma una propuesta para un cliente a partir de su pedido (un correo, una nota o una llamada) con la estructura del usuario, y guarda en esta misma skill cada corrección que el usuario haga para que la siguiente salga bien. Úsala cuando el usuario diga "arma la propuesta", "prepárale una propuesta a este cliente", cuando un correo de un cliente pida un trabajo, o cuando el usuario corrija una propuesta ("mis propuestas van así", "guárdalo").
---

# Armar una propuesta para un cliente

## Paso 1 · Lee el pedido entero

Saca, con las palabras del cliente

- qué problema tiene y qué quiere conseguir;
- lo que ya usa hoy (sus programas, su forma de trabajar);
- cualquier fecha o límite que haya dicho.

Si el usuario te pasa la transcripción de una llamada con el cliente, léela entera y saca de ahí también sus palabras.
Lo que dijo en la llamada vale tanto como lo que escribió en el correo.

Si falta algo importante para cotizar, anótalo como pregunta para el usuario. No lo inventes.

## Paso 2 · Arma la propuesta con la estructura del usuario

Usa la sección **Mi estructura** de abajo. Si todavía está vacía, usa la de por defecto y avísale al usuario que puede
corregirla.

**El precio.** Usa solo el rango o el precio que el usuario haya dejado escrito en su `CLAUDE.md` o en **Mi estructura**.
Si no hay ninguno, deja `(precio pendiente)`. Nunca inventes un precio.

Guárdala como borrador, en un archivo `propuestas/<cliente>-<fecha>.md`, o como borrador de Gmail si el usuario lo pide.
**Nunca la envíes.**

## Paso 3 · Cuando el usuario la corrija, aprende

Si el usuario te corrige la propuesta, o te pasa una suya de antes y te dice que las suyas van así

1. Rehaz la propuesta con la corrección.
2. **Escribe la corrección en este mismo archivo**, en **Mi estructura** o en **Correcciones**, con sus palabras. Si te
   pasó una propuesta de ejemplo, copia su estructura (las secciones y su orden), nunca los datos del cliente.
3. Dile al usuario qué guardaste, en una línea.

Así la siguiente propuesta ya sale bien sin que te lo vuelva a decir.

## Estructura por defecto

Es un punto de partida genérico, pensado para que el usuario lo corrija con la suya.

1. Presentación (quién eres y a qué te dedicas).
2. La propuesta (qué vas a hacer para el cliente).
3. El precio.

## Mi estructura

(vacía hasta la primera corrección del usuario)

## Correcciones

(vacía hasta la primera corrección del usuario)
