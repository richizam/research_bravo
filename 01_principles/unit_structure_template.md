# Plantilla de Estructura de Unidad

## Instrucciones de uso

Este documento es la plantilla canónica para todas las unidades del currículo. Cada unidad debe contener los **20 campos obligatorios** listados aquí. No se puede omitir ningún campo; si un campo no aplica, se indica explícitamente con el valor `N/A` y una justificación.

Los campos marcados con `[OBLIGATORIO]` deben completarse antes de que una unidad pueda cambiar de estado `borrador` a `revisado`.

---

## Campo 1: id `[OBLIGATORIO]`

**Tipo:** string
**Formato:** `NIVEL_UNN` (p. ej., `A1_U01`)
**Descripción:** Identificador único de la unidad en todo el repositorio.

---

## Campo 2: titulo `[OBLIGATORIO]`

**Tipo:** string
**Descripción:** Título completo de la unidad, en español, orientado al estudiante. Debe describir la situación comunicativa o el tema central.
**Ejemplo:** "Saludos y presentaciones"

---

## Campo 3: nivel `[OBLIGATORIO]`

**Tipo:** string
**Valores válidos:** A1 | A2 | B1 | B2 | C1 | C2
**Descripción:** Nivel MCER al que pertenece la unidad.

---

## Campo 4: numero_unidad `[OBLIGATORIO]`

**Tipo:** entero
**Descripción:** Número de orden de la unidad dentro del nivel (1–10 para A1).

---

## Campo 5: tema_central `[OBLIGATORIO]`

**Tipo:** string
**Descripción:** Descripción breve (1–2 oraciones) del tema o situación comunicativa que articula la unidad.
**Ejemplo:** "El estudiante aprende a presentarse y a saludar en contextos formales e informales."

---

## Campo 6: duracion_estimada `[OBLIGATORIO]`

**Tipo:** string
**Formato:** "N–M horas de práctica activa"
**Descripción:** Tiempo estimado de práctica activa para completar la unidad.
**Ejemplo:** "4–6 horas de práctica activa"

---

## Campo 7: unidades_prerequisito `[OBLIGATORIO]`

**Tipo:** lista de strings (IDs de unidad)
**Descripción:** IDs de las unidades que el estudiante debe haber completado antes de comenzar esta unidad. Si es la primera unidad, el valor es `[]`.
**Ejemplo:** `["A1_U01", "A1_U02"]`

---

## Campo 8: funciones_comunicativas `[OBLIGATORIO]`

**Tipo:** lista de strings
**Descripción:** Las funciones comunicativas que el estudiante practicará en esta unidad. Deben formularse como acciones ("Presentarse a alguien", "Pedir información").
**Mínimo:** 3 funciones por unidad
**Ejemplo:**
- "Saludar y despedirse en contextos formales e informales"
- "Presentarse indicando nombre y procedencia"
- "Preguntar y dar información personal básica"

---

## Campo 9: vocabulario_clave `[OBLIGATORIO]`

**Tipo:** lista de strings
**Descripción:** Palabras y expresiones nuevas que se introducen en la unidad, organizadas por subcampos semánticos cuando proceda.
**Límite:** Máximo 25 elementos en A1
**Ejemplo:**
- hola, buenos días, buenas tardes, buenas noches, adiós, hasta luego
- ¿Cómo te llamas? / ¿Cómo se llama usted?
- Me llamo..., Soy...

---

## Campo 10: contenido_gramatical `[OBLIGATORIO]`

**Tipo:** lista de strings
**Descripción:** Estructuras gramaticales y patrones sintácticos que se introducen o consolidan en la unidad. Se indica si cada elemento es **nuevo** (N) o **reciclado** (R).
**Ejemplo:**
- [N] Verbo *ser* en presente singular: soy, eres, es
- [N] Pronombres personales sujeto: yo, tú, él/ella, usted
- [R] Artículo indefinido: un, una

---

## Campo 11: contenido_fonetico `[OBLIGATORIO]`

**Tipo:** lista de strings
**Descripción:** Fenómenos fonéticos y de pronunciación que se trabajan en la unidad. En A1 el foco es receptivo (reconocimiento); la producción es un objetivo secundario.
**Ejemplo:**
- Pronunciación de la vocal /e/ (diferencia con el inglés)
- Acento tónico en palabras esdrújulas: *México*, *América*
- El sonido /x/ (jota): *me llamo*, *eje*

---

## Campo 12: habilidades_objetivo `[OBLIGATORIO]`

**Tipo:** lista de strings (IDs de skills del catálogo `04_skills/`)
**Descripción:** IDs de las skills del catálogo que esta unidad trabaja de forma principal o secundaria.
**Ejemplo:** `["A1-SK-001", "A1-SK-002", "A1-SK-003"]`

---

## Campo 13: declaraciones_puedo_hacer `[OBLIGATORIO]`

**Tipo:** lista de strings
**Descripción:** Declaraciones en primera persona del singular que describen lo que el estudiante puede hacer al completar la unidad. Son la traducción operativa de las funciones comunicativas.
**Formato:** "Puedo [verbo] [contexto]"
**Mínimo:** 3 declaraciones por unidad
**Ejemplo:**
- "Puedo saludar y despedirme en situaciones formales e informales."
- "Puedo presentarme indicando mi nombre, mi país de origen y mi profesión."
- "Puedo preguntar el nombre de alguien y entender su respuesta."

---

## Campo 14: contenido_cultural `[OBLIGATORIO]`

**Tipo:** objeto con subcampos
**Descripción:** Elementos de conciencia cultural directamente relacionados con la situación comunicativa de la unidad.
**Subcampos:**
- `nota`: descripción del elemento cultural (2–5 oraciones)
- `variacion_regional`: diferencias relevantes entre variedades del español (si aplica)
- `contraste_cultural`: diferencia con la cultura anglófona o de la L1 del estudiante (si aplica)

---

## Campo 15: actividades `[OBLIGATORIO]`

**Tipo:** lista de objetos
**Descripción:** Actividades de la unidad en orden IOPA. Cada actividad tiene:
- `id`: identificador interno de la actividad (p. ej., A1_U01_ACT01)
- `tipo`: input | output_guiado | practica | aplicacion
- `descripcion`: qué hace el estudiante en esta actividad (2–4 oraciones)
- `duracion_estimada`: tiempo aproximado en minutos
- `habilidades_trabajadas`: lista de IDs de skills del catálogo

**Mínimo:** 4 actividades por unidad (una por cada etapa IOPA)

---

## Campo 16: recursos_recomendados `[OBLIGATORIO]`

**Tipo:** lista de strings
**Descripción:** Referencias a recursos pedagógicos relevantes para la unidad (diccionarios, gramáticas de referencia, corpus, etc.). No incluir URLs de productos comerciales.
**Ejemplo:**
- "DRAE (Diccionario de la Real Academia Española) para definiciones de vocabulario"
- "Corpus del Español (Davies) para ejemplos en contexto"
- "Gramática de uso del español A1-A2, Ed. SM"

---

## Campo 17: criterios_evaluacion `[OBLIGATORIO]`

**Tipo:** lista de objetos
**Descripción:** Criterios observables que determinan si el estudiante ha superado la unidad. Cada criterio tiene:
- `id`: ID de criterio (patrón `NIVEL-CR-NNN`)
- `descripcion`: qué hace el estudiante para demostrar la competencia
- `nivel_minimo`: descripción del desempeño mínimo aceptable
- `nivel_optimo`: descripción del desempeño excelente

**Mínimo:** 3 criterios por unidad

---

## Campo 18: notas_pedagogicas `[OBLIGATORIO]`

**Tipo:** texto libre (string)
**Descripción:** Observaciones sobre dificultades anticipadas, estrategias de enseñanza recomendadas, advertencias sobre errores frecuentes y cualquier otro dato relevante para quien diseñe las actividades o configure el agente de IA.
**Longitud sugerida:** 100–300 palabras

---

## Campo 19: perfil_aprendiz `[OBLIGATORIO]`

**Tipo:** objeto con subcampos
**Descripción:** Información sobre qué tipo de estudiante se beneficia más de esta unidad y qué adaptaciones pueden ser necesarias.
**Subcampos:**
- `motivacion_principal`: qué motivaciones del estudiante atiende esta unidad (p. ej., viajes, trabajo)
- `dificultades_esperadas`: aspectos de la unidad que suelen resultar difíciles para el perfil objetivo
- `adaptaciones_posibles`: cómo puede ajustarse la unidad para estudiantes con necesidades diferentes

---

## Campo 20: estado `[OBLIGATORIO]`

**Tipo:** string
**Valores válidos:** borrador | revisado | aprobado
**Descripción:** Estado de desarrollo de la unidad.
- `borrador`: en construcción, no verificada.
- `revisado`: todos los campos completos, revisada por al menos una persona.
- `aprobado`: verificada pedagógicamente y lista para implementación.

---

## Resumen de campos obligatorios

| N° | Campo | Tipo | Mínimo |
|---|---|---|---|
| 1 | id | string | — |
| 2 | titulo | string | — |
| 3 | nivel | enum | — |
| 4 | numero_unidad | entero | — |
| 5 | tema_central | string | 1–2 oraciones |
| 6 | duracion_estimada | string | — |
| 7 | unidades_prerequisito | lista | — |
| 8 | funciones_comunicativas | lista | 3 funciones |
| 9 | vocabulario_clave | lista | ≤ 25 elementos |
| 10 | contenido_gramatical | lista | ≥ 1 elemento |
| 11 | contenido_fonetico | lista | ≥ 1 elemento |
| 12 | habilidades_objetivo | lista de IDs | ≥ 2 IDs |
| 13 | declaraciones_puedo_hacer | lista | 3 declaraciones |
| 14 | contenido_cultural | objeto | 1 nota |
| 15 | actividades | lista de objetos | 4 actividades |
| 16 | recursos_recomendados | lista | ≥ 1 recurso |
| 17 | criterios_evaluacion | lista de objetos | 3 criterios |
| 18 | notas_pedagogicas | texto | 100–300 palabras |
| 19 | perfil_aprendiz | objeto | 3 subcampos |
| 20 | estado | enum | — |
