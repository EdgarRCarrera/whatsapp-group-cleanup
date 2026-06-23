# Solución de problemas

Notas prácticas basadas en pruebas reales de la skill. Si algo se traba, casi siempre es uno de estos casos.

## 1. El primer intento de control del navegador falla con "Permission denied"

**Síntoma.** Invocás la skill y la primera acción sobre el navegador (abrir WhatsApp Web) se rechaza con un error tipo *"Permission denied"*, aparentemente sin que se te haya pedido permiso.

**Por qué pasa.** El permiso para controlar el navegador **no se gestiona en Cowork**, sino del lado de la **extensión Claude in Chrome**, dentro del navegador. La extensión suele estar en modo **"Preguntar antes de actuar"**, así que cada acción necesita tu aprobación. En el primer intento todavía no existe una "pestaña controlada" para la conversación (Cowork y la extensión aún no se dieron la mano), por lo que esa primera orden se deniega por defecto. El aviso de permiso aparece en el **panel lateral de la extensión, en Chrome** —no como un popup grande—, así que es fácil que pase desapercibido y quede registrado como denegado.

**Solución.**
1. Antes de invocar la skill, abrí el ícono de la extensión **Claude in Chrome** y dejá su panel a la vista.
2. Asegurate de tener WhatsApp Web abierto y logueado en ese mismo navegador.
3. Invocá la skill de nuevo. Cuando aparezca el pedido de permiso en el panel de la extensión, dale **"Permitir / Allow"**.
4. Si volvés a ver el error, simplemente reintentá: una vez establecida la conexión (la "pestaña controlada"), las siguientes acciones se aprueban sin problema.

> Nota: la extensión abre WhatsApp Web en **su propia pestaña controlada**. Como ya estás logueado en ese Chrome, normalmente entra sin pedir el código QR otra vez.

## 2. Aparece un código QR en WhatsApp Web

Significa que esa sesión del navegador no está logueada. Escaneá el QR desde tu teléfono (WhatsApp → Dispositivos vinculados) y volvé a intentar.

## 3. "No eres administrador" / no se pueden remover miembros

Necesitás ser **administrador** del grupo para remover participantes. Si no lo sos, pedí a un admin que te promueva, o que ejecute la limpieza.

## 4. No se puede remover a otro administrador

WhatsApp no permite remover a otros admins directamente. La skill los salta y los anota en el reporte final. Si querés removerlos, primero hay que **quitarles el rol de admin** (Degradar) y luego removerlos.

## 5. Aviso de "demasiado rápido" / límite de velocidad (rate limit)

En grupos grandes (cientos o miles de miembros) WhatsApp puede limitar la velocidad de remoción. La skill pausa automáticamente ~10-15 segundos y reanuda. Es normal en cohortes grandes; no canceles, solo dejá que continúe.

## 6. El conteo de miembros no cambia tras remover

Refrescá la página, reabrí la información del grupo y continuá. A veces la lista tarda en actualizarse por la carga perezosa (lazy-load).

## 7. Grupo no encontrado

Confirmá el **nombre exacto** del grupo (mayúsculas, espacios, tildes). La skill lo busca por nombre en la barra lateral.
