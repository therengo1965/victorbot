[🏠 Inicio](README.md) | **📅 Hoja de Ruta** | [📘 Guía](GUIA.md)

# Hoja de Ruta para VictorBot (Roadmap) 📅

## Resumen Ejecutivo
VictorBot se encuentra actualmente en su fase inicial de desarrollo. Para alcanzar una funcionalidad mínima operativa (MVP), te faltan completar **5 pasos críticos** que detallamos en nuestro [Camino al MVP](#camino-al-mvp).

**Progreso Total Estimado: 17%**

<svg viewBox="0 0 200 20" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Progreso: 17%"><title>Progreso: 17%</title><rect width="200" height="20" fill="#eee" rx="4"/><rect width="34" height="20" fill="#4caf50" rx="4"/><text x="100" y="15" fill="#333" font-size="12" font-family="sans-serif" text-anchor="middle">17%</text></svg>

*Nota: Fase 1 al 100%. El progreso total (17%) se calcula de forma ponderada sobre las 6 fases del proyecto.*

---

<h2 id="indice">📋 Índice de Fases</h2>

[Fase 1](#fase-1) | [Fase 2](#fase-2) | [Fase 3](#fase-3) | [Fase 4](#fase-4) | [Fase 5](#fase-5) | [Fase 6](#fase-6) | [🚀 Camino al MVP](#camino-al-mvp) | [📦 Módulos Pendientes](#resumen-modulos)

---

<h2 id="fase-1">Fase 1: Configuración del Entorno y Estructura Base</h2>

- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Estado:** ✅ Completado (100%)
- [x] Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
- [x] Configurar diarios del agente (`.Jules/`).
- [x] Configurar archivos de gestión de dependencias (`requirements.txt`).
- [x] Configurar estructura para variables de entorno (`.env.example`).

[⬆️ Volver al índice](#indice)

<h2 id="fase-2">Fase 2: Integración del Núcleo de IA (LLM)</h2>

- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Estado:** ⏳ Pendiente
- [ ] Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
- [ ] Crear un módulo de procesamiento de mensajes que envíe prompts y reciba respuestas básicas.
- [ ] Definir el "System Prompt" inicial para establecer la personalidad y el propósito de VictorBot.

[⬆️ Volver al índice](#indice)

<h2 id="fase-3">Fase 3: Gestión de Memoria y Contexto</h2>

- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente en la conversación.
- **Estado:** ⏳ Pendiente
- [ ] Implementar un sistema de historial de chat (Chat History).
- [ ] Gestionar el límite de tokens para asegurar que el contexto no exceda la capacidad del modelo.
- [ ] Añadir persistencia básica para sesiones de usuario.

[⬆️ Volver al índice](#indice)

<h2 id="fase-4">Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)</h2>

- **Objetivo:** Darle al bot acceso a información específica y autoritativa (documentos técnicos, manuales).
- **Estado:** ⏳ Pendiente
- [ ] Configurar una base de datos vectorial (como ChromaDB, Pinecone o FAISS).
- [ ] Implementar el proceso de ingesta de documentos (PDF, texto, etc.) y su conversión a embeddings.
- [ ] Conectar la búsqueda semántica con el LLM para que las respuestas se basen en datos reales.

[⬆️ Volver al índice](#indice)

<h2 id="fase-5">Fase 5: Interfaz de Usuario (UI)</h2>

- **Objetivo:** Crear una forma amigable para que los usuarios interactúen con el bot.
- **Estado:** ⏳ Pendiente
- [ ] Desarrollar una interfaz web sencilla (usando Streamlit o un framework similar).
- [ ] Implementar componentes de chat (entrada de texto, burbujas de diálogo).
- [ ] Visualización de fuentes/referencias utilizadas por el RAG.

[⬆️ Volver al índice](#indice)

<h2 id="fase-6">Fase 6: Pruebas, Refinamiento y Despliegue</h2>

- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Estado:** ⏳ Pendiente
- [ ] Realizar pruebas de "Prompt Engineering" para evitar alucinaciones.
- [ ] Pruebas de integración para verificar que todos los módulos funcionan juntos.
- [ ] Configurar el despliegue automático (CI/CD) y el alojamiento en la nube.

[⬆️ Volver al índice](#indice)

---

<h2 id="camino-al-mvp">🚀 Camino al MVP (Pasos Faltantes)</h2>

Para ver a VictorBot funcionando de la manera más rápida y eficiente posible, se ha definido una ruta crítica de **5 pasos funcionales de alta prioridad**:

1. **Integración de IA (Fase 2):** Establecer la conexión con el modelo (Gemini o OpenAI) y configurar el módulo del cerebro (`src/brain.py`).
2. **Configuración del System Prompt (Fase 2):** Definir el rol y las reglas del bot para asegurar un comportamiento experto y enfocado.
3. **Memoria de Sesión (Fase 3):** Implementar la retención del historial de chat para permitir una conversación natural y fluida.
4. **Interfaz de Usuario con Streamlit (Fase 5):** Crear el frontend web interactivo para que el usuario pueda escribir y leer las respuestas visualmente.
5. **Implementación de RAG (Fase 4):** Conectar la base de datos vectorial para dotar al bot de conocimiento especializado, cerrando el ciclo del MVP funcional.

[⬆️ Volver al índice](#indice)

---

<h2 id="resumen-modulos">📦 Resumen de Módulos Pendientes</h2>

Para completar el desarrollo de VictorBot, actualmente quedan pendientes **5 módulos principales**:

| Módulo | Fase | Estado | Descripción |
| :--- | :---: | :---: | :--- |
| **Núcleo de IA (IA Nucleus)** | Fase 2 | 🔴 Pendiente | Cliente del LLM, procesador de mensajes y definición del prompt de sistema. |
| **Memoria Contextual (Contextual Memory)** | Fase 3 | 🔴 Pendiente | Historial de chat en memoria con gestión de tokens y persistencia de sesión. |
| **Recuperación RAG (RAG Retrieval)** | Fase 4 | 🔴 Pendiente | Base de datos vectorial, embeddings, chunking e integración semántica. |
| **Interfaz de Usuario (User Interface)** | Fase 5 | 🔴 Pendiente | Frontend en Streamlit con componentes interactivos de chat y fuentes RAG. |
| **Pruebas y Despliegue (Testing & Deploy)** | Fase 6 | 🔴 Pendiente | Pruebas de integración, prevención de alucinaciones y pipeline CI/CD. |

[⬆️ Volver al índice](#indice)
