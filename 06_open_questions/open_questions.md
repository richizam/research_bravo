# Preguntas Abiertas e Hipótesis Pendientes

## Propósito

Este documento registra las decisiones no resueltas, las hipótesis que requieren validación empírica y los dilemas de diseño que están abiertos. No son preguntas retóricas: cada entrada debe (1) describir el problema, (2) listar las opciones consideradas y (3) indicar qué información o criterio permitiría resolverla.

Las preguntas resueltas se mueven a `00_overview/scope_and_decisions.md` con la decisión adoptada.

---

## OQ-01: ¿Cuántas horas reales necesita un adulto anglófono para alcanzar A1?

**Contexto:** La literatura de SLA estima entre 40 y 150 horas de instrucción para A1, con una varianza muy alta dependiendo del método, el perfil del estudiante y la intensidad de la práctica. El currículo actual estima 40–50 horas de práctica activa.

**Opciones:**
- Mantener la estimación de 40–50 horas y ajustarla con datos reales de usuarios.
- Reducir a 30–40 horas asumiendo que la práctica con IA es más densa que la instrucción tradicional.
- No dar estimación de horas y usar unidades completadas como métrica de progreso.

**Criterio de resolución:** Datos de uso real de la plataforma (tiempo por sesión × sesiones para completar el nivel). No resoluble sin datos empíricos.

---

## OQ-02: ¿Debe la plataforma enseñar en español desde el primer día (inmersión total) o usar el inglés como andamiaje inicial?

**Contexto:** El principio PP-09 establece que la L1 es un recurso estratégico. Sin embargo, el grado de uso del inglés en las instrucciones y explicaciones de A1 no está definido con precisión.

**Opciones:**
a) Inmersión total desde A1: todas las instrucciones en español, con input comprensible muy graduado.
b) Andamiaje bilingüe en A1: instrucciones en inglés con español en los diálogos y ejercicios. A partir de A2, transición a español total.
c) Híbrido adaptativo: por defecto en español; el estudiante puede activar la traducción al inglés cuando lo necesite.

**Consideraciones:**
- La opción (a) maximiza la exposición pero puede generar frustración en los primeros días.
- La opción (b) es más común en EFL/ELE pero reduce el input en L2.
- La opción (c) requiere diseño de interfaz más complejo pero es pedagógicamente más flexible.

**Criterio de resolución:** Decisión de producto + validación con usuarios beta (¿abandono en primeras sesiones correlaciona con nivel de andamiaje?).

---

## OQ-03: ¿Cómo manejar la variación dialectal en las respuestas del agente de IA?

**Contexto:** El currículo usa "español estándar internacional", pero el agente de IA producirá español con características fonéticas y léxicas específicas. Un agente con acento peninsular puede confundir a un estudiante que quiere aprender español latinoamericano, y viceversa.

**Opciones:**
a) El agente usa una variedad estándar neutra (preferentemente latinoamericana, dado el tamaño del mercado).
b) El estudiante elige la variedad regional al inicio (español de España, México, Colombia, Argentina...).
c) El agente expone al estudiante a múltiples variedades desde A1 con etiquetas explícitas.

**Consideraciones:**
- La opción (b) puede aumentar la relevancia personal y la motivación.
- La opción (c) puede sobrecargar al estudiante en nivel inicial.
- Ninguna variedad es "más correcta"; la elección es pragmática.

**Criterio de resolución:** Decisión de producto + datos sobre perfil del usuario objetivo (¿dónde viajan/trabajan mayoritariamente?).

---

## OQ-04: ¿Con qué frecuencia debe ocurrir la corrección de errores durante la práctica libre?

**Contexto:** La investigación en SLA muestra que la corrección inmediata de todos los errores puede interrumpir el flujo comunicativo y aumentar la ansiedad. La no corrección puede llevar a la fosilización de errores.

**Opciones:**
a) Corrección inmediata de todos los errores: máxima corrección, mínimo flujo.
b) Corrección solo de errores bloqueantes durante la práctica; corrección de todos al final.
c) Corrección diferida: el agente completa el intercambio y presenta un resumen de errores al final.
d) Corrección adaptativa: más corrección en actividades de práctica controlada, menos en tareas libres.

**Consideraciones:**
- La opción (d) está más alineada con la pedagogía comunicativa moderna.
- La decisión afecta directamente el diseño de las instrucciones del agente.

**Criterio de resolución:** Decisión pedagógica + validación con usuarios (¿qué tipo de corrección prefieren y con cuál aprenden más?).

---

## OQ-05: ¿Es necesaria una prueba de nivel al inicio para clasificar a estudiantes con conocimiento previo parcial?

**Contexto:** No todos los estudiantes que llegan al nivel A1 son principiantes absolutos. Algunos pueden tener contacto previo con el español (escuela secundaria, viajes, familia).

**Opciones:**
a) No hay prueba de nivel: todos empiezan desde A1_U01. Quienes ya saben pasan rápido.
b) Prueba de nivel breve (10–15 minutos) que permite saltar unidades o niveles.
c) Prueba de nivel extensa que ubica al estudiante en cualquier punto del currículo.

**Consideraciones:**
- La opción (a) es la más simple de implementar pero puede ser frustrante para el que ya sabe.
- La opción (b) es un buen balance entre simplicidad y personalización.
- La opción (c) requiere validación psicométrica del instrumento de clasificación.

**Criterio de resolución:** Decisión de producto en función del perfil demográfico de los primeros usuarios.

---

## OQ-06: ¿Cómo secuenciar las habilidades productivas (oral vs. escrito) dentro de la unidad?

**Contexto:** En el currículo actual, las actividades de producción oral y escrita coexisten dentro de cada unidad. Sin embargo, no está definido si el oral debe preceder al escrito (hipótesis de transferencia: lo que se puede decir, se puede escribir) o si el escrito sirve de andamiaje para el oral.

**Opciones:**
a) Oral primero: la actividad escrita es una consolidación posterior a la práctica oral.
b) Escrito primero: el estudiante planifica por escrito antes de producir oralmente.
c) Paralelo: las habilidades oral y escrita se trabajan de forma independiente sin secuencia fija.

**Criterio de resolución:** Decisión pedagógica basada en el tipo de tarea. Propuesta provisional: en tareas de interacción (diálogos, pedidos), oral primero; en tareas de producción extensa (presentaciones, mensajes), escrito primero como planificación.

---

## OQ-07: ¿Qué métricas de aprendizaje debe rastrear la plataforma?

**Contexto:** El currículo define qué enseñar y cómo evaluarlo, pero no qué datos operativos son útiles para monitorear el progreso del estudiante y mejorar el currículo.

**Candidatos a métricas:**
- Tiempo por sesión
- Número de sesiones por unidad
- Tasa de abandono por unidad (¿hay unidades con mayor abandono?)
- Porcentaje de criterios superados en la tarea final
- Errores más frecuentes por unidad
- Autoevaluación del estudiante (correlación con evaluación objetiva)
- Tiempo hasta superar cada criterio

**Pregunta específica:** ¿Qué métricas son accionables para el diseño curricular (mejoran el currículo) vs. cuáles son solo informativas para el estudiante?

**Criterio de resolución:** Decisión de producto en función de la infraestructura de datos disponible y de los objetivos de mejora del currículo.

---

## OQ-08: ¿Cómo tratar las expresiones de relleno y las estrategias de comunicación en A1?

**Contexto:** Los hablantes nativos usan constantemente expresiones de relleno (*pues*, *bueno*, *o sea*, *a ver*) y estrategias de comunicación (pedir aclaración, parafrasear, usar L1 como último recurso). El estudiante A1 necesita estas estrategias para sobrevivir en conversaciones reales.

**Pregunta:** ¿Deben enseñarse explícitamente las estrategias de comunicación en A1, o emergen naturalmente del uso?

**Opciones:**
a) Enseñarlas explícitamente desde A1_U01 (pedir repetición, pedir que se hable despacio, pedir la traducción de una palabra).
b) Introducirlas de forma implícita en las actividades de input y esperar que el estudiante las adopte.
c) Enseñar solo las más básicas (pedir repetición, pedir que se hable despacio) en A1; el resto en A2.

**Propuesta provisional:** La opción (c) parece la más equilibrada. `A1-SK-IO-003` ya incluye "pedir que el interlocutor repita o hable más despacio". Las demás estrategias se introducirán en A2.

**Estado:** Parcialmente resuelto; queda pendiente definir si el agente debe modelar explícitamente el uso de estas estrategias o solo responder a ellas.

---

## OQ-09: ¿Qué hacer cuando el estudiante produce lenguaje significativamente por encima del nivel A1?

**Contexto:** Algunos estudiantes con exposición previa al español (pero no sistemática) pueden producir enunciados de nivel A2 o B1 en unidades A1. Esto crea un desajuste entre el currículo y el desempeño real.

**Opciones:**
a) El agente ignora el nivel superior y evalúa solo los criterios A1.
b) El agente detecta el nivel superior, lo menciona al estudiante y sugiere una prueba de nivel.
c) El agente se adapta al nivel del estudiante y abandona el guion de A1.

**Criterio de resolución:** Decisión de diseño del agente. Recomendación provisional: opción (b) en la tarea diagnóstica inicial; opción (a) durante las tareas de unidad (el foco es la evaluación A1, no el nivel real del estudiante).

---

## OQ-10: ¿Cuántas unidades de A2 son necesarias para preparar al estudiante para situaciones laborales básicas en español?

**Contexto:** Muchos usuarios tienen como objetivo específico usar el español en un contexto laboral. El nivel A1 no es suficiente para esto; A2 probablemente tampoco lo es para situaciones complejas.

**Pregunta:** ¿Debería haber una "pista laboral" (track) dentro del currículo general, con unidades adicionales de contexto profesional en A2–B1?

**Estado:** Fuera del alcance de la fase actual. Documentado aquí para informar el diseño de A2.
