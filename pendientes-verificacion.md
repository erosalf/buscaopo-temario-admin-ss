# Pendientes de verificación y alcance normativo

Este archivo registra todo lo que **no consta literalmente** en el temario oficial del Anexo I de la convocatoria `BOE-A-2026-27055` o que **no dispone de texto consolidado en `boe.es`**, o que requiere confirmación de alcance antes de incorporarse a los cuadernos de NotebookLM (Fase 2) y a la exportación para Moodle (Fase 3).

Regla aplicada: en BuscaOpo no se inventan normas, plazos ni contenidos que no consten.

---

## 1. Normas sin texto consolidado en la API de legislación consolidada del BOE (Derecho de la Unión Europea)

Las siguientes materias figuran en el temario oficial, pero sus textos consolidados pertenecen al Diario Oficial de la Unión Europea (EUR-Lex) y **no figuran como legislación consolidada en `boe.es`**:

1. **Temas I.A.10 y I.A.11 (Unión Europea: Instituciones y fuentes del Derecho de la UE):**
   - *Tratado de la Unión Europea (TUE)* y *Tratado de Funcionamiento de la Unión Europea (TFUE)* (versiones consolidadas): en `boe.es` solo consta la Ley Orgánica 1/2008 de autorización de ratificación del Tratado de Lisboa (`BOE-A-2008-13033`), no los tratados consolidados.
   - **Acción pendiente:** decidir si se incorporan las versiones consolidadas oficiales desde EUR-Lex (`eur-lex.europa.eu`) en una carpeta de fuentes UE aparte.
2. **Tema I.A.22 (Protección de datos personales):**
   - *Reglamento (UE) 2016/679 (RGPD)*: es un reglamento europeo publicado en el DOUE (EUR-Lex), sin texto consolidado en `boe.es`. En el repositorio sí está descargada la transposición/garantía estatal (`BOE-A-2018-16673`, Ley Orgánica 3/2018).
   - **Acción pendiente:** decidir si se añade el texto consolidado oficial del RGPD desde EUR-Lex.

---

## 2. Reglamentos de desarrollo y normativa complementaria de Seguridad Social y función pública (confirmar alcance antes de añadir)

El temario oficial en el Anexo I **solo nombra expresamente 4 normas**: Constitución Española de 1978, Ley 4/2023 (personas trans y LGTBI), Texto Refundido de la Ley General de la Seguridad Social y Ley 27/2011. Además de esas 4, se han descargado las **19 leyes/normas de cabecera vigentes** directamente aplicables a los temas del Anexo I.

Quedan **pendientes de decisión de Monkey** las siguientes normas reglamentarias o sectoriales, que **sí tienen texto consolidado vigente en `boe.es`** (verificado el 26/12/2026) pero cuya inclusión conviene confirmar para no sobrecargar los cuadernos de NotebookLM en el piloto:

| Tema(s) | Norma (verificada vigente en boe.es) | ID BOE | Actualización API BOE | Motivo de consulta |
|---|---|---|---|---|
| I.B.2, I.B.3 | Real Decreto 84/1996, de 26 de enero — Reglamento General sobre inscripción de empresas y afiliación, altas, bajas y variaciones de datos | `BOE-A-1996-4447` | 30/07/2026 | Desarrollo reglamentario clave de afiliación, altas, bajas e inscripción |
| I.B.4 | Real Decreto 2064/1995, de 22 de diciembre — Reglamento General sobre Cotización y Liquidación de otros Derechos de la Seguridad Social | `BOE-A-1996-1579` | 20/11/2026 | Desarrollo reglamentario clave de cotización y liquidación |
| I.B.5, I.B.6 | Real Decreto 1415/2004, de 11 de junio — Reglamento General de Recaudación de la Seguridad Social | `BOE-A-2004-11836` | 14/12/2026 | Desarrollo reglamentario clave de recaudación en periodo voluntario y vía ejecutiva (apremio, embargos, tercerías) |
| I.B.13 | Real Decreto 1221/1992, de 9 de octubre — sobre el patrimonio de la Seguridad Social | `BOE-A-1992-24743` | 04/05/2026 | Desarrollo del patrimonio único de la Seguridad Social |
| I.B.13 | Real Decreto 100/2025, de 18 de febrero — regulación del Fondo de Reserva de la Seguridad Social | `BOE-A-2025-3188` | 20/12/2025 | Desarrollo vigente del Fondo de Reserva (la Ley 28/2003 y el RD 337/2004 constan con vigencia agotada) |
| I.A.20 | Real Decreto 208/1996, de 9 de febrero — servicios de información administrativa y atención al ciudadano | `BOE-A-1996-4997` | 14/09/2026 | Regula información general y particular, iniciativas, reclamaciones y quejas |
| I.A.20 | Ley Orgánica 4/2001, de 12 de noviembre — reguladora del Derecho de Petición | `BOE-A-2001-21090` | 18/12/2025 | Corresponde a «Peticiones» del Tema I.A.20 |
| I.A.19 | Real Decreto 33/1986, de 10 de enero — Reglamento de Régimen Disciplinario de los Funcionarios de la Administración del Estado (BOE-A-1986-1216, vigente); Real Decreto 364/1995, de 10 de marzo — Reglamento General de Ingreso (BOE-A-1995-8729, vigente); Ley 30/1984, de 2 de agosto (BOE-A-1984-17387, vigencia no agotada) | ver columna anterior | ver API BOE | En I.A.19 aparecen carrera administrativa y régimen disciplinario; comprobar si basta el TREBEP o se añaden los reglamentos AGE |
| I.A.13, I.A.14 | Código Civil (art. 1, fuentes del ordenamiento) / Ley 50/1997 (ya descargada) | pendiente confirmar inclusión | — | Temas de carácter doctrinal y constitucional; las fuentes del Derecho Administrativo no se agotan en una única ley |
| I.B.8, I.B.9, I.B.10, I.B.11 | Reglamentos de prestaciones concretas (IT, IP, nacimiento y cuidado de menor, jubilación, muerte y supervivencia, convenio especial) | pendiente confirmar inclusión | — | La base legal está en la LGSS (`BOE-A-2015-11724`, descargada); decidir si en el piloto se bajan también reales decretos y órdenes de desarrollo |

---

## 3. Notas de verificación sobre las 23 normas ya descargadas

1. **Dos fechas distintas en `boe.es`:** en cada ficha y cabecera Markdown se consignan ambas sin confundirlas:
   - *Fecha de última actualización (API de legislación consolidada)*: fecha en que el BOE actualizó el registro consolidado en su API.
   - *Metadato `Subject` del PDF oficial («actualizado a ...»)*: fecha de la última modificación incorporada al texto consolidado según la portada del propio PDF del BOE.
2. **Imágenes incrustadas en la LGSS (`BOE-A-2015-11724`) y Ley 27/2011 (`BOE-A-2011-13242`):** algunos bloques contienen fórmulas o cuadros en formato imagen (`<img>`) en el XML del BOE. En los Markdown de `02-notebooklm/` se deja la referencia explícita a la URL oficial de la imagen en `boe.es` y al PDF consolidado local para no perder ningún dato.
3. **Tema I.A.12 (Ministerio de Inclusión, Seguridad Social y Migraciones):** el `Real Decreto 501/2024` (`BOE-A-2024-10237`) figura vigente y con última actualización el 23/07/2026 en `boe.es`, y es además el citado en el encabezamiento de la propia convocatoria `BOE-A-2026-27055`.
4. **Tema I.B.1 («texto refundido de la Ley General de la Seguridad Social»):** el temario no indica el número del Real Decreto Legislativo; se ha descargado el vigente (`Real Decreto Legislativo 8/2015`, `BOE-A-2015-11724`). El anterior (`Real Decreto Legislativo 1/1994`, `BOE-A-1994-14960`) figura en el BOE con `vigencia_agotada=S`.
