# Cola activa de investigación

Última actualización: `AAAA-MM-DD`  
Límite: tres preguntas activas.

| ID | Pregunta comprobable | Prioridad | Semáforo | Estado | Evidencia buscada | Cambio esperado | Próxima acción | Presupuesto / parada | Condición de cierre | Fuentes |
|---|---|---:|---|---|---|---|---|---|---|---|
| Q001 | `[pregunta]` | Alta | Verde | Pendiente | `[documento o dato]` | `[decisión que podría cambiar]` | `[colección, rango y variantes]` | `[minutos/unidad; parada]` | `[qué permite cerrarla]` | `F###` |

## Estados permitidos

- `pendiente`: todavía no se ha iniciado la acción siguiente.
- `en curso`: existe una revisión activa y delimitada.
- `bloqueada`: falta acceso, consentimiento o material; indicar el bloqueo.
- `en espera`: depende de una respuesta o fecha externa.

Cuando una pregunta se resuelva, se descarte o se pause sin próxima acción, retirar su fila y registrar el desenlace en [`HISTORIAL-DE-INTENTOS.md`](HISTORIAL-DE-INTENTOS.md). No borrar sus fichas ni reutilizar su ID.

## Regla de enfoque

Antes de agregar `Q004`, cerrar, pausar o devolver al backlog una de las tres preguntas existentes. La cola sirve para decidir qué hacer ahora, no para almacenar todas las curiosidades posibles.

Aplicar el semáforo y los límites de [`../05-PROTOCOLO-ANTIDERIVA.md`](../05-PROTOCOLO-ANTIDERIVA.md). Una pregunta roja debe salir de la ejecución activa y conservar una condición explícita de reactivación.
