# Exportación para Moodle (Fase 3)

Piloto del Cuerpo Administrativo de la Administración de la Seguridad Social, convocatoria `BOE-A-2026-27055`.

El paquete `.mbz` y el manifiesto `MD5` están generados y verificados en local. **Todavía no se ha importado en un servidor Moodle externo**, porque no se ha indicado ninguno.

## Entregables

- `buscaopo-admin-ss-BOE-A-2026-27055.mbz`: copia de seguridad de curso Moodle (tar.gz, formato moodle2, declarado como Moodle 4.5).
- `bancos-preguntas/preguntas-admin-ss-moodle.xml`: 40 preguntas tipo test en Moodle XML, en 4 categorías.
- `bancos-preguntas/preguntas-admin-ss.gift`: las mismas 40 preguntas en GIFT.
- `publicacion-moodle.json`: metadatos de publicación.
- `PUBLICACION-MOODLE.md5`: huellas MD5 de esos entregables.

El curso tiene 5 secciones:

- Sección 0: introducción, convocatoria `BOE-A-2026-27055`, enlaces a los 4 cuadernos de NotebookLM, trazabilidad de fuentes BOE y nota de pendientes.
- Secciones 1 a 4: un bloque de estudio cada una, con una página (temario oficial del bloque, esquema por tema con citas BOE, tabla de memorización y enlaces a `boe.es`) y un enlace al cuaderno de NotebookLM.

Las 40 preguntas (10 por bloque) están en `questions.xml` dentro del `.mbz`. No hay una actividad de cuestionario: el banco queda en el curso para añadirlo después a un cuestionario.

## Restaurar el `.mbz` en Moodle

1. Entra en Moodle con una cuenta que pueda restaurar cursos.
2. Ve a **Administración del sitio → Cursos → Restaurar curso**, o abre un curso y usa **Más → Reutilización de curso → Restaurar**.
3. Sube `buscaopo-admin-ss-BOE-A-2026-27055.mbz` y pulsa **Restaurar**.
4. Confirma que el archivo es una copia de seguridad de curso y continúa.
5. Elige **Restaurar como curso nuevo** (recomendado para este piloto) o restaurar en un curso existente.
6. Deja marcadas las actividades y el banco de preguntas. No incluye usuarios.
7. Revisa el resumen y ejecuta la restauración.
8. Comprueba desde el curso: la sección de introducción, las 4 secciones de bloque, las 5 páginas, los 4 enlaces a NotebookLM y las 40 preguntas en el banco de preguntas.

La restauración real no se ha probado en un Moodle externo.

## Importar solo las preguntas en un curso existente

1. Entra en el curso de destino.
2. Ve a **Más → Banco de preguntas → Importar**.
3. Elige el formato **Moodle XML** y sube `bancos-preguntas/preguntas-admin-ss-moodle.xml`, o el formato **GIFT** y sube `bancos-preguntas/preguntas-admin-ss.gift`.
4. Importa. Deben entrar 40 preguntas, agrupadas en Bloque 1 a Bloque 4.
5. La retroalimentación general de cada pregunta cita el artículo del BOE indicado en el contenido de NotebookLM.

## Verificar la integridad

Desde `03-moodle-export/`:

```bash
md5sum -c PUBLICACION-MOODLE.md5
```

Desde la raíz del repositorio `/workspace/buscaopo-temario-admin-ss/`:

```bash
md5sum -c MANIFEST.md5
sha256sum -c SHA256SUMS.txt
```

## Avisos de verificación

- Bloque 1, pregunta 5: corregida y verificada con el BOE consolidado. El enunciado dice ahora «en el plazo máximo de un mes», plazo literal del art. 2.5 de la LO 3/1981 (BOE-A-1981-10325) para formular sucesivas propuestas. La respuesta correcta es B.
- Bloque 3, pregunta 2: corregida y verificada con el BOE consolidado. La justificación cita el art. 89.5 del TREBEP (BOE-A-2015-11719): reserva del puesto durante los seis primeros meses y retribuciones íntegras durante los dos primeros meses. La respuesta correcta es C.
