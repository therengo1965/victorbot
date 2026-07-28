[🏠 Inicio](README.md) | **Hoja de Ruta** | [📘 Guía](GUIA.md)

# Hoja de Ruta para VictorBot (Roadmap) 📅

## Resumen Ejecutivo
VictorBot se encuentra actualmente en su fase inicial de desarrollo. Para alcanzar una funcionalidad mínima operativa (MVP), te faltan completar **5 pasos críticos** que detallamos en nuestro [Camino al MVP](#camino-al-mvp).

**Progreso Total Estimado: 17%**

<svg width="200" height="20" viewBox="0 0 200 20" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Progreso: 17%"><title>Progreso: 17%</title><rect width="200" height="20" fill="#eee" rx="4"/><rect width="34" height="20" fill="#4caf50" rx="4"/><text x="100" y="15" fill="#333" font-size="12" font-family="sans-serif" text-anchor="middle">17%</text></svg>

*Nota: Fase 1 al 100%. El progreso total (17%) se calcula de forma ponderada sobre las 6 fases del proyecto.*

---

<a id="camino-al-mvp"></a>
## 🚀 Camino al MVP (Pasos Faltantes)
Para ver a VictorBot funcionando, debemos completar estos hitos prioritarios:

1. **Integración del Núcleo de IA (Fase 2):** Conectar el bot con Gemini u otro LLM.
2. **Configuración del System Prompt (Fase 2):** Definir su personalidad y reglas de comportamiento.
3. **Gestión de Memoria de Sesión (Fase 3):** Implementar el historial para que no "olvide" la charla.
4. **Interfaz Streamlit (Fase 5):** Crear el chat web para interactuar visualmente.
5. **Implementación de RAG (Fase 4):** Cargar documentos para que responda con base en datos reales.

---

<a id="indice-fases"></a>
## 📋 Índice de Fases
1. [Fase 1: Configuración del Entorno](#fase-1) - ✅ 100%
2. [Fase 2: Integración del LLM](#fase-2) - ⏳ Pendiente
3. [Fase 3: Gestión de Memoria](#fase-3) - ⏳ Pendiente
4. [Fase 4: Implementación de RAG](#fase-4) - ⏳ Pendiente
5. [Fase 5: Interfaz de Usuario (UI)](#fase-5) - ⏳ Pendiente
6. [Fase 6: Pruebas y Despliegue](#fase-6) - ⏳ Pendiente

---

<a id="fase-1"></a>
## Fase 1: Configuración del Entorno y Estructura Base
- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Estado:** ✅ Completado (100%)
- [x] Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
- [x] Configurar diarios del agente (`.Jules/`).
- [x] Configurar archivos de gestión de dependencias (`requirements.txt`).
- [x] Configurar estructura para variables de entorno (`.env.example`).

[⬆️ Volver al índice](#indice-fases)

<a id="fase-2"></a>
## Fase 2: Integración del Núcleo de IA (LLM)
- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Estado:** ⏳ Pendiente
- [ ] Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
- [ ] Crear un módulo de procesamiento de mensajes que envíe prompts y reciba respuestas básicas.
- [ ] Definir el "System Prompt" inicial para establecer la personalidad y el propósito de VictorBot.

[⬆️ Volver al índice](#indice-fases)

<a id="fase-3"></a>
## Fase 3: Gestión de Memoria y Contexto
- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente en la conversación.
- **Estado:** ⏳ Pendiente
- [ ] Implementar un sistema de historial de chat (Chat History).
- [ ] Gestionar el límite de tokens para asegurar que el contexto no exceda la capacidad del modelo.
- [ ] Añadir persistencia básica para sesiones de usuario.

[⬆️ Volver al índice](#indice-fases)

<a id="fase-4"></a>
## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
- **Objetivo:** Darle al bot acceso a información específica y autoritativa (documentos técnicos, manuales).
- **Estado:** ⏳ Pendiente
- [ ] Configurar una base de datos vectorial (como ChromaDB, Pinecone o FAISS).
- [ ] Implementar el proceso de ingesta de documentos (PDF, texto, etc.) y su conversión a embeddings.
- [ ] Conectar la búsqueda semántica con el LLM para que las respuestas se basen en datos reales.

[⬆️ Volver al índice](#indice-fases)

<a id="fase-5"></a>
## Fase 5: Interfaz de Usuario (UI)
- **Objetivo:** Crear una forma amigable para que los usuarios interactúen con el bot.
- **Estado:** ⏳ Pendiente
- [ ] Desarrollar una interfaz web sencilla (usando Streamlit o un framework similar).
- [ ] Implementar componentes de chat (entrada de texto, burbujas de diálogo).
- [ ] Visualización de fuentes/referencias utilizadas por el RAG.

[⬆️ Volver al índice](#indice-fases)

<a id="fase-6"></a>
## Fase 6: Pruebas, Refinamiento y Despliegue
- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Estado:** ⏳ Pendiente
- [ ] Realizar pruebas de "Prompt Engineering" para evitar alucinaciones.
- [ ] Pruebas de integración para verificar que todos los módulos funcionan juntos.
- [ ] Configurar el despliegue automático (CI/CD) y el alojamiento en la nube.

[⬆️ Volver al índice](#indice-fases)
