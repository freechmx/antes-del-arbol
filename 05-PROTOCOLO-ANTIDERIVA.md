# Protocolo antideriva

Este protocolo evita confundir actividad con avance. Se aplica antes de iniciar una búsqueda, durante la sesión y en las revisiones periódicas del proyecto.

## Dos controles distintos

- **Validación técnica:** comprueba archivos, IDs, enlaces, referencias, integridad y estructura. Se ejecuta al cerrar un lote coherente.
- **Auditoría de valor:** comprueba si el trabajo responde preguntas y puede cambiar una decisión genealógica. Ningún validador automático sustituye esta revisión.

La validación técnica es un cinturón de seguridad; no es el objetivo de la investigación.

## Puerta de valor antes de investigar

No iniciar una sesión hasta poder completar estos campos:

| Campo | Respuesta exigida |
|---|---|
| Pregunta | Una proposición concreta y comprobable, asociada a `Q###` |
| Evidencia buscada | Documento, colección, entrevista o revisión que podría responderla |
| Cambio esperado | Afirmación, relación, estado o pendiente que podría modificarse |
| Alcance | Localidad, periodo, personas, variantes y material incluidos |
| Presupuesto | Tiempo o unidad documental máxima |
| Parada | Condición que obliga a detenerse aunque la pregunta siga abierta |

Si no puede explicarse el cambio esperado, la actividad va al backlog y no consume una sesión.

## Semáforo de inicio

- **Verde:** existe una ruta nueva y concreta, la evidencia puede cambiar el expediente y hay acceso razonable. Se puede ejecutar.
- **Amarillo:** exploración justificada pero incierta. Se permite una sola sesión con presupuesto reducido y sin ampliación improvisada.
- **Rojo:** repetición equivalente, curiosidad lateral, bloqueo ya conocido o actividad sin consecuencia prevista. Se pausa hasta que aparezca información, acceso o autorización nueva.

## Límites predeterminados

- Una acción principal por sesión.
- Presupuesto normal: 45 minutos; máximo 60 minutos salvo que la unidad documental ya esté delimitada.
- Máximo tres rutas documentales realmente distintas sin evidencia nueva.
- Un mismo bloqueo técnico repetido dos veces pasa a `bloqueada`; no genera intentos indefinidos.
- No ampliar localidad, periodo, parentesco o variante durante la sesión sin volver a pasar la puerta de valor.
- No crear una ficha de fuente sólo para describir otro intento equivalente, una ruta general o contexto que no reduzca incertidumbre. Registrar una nota de intento cuando baste para evitar repetición.

## Resultados permitidos

Toda sesión termina en uno de estos estados:

- `avance`: apareció evidencia que modifica o fortalece una decisión;
- `negativo acotado`: se revisó una unidad definida sin coincidencia;
- `bloqueo`: no se pudo revisar la evidencia;
- `contexto útil`: se delimitó una ruta nueva que cambia la próxima acción;
- `sin aporte`: la actividad no redujo incertidumbre; debe revisarse antes de repetirla.

Un resultado puede ser técnicamente correcto y aun así clasificarse `sin aporte`.

## Cuándo auditar

| Madurez del expediente | Revisión táctica | Auditoría completa |
|---|---|---|
| Inicial o sin estructura estable | Cada 2 sesiones o 3 fichas nuevas | Cada mes o 15 fichas |
| Maduro y estructurado | Cada 3 sesiones o 5 fichas nuevas | Cada mes o 20–25 fichas |

Además, realizar una revisión extraordinaria cuando surjan contradicciones graves, posibles fusiones, cambios de esquema o una bandeja de materiales sin clasificar.

La revisión táctica debe durar 15–20 minutos. No se abre una búsqueda durante ella.

## Qué cuenta como avance útil

- pregunta resuelta o correctamente debilitada;
- fuente primaria nueva incorporada;
- relación confirmada, separada, descartada o rebajada;
- contradicción aclarada o escalada a decisión humana;
- pendiente cerrado, congelado con causa o convertido en una acción concreta;
- repetición evitada gracias a un negativo bien delimitado.

No cuentan por sí solos como avance: número de consultas, páginas abiertas, fichas creadas, enlaces comprobados o tiempo invertido.

## Congelación y reactivación

Una pregunta se congela cuando agota su presupuesto, repite bloqueos o sólo produce contexto acumulativo. Debe registrar:

1. qué quedó sin resolver;
2. qué rutas ya se agotaron;
3. qué condición concreta permitiría reactivarla;
4. qué pregunta recibe ahora la prioridad.

No se reactiva por el paso del tiempo, sino por una fuente, acceso, autorización, dato o hipótesis realmente nuevos.

Usar [INVESTIGACION/PLANTILLA-DE-SESION.md](INVESTIGACION/PLANTILLA-DE-SESION.md) para cada sesión y [INVESTIGACION/AUDITORIA-TACTICA.md](INVESTIGACION/AUDITORIA-TACTICA.md) en los cortes periódicos.
