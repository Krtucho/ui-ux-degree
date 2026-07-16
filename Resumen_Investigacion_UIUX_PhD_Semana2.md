# Investigación bibliográfica — Generación y Evaluación de UI/UX con IA
### Plan doctoral (5 años) — Semana 2

> Continúa de [`Resumen_Investigacion_UIUX_PhD.md`](Resumen_Investigacion_UIUX_PhD.md) (semana 1). Ese documento mantiene el mapeo original de los Ejes 1/2/3 y la bibliografía revisada hasta ese punto — no se modifica. Aquí se documenta el análisis de brechas (gap analysis) que era el próximo paso pendiente.

---

## 1. Objetivo de esta semana

Construir la lista **más exhaustiva posible** de gaps/vacíos de investigación en el campo "IA + UI/UX", combinando tres fuentes de evidencia:
1. Gaps declarados **dentro de Lu2024** por sí solo (su propia discusión, limitaciones y observaciones sección por sección).
2. Gaps declarados **dentro de Ahmed & Imran 2025** por sí solo (sus propias limitaciones, RQ3 y recomendaciones de trabajo futuro).
3. Gaps que emergen del **cruce** entre ambos mapas y la bibliografía ya revisada en semana 1 (Ejes 1/2/3).

Cada gap incluye una estimación de **dificultad de investigación** (Baja / Media / Media-Alta / Alta / Muy alta) con la razón concreta detrás de esa estimación (acceso a datos, necesidad de partnerships, tipo de estudio requerido, etc.), para poder priorizar según lo que sea realista abordar en un doctorado de 5 años.

## 2. Fuentes analizadas

**Lu, Yang, Zhao, Zhang, Li (2024)** — *"AI Assistance for UX: A Literature Review Through Human-Centered AI"* — 🔗 https://arxiv.org/abs/2402.06089 — 📄 `papers/Lu2024_AIAssistanceForUX_LitReview.pdf`
SLR de 359 papers (corte jul-2023), framework Double Diamond (Discover/Define/Develop/Deliver) + Datasets + Modelos Generales de IA.

**Ahmed & Imran (2025)** — *"The role of large language models in UI/UX design: A systematic literature review"* — 🔗 https://arxiv.org/abs/2507.04469 — 📄 `papers/Ahmed2025_LLMinUIUXDesign_SLR.pdf`
SLR específico de LLMs, 38 papers (2022-2025). 3 RQs: integración de LLMs, mejores prácticas, limitaciones. Concluye que el campo está fragmentado, sin benchmarks compartidos.

**Dato clave del cruce**: ninguno de los 397 papers combinados menciona "debt"/"deuda" — el Eje 3 (deuda de UX) y sus intersecciones son terreno virgen no cartografiado por ningún mapa general existente.

---

## 3. Gaps propios de Lu2024 (lista exhaustiva, independiente de tu bibliografía)

### Hallazgos transversales

- **Desbalance humano-centrado vs. tecnocéntrico** (§4, Fig. 5a) — Solo 24.3% de los papers usa metodologías humano-centradas para entender necesidades de usuario. *Dificultad: Media* — meta-análisis + posible encuesta propia a practicantes.
- **Desbalance entre fases del Double Diamond** (§4, Fig. 5b) — Define está muy subrepresentada frente a Develop/Deliver. *Dificultad: Media* — análisis bibliométrico + estudio cualitativo del porqué.

### Discover

- **Review mining: equivalencia no validada entre métricas y necesidad real** (§4.1.1). *Dificultad: Media* — estudio comparando salida del modelo vs. entrevistas reales.
- **Review mining: generalizabilidad limitada entre dominios** (§4.1.1). *Dificultad: Media* — corpora multi-dominio + evaluación cruzada.
- **Persona basada en datos erosiona la empatía del investigador** (§4.1.2). *Dificultad: Alta* — estudio comparativo longitudinal, constructo "empatía" difícil de operacionalizar.
- **Métodos mixtos de persona sin evaluación estandarizada** (§4.1.2). *Dificultad: Alta* — diseño experimental controlado con practicantes profesionales.
- **Ideación con IA confinada a texto y estructura lineal** (§4.1.3). *Dificultad: Media* — problema técnico/de interacción, reproducible en solitario.
- **Ideación: pocos sistemas aprenden del contexto de diseño específico** (§4.1.3). *Dificultad: Media* — fine-tuning/RAG sobre corpora de dominio.
- **Ideación colaborativa humano-IA: efectos sociales negativos poco estudiados** (§4.1.3) — distracción, carga cognitiva, "free-riding". *Dificultad: Alta* — estudios de grupo controlados, logística costosa.
- **Entrevistas mediadas por IA: efecto sobre profundidad de comprensión desconocido** (§4.1.4). *Dificultad: Alta* — estudio de campo comparativo con usuarios reales.
- **Personas tratadas como "entregable automatizable" en vez de proceso de síntesis** (§4.1.5). *Dificultad: Media* — reencuadre conceptual/de herramientas.
- **Falta profundizar en procesos cognitivos de empatía del diseñador** (§4.1.5). *Dificultad: Alta* — métodos de estudio cognitivo/etnográfico con expertos.

### Define

- **Automatización de análisis cualitativo rompe el flujo de trabajo** (§4.2.1). *Dificultad: Media* — estudios controlados de uso de herramientas.
- **Construcción de codebook: riesgo de eliminar proceso cognitivo humano valioso** (§4.2.1). *Dificultad: Alta* — estudios con investigadores cualitativos evaluando pérdida de agencia.
- **Evaluación de ideas de diseño con IA: solo 2 papers en toda la muestra de 359** (§4.2.2). *Dificultad: Muy alta* — subcampo casi inexistente, metodología por definir desde cero.
- **Métricas generales de IA no capturan naturaleza subjetiva/task-dependent de evaluar ideas** (§4.2.2). *Dificultad: Alta* — estudio con múltiples equipos en contextos reales distintos.
- **Falta de comprensión empírica de cómo la IA encajaría en procesos manuales de evaluación existentes** (§4.2.2/4.2.3). *Dificultad: Alta* — investigación etnográfica/de campo.

### Develop

- **Generación de alta fidelidad aún incipiente para producción real** (§4.3.1). *Dificultad: Media-Alta* — investigación técnica en arquitecturas generativas, costosa en cómputo.
- **Brecha entre resultados generados y prácticas de diseño centradas en el usuario** (§4.3.1). *Dificultad: Alta* — co-diseño con practicantes.
- **Generación de componentes poco alineada con design systems corporativos** (§4.3.1). *Dificultad: Media* — requiere acceso a design systems reales o simulación de restricciones.
- **"Design fixation" y "focus drift" no resueltos en herramientas de inspiración** (§4.3.2). *Dificultad: Media* — estudios de uso de herramientas.
- **Dificultad de traducir principios estéticos en restricciones computables** (§4.3.3). *Dificultad: Alta* — problema técnico + filosófico, requiere datasets etiquetados por expertos.
- **Consistency-checking y adherencia a guías de diseño poco explorados** (§4.3.3/4.3.4). *Dificultad: Baja-Media* — reproducible con reglas + ML sobre datasets existentes.

### Deliver

- **Predicción de saliencia visual: dependencia de eye-tracking costoso, cobertura parcial de subgrupos** (§4.4.1). *Dificultad: Media* — datasets existentes + crowdsourcing.
- **Análisis estético automático no captura trade-offs de diseño reales** (§4.4.2). *Dificultad: Alta* — estudio de campo con diseñadores usando herramientas de evaluación estética.
- **Detección de errores visuales: mayormente post-desarrollo, poca generalización cross-platform** (§4.4.3). *Dificultad: Media* — datasets de screenshots multi-plataforma.
- **Predicción de sentimiento/satisfacción del usuario: "poco explorado"** (§4.4.4). *Dificultad: Media* — NLP sobre datos de reviews/logs existentes.
- **Pruebas A/B automatizadas: "poco explorado"** (§4.4.4). *Dificultad: Alta* — requiere acceso a productos en producción (partnership).
- **Detección de dark patterns: "poco explorado" (solo 1 referencia)** (§4.4.4). *Dificultad: Media-Alta* — datasets etiquetados escasos.
- **Pruebas de accesibilidad automatizadas: incipientes pese a relevancia creciente** (§4.4.4). *Dificultad: Media* — hay estándares (WCAG) reutilizables.
- **Foco en pantallas individuales, no en flujos de interacción/UX holística** (§4.4 Summary). *Dificultad: Alta* — requiere datasets multi-pantalla y nueva metodología de medición.
- **Métricas visuales no alineadas con estéticas particulares (flat design, skeuomorphism)** (§4.4 Summary). *Dificultad: Media* — datasets etiquetados por estilo.

### Datasets

- **Datasets ignoran la experiencia de usuario subyacente** (§4.5) — sesgan la investigación hacia develop/deliver. *Dificultad: Alta* — estudios de campo extensos para datasets ricos en intención/contexto.
- **Falta de benchmarks universales de calidad de diseño** (§4.5). *Dificultad: Muy alta* — problema de definición conceptual + consenso comunitario.
- **Datasets carecen de conexiones entre pantallas (multi-screen/flujos)** (§4.5.3). *Dificultad: Alta* — recolección de sesiones completas, anotación costosa.
- **Métricas de evaluación no correlacionan con calidad UX percibida** (§4.5.3). *Dificultad: Alta* — estudios psicométricos.
- **Falta de datasets centrados en el diseñador (vs. centrados en usuario final)** (§4.5.3). *Dificultad: Alta* — partnership con empresas o recolección manual masiva.
- **Sesgo de cobertura hacia mobile/web; VR/AR/desktop ausentes** (§4.5, implícito). *Dificultad: Media-Alta* — depende de acceso a nuevas plataformas.

### General AI Models

- **Detección de componentes de UI: precisión geométrica exigida difiere de detección de objetos genérica** (§4.6.1). *Dificultad: Media* — reproducible con datasets existentes.
- **Comprensión semántica de UI subexplota modalidades más allá del píxel (SVG/vectorial)** (§4.6.4). *Dificultad: Media* — datasets vectoriales existentes.
- **Automatización de interacción: predomina lo simple, acciones multi-turno menos exploradas** (§4.6.3). *Dificultad: Media-Alta* — entornos de simulación/agentes RL.
- **Falta de conexión entre avances técnicos puros y comunidades UX** (§4.6.4). *Dificultad: Alta* — colaboración interdisciplinaria sostenida.

### Discusión / Limitaciones del propio review

- **Empatía como núcleo ignorado de las metodologías UX** (§5.2.1) — hallazgo central del paper. *Dificultad: Muy alta* — marco teórico nuevo + validación empírica.
- **De pantallas individuales a experiencias holísticas (multi-pantalla)** (§5.2.2). *Dificultad: Alta* — mismo problema que en Datasets.
- **Brecha entre exploración académica y restricciones de design systems industriales** (§5.2.2). *Dificultad: Alta* — partnership con equipos de producto.
- **IA basada en video/movimiento para animación de UI subexplorada** (§5.2.2). *Dificultad: Media-Alta* — pocos datasets de animación etiquetados.
- **Falta de marco de "delegabilidad" aplicado sistemáticamente a metodologías UX** (§5.3). *Dificultad: Alta* — trabajo conceptual + validación empírica extensa.
- **Necesidad de datasets Y métricas centrados en el diseñador** (§5.4). *Dificultad: Muy alta* — colaboración UX+IA sostenida a escala.
- **Riesgos éticos de LLMs/VLMs pre-entrenados en flujos UX (filtración de datos de usuario)** (§5.4). *Dificultad: Alta* — expertise en privacidad + acceso a producción.
- **El review mismo tiene corte en 2023, no captura la ola de LLMs posterior** (§7, reconocido por autores). *Dificultad: Baja* — actualizar el review es síntesis, no investigación original.

---

## 4. Gaps propios de Ahmed & Imran 2025 (lista exhaustiva, independiente de tu bibliografía)

### Las 7 categorías de limitación (RQ3)

- **Alucinaciones, imprecisión y fiabilidad** (§4.3.1) — elementos de UI ficticios, críticas erróneas, código inválido. *Dificultad: Alta* — problema abierto de LLMs en general, requiere benchmarks de alucinación específicos del dominio.
- **Inestabilidad de prompts / ingeniería de prompts como cuello de botella** (§4.3.2). *Dificultad: Media* — reproducible con experimentos de variación controlada.
- **Ambigüedad, pérdida de contexto y razonamiento multimodal limitado** (§4.3.3) — límites de tokens, sin memoria persistente para flujos multi-pantalla. *Dificultad: Alta* — arquitecturas de contexto extendido, área activa de investigación.
- **Restricciones de creatividad y sobre-dependencia/estancamiento de habilidades** (§4.3.4). *Dificultad: Muy alta* — estudio longitudinal con diseñadores en formación durante meses/años.
- **Confianza, transparencia e interpretabilidad ("caja negra")** (§4.3.5). *Dificultad: Alta* — XAI aplicado a diseño + estudios de percepción de confianza.
- **Riesgos éticos, de privacidad y legales** (§4.3.6) — propiedad del contenido generado, sesgos, falta de gobernanza. *Dificultad: Muy alta* — expertise legal/ética + colaboración con reguladores/empresas.
- **Brechas de integración de herramientas (tooling gaps)** (§4.3.7) — integración con Figma/Sketch, colaboración en tiempo real, recuperación de errores. *Dificultad: Media* — ingeniería de producto/plugins.

### Recomendaciones de "future work" explícitas

- **Validación y explicabilidad** (§4.3.7) — razonamiento transparente (confidence scores, justificación). *Dificultad: Alta* — XAI aplicada a artefactos de diseño.
- **Soporte de diseño de prompts** (§4.3.7) — plantillas estructuradas, "gramáticas de diseño", copilotos interactivos. *Dificultad: Media* — proyecto de HCI/tooling abordable en solitario.
- **Salvaguardas éticas** (§4.3.7) — checks legales/éticos desde etapas tempranas, auditoría de datasets. *Dificultad: Alta* — cruza con derecho y políticas públicas.
- **Estándares de evaluación** (§4.3.7) — benchmarks de creatividad, usabilidad, accesibilidad, sesgo. *Dificultad: Muy alta* — consenso comunitario amplio, recolección multi-institucional.

### Reflexiones adicionales (gaps implícitos)

- **Fragmentación de prácticas: ausencia de estándares/marco común** (§4.4). *Dificultad: Alta* — esfuerzo de estandarización a nivel de industria/comunidad.
- **Falta de preparación organizacional (organizational readiness)** (§4.4). *Dificultad: Alta* — acceso a organizaciones reales, estudio de cambio organizacional.
- **Equidad en diseño inclusivo: quién es empoderado vs. excluido por supuestos ocultos en datos/prompts** (§4.4). *Dificultad: Alta* — estudios de equidad algorítmica con participantes diversos.
- **Riesgo de acelerar ciclos de diseño sin reflexión ética/de largo plazo suficiente** (§4.4). *Dificultad: Alta* — estudio de campo comparando velocidad de ciclo vs. calidad/daño a largo plazo.

### Limitaciones metodológicas/de alcance del propio review

- **Sesgo de selección por corte de relevancia; Scopus excluido** (§3.5.1). *Dificultad: Baja* — repetir búsqueda sin cutoff, trabajo de síntesis.
- **Sesgo de publicación: predominan papers de conferencia sobre journals** (§3.5.2). *Dificultad: Baja-Media* — ampliar corpus con otros criterios de inclusión.
- **Sesgo de idioma: solo estudios en inglés** (§3.5.3). *Dificultad: Alta* — corpus multi-idioma, acceso a bases de datos regionales.
- **Ambigüedad terminológica en la búsqueda booleana** (§3.5.4). *Dificultad: Baja* — iteración de queries, puramente metodológico.
- **Corpus pequeño (38 estudios) por criterios estrictos** (§3.3.3). *Dificultad: Media* — se resuelve con el tiempo/repetición del review.
- **Exclusión deliberada de estudios de personas generadas por LLM** (§3.3.2). *Dificultad: Media* — subcampo autocontenido, revisión sistemática dedicada.
- **Falta de representación no-occidental en datos de adopción profesional citados** (§2) — muestras de Brasil (123) y otra región (73) únicamente. *Dificultad: Alta* — encuestas propias multi-región.
- **Ausencia de datos longitudinales/de campo sobre adopción** (§3.5.2, implícito). *Dificultad: Muy alta* — estudio de campo longitudinal con organizaciones colaboradoras.

### Hallazgos de RQ1/RQ2 señalados como incompletos

- **Modelos no-GPT (Claude, LLaMA) infrarrepresentados en integración directa** (§4.1, Tabla 6). *Dificultad: Baja-Media* — reproducible replicando estudios existentes con estos modelos.
- **LLMs propietarios/internos en entornos industriales opacos** (§4.1.1). *Dificultad: Alta* — requiere partnership con empresas dispuestas a revelar su stack.
- **Buenas prácticas (RQ2) no validadas empíricamente de forma cruzada** (§4.2). *Dificultad: Alta* — meta-estudio experimental entre múltiples equipos/proyectos.
- **Métricas de usabilidad estandarizadas (SUM, USE) no confirmadas como válidas para output de LLM** (§4.2.6). *Dificultad: Media* — estudio psicométrico abordable en solitario.
- **Colaboración en tiempo real multi-usuario con LLMs poco explorada** (§4.3.7). *Dificultad: Alta* — sistemas multi-usuario prototipo + estudios con equipos completos.
- **Razonamiento multimodal espacial (AR/VR) con LLMs aún incipiente** (§4.4). *Dificultad: Muy alta* — visión por computador + XR + hardware especializado.
- **Restricciones de hardware/despliegue para sistemas multimodales en tiempo real** (§4.3.7). *Dificultad: Media-Alta* — benchmarks de latencia/recursos.

---

## 5. Gaps de intersección con tu bibliografía (Ejes 1/2/3)

Estos son los gaps que ya no solo están señalados por los mapas, sino que específicamente conectan con lo que ya revisaste en semana 1 — por eso son los de mayor "ventaja competitiva" para anclar la tesis.

| # | Gap | Eje(s) | Dificultad | Por qué es viable |
|---|-----|--------|------------|--------------------|
| 1 | **Detección de discrepancia diseño→implementación como forma de deuda de UX** | Eje 2 × Eje 3 | **Media** | Lu2024 §4.4.3 describe el fenómeno sin nombrarlo "debt"; se ancla directo al framework de Lyons2021 ya revisado |
| 2 | **Deuda técnica en código UI generado por LLMs vs. código humano** | Eje 1 × Eje 3 | **Media** | Experimento operacionalizable: generar UIs con herramientas del Eje 1, correr las 466 reglas de análisis estático ya revisadas |
| 3 | Benchmark unificado (creatividad + usabilidad + accesibilidad + sesgo) | Eje 2 | **Muy alta** | Pedido por ambos papers, pero requiere consenso comunitario/multi-institucional |
| 4 | Evaluación automatizada de conceptos/ideas de diseño (fase Define) | Eje 2 (+ Eje 3) | **Alta** | Solo 2/359 papers lo tocan; casi sin precedente metodológico |
| 5 | Generación y evaluación accesible (WCAG) como línea propia | Eje 1 × Eje 2 | **Media** | WCAG da estándar de validación externo objetivo, poco común en HCI |
| 6 | Generación de UI restringida por design systems corporativos | Eje 1 | **Media** | Métrica objetiva (adherencia a componentes), pero requiere acceso a design systems reales |
| 7 | Estudio de campo longitudinal con diseñadores profesionales | Transversal | **Muy alta** | Requiere organización colaboradora durante meses |
| 8 | Generación de UI en VR/AR/XR | Eje 1 | **Alta** | Frontera nueva (post-2024), requiere expertise técnico adicional en XR |

**Recomendación de anclaje**: #1 y #2 combinan la mejor originalidad (0 menciones de "debt" en 397 papers) con la dificultad más baja de todo este documento (Media) precisamente porque reutilizan bibliografía y metodología que ya revisaste en semana 1 — no dependen de partnerships externos ni estudios longitudinales.

---

## 6. Vista rápida por dificultad (todos los gaps recopilados, ~70 ítems)

- **Baja**: actualizar/repetir un review existente, iterar queries de búsqueda, ampliar corpus con otros criterios — son tareas de síntesis bibliográfica, buen "quick win" pero poco valor de tesis original por sí solas.
- **Media**: la mayoría de gaps técnicos reproducibles en solitario con datasets/herramientas ya existentes (ej. gaps #1, #2, #5, #6 de la Sección 5; consistency-checking; detección de componentes; prompting estructurado). **Este es el rango donde conviene buscar el anclaje principal de la tesis.**
- **Media-Alta / Alta**: requieren estudios con usuarios/diseñadores reales, datasets nuevos, o acceso a partnerships — viables como capítulos secundarios o líneas exploratorias, no como único pilar de 5 años salvo que ya exista una relación institucional que facilite el acceso.
- **Muy alta**: requieren consenso comunitario amplio (benchmarks universales), estudios longitudinales de años, o cruce con derecho/políticas públicas — poco realistas como tesis única, pero útiles como "visión a futuro" en la introducción/conclusión de la tesis.

---

## 7. Próximos pasos

1. **Decidir el anclaje de tesis** — recomendación: gaps #1 y/o #2 de la Sección 5 (dificultad Media, máxima reutilización de lo ya revisado).
2. Si se prefiere explorar más allá de la intersección con deuda de UX, revisar las listas de las Secciones 3 y 4 filtrando por dificultad Media o menor.
3. Descargar y confirmar arXiv ID/venue exacto de los 4 papers de Eje 2 aún sin PDF (GPT-4o+Nielsen, Avenir-UX, UXBench, AidUI) — pendiente desde semana 1.
4. Redactar una pregunta de investigación (RQ) concreta y falsable a partir del gap elegido, y esbozar el diseño metodológico del primer estudio piloto (año 1 del doctorado).
5. Con el anclaje fijado, construir el documento de semana 3: estructura del plan de 5 años en fases (Año 1: revisión + piloto; Años 2-3: estudios centrales; Año 4: validación/generalización; Año 5: escritura de tesis).
