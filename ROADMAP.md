[🏠 Inicio](README.md) | [📅 Hoja de Ruta](ROADMAP.md) | [📘 Guía](GUIA.md)

# Hoja de Ruta para VictorBot (Roadmap) 📅

## Resumen Ejecutivo
VictorBot se encuentra actualmente en su fase inicial de desarrollo. Para alcanzar una funcionalidad mínima operativa (MVP), se requiere completar los siguientes módulos clave:

1. **Módulo LLM:** El motor de razonamiento del bot.
2. **Módulo de Memoria:** Persistencia del contexto de la conversación.
3. **Módulo RAG:** Acceso a base de conocimientos externa.
4. **Módulo UI:** Interfaz de usuario para interacción.

**Progreso Total Estimado: 10%**

<svg width="200" height="24" viewBox="0 0 200 24" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Progreso del proyecto: 10%"><rect width="200" height="24" rx="4" fill="#e0e0e0"/><rect width="20" height="24" rx="4" fill="#4caf50"/><text x="100" y="17" font-family="sans-serif" font-size="12" font-weight="bold" text-anchor="middle" fill="#333">10% Completado</text></svg>

*Nota: Fase 1 al 60%. El progreso total (10%) se calcula de forma ponderada sobre las 6 fases del proyecto.*

---

<a id="índice-de-fases"></a>
## 📋 Índice de Fases
1. <a href="#fase-1">Fase 1: Configuración del Entorno</a> - 🚧 60%
2. <a href="#fase-2">Fase 2: Integración del LLM</a> - ⏳ Pendiente
3. <a href="#fase-3">Fase 3: Gestión de Memoria</a> - ⏳ Pendiente
4. <a href="#fase-4">Fase 4: Implementación de RAG</a> - ⏳ Pendiente
5. <a href="#fase-5">Fase 5: Interfaz de Usuario (UI)</a> - ⏳ Pendiente
6. <a href="#fase-6">Fase 6: Pruebas y Despliegue</a> - ⏳ Pendiente

---

<a id="fase-1"></a>
## Fase 1: Configuración del Entorno y Estructura Base
- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Estado:** 🚧 En Progreso (60%)
- [x] Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
- [x] Configurar diarios del agente (`.jules/`).
- [ ] Configurar archivos de gestión de dependencias (`requirements.txt` o `pyproject.toml`).
- [ ] Configurar variables de entorno (.env) para claves de API de forma segura.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-2"></a>
## Fase 2: Integración del Núcleo de IA (LLM)
- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Estado:** ⏳ Pendiente
- [ ] Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
- [ ] Crear un módulo de procesamiento de mensajes que envíe prompts y reciba respuestas básicas.
- [ ] Definir the "System Prompt" inicial para establecer la personalidad y el propósito de VictorBot.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-3"></a>
## Fase 3: Gestión de Memoria y Contexto
- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente en la conversación.
- **Estado:** ⏳ Pendiente
- [ ] Implementar un sistema de historial de chat (Chat History).
- [ ] Gestionar el límite de tokens para asegurar que el contexto no exceda la capacidad del modelo.
- [ ] Añadir persistencia básica para sesiones de usuario.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-4"></a>
## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
- **Objetivo:** Darle al bot acceso a información específica y autoritativa (documentos técnicos, manuales).
- **Estado:** ⏳ Pendiente
- [ ] Configurar una base de datos vectorial (como ChromaDB, Pinecone o FAISS).
- [ ] Implementar el proceso de ingesta de documentos (PDF, texto, etc.) y su conversión a embeddings.
- [ ] Conectar la búsqueda semántica con el LLM para que las respuestas se basen en datos reales.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-5"></a>
## Fase 5: Interfaz de Usuario (UI)
- **Objetivo:** Crear una forma amigable para que los usuarios interactúen con el bot.
- **Estado:** ⏳ Pendiente
- [ ] Desarrollar una interfaz web sencilla (usando Streamlit o un framework similar).
- [ ] Implementar componentes de chat (entrada de texto, burbujas de diálogo).
- [ ] Visualización de fuentes/referencias utilizadas por el RAG.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-6"></a>
## Fase 6: Pruebas, Refinamiento y Despliegue
- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Estado:** ⏳ Pendiente
- [ ] Realizar pruebas de "Prompt Engineering" para evitar alucinaciones.
- [ ] Pruebas de integración para verificar que todos los módulos funcionan juntos.
- [ ] Configurar el despliegue automático (CI/CD) y el alojamiento en la nube.

[⬆️ Volver al índice](#índice-de-fases)
