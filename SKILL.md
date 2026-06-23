---
name: whatsapp-group-cleanup
description: Remueve en bloque a todos los miembros de un grupo de WhatsApp y luego borra el grupo, usando automatización de navegador (Chrome MCP) o de escritorio (computer-use). Convierte una hora de clics repetitivos en un proceso automático.
when_to_use: Usar cuando el usuario necesita disolver, vaciar o limpiar un grupo de WhatsApp sin remover cientos de miembros a mano. Frases disparadoras - "eliminar grupo de WhatsApp", "vaciar grupo", "remover miembros del grupo", "borrar grupo", "limpiar WhatsApp", "remove WhatsApp group members", "delete WhatsApp group", "close my WhatsApp group", "disband group". También cuando el usuario describe el dolor de remover estudiantes, participantes o contactos uno por uno.
argument-hint: [nombre-del-grupo]
disable-model-invocation: true
allowed-tools: mcp__Claude_in_Chrome__navigate, mcp__Claude_in_Chrome__find, mcp__Claude_in_Chrome__get_page_text, mcp__Claude_in_Chrome__computer, mcp__computer-use__screenshot, mcp__computer-use__left_click, mcp__computer-use__request_access
---

# WhatsApp Group Cleanup

Automatiza la parte más tediosa de cerrar un grupo de WhatsApp: remover a cada miembro uno por uno y luego borrar el grupo. Lo que normalmente toma una hora de clics repetitivos se maneja automáticamente.

**Caso de uso típico:** un instructor termina una cohorte y necesita disolver el grupo de soporte de WhatsApp antes de que empiece la siguiente.

Grupo objetivo: **$ARGUMENTS** (si no se indicó, pregunta el nombre exacto del grupo).

> **Acción destructiva e irreversible.** Esta skill solo se invoca manualmente (`/whatsapp-group-cleanup`); Claude no la activa por su cuenta. Remover miembros y borrar el grupo no se puede deshacer.

## Compatibilidad

- **Preferido:** Claude in Chrome MCP (`mcp__Claude_in_Chrome__*`) — trabaja a nivel del DOM: más rápido, más barato en tokens y más confiable que el clic por píxeles.
- **Alternativo:** computer-use MCP (`mcp__computer-use__*`) — automatización por capturas de pantalla, funciona sin la extensión de Chrome.

## Antes de empezar — Verificar prerequisitos

Confirma que el usuario:
1. Es **administrador** del grupo objetivo.
2. Puede acceder a **WhatsApp Web** en https://web.whatsapp.com (preferido) o tiene WhatsApp Desktop abierto.

No esperes confirmación de ambos puntos por separado; solo señala cualquier bloqueo que encuentres.

---

## Step 0: Detección de plataforma

Revisa qué herramientas están disponibles en la sesión actual:

- Si `mcp__Claude_in_Chrome__navigate` está disponible → **Path A: Chrome MCP**.
- Si no → **Path B: Computer Use**.

---

## Path A: Chrome MCP (preferido)

### 1. Abrir WhatsApp Web

```
Navegar a: https://web.whatsapp.com
```

Espera a que cargue la lista de chats. Si aparece un código QR, pide al usuario que lo escanee con su teléfono y espera.

### 2. Encontrar el grupo

Usa `mcp__Claude_in_Chrome__find` para localizar el grupo **$ARGUMENTS** en la barra lateral. Haz clic para abrir la conversación.

### 3. Abrir info del grupo

Haz clic en el nombre del grupo (arriba del chat) para abrir el panel de información a la derecha.

### 4. CONFIRMACIÓN 1 — Antes de remover (obligatoria)

Desplázate por el panel para que se carguen todos los participantes y **cuenta cuántos miembros removibles hay** (todos menos tú y otros admins). Luego **detente y pide confirmación explícita** al usuario:

> "Voy a remover **N miembros** del grupo '$ARGUMENTS' y después borrar el grupo. Esto es irreversible. ¿Confirmas que proceda?"

No continúes hasta recibir un sí claro. Si el usuario duda o dice que no, detente y reporta.

### 5. Remover todos los miembros (secuencial, sin pausas por miembro)

Una vez confirmado, recorre la lista de forma automática. Para cada miembro que **no seas tú**:
1. Pasa el cursor sobre la fila para revelar el ícono de opciones (⋮).
2. Haz clic en el ícono de opciones.
3. Haz clic en **"Remove from group"** / **"Eliminar del grupo"**.
4. Confirma el diálogo de WhatsApp que aparece.
5. Espera ~1 segundo antes del siguiente (evita rate limiting).

**No pidas confirmación al usuario entre miembros** — la confirmación ya se dio en el paso 4. La idea es remover en bloque (hasta ~2000 miembros) de forma corrida.

**Desplázate hacia abajo** para cargar más miembros conforme avanzas — WhatsApp carga la lista de forma perezosa (lazy-load).

Tips:
- Sáltate a ti mismo (eres el admin que ejecuta esto).
- Si otro admin no se puede remover, anótalo y continúa.
- Si ves un mensaje de "slow down" o rate limit, pausa 10 segundos y reanuda.
- Da un update de progreso cada ~50 remociones (no por cada una) para no inflar tokens.

### 6. CONFIRMACIÓN 2 — Antes de borrar el grupo (obligatoria)

Cuando no queden miembros removibles, **detente otra vez antes del paso irreversible final**:

> "Ya no quedan miembros removibles. ¿Confirmas que borre el grupo '$ARGUMENTS' de forma definitiva?"

Solo tras un sí claro:
1. En el panel de info del grupo, abre el **menú ⋮** (arriba a la derecha).
2. Selecciona **"Delete group"** / **"Eliminar grupo"**.
3. Confirma la eliminación.

### 7. Reporte

Informa al usuario:
- ✅ Cuántos miembros se removieron.
- ⚠️ Quién no se pudo remover (otros admins, etc.).
- ✅ Si el grupo se borró correctamente.

---

## Path B: Computer Use (alternativo)

Úsalo cuando Claude in Chrome MCP no esté disponible.

### 1. Solicitar acceso

```
mcp__computer-use__request_access
Aplicaciones: [el navegador con WhatsApp Web, o WhatsApp Desktop]
```

### 2. Captura inicial

Empieza siempre con una captura para entender el estado actual de la pantalla.

### 3. Abrir WhatsApp

Si WhatsApp Web no está abierto, abre un navegador y ve a