# Piloto temario — Cuerpo Administrativo de la Administración de la Seguridad Social

**Fase 1 completada:** repositorio estructurado con fuentes indubitadas del BOE.

- **Convocatoria:** Resolución de 16 de diciembre de 2026, de la Subsecretaría (BOE-A-2026-27055), BOE núm. 318 de 24/12/2026, págs. 176163-176190.
- **PDF oficial:** https://www.boe.es/boe/dias/2026/12/24/pdfs/BOE-A-2026-27055.pdf
- **Tarea del gestor:** piloto documentado en gestor.buscaopo.es antes de implementar (proyecto buscaopo.es), vinculado a la tarea #32 de la convocatoria.
- **Descargas realizadas:** 26/12/2026 (hora de Madrid).

## Temario oficial

El programa está **dentro de la propia convocatoria**, en el **Anexo I**. La base 11.1 dice: «El programa que ha de regir los procesos selectivos se incluye como anexo I de esta convocatoria.» No remite a otra orden ni resolución.

| Bloque | Título oficial | Temas |
|---|---|---|
| ANEXO I.A | Temario general | 23 |
| ANEXO I.B | Temario específico Seguridad Social | 13 |
| **Total** | | **36** |

Transcripción literal en temario-oficial.json y temario-oficial.md, tomada del XML oficial del BOE (solo se normalizaron espacios no separables).

## Normas consolidadas descargadas

**23 normas** de legislación consolidada del BOE, todas con estatus_derogacion=N, estatus_anulacion=N y vigencia_agotada=N según la API oficial:

- **4 citadas literalmente** en el Anexo I: Constitución Española, Ley 4/2023, texto refundido de la Ley General de la Seguridad Social (Real Decreto Legislativo 8/2015) y Ley 27/2011.
- **19 aplicables por correspondencia de materia**, no citadas literalmente en el temario. El criterio de cada una está en su metadatos.json y en la cabecera de su Markdown. Esta correspondencia es una propuesta de trabajo, no una lista oficial de normas del temario.

Para cada norma, en 01-fuentes-boe/<BOE-ID>/:

- <BOE-ID>-consolidado.pdf — PDF consolidado oficial (cabecera %PDF- verificada)
- <BOE-ID>-consolidado.txt — texto extraído de ese PDF con pdftotext
- <BOE-ID>-texto-consolidado.xml — texto consolidado estructurado de la API de datos abiertos
- <BOE-ID>-metadatos.xml y <BOE-ID>-analisis.xml — metadatos y análisis oficiales de la API
- <BOE-ID>-metadatos.json — ficha normalizada (id, título, URL, fechas, vigencia, relación con el temario, huellas del PDF)

Y en 02-notebooklm/, un Markdown por norma con cabecera indubitada y el articulado vigente.

| ID BOE | Título oficial | Relación | Temas | Actualización API BOE | PDF «actualizado a» |
|---|---|---|---|---|---|
| BOE-A-1978-31229 | Constitución Española. | citada en el temario | I.A.1, I.A.2, I.A.4, I.A.5, I.A.6, I.A.7, I.A.9, I.B.1 | 04/11/2026 | 20 de mayo de 2026 |
| BOE-A-2023-5366 | Ley 4/2023, de 28 de febrero, para la igualdad real y efectiva de las personas trans y para la garantía de los derechos de las personas LGTBI. | citada en el temario | I.A.21 | 20/12/2025 | 01 de marzo de 2023 |
| BOE-A-2015-11724 | Real Decreto Legislativo 8/2015, de 30 de octubre, por el que se aprueba el texto refundido de la Ley General de la Seguridad Social. | citada en el temario | I.B.1, I.B.2, I.B.3, I.B.4, I.B.5, I.B.6, I.B.7, I.B.8, I.B.9, I.B.10, I.B.11, I.B.12, I.B.13 | 01/12/2026 | 25 de noviembre de 2026 |
| BOE-A-2011-13242 | Ley 27/2011, de 1 de agosto, sobre actualización, adecuación y modernización del sistema de Seguridad Social. | citada en el temario | I.B.10 | 19/12/2025 | 22 de mayo de 2024 |
| BOE-A-1979-23709 | Ley Orgánica 2/1979, de 3 de octubre, del Tribunal Constitucional. | aplicable por materia | I.A.3 | 12/06/2026 | 02 de agosto de 2024 |
| BOE-A-1981-10325 | Ley Orgánica 3/1981, de 6 de abril, del Defensor del Pueblo. | aplicable por materia | I.A.5 | 16/12/2025 | 04 de noviembre de 2009 |
| BOE-A-1985-12666 | Ley Orgánica 6/1985, de 1 de julio, del Poder Judicial. | aplicable por materia | I.A.6 | 23/12/2026 | 17 de febrero de 2025 |
| BOE-A-1997-25336 | Ley 50/1997, de 27 de noviembre, del Gobierno. | aplicable por materia | I.A.7 | 16/12/2026 | 03 de enero de 2025 |
| BOE-A-1980-8648 | Ley Orgánica 3/1980, de 22 de abril, del Consejo de Estado. | aplicable por materia | I.A.7 | 16/12/2025 | 02 de agosto de 2024 |
| BOE-A-2015-10566 | Ley 40/2015, de 1 de octubre, de Régimen Jurídico del Sector Público. | aplicable por materia | I.A.8, I.A.13, I.A.14, I.A.23 | 17/12/2026 | 02 de agosto de 2024 |
| BOE-A-1985-5392 | Ley 7/1985, de 2 de abril, Reguladora de las Bases del Régimen Local | aplicable por materia | I.A.9 | 09/12/2026 | 03 de octubre de 2026 |
| BOE-A-2024-10237 | Real Decreto 501/2024, de 21 de mayo, por el que se desarrolla la estructura orgánica básica del Ministerio de Inclusión, Seguridad Social y Migraciones, y se modifica el Real Decreto 1009/2023, de 5 de diciembre, por el que se establece la estructura orgánica básica de los departamentos ministeriales. | aplicable por materia | I.A.12 | 23/07/2026 | 23 de julio de 2026 |
| BOE-A-2015-10565 | Ley 39/2015, de 1 de octubre, del Procedimiento Administrativo Común de las Administraciones Públicas. | aplicable por materia | I.A.15, I.A.16, I.A.17, I.A.18, I.A.23 | 21/12/2026 | 06 de noviembre de 2024 |
| BOE-A-1998-16718 | Ley 29/1998, de 13 de julio, reguladora de la Jurisdicción Contencioso-administrativa. | aplicable por materia | I.A.18 | 05/03/2026 | 03 de enero de 2025 |
| BOE-A-2015-11719 | Real Decreto Legislativo 5/2015, de 30 de octubre, por el que se aprueba el texto refundido de la Ley del Estatuto Básico del Empleado Público. | aplicable por materia | I.A.19 | 03/12/2026 | 25 de noviembre de 2026 |
| BOE-A-1985-151 | Ley 53/1984, de 26 de diciembre, de Incompatibilidades del personal al servicio de las Administraciones Públicas. | aplicable por materia | I.A.19 | 23/11/2026 | 21 de noviembre de 2026 |
| BOE-A-2007-6115 | Ley Orgánica 3/2007, de 22 de marzo, para la igualdad efectiva de mujeres y hombres. | aplicable por materia | I.A.21 | 27/11/2026 | 02 de agosto de 2024 |
| BOE-A-2004-21760 | Ley Orgánica 1/2004, de 28 de diciembre, de Medidas de Protección Integral contra la Violencia de Género. | aplicable por materia | I.A.21 | 29/10/2026 | 07 de septiembre de 2022 |
| BOE-A-2013-12632 | Real Decreto Legislativo 1/2013, de 29 de noviembre, por el que se aprueba el Texto Refundido de la Ley General de derechos de las personas con discapacidad y de su inclusión social. | aplicable por materia | I.A.20, I.A.21 | 06/10/2026 | 03 de octubre de 2026 |
| BOE-A-2006-21990 | Ley 39/2006, de 14 de diciembre, de Promoción de la Autonomía Personal y Atención a las personas en situación de dependencia. | aplicable por materia | I.A.21 | 11/11/2026 | 11 de noviembre de 2026 |
| BOE-A-2018-16673 | Ley Orgánica 3/2018, de 5 de diciembre, de Protección de Datos Personales y garantía de los derechos digitales. | aplicable por materia | I.A.22 | 08/10/2026 | 27 de diciembre de 2025 |
| BOE-A-2021-5032 | Real Decreto 203/2021, de 30 de marzo, por el que se aprueba el Reglamento de actuación y funcionamiento del sector público por medios electrónicos. | aplicable por materia | I.A.23 | 05/11/2026 | 02 de abril de 2025 |
| BOE-A-2021-21007 | Ley 19/2021, de 20 de diciembre, por la que se establece el ingreso mínimo vital. | aplicable por materia | I.B.12 | 05/10/2026 | 03 de octubre de 2026 |

Las dos fechas son datos distintos publicados por el BOE y se conservan ambas. No se ha elegido una como «la» fecha de consolidación.

## Pendientes

Ver pendientes-verificacion.md:

- Tratados de la UE (temas I.A.10 y I.A.11) y Reglamento (UE) 2016/679 (tema I.A.22): no tienen texto consolidado en la legislación consolidada de boe.es.
- Reglamentos de desarrollo de Seguridad Social y normas complementarias de atención al público, peticiones y régimen disciplinario: verificados como vigentes en boe.es, pero no citados en el temario. No se han descargado hasta confirmar el alcance.

## Estructura

    buscaopo-temario-admin-ss/
    ├── 00-convocatoria/        PDF, XML, HTML oficiales de BOE-A-2026-27055 y texto extraído
    ├── 01-fuentes-boe/         una carpeta por norma consolidada (PDF + XML + metadatos)
    ├── 02-notebooklm/          Markdown por norma + README-notebooklm.md
    ├── 03-moodle-export/       README.md con el flujo de la Fase 3
    ├── temario-oficial.json
    ├── temario-oficial.md
    ├── pendientes-verificacion.md
    ├── manifest.json
    ├── MANIFEST.md5
    ├── SHA256SUMS.txt
    └── README.md

## Integridad

Desde la raíz del repositorio:

    md5sum -c MANIFEST.md5
    sha256sum -c SHA256SUMS.txt

manifest.json inventaría cada archivo con id_boe, título, url_oficial, fecha_actualizacion_boe, ruta_local, bytes, md5 y sha256. Los propios ficheros de checksum no se incluyen a sí mismos.

## Cómo seguir

- **Fase 2 — NotebookLM:** seguir 02-notebooklm/README-notebooklm.md (orden de carga por cuadernos y criterio de citar artículo y norma). Antes, decidir los pendientes de pendientes-verificacion.md.
- **Fase 3 — Moodle:** a partir de las salidas curadas de NotebookLM, generar el paquete de curso .mbz y el manifiesto MD5 de publicación. El flujo está en 03-moodle-export/README.md. Todavía no hay .mbz: depende de la Fase 2.
