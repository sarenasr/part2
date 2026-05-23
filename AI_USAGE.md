# Uso de IA generativa

Esta bitácora documenta el uso de modelos generativos durante el desarrollo del proyecto, separando dos categorías: (1) IA usada para **generar datos sintéticos** que entrenarían un modelo, y (2) IA usada como **asistente de programación**.

---

## 1. Generación de datos sintéticos

### Proveedor y modelo
- **Proveedor:** OpenRouter
- **Modelo:** `google/gemini-2.5-flash` (variante low-cost)
- **Presupuesto consumido:** ~USD $1 de un crédito de $5

### Objetivo
Reforzar las décadas donde el modelo base tenía menor accuracy generando párrafos sintéticos en el estilo de cada época.

### Prompt usado
El prompt completo está en `configs/llm_decade_eval_prompt.md`. Esquema:

- **Sistema:** "Eres un clasificador estricto en JSON para español histórico..." (también se usó como evaluador, no solo generador).
- **Few-shot:** se incluían 3 ejemplos reales del `train.csv` de la década objetivo para forzar la imitación del registro de la época.
- **Restricción explícita:** "no modernices la ortografía".

### Cantidad generada
- Décadas trabajadas: principalmente las del medio (160–175) que tenían accuracy más baja en los OOF.
- Total de muestras sintéticas producidas y guardadas: aproximadamente **300–500 párrafos** distribuidos entre esas décadas. Quedan como referencia en los logs y scripts (`src/llm_generate_aug.py`).

### Resultado del experimento
Los experimentos `augexp_llm_5pc_beto_small_*` en `oof/` y `submissions/` corresponden a entrenamientos de BETO añadiendo ~5% de muestras sintéticas al fold respectivo. No se observó mejora consistente sobre el baseline equivalente sin datos sintéticos. Posibles causas:

- Cantidad insuficiente (5% de los datos puede ser muy poco para mover una clase de 39).
- Calidad mixta: el LLM tiende a "modernizar" sutilmente el español incluso con el few-shot.
- No se aplicó un filtro de calidad estricto (la idea de filtrar las muestras generadas usando el propio modelo está implementada en `src/eval_llm_decade.py` pero no se integró al pipeline de aug).

Por estas razones **la submission final NO incluye datos sintéticos generados por LLM**. El experimento queda documentado como ejercicio.

---

## 2. IA como asistente de programación

Durante el desarrollo del proyecto se usó un asistente de IA basado en `claude` para:

- Discutir la arquitectura general del pipeline y prioridades de experimentos (las decisiones quedaron consolidadas en `PLAN.md`).
- Generar boilerplate de scripts (parsing de argumentos, Trainer de HuggingFace, plantillas de inferencia chunked).
- Debugging de errores de tokenización y de configuración de `Trainer`/`TrainingArguments` para versiones específicas de `transformers`.
- Revisión de la lógica de `chunked_predict_proba` y `SoftLabelTrainer` en `src/train_hmbert.py`.

**Decisiones de diseño, elección de modelos, configuración de hiperparámetros, criterios de selección de submission y la interpretación de los resultados son del autor.** Todo el código fue revisado, probado y, cuando fue necesario, modificado a mano antes de su uso.

---

## 3. Reproducibilidad

- Los prompts usados están en `configs/llm_decade_eval_prompt.md`.
- Los scripts que invocan al LLM están en `src/llm_generate_aug.py` y `src/eval_llm_decade.py`.
- Las muestras sintéticas que se llegaron a usar en experimentos están reflejadas en los nombres de los runs `augexp_llm_*` bajo `oof/` y `submissions/`.
