# Antes del árbol

Kit básico para iniciar una investigación familiar.

Versión: `0.1.0`  
Estado: versión pública inicial.  
Formato: Markdown, sin software especializado.

Nombre y grafía aprobados: **Antes del árbol**, con mayúscula inicial y `árbol` en minúscula conforme a la ortografía española de los títulos.  
Licencia: [Creative Commons Atribución 4.0 Internacional](LICENSE.md).

La versión `0.1.0` fue probada de manera privada con dos documentos oficiales reales. La prueba permitió registrar, comparar y cerrar una pregunta sin modificar originales ni duplicar identificadores completos en las fichas. El kit no contiene datos ni fragmentos del expediente utilizado para probarlo.

## Para qué sirve

Este kit ofrece una estructura mínima para investigar una familia sin empezar con una carpeta vacía ni depender de un árbol colaborativo como única fuente de verdad. Ayuda a separar:

- lo que una persona recuerda;
- lo que un documento dice;
- lo que la investigación interpreta;
- lo que todavía es una hipótesis;
- lo que se buscó sin resultado;
- lo que no pudo revisarse por un bloqueo técnico.

Está diseñado para expedientes pequeños o en etapa inicial. No incluye una base de datos, GEDCOM, automatización de búsquedas ni un validador. Si el proyecto crece, esta estructura puede migrarse posteriormente a CSV u otra base estructurada.

## Antes de usarlo

1. Trabaja sobre una copia del kit; conserva esta versión vacía como plantilla.
2. No escribas información real dentro de `EJEMPLO-FICTICIO/`.
3. Decide qué datos de personas vivas necesitas realmente y quién puede verlos.
4. Empieza con una pregunta concreta, no con “investigar toda mi familia”.
5. Guarda los originales sin editarlos; cualquier recorte, OCR o anotación es un derivado.

## Ruta rápida de 15 minutos

1. Lee [`00-EMPIEZA-AQUI.md`](00-EMPIEZA-AQUI.md).
2. Define una pregunta en [`01-OBJETIVO-Y-ALCANCE.md`](01-OBJETIVO-Y-ALCANCE.md).
3. Completa las reglas mínimas de [`02-PRIVACIDAD-Y-CONSENTIMIENTO.md`](02-PRIVACIDAD-Y-CONSENTIMIENTO.md).
4. Si entrevistarás a alguien, prepara [`03-CUESTIONARIO-FAMILIAR.md`](03-CUESTIONARIO-FAMILIAR.md).
5. Registra tu primera fuente con [`FUENTES/PLANTILLA-DE-FUENTE.md`](FUENTES/PLANTILLA-DE-FUENTE.md).
6. Añádela a [`FUENTES/INDICE.md`](FUENTES/INDICE.md).
7. Abre hasta tres preguntas en [`INVESTIGACION/COLA-ACTIVA.md`](INVESTIGACION/COLA-ACTIVA.md).
8. Pasa la pregunta por el [`05-PROTOCOLO-ANTIDERIVA.md`](05-PROTOCOLO-ANTIDERIVA.md) y abre una [`plantilla de sesión`](INVESTIGACION/PLANTILLA-DE-SESION.md).
9. Al terminar, usa [`04-CHECKLIST-DE-CIERRE.md`](04-CHECKLIST-DE-CIERRE.md) y actualiza [`HANDOFF.md`](HANDOFF.md).

## Estructura

```text
antes-del-arbol-v0.1.0/
├── README.md
├── LICENSE.md
├── CHANGELOG.md
├── 00-EMPIEZA-AQUI.md
├── 01-OBJETIVO-Y-ALCANCE.md
├── 02-PRIVACIDAD-Y-CONSENTIMIENTO.md
├── 03-CUESTIONARIO-FAMILIAR.md
├── 04-CHECKLIST-DE-CIERRE.md
├── 05-PROTOCOLO-ANTIDERIVA.md
├── MAPA-DEL-PROYECTO.md
├── HANDOFF.md
├── FUENTES/
│   ├── INDICE.md
│   └── PLANTILLA-DE-FUENTE.md
├── INVESTIGACION/
│   ├── COLA-ACTIVA.md
│   ├── HISTORIAL-DE-INTENTOS.md
│   ├── PLANTILLA-DE-SESION.md
│   └── AUDITORIA-TACTICA.md
└── EJEMPLO-FICTICIO/
    ├── README.md
    └── F001-ejemplo-ficticio.md
```

## Flujo de trabajo

```text
pregunta
  → entrevista o búsqueda
  → original conservado
  → ficha de fuente
  → afirmación con estado y confianza
  → mapa o relato provisional
  → nueva pregunta
```

## Reglas esenciales

1. No fusionar personas sólo por nombre, edad aproximada o localidad.
2. No corregir silenciosamente la grafía de una fuente.
3. No presentar un índice como si fuera la imagen original.
4. No interpretar un bloqueo técnico como resultado negativo.
5. Toda búsqueda negativa debe decir dónde, cuándo y con qué variantes se hizo.
6. El árbol o relato es una vista: no reemplaza las fuentes.
7. Los IDs `F###` y `Q###` no se reutilizan.
8. Mantener un máximo de tres preguntas activas.
9. Archivar intentos cerrados; no acumularlos indefinidamente en la cola.
10. No publicar información de personas vivas sólo porque esté disponible.
11. No iniciar una búsqueda sin declarar evidencia buscada, cambio esperado, presupuesto y parada.
12. Medir decisiones genealógicas, no cantidad de consultas o fichas.
13. Comparar un identificador no obliga a transcribirlo: declarar qué datos sensibles permanecen sólo en el original.
14. No derivar hechos de una clave codificada como si fueran campos visibles del documento.
15. Dos documentos coincidentes pueden depender del mismo registro o índice; comprobar su independencia antes de llamarlos corroboración.

## Identificadores

- `F001`, `F002`… identifican fichas de fuente.
- `Q001`, `Q002`… identifican preguntas de investigación.

Un ID identifica un registro del proyecto, no demuestra que una interpretación sea verdadera. Si una ficha se retira, conserva el ID y documenta el motivo; no lo asignes de nuevo.

## Qué no resuelve este kit

- No determina si dos homónimos son la misma persona.
- No sustituye una imagen primaria por un índice.
- No garantiza que una búsqueda haya sido completa.
- No ofrece asesoría legal, archivística o de privacidad.
- No decide qué información familiar debería hacerse pública.
- No protege por sí solo tus archivos: necesitas respaldos y controles de acceso.

## Licencia

Los textos, plantillas y el ejemplo ficticio se distribuyen bajo [Creative Commons Atribución 4.0 Internacional](LICENSE.md), por Gonzalo Hernández Araujo. Puedes compartirlos y adaptarlos, incluso con fines comerciales, con atribución, enlace a la licencia e indicación de cambios.

La licencia no cubre documentos, testimonios o datos que incorpores a tu propia investigación. Tampoco concede derechos sobre el nombre o un futuro logotipo como signos distintivos.

Si una versión futura incluye software, ese código tendrá una licencia separada —por ejemplo, MIT— y no CC BY 4.0.
