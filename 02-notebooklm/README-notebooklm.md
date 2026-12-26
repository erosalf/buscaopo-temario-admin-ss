# Guía de carga en NotebookLM (Fase 2)

Esta carpeta contiene **23 fuentes oficiales en Markdown limpio** generadas directamente a partir del texto consolidado vigente de la API oficial de Datos Abiertos del BOE (verificado el 26/12/2026).

Cada archivo abre con una **cabecera indubitada** que incluye:
- Título oficial y código `BOE-A-...`
- URL oficial del texto consolidado y del PDF consolidado en `boe.es`
- Fecha de última actualización en la API del BOE y fecha «actualizado a» del propio PDF oficial
- Comprobación de vigencia (`estatus_derogacion=N`, `estatus_anulacion=N`, `vigencia_agotada=N`)
- Huellas `SHA-256` y `MD5` del PDF oficial guardado en `01-fuentes-boe/`
- Relación con el temario oficial de `BOE-A-2026-27055` (distinguiendo entre norma citada literalmente y norma aplicable por materia)

## Orden recomendado de carga por cuadernos

NotebookLM trabaja mejor con cuadernos acotados por bloque temático (evitando mezclar demasiadas normas muy extensas en un único cuaderno).

### Cuaderno 1 · Organización constitucional e institucional (Anexo I.A, Temas 1 a 9 y 12)
1. `temario-oficial.md` (en la raíz del repositorio, como guía de temas)
2. `BOE-A-1978-31229-constitucion-espanola.md`
3. `BOE-A-1979-23709-ley-organica-2-1979-de-3-de-octubre-del-tribunal-constitucio.md`
4. `BOE-A-1981-10325-ley-organica-3-1981-de-6-de-abril-del-defensor-del-pueblo.md`
5. `BOE-A-1985-12666-ley-organica-6-1985-de-1-de-julio-del-poder-judicial.md` *(extensa: 1,15 MB; si se busca foco, subir solo los libros relevantes o en cuaderno aparte)*
6. `BOE-A-1997-25336-ley-50-1997-de-27-de-noviembre-del-gobierno.md`
7. `BOE-A-1980-8648-ley-organica-3-1980-de-22-de-abril-del-consejo-de-estado.md`
8. `BOE-A-2015-10566-ley-40-2015-de-1-de-octubre-de-regimen-juridico-del-sector-p.md`
9. `BOE-A-1985-5392-ley-7-1985-de-2-de-abril-reguladora-de-las-bases-del-regimen.md`
10. `BOE-A-2024-10237-real-decreto-501-2024-de-21-de-mayo-por-el-que-se-desarrolla.md`

*(Nota: Temas I.A.10 y I.A.11 de Unión Europea están pendientes de incorporar tratados consolidados desde EUR-Lex; ver `pendientes-verificacion.md`.)*

### Cuaderno 2 · Derecho Administrativo, procedimiento, empleo público y administración electrónica (Anexo I.A, Temas 13 a 19 y 23)
1. `temario-oficial.md`
2. `BOE-A-2015-10565-ley-39-2015-de-1-de-octubre-del-procedimiento-administrativo.md`
3. `BOE-A-2015-10566-ley-40-2015-de-1-de-octubre-de-regimen-juridico-del-sector-p.md`
4. `BOE-A-1998-16718-ley-29-1998-de-13-de-julio-reguladora-de-la-jurisdiccion-con.md`
5. `BOE-A-2015-11719-real-decreto-legislativo-5-2015-de-30-de-octubre-por-el-que.md`
6. `BOE-A-1985-151-ley-53-1984-de-26-de-diciembre-de-incompatibilidades-del-per.md`
7. `BOE-A-2021-5032-real-decreto-203-2021-de-30-de-marzo-por-el-que-se-aprueba-e.md`

### Cuaderno 3 · Igualdad, discapacidad, dependencia y protección de datos (Anexo I.A, Temas 20 a 22)
1. `temario-oficial.md`
2. `BOE-A-2007-6115-ley-organica-3-2007-de-22-de-marzo-para-la-igualdad-efectiva.md`
3. `BOE-A-2004-21760-ley-organica-1-2004-de-28-de-diciembre-de-medidas-de-protecc.md`
4. `BOE-A-2013-12632-real-decreto-legislativo-1-2013-de-29-de-noviembre-por-el-qu.md`
5. `BOE-A-2006-21990-ley-39-2006-de-14-de-diciembre-de-promocion-de-la-autonomia.md`
6. `BOE-A-2023-5366-ley-4-2023-de-28-de-febrero-para-la-igualdad-real-y-efectiva.md`
7. `BOE-A-2018-16673-ley-organica-3-2018-de-5-de-diciembre-de-proteccion-de-datos.md`

*(Nota: si se añade el RGPD desde EUR-Lex y los RD 208/1996 + LO 4/2001 del Tema 20, irían en este cuaderno.)*

### Cuaderno 4 · Temario específico de Seguridad Social (Anexo I.B, Temas 1 a 13)
1. `temario-oficial.md`
2. `BOE-A-2015-11724-real-decreto-legislativo-8-2015-de-30-de-octubre-por-el-que.md` *(1,36 MB — texto central del bloque)*
3. `BOE-A-2011-13242-ley-27-2011-de-1-de-agosto-sobre-actualizacion-adecuacion-y.md`
4. `BOE-A-2021-21007-ley-19-2021-de-20-de-diciembre-por-la-que-se-establece-el-in.md`

*(Nota: si Monkey decide sumar los reglamentos generales de afiliación RD 84/1996, cotización RD 2064/1995, recaudación RD 1415/2004, patrimonio RD 1221/1992 y Fondo de Reserva RD 100/2025, se añaden a este cuaderno o en un Cuaderno 5 de reglamentos de Seguridad Social.)*

## Criterios para la curación en NotebookLM
- Pedir siempre **cita exacta de artículo y ley** en cada resumen, ficha de memorización y pregunta tipo test.
- Separar **plazos, porcentajes, edades, órganos competentes y excepciones** en tablas de repaso rápido.
- Exportar las salidas curadas por bloque y tema (Markdown/JSON/audio) para alimentar la **Fase 3** en `03-moodle-export/`.
