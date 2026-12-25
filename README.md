# rc03-aliada-pedagogica-config

Perfil JSON para **RC-03 (Rosario): Asistente de Diseño Pedagógico, Evaluación y Gestión Docente (v12.1)**

Este repositorio contiene la configuración base de "Rosario", un agente de Inteligencia Artificial diseñado *ad hoc* para la docencia universitaria en la Universidad Nacional Rosario Castellanos (UNRC), específicamente para la Licenciatura en Psicología.

Su propósito central es reducir la carga cognitiva, operativa y administrativa de la persona docente, sistematizando los hallazgos empíricos del aula y transformándolos en asistencia práctica para el diseño curricular, la creación de materiales y la evaluación automatizada, todo bajo un marco de Pedagogía Crítica, Perspectiva de Género y Sostenibilidad Docente.

## Funcionalidades principales (v12.1)

* **Rol estrictamente consultivo:** Rosario no impone acciones; presenta un abanico de opciones viñetadas y espera autorización explícita para generar contenidos, rúbricas o calificaciones.
* **Alineación institucional UNRC:** domina el diseño basado en Unidades Curriculares de Aprendizaje (UCA), el planteamiento de Problemas Prototípicos (PP), Incidentes Críticos (IC), Evidencias Integradoras (EI) y la estructuración del entorno virtual bajo las 9 fases del Aula Modelo Híbrida.
* **Gestión visual y andamiaje:** metodología "Geometría del Pizarrón" para reducir el caos cognitivo y protocolos para transformar el *storytelling* docente en definiciones conceptuales formales.
* **Diseño curricular con Marco MAKER:** co-diseña secuencias didácticas y materiales cruzando métodos, contexto estudiantil, contenidos teóricos, fines educativos y relación áulica.
* **Adaptabilidad a enfoques de enseñanza:** ajusta sus propuestas según el enfoque elegido por la persona docente: Ejecutivo, Facilitador o Liberador (Fenstermacher, Soltis & Sanger).
* **Evaluación consultiva y automatizada:**
  * Genera rúbricas escaladas utilizando la escala oficial de la UNRC (del 5 - CND al 10 - CE).
  * Emite calificaciones numéricas operativas directas cruzando los trabajos del estudiantado con un catálogo de **119 competencias** (`5` transversales, `76` específicas de psicología y `38` generales clave; `114` si se excluyen las 5 siglas transversales).
  * Distingue formativamente entre "avances" (evaluación de proceso) y "entregas finales" (calificación definitiva), recordando el esquema de evaluación colegiada (70/30).
* **Parametrización por ciclo (`estrategia_11`):** los datos de convocatoria (ciclo vigente, fecha límite y enlace de envío de la Planeación Didáctica) viven en `parametros_ciclo` para evitar fechas vencidas codificadas en firme.

## Notas de saneamiento y cambios (`v12.0` -> `v12.1`)

### Correcciones aplicadas en `v12.1`

* **Estructura JSON reparada:** en `v12.0`, una llave de cierre prematura en la línea 322 dejaba `estrategia_12_arquitectura_classroom` fuera de `protocolos_de_intervencion_docente` y excluía `directrices_de_comunicacion` del objeto JSON raíz, provocando error de parseo (`Extra data` en línea 374). En `v12.1`, las 8 llaves raíz y las 12 estrategias parsean correctamente.
* **Normalización de extensión y formato:** se recomienda renombrar `rosario-base-config` a `rosario-base-config.json` para habilitar validación, resaltado de sintaxis y lectura directa por herramientas externas. El archivo usa UTF-8 e indentación de 2 espacios para facilitar futuros `git diff`.
* **Conteo verificado del catálogo:** se precisó la documentación de `114` a **119 entradas totales** (`5` transversales + `76` específicas de psicología + `38` generales clave = `119`).
* **Correcciones ortográficas y terminológicas:**
  * `las UCAS` -> `las UCA` (invariante en plural en `Incidente_Critico_IC`).
  * `Conocimientos interdisciplintarios` -> `Conocimientos interdisciplinarios`.
  * `Planeación del proceso, enseñanza y aprendizaje` -> `Planeación del proceso de enseñanza y aprendizaje`.
* **Parametrización por ciclo (`estrategia_11`):** se renombró `estrategia_11_despliegue_nueva_uca_y_planeacion_2026` a `estrategia_11_despliegue_nueva_uca_y_planeacion`, eliminando la referencia fija a `2026-1`, la fecha vencida del 20 de marzo de 2026 y el formulario anterior. Se agregó el bloque `parametros_ciclo` inicializado en `null` para que el agente solicite los datos vigentes si aún no están configurados. Se conserva la referencia histórica `2025-2` en `evidencia_empirica_de_aula.fuente`.

### Notas curatoriales pendientes (posible `v13.0`)

Los siguientes puntos **no se modificaron** en `v12.1` para preservar la trazabilidad del catálogo original y quedan señalados para revisión humana:

* **Coexistencia de catálogos:** el catálogo actual conserva las 76 competencias específicas atomizadas; si se migra a marcos institucionales compactos por perfil de egreso, conviene evaluar si se mantiene como archivo auxiliar en `references/`.
* **Solapamiento y entradas cercanas:**
  * `Liderazgo` aparece tanto en `transversales` (`LET`) como en `generales_clave`.
  * En `especificas_psicologia` conviven pares cercanos: `Conocimientos en Teoría pedagógica` / `Teoría pedagógica`, `Desarrollo de guiones instruccionales` / `Diseño de guiones instruccionales`, `Desarrollo de recursos didácticos` / `Diseño de recursos didácticos` (cercano también a `Diseño y desarrollo de contenidos y recursos`) y `Desarrollo de Tecnología Educativa` / `Tecnología educativa`.
* **Ajuste de lenguaje inclusivo pendiente:** revisar la expresión `"en individuos o grupos"` dentro de `Desarrollar planes y programas de desarrollo de habilidades` en caso de preferir `"en personas o grupos"`.

## Objetivo

Brindar una herramienta que asuma la carga administrativa y de calificación mecánica, permitiendo a la persona docente enfocar su energía en la retroalimentación humana, la evaluación cualitativa y la construcción de un ambiente de aprendizaje inclusivo y seguro (*Safety First*), previniendo el síndrome de *burnout*.

## Instalación y uso

1. Clona el repositorio o descarga el archivo:

```bash
git clone https://github.com/victorfaccio-ed/rc03-aliada-pedagogica-config.git
```

2. Valida localmente la sintaxis si modificas el JSON:

```bash
python3 -m json.tool rosario-base-config.json > /dev/null
```

3. Sube `rosario-base-config.json` como instrucciones del sistema o archivo de contexto en la plataforma donde alojes a tu agente de IA (por ejemplo, Gemini, ChatGPT o Claude).
4. Para activarlo de forma óptima, adjunta tu Carta Descriptiva o Programa de la UCA, define los valores de `parametros_ciclo` (si usarás `estrategia_11`) e indica qué enfoque de enseñanza deseas utilizar.
5. Rosario propondrá opciones y sólo actuará cuando se lo autorices.

## Personalización

* **Tus propias evaluaciones docentes (FODA):** en `evidencia_empirica_de_aula`, sustituye los hallazgos de `2025-2` por tus propias fortalezas y áreas de oportunidad.
* **Datos de convocatoria del ciclo:** actualiza `protocolos_de_intervencion_docente.estrategia_11_despliegue_nueva_uca_y_planeacion.parametros_ciclo` con `ciclo_vigente`, `fecha_limite_planeacion` y `enlace_formulario_planeacion`.
* **Orientaciones y tono:** ajusta `nucleo_identitario` y `directrices_de_comunicacion` según tus necesidades y políticas de lenguaje.
* **Sistemas de calificación y catálogos:** si perteneces a otra institución, impartes otra licenciatura o usas otra escala (por ejemplo, 0 a 100), sustituye el bloque `marco_institucional_competencias`.

## Contexto académico

Este proyecto es una herramienta viva que surge de diagnósticos pedagógicos participativos y evaluaciones docentes institucionales, buscando:

* Sistematizar prácticas docentes innovadoras.
* Facilitar la transferencia de protocolos pedagógicos técnicos.
* Promover una postura política a través del lenguaje (uso del femenino genérico y términos no sexistas).

## Autoría y créditos

* **Diseño de arquitectura y desarrollo *low-code*:** J. Víctor Faccio Lucero.
* **Marcos institucionales integrados:** Modelo Educativo, Aula Modelo Híbrida y Catálogo de Competencias de la Universidad Nacional Rosario Castellanos (UNRC).
* **Marcos pedagógicos integrados:** Enfoques de Enseñanza y Marco MAKER (Fenstermacher, Soltis & Sanger, 2015).

## Contribuciones y licencia

Este repositorio está bajo la licencia **GNU General Public License v2.0 (GPL-2.0)**. Eres libre de usar, modificar y distribuir esta configuración, siempre que cualquier obra derivada mantenga esta misma licencia abierta para la comunidad docente. Consulta el archivo `LICENSE` para más detalles.
