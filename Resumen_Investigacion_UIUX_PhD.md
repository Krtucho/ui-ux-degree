# Investigación bibliográfica — Generación y Evaluación de UI/UX con IA
### Plan doctoral (5 años)

> Estado: resumen preliminar basado en investigación en curso. Los PDFs completos están descargados en `papers/` junto a este archivo.

---

## Alcance de la investigación

- **Eje 1 — Generación**: creación de interfaces de usuario (UI/UX) mediante IA generativa (LLMs, modelos de difusión, GANs), a partir de texto, bocetos o wireframes, incluyendo co-diseño humano-IA.
- **Eje 2 — Evaluación**: evaluación automatizada/computacional de la calidad de UI/UX (heurísticas de usabilidad, accesibilidad, simulación de interacción, "jueces" basados en LLM/VLM).
- **Eje 3 — Deuda de UX**: conexión con la línea previa de investigación sobre "deuda de UI/UX" (UX debt / design debt) — si la IA generativa introduce o mitiga esta deuda, y si existen formas de detectarla automáticamente.

---

## 1. Generación de UI/UX con IA generativa

### WireGen — Wireframes desde lenguaje natural
**Feng, Yuan, Chen, Xing, Chen (2023)** — *"Designing with Language: Wireframing UI Design Intent with Generative Large Language Models"*
- 🔗 https://arxiv.org/abs/2312.07755
- 📄 `papers/Feng2023_WireGen_DesigningWithLanguage.pdf`

LLM afinado que convierte una descripción breve de intención de diseño en un wireframe de fidelidad media, sin pasos manuales de añadir contenido o elegir iconos. Reporta wireframes 77.5% "significativamente mejores" que dos baselines de in-context learning, según evaluación humana.

**Relevancia**: ejemplo directo de generación UI-desde-texto; punto de partida clásico para el Eje 1.

---

### Generación de UI con modelos de difusión
**Duan et al. (2025)** — *"Automated UI Interface Generation via Diffusion Models: Enhancing Personalization and Efficiency"*
- 🔗 https://arxiv.org/abs/2503.20229
- 📄 `papers/Duan2025_DiffusionUIGeneration.pdf`

Modelo de difusión con entradas multimodales (texto + boceto), mecanismo de generación condicional, módulo de optimización de diseño y feedback de usuario durante el denoising. Evaluado con PSNR/SSIM/FID contra GAN/VAE/DALL-E.

> ⚠️ Nota: en verificación adversarial, algunos detalles específicos de esta afirmación fueron parcialmente refutados — el núcleo se sostiene, pero revisar el paper original antes de citar detalles finos.

---

### Tres enfoques de IA para inspirar diseño de UI
**Wei, Courbis, Lambolais, Dray, Maalej (2024)** — *"On AI-Inspired UI-Design"*
- 🔗 https://arxiv.org/abs/2406.13631
- 📄 `papers/Wei2024_OnAI-InspiredUIDesign.pdf`

Compara: (a) LLMs (GPT-4/4o) en proceso de 3 pasos — refinar descripción → generar HTML → ajustar HTML; (b) VLMs para búsqueda semántica en datasets de screenshots de apps; (c) modelos de difusión para generación de imágenes de UI. GPT-4o logra buenos resultados sin fine-tuning, genera una UI en ~30s.

**Relevancia**: buen "mapa" para justificar la elección de enfoque (LLM vs. VLM vs. difusión).

---

### PrototypeFlow — generación iterativa humano-IA
**Yuan, Chen, Hu, Feng, Xie, Mohammadi, Xing, Quigley** — *"Towards Human-AI Synergy in UI Design: Supporting Iterative Generation with LLMs"* (UIST '24 / ACM TOCHI)
- 🔗 https://arxiv.org/abs/2412.20071
- 📄 `papers/Yuan2024_PrototypeFlow_HumanAISynergy.pdf`

Identifica que la mayoría de sistemas de generación de UI son end-to-end (un solo resultado final) sin soportar refinamiento iterativo guiado por el diseñador. Proponen PrototypeFlow, sistema multimodal (texto + preferencias de layout) que sí soporta ese proceso.

**Posible gap de tesis**: la falta de soporte a procesos iterativos de diseño en sistemas generativos de UI.

> ⚠️ No menciona a Nielsen ni "UX/design debt" — cualquier conexión con esos temas es una hipótesis propia, no algo textual del paper.

---

## 2. Evaluación automatizada de UI/UX

**Guerino, Rodrigues, Capeleti, Mello, Freire, Zaina (2025)** — *"Can GPT-4o Evaluate Usability Like Human Experts? A Comparative Study on Issue Identification in Heuristic Evaluation"*
- 🔗 https://arxiv.org/abs/2506.16345
- 📄 `papers/Guerino2025_GPT4o_vs_HumanExperts_Heuristics.pdf`

Aplicó las 10 heurísticas de Nielsen vía GPT-4o sobre 30 sitios open-source, generando 850+ evaluaciones heurísticas (3 corridas independientes por sitio). Solo 21.2% de los issues identificados por expertos humanos también fueron detectados por GPT-4o, aunque el modelo encontró 27 problemas no reportados previamente. Destaca en temas estéticos/de diseño, pero falla en control del usuario y eficiencia; produce falsos positivos por alucinación.

**Tan, Lim, Durgad, Obegi, Li (2026)** — *"Avenir-UX: Automated UX Evaluation via Simulated Human Web Interaction with GUI Grounding"*
- 🔗 https://arxiv.org/abs/2604.09581
- 📄 `papers/Tan2026_AvenirUX_SimulatedInteraction.pdf`

Simula interacción humana con interfaces web usando LLM/VLM con "GUI grounding" (en vez de parsing de DOM), motivado por el alto costo de las pruebas de usabilidad tradicionales. Integra metodologías establecidas (System Usability Scale, ease ratings por paso, think-aloud concurrente) generando un reporte de experiencia automático.

- **UXBench**: benchmark que evalúa LLMs como "jueces de UX ancorados en interacción" — exige que el modelo navegue y ejercite controles en fixtures web reales antes de emitir una crítica, midiendo la calidad de esa crítica por si un agente de reparación puede mejorar la interfaz a partir de ella (accionabilidad).
- **AidUI**: herramienta de visión computacional + NLP para detectar patrones oscuros (dark patterns) de UI; precision 0.66, recall 0.67, F1 0.65 en diez tipos de patrones.

*(UXBench y AidUI aún no tienen PDF descargado — falta confirmar su arXiv ID o venue exacto.)*

---

## 3. Deuda de UX / Design Debt

### El paper fundacional
*"UX Debt: Developers Borrow While Users Pay"* (2021)
- 🔗 https://arxiv.org/abs/2104.06908
- 📄 `papers/Lyons2021_UXDebt.pdf`

Acuña formalmente "UX debt" como analogía de la deuda técnica. Propone 3 clases (código, arquitectura de software, flujo de trabajo/proceso) y 2 dimensiones: quién paga el costo (desarrolladores vs. usuarios) y cómo se detecta (análisis de código vs. estudios con usuarios).

**Relevancia**: pieza central que conecta la línea previa de "deuda de UI/UX" con el resto de la investigación.

### Otros hallazgos relacionados
- **Systematic Mapping Study sobre cuantificación de Deuda Técnica**: 4 enfoques — smells (código/diseño/arquitectura), ROI de refactorización, comparación ideal-vs-actual, análisis de rutas.

**Ernst, Bellomo, Ozkaya, Nord (2017)** — *"What to Fix? Distinguishing between design and non-design rules in automated tools"* (ICSA 2017)
- 🔗 https://arxiv.org/abs/1705.11087
- 📄 `papers/Ernst2017_DesignVsNonDesignRules.pdf`

Categorización manual de 466 reglas de calidad de código de tres herramientas comerciales (CAST, SonarQube, NDepend), distinguiendo problemas de diseño/arquitectura de problemas sintácticos. Resultado: 55% se etiquetó fácilmente como "no-diseño", 19% como "diseño", y 26% generó desacuerdo entre evaluadores — paso metodológico hacia la detección automática de deuda de diseño.

**Relevancia**: define operacionalmente qué es una "regla de diseño" en herramientas de análisis estático — insumo directo para el gap #2 (deuda técnica en código UI generado por LLMs) del análisis de semana 2.

---

## 4. Revisión de literatura — mapa del campo

**Lu, Yang, Zhao, Zhang, Li (2024)** — *"AI Assistance for UX: A Literature Review Through Human-Centered AI"*
- 🔗 https://arxiv.org/abs/2402.06089
- 📄 `papers/Lu2024_AIAssistanceForUX_LitReview.pdf`

Revisión sistemática de 359 papers (muestreo snowball desde 19 semillas), codificados con el framework Double Diamond (Discover/Define/Develop/Deliver) + Datasets + Modelos Generales de IA.

**Relevancia**: mejor punto de partida — mapa curado de todo el campo "IA + UX" hasta 2024, con su propia bibliografía de 359 referencias.

---

## 5. Venues y comunidad activa

- **GenAICHI 2025**: workshop oficial de CHI 2025 sobre IA generativa y HCI (27 abril 2025, híbrido Yokohama/online) — buen punto de entrada para identificar grupos de investigación activos.
- **UXR Point of View Pyramid** (Dogan et al., CHI 2024/2025): framework metodológico de UX Research que incorpora IA generativa como apoyo epistémico (no como autoridad autónoma) — relevante para pensar co-diseño/co-evaluación humano-IA.
- Venues clave a seguir monitoreando: **CHI, UIST, DIS, IUI, CSCW, TOCHI, IJHCS**.

---

## Próximos pasos

1. Terminar la síntesis del reporte de investigación profunda (en curso) — incluirá gaps de investigación explícitos y terminología clave en inglés/español para seguir buscando.
2. Leer en detalle los 6 PDFs descargados, priorizando:
   - `Lu2024_AIAssistanceForUX_LitReview.pdf` (mapa general del campo)
   - `Lyons2021_UXDebt.pdf` (concepto fundacional de deuda de UX)
   - `Yuan2024_PrototypeFlow_HumanAISynergy.pdf` (gap de iteratividad — candidato a semilla de tesis)
3. Discutir si el foco de la tesis se inclina hacia: (a) generación, (b) evaluación automatizada, o (c) la intersección con deuda de UX — cada uno tiene bibliografía de partida distinta.
4. Analizar este documento y el pdf del mapa general del campo para buscar que sectores faltan por investigar: https://arxiv.org/pdf/2507.04469