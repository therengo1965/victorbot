# Hoja de Ruta para VictorBot (Roadmap)

Este documento detalla los pasos y módulos necesarios para llevar a VictorBot desde su concepción hasta un estado funcional y operativo.

## 📊 Resumen Ejecutivo
- **Estado Actual:** Fase 1 (Configuración)
- **Progreso Estimado:** 10%
- **Carga de Trabajo Restante:** 5 módulos principales
- **Barra de Progreso:**
  <svg width="200" height="20" role="img" aria-label="Progreso: 10%"><rect width="200" height="20" fill="#eee" rx="4"/><rect width="20" height="20" fill="#4caf50" rx="4"/><text x="100" y="15" fill="#333" font-size="12" font-family="sans-serif" text-anchor="middle">10%</text></svg>

---

<a id="indice-de-fases"></a>
## 📋 Índice de Fases
1. [Fase 1: Configuración del Entorno](#fase-1)
2. [Fase 2: Integración del Núcleo de IA (LLM)](#fase-2)
3. [Fase 3: Gestión de Memoria y Contexto](#fase-3)
4. [Fase 4: Implementación de RAG](#fase-4)
5. [Fase 5: Interfaz de Usuario (UI)](#fase-5)
6. [Fase 6: Pruebas, Refinamiento y Despliegue](#fase-6)

---

<a id="fase-1"></a>
## Fase 1: Configuración del Entorno y Estructura Base
- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Pasos:**
    - [x] Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
    - [ ] Configurar archivos de gestión de dependencias (`requirements.txt` o `pyproject.toml`).
    - [ ] Configurar variables de entorno (.env) para claves de API de forma segura.

[⬆️ Volver al índice](#indice-de-fases)

---

<a id="fase-2"></a>
## Fase 2: Integración del Núcleo de IA (LLM)
- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Pasos:**
    - [ ] Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
    - [ ] Crear un módulo de procesamiento de mensajes que envíe prompts y reciba respuestas básicas.
    - [ ] Definir el "System Prompt" inicial para establecer la personalidad y el propósito de VictorBot.

[⬆️ Volver al índice](#indice-de-fases)

---

<a id="fase-3"></a>
## Fase 3: Gestión de Memoria y Contexto
- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente en la conversación.
- **Pasos:**
    - [ ] Implementar un sistema de historial de chat (Chat History).
    - [ ] Gestionar el límite de tokens para asegurar que el contexto no exceda la capacidad del modelo.
    - [ ] Añadir persistencia básica para sesiones de usuario.

[⬆️ Volver al índice](#indice-de-fases)

---

<a id="fase-4"></a>
## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
- **Objetivo:** Darle al bot acceso a información específica y autoritativa (documentos técnicos, manuales).
- **Pasos:**
    - [ ] Configurar una base de datos vectorial (como ChromaDB, Pinecone o FAISS).
    - [ ] Implementar el proceso de ingesta de documentos (PDF, texto, etc.) y su conversión a embeddings.
    - [ ] Conectar la búsqueda semántica con el LLM para que las respuestas se basen en datos reales.

[⬆️ Volver al índice](#indice-de-fases)

---

<a id="fase-5"></a>
## Fase 5: Interfaz de Usuario (UI)
- **Objetivo:** Crear una forma amigable para que los usuarios interactúen con el bot.
- **Pasos:**
    - [ ] Desarrollar una interfaz web sencilla (usando Streamlit o un framework similar).
    - [ ] Implementar componentes de chat (entrada de texto, burbujas de diálogo).
    - [ ] Visualización de fuentes/referencias utilizadas por el RAG.

[⬆️ Volver al índice](#indice-de-fases)

---

<a id="fase-6"></a>
## Fase 6: Pruebas, Refinamiento y Despliegue
- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Pasos:**
    - [ ] Realizar pruebas de "Prompt Engineering" para evitar alucinaciones.
    - [ ] Pruebas de integración para verificar que todos los módulos funcionan juntos.
    - [ ] Configurar el despliegue automático (CI/CD) y el alojamiento en la nube.

[⬆️ Volver al índice](#indice-de-fases)
