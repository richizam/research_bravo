# Convenciones de Nombres

## Propósito

Este documento establece las convenciones de nomenclatura para todos los archivos, carpetas e identificadores del proyecto. La consistencia en la nomenclatura permite automatización futura y facilita la navegación humana del repositorio.

---

## Convenciones de carpetas

### Estructura de nivel superior

Las carpetas de nivel superior siguen el patrón: `NN_nombre_descriptivo`

- `NN` es un número de dos dígitos (00–09) que indica el orden lógico de la carpeta.
- `nombre_descriptivo` usa guiones bajos como separadores; sin tildes ni caracteres especiales.

**Ejemplo:**
```
00_overview/
01_principles/
02_curriculum_maps/
03_units/
04_skills/
05_assessment/
06_open_questions/
07_reviews/
08_exports/
```

---

### Carpetas de unidades

Las carpetas de unidades individuales siguen el patrón: `NIVEL_UNN_tema_en_minusculas`

- `NIVEL`: A1, A2, B1, B2, C1, C2 (siempre en mayúsculas)
- `U`: literal, indica "unidad"
- `NN`: número de unidad con cero a la izquierda (01, 02, ... 10)
- `tema_en_minusculas`: slug descriptivo del tema; guiones bajos como separadores; sin tildes ni caracteres especiales

**Ejemplos:**
```
A1_U01_saludos_y_presentaciones/
A1_U02_pedir_comida_en_un_restaurante/
A1_U03_en_la_tienda/
B1_U05_hablar_del_pasado/
```

---

## Convenciones de nombres de archivo

### Archivos de unidad

| Archivo | Nombre fijo |
|---|---|
| Descripción narrativa | `unit.md` |
| Datos estructurados | `unit.yaml` |

Estos nombres son fijos y siempre viven dentro de la carpeta de la unidad. La identidad completa del archivo es la carpeta que lo contiene.

**Ejemplo:**
```
03_units/A1_U01_saludos_y_presentaciones/unit.md
03_units/A1_U01_saludos_y_presentaciones/unit.yaml
```

---

### Archivos de mapas curriculares

Patrón: `NIVEL_curriculum_map.md` y `NIVEL_curriculum_map.yaml`

**Ejemplo:**
```
02_curriculum_maps/A1_curriculum_map.md
02_curriculum_maps/A1_curriculum_map.yaml
```

---

### Archivos de principios y referencia

Nombres en `snake_case`, descriptivos, sin prefijo numérico:

```
pedagogical_principles.md
sequencing_rules.md
naming_conventions.md
unit_structure_template.md
unit_structure_template.yaml
```

---

### Archivos de evaluación

Patrón: `nombre_descriptivo.md`; si son específicos de nivel, incluir el nivel:

```
assessment_framework.md
rubrics_A1.md
rubrics_A2.md
```

---

## Convenciones de IDs internos

### ID de unidad

Patrón: `NIVEL_UNN`

- Mismo formato que el prefijo de la carpeta.
- Único en todo el repositorio.

**Ejemplos:** `A1_U01`, `A1_U02`, `B1_U05`

---

### ID de skill

Patrón: `NIVEL-SK-NNN`

- `NIVEL`: nivel MCER en mayúsculas
- `SK`: literal, indica "skill"
- `NNN`: número de tres dígitos con ceros a la izquierda

**Ejemplos:** `A1-SK-001`, `A1-SK-012`, `B1-SK-007`

---

### ID de criterio de evaluación

Patrón: `NIVEL-CR-NNN`

- `CR`: literal, indica "criterio"

**Ejemplos:** `A1-CR-001`, `A1-CR-015`

---

## Reglas generales de nomenclatura

1. **Sin tildes ni caracteres especiales** en nombres de archivo o carpeta. El contenido interno de los archivos sí puede y debe tener tildes.
2. **Sin espacios** en nombres de archivo o carpeta. Usar guiones bajos (`_`).
3. **Minúsculas** en nombres de archivo y carpeta, excepto en los prefijos de nivel (A1, B2...).
4. **Sin abreviaciones ambiguas.** El nombre debe ser autoexplicativo fuera de contexto.
5. **Extensiones explícitas:** siempre `.md` para Markdown, `.yaml` para YAML (no `.yml`).

---

## Tabla de referencia rápida

| Elemento | Patrón | Ejemplo |
|---|---|---|
| Carpeta de nivel superior | `NN_nombre` | `01_principles` |
| Carpeta de unidad | `NIVEL_UNN_tema` | `A1_U03_en_la_tienda` |
| Archivo de unidad MD | `unit.md` | `unit.md` |
| Archivo de unidad YAML | `unit.yaml` | `unit.yaml` |
| Mapa curricular MD | `NIVEL_curriculum_map.md` | `A1_curriculum_map.md` |
| ID de unidad | `NIVEL_UNN` | `A1_U07` |
| ID de skill | `NIVEL-SK-NNN` | `A1-SK-023` |
| ID de criterio | `NIVEL-CR-NNN` | `A1-CR-004` |
