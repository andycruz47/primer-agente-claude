# Tu primer agente de inteligencia artificial con Claude Code

Esta es la guía del video **Crea tu primer agente de IA con Claude Code (en 15 minutos)**, con el prompt de la entrevista
y las dos skills que uso ahí. Con esto armas un agente que lleva las tareas de tu negocio, lee tu correo, te deja las
propuestas a clientes listas y trabaja solo cada mañana, aunque apagues tu computadora.

Y lo más importante, **nunca envía nada sin que tú lo apruebes.**

## Qué trae

| Skill | Qué hace |
|---|---|
| `crear-agente` | Te entrevista una pregunta a la vez y escribe el manual de tu agente (`CLAUDE.md`). Se usa una vez |
| `propuesta-cliente` | Arma una propuesta a partir del pedido de un cliente. Cuando la corriges, guarda la corrección en ella misma y la próxima ya sale bien |

## Lo que necesitas

- La aplicación de escritorio de Claude, en Windows o en Mac.
- Una suscripción de Claude. Con el plan de 20 dólares al mes alcanza para empezar. Si vas a tener varias rutinas en
  distintas áreas de tu negocio, te conviene el de 100.
- Una cuenta de Gmail y una de GitHub, las dos gratis.
- Una cuenta gratis de Fathom para grabar tus llamadas con clientes. El plan gratis graba y transcribe sin límite.

## Paso 0 · La casa del agente

1. Crea una carpeta vacía en tus documentos, por ejemplo `agente-negocio`.
2. Abre la aplicación de Claude, entra a **Code** y, donde dice la carpeta, elige **Abrir una carpeta** y selecciona la tuya.
3. Te va a preguntar si confías en esa carpeta. Dile que sí.
4. Elige el modelo y deja los permisos en **Automático**. Si prefieres ir más tranquilo, ponlos en **Manual** y te
   pregunta antes de cada cambio.

## Paso 1 · Instala las skills

Pídeselo a Claude en esa misma sesión

```
Instala las skills de este repositorio en esta carpeta.
https://github.com/andycruz47/primer-agente-claude
```

Si prefieres hacerlo a mano, copia las dos carpetas de `skills/` en `.claude/skills/` dentro de tu carpeta.

## Paso 2 · Su manual

Dile **"crea mi agente"**. Te va a entrevistar una pregunta a la vez. Contesta hablando con el micrófono, que es mucho
más rápido. Al terminar escribe el `CLAUDE.md` solo, en tres partes. Quién eres y qué vendes, cómo trabaja el agente y
lo que no hace nunca.

Si no quieres instalar nada, este es el prompt de la entrevista

```
Vas a ser mi agente de tareas del negocio. Antes de escribir nada, hazme las
preguntas que necesites, una por una, para armar tu CLAUDE.md. Al final escríbelo
en tres partes. Quién soy y qué vendo, cómo trabajas, y lo que no haces nunca.
Una regla va siempre en lo que no haces nunca. No envías correos ni mensajes a
nadie sin que yo lo apruebe, y no borras nada.
```

## Paso 3 · Conecta Gmail con frenos

En la aplicación, ve a **Plugins**, busca **Gmail** y dale a **Conectar**. Luego entra a la pestaña **Permisos** del
conector y déjalo así

| Herramientas | Permiso |
|---|---|
| Leer y buscar correos | Permitir siempre |
| Crear y editar borradores | Permitir siempre |
| Enviar, responder y reenviar | **Preguntar siempre** |
| Mover a la papelera, marcar como spam | **Bloqueado** |

Con esto, cuando trabaja solo en la nube **ni siquiera puede enviar**, solo deja borradores. Y cuando tú le pides que
mande algo, te pregunta antes. Si activas **Remote Control** en la sesión, esa pregunta te llega también al celular y
la apruebas desde ahí.

## Paso 4 · Su app de tareas

Pídele esto

```
Hazme una app sencilla con mis tareas del negocio, ordenadas por cliente, que pueda
abrir en el celular. Publícala como artefacto y anota su dirección en tu CLAUDE.md
para actualizarla cada vez que trabajes.
```

## Paso 5 · Su trabajo, las propuestas

Cuando un cliente te pida un trabajo por correo, dile **"arma la propuesta para este cliente"**. Si después tuvieron una llamada,
copia la transcripción en Fathom (**Transcript → Copy Transcript**) y pásasela junto con el correo. La primera va a salir
genérica. Corrígela pasándole una propuesta tuya de antes, sin el nombre del cliente. Luego dile *"mis propuestas van con
esta estructura, guárdalo"*. La skill la anota y la siguiente ya sale como las tuyas.

## Paso 6 · Que trabaje solo

1. Si no tienes cuenta de GitHub, créala gratis en github.com.
2. Pídele a Claude **"instala lo que haga falta y sube esta carpeta a un repositorio privado de mi GitHub"**.
   Si no tienes Git, lo instala. En Windows te van a salir una o dos ventanas pidiendo permiso para hacer cambios en el
   equipo, y le dices que sí. Luego te da un código y la dirección `github.com/login/device`. Ábrela, pega el código y
   dale a autorizar. Con eso crea el repositorio en privado y sube tu carpeta.
3. Instala la app de Claude en tu GitHub (`github.com/apps/claude`) y dale acceso **solo a ese repositorio**. Sin esto,
   la tarea en la nube no lo puede ver.
4. En la barra lateral entra a **Programadas**, luego **Nueva tarea** y **Configurar manualmente**.
5. Ponle un nombre, por ejemplo *Revisión de la mañana*. En instrucciones pega esto

```
Lee mis correos nuevos desde ayer. Actualiza mis tareas por cliente en mi app de
tareas (la dirección está en CLAUDE.md), con la hora de mi país. Si algún cliente
pidió un trabajo, arma la propuesta con la skill propuesta-cliente y déjala como
borrador. No envíes nada.
```

6. En el activador elige **Diario** y la hora, por ejemplo las 7:00.
7. En repositorio elige la carpeta que acabas de subir y dale a **Crear**.
8. Dale a **Ejecutar ahora** una vez para probarla.

Cada mañana corre sola, aunque tu computadora esté apagada. Lo que hizo lo ves en el historial de la tarea y en tu app.

**Ojo con esto.** La tarea de la mañana trabaja con la copia que está en GitHub, no con la de tu computadora. Cada vez
que le corrijas algo al agente (su manual o una propuesta), dile **"súbelo a GitHub"** para que la tarea use lo último.
El manual que escribe `crear-agente` ya lleva esa regla.

## Licencia

MIT. Úsalas, cámbialas y compártelas como quieras.
