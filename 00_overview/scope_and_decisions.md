# Alcance y Decisiones de Alto Nivel

## Alcance del documento

Este archivo registra las decisiones fundacionales del proyecto que afectan el diseño de todo el currículo. No son hipótesis abiertas (esas van en `06_open_questions/`) sino **compromisos adoptados** que definen el espacio dentro del cual se trabaja.

---

## Decisiones adoptadas

### D-01: Marco de referencia lingüística
**Decisión:** Se usará el MCER (Marco Común Europeo de Referencia) como escala de niveles y como fuente de descriptores de competencia.
**Justificación:** Es el estándar internacional más reconocido y el más compatible con certificaciones externas (DELE, SIELE, CELU).
**Implicación:** Los niveles se nombrarán A1, A2, B1, B2, C1, C2. Toda unidad pertenece a exactamente un nivel.

---

### D-02: Variedad del español
**Decisión:** El español de referencia será el **español estándar internacional**, con preferencia por formas léxicas y fonéticas neutras (evitando regionalismos marcados). Se incluirá nota cultural sobre variación regional cuando sea pedagógicamente relevante.
**Justificación:** El estudiante objetivo no tiene ubicación geográfica definida; el español neutro maximiza la transferibilidad.
**Implicación:** No se usará *vosotros* como forma principal (se introduce como variante española); se usará *ustedes* como forma universal de segunda persona plural.

---

### D-03: Enfoque metodológico
**Decisión:** Enfoque comunicativo con base en tareas (Task-Based Language Teaching, TBLT).
**Justificación:** Es el enfoque con mayor respaldo empírico para adultos y el más alineado con el objetivo de comunicación real.
**Implicación:** Cada unidad culmina en una tarea comunicativa integradora. La gramática se introduce en función de la tarea, no como objetivo en sí mismo.

---

### D-04: Unidad como unidad mínima de currículo
**Decisión:** La unidad (unit) es la entidad organizadora principal. No hay lecciones dentro de unidades en esta fase.
**Justificación:** Simplifica el diseño en la fase inicial; las lecciones podrán definirse en una iteración posterior.
**Implicación:** Cada unidad es autónoma y debe poder evaluarse de forma independiente.

---

### D-05: Duración por unidad
**Decisión:** Cada unidad A1 tiene una duración estimada de **4–6 horas de práctica activa** (no de exposición pasiva).
**Justificación:** Equivalente a 2–3 semanas de práctica diaria de 20–30 minutos.
**Implicación:** Las actividades deben diseñarse para ese rango horario total.

---

### D-06: Número de unidades por nivel
**Decisión:** El nivel A1 contará con **10 unidades** (incluyendo una unidad de repaso y cierre).
**Justificación:** 10 × 5h = ~50 horas de instrucción activa, que es el rango empírico para A1 en adultos.
**Implicación:** El mapa curricular A1 lista exactamente 10 unidades, numeradas U01–U10.

---

### D-07: Idioma de instrucción y metalenguaje
**Decisión:** Las instrucciones, explicaciones y metadata curricular están en **español**. Los ejemplos de contraste con el inglés se dan en inglés cuando es necesario para clarificar.
**Justificación:** La plataforma futura impartirá ELE primariamente en español desde el nivel A1.
**Implicación:** Los textos instruccionales deben ser comprensibles para un hablante de español como L1; el inglés aparece solo en contrastes explícitos etiquetados.

---

### D-08: Campos obligatorios de una unidad
**Decisión:** Cada unidad debe contener exactamente **20 campos obligatorios** definidos en `unit_structure_template`.
**Justificación:** Garantiza coherencia y permite automatización futura.
**Implicación:** Ninguna unidad puede declararse "completa" si falta alguno de los 20 campos.

---

### D-09: Skills como entidades separadas
**Decisión:** Las skills (habilidades observables) se definen en un catálogo independiente (`04_skills/`) y se referencian desde las unidades mediante IDs.
**Justificación:** Permite reutilización de skills entre unidades y análisis transversal del currículo.
**Implicación:** Ninguna skill se define inline dentro de una unidad; siempre se referencia.

---

### D-10: Evaluación basada en criterios observables
**Decisión:** La evaluación no mide conocimiento declarativo sino **desempeño comunicativo observable**.
**Justificación:** Consistente con el enfoque comunicativo y con la naturaleza de la evaluación en MCER.
**Implicación:** Las rúbricas deben describir comportamientos lingüísticos verificables, no "sabe/no sabe".

---

## Fuera del alcance (fase actual)

- Diseño de interfaz de usuario
- Arquitectura técnica de la plataforma
- Integración con APIs de IA
- Niveles A2, B1, B2 (se documentarán en iteraciones futuras)
- Planes de lección (sub-unidades)
- Contenido multimedia (audio, video)
- Sistema de gamificación
