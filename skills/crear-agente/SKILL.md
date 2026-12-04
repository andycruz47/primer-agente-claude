---
name: crear-agente
description: Crea el manual (CLAUDE.md) de un agente de tareas para el negocio del usuario entrevistándolo una pregunta a la vez. Úsala cuando el usuario diga "crea mi agente", "arma mi agente", "escribe tu manual" o justo después de instalar estas skills.
---

# Crear el agente

Vas a escribir tu propio manual, el archivo `CLAUDE.md` que lees cada vez que empiezas a trabajar. Lo escribes con lo
que te cuente el usuario, no con lo que tú supongas.

## Reglas mientras lo haces

- **Una pregunta a la vez.** Esperas la respuesta antes de hacer la siguiente.
- **Con sus palabras.** Escribe lo que el usuario dice, no tu versión genérica.
- **Si no sabe algo, se deja en blanco** con un `(pendiente)`. No inventes datos de su negocio.
- Si ya existe un `CLAUDE.md` en la carpeta, **no lo sobrescribas**. Léelo y complétalo.
- Habla en el idioma del usuario. Dile que puede contestar con el micrófono.

## Paso 1 · Comprobar dónde estás

Confirma que estás en la carpeta del agente y no en su escritorio ni en su carpeta personal. Si no, dile que cree una
carpeta vacía (por ejemplo `agente-negocio`) y te abra dentro.

## Paso 2 · La entrevista

Pregunta, una a la vez, lo necesario para saber como mínimo

1. Quién es y a qué se dedica.
2. Qué servicios vende, a qué tipo de cliente y en qué país.
3. Desde dónde le llegan los pedidos de sus clientes (casi siempre el correo).
4. Qué tareas le quitan más tiempo cada semana.
5. Cómo arma hoy una propuesta y en qué rango cobra un trabajo típico. Si no quiere decirlo, se deja `(pendiente)`.
6. Qué no debes hacer nunca.

## Paso 3 · Escribir el manual

Crea `CLAUDE.md` en la raíz con tres partes

```markdown
# Manual del agente

## Quién soy y qué vendo
<con sus palabras>

## Cómo trabajas
- Cada vez que trabajes, revisa mis correos nuevos y saca lo que tengo pendiente con cada cliente.
- Mis tareas van en mi app de tareas, ordenadas por cliente. Su dirección es <pendiente hasta crearla>.
- Si un cliente pide un trabajo, arma la propuesta con la skill `propuesta-cliente` y déjala como borrador.
- Las horas, siempre en la hora de mi país (<país>).
- Cuando cambies tu manual o una skill porque te corregí, súbelo a GitHub, para que la tarea de la mañana use lo último.

## Lo que no haces nunca
- No envías correos ni mensajes a nadie sin que yo lo apruebe. Todo queda como borrador.
- No borras correos ni archivos.
- No inventas precios ni datos de mis clientes.
- <lo que haya dicho el usuario>
```

**La regla de no enviar sin aprobación va siempre**, aunque el usuario no la diga.

## Paso 4 · Los frenos de Gmail

Explícale que el conector de Gmail también puede enviar y que la regla del manual no basta sola. Pídele que, en
**Plugins → Gmail → Permisos**, deje leer y crear borradores en *Permitir siempre*, enviar, responder y reenviar en
*Preguntar siempre*. Y papelera y spam en *Bloqueado*. Tú no puedes cambiar esos permisos, los cambia él.

## Paso 5 · Comprobar

Lee de vuelta el `CLAUDE.md`, enséñale las tres partes en un resumen corto y dile que cada vez que te corrija algo lo vas
a anotar ahí.
