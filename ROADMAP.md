🏠 [Inicio](README.md) | 📅 **Hoja de Ruta** | 📔 [Guía Técnica](GUIA.md)

---

# Hoja de Ruta para VictorBot (Roadmap)

Este documento detalla los pasos y módulos necesarios para llevar a VictorBot desde su concepción hasta un estado funcional y operativo.

## 📋 Índice de Fases

- [Fase 1: Configuración del Entorno y Estructura Base](#fase-1)
- [Fase 2: Integración del Núcleo de IA (LLM)](#fase-2)
- [Fase 3: Gestión de Memoria y Contexto](#fase-3)
- [Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)](#fase-4)
- [Fase 5: Interfaz de Usuario (UI)](#fase-5)
- [Fase 6: Pruebas, Refinamiento y Despliegue](#fase-6)

---

<a id="fase-1"></a>
## Fase 1: Configuración del Entorno y Estructura Base
- **Estado:** 🟢 En progreso (80%)
- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Pasos:**
    - [x] Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
    - [x] Configurar archivos de gestión de dependencias (`requirements.txt` y `package.json`).
    - [ ] Configurar variables de entorno (.env) para claves de API de forma segura.

[⬆️ Volver al índice](#índice-de-fases)

---

<a id="fase-2"></a>
## Fase 2: Integración del Núcleo de IA (LLM)
- **Estado:** ⚪ Pendiente
- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Pasos:**
    - [ ] Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
    - [ ] Crear un módulo de procesamiento de mensajes que envíe prompts y reciba respuestas básicas.
    - [ ] Definir el "System Prompt" inicial para establecer la personalidad y el propósito de VictorBot.

[⬆️ Volver al índice](#índice-de-fases)

---

<a id="fase-3"></a>
## Fase 3: Gestión de Memoria y Contexto
- **Estado:** ⚪ Pendiente
- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente en la conversación.
- **Pasos:**
    - [ ] Implementar un sistema de historial de chat (Chat History).
    - [ ] Gestionar el límite de tokens para asegurar que el contexto no exceda la capacidad del modelo.
    - [ ] Añadir persistencia básica para sesiones de usuario.

[⬆️ Volver al índice](#índice-de-fases)

---

<a id="fase-4"></a>
## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
- **Estado:** ⚪ Pendiente
- **Objetivo:** Darle al bot acceso a información específica y autoritativa (documentos técnicos, manuales).
- **Pasos:**
    - [ ] Configurar una base de datos vectorial (como ChromaDB, Pinecone o FAISS).
    - [ ] Implementar el proceso de ingesta de documentos (PDF, texto, etc.) y su conversión a embeddings.
    - [ ] Conectar la búsqueda semántica con el LLM para que las respuestas se basen en datos reales.

[⬆️ Volver al índice](#índice-de-fases)

---

<a id="fase-5"></a>
## Fase 5: Interfaz de Usuario (UI)
- **Estado:** ⚪ Pendiente
- **Objetivo:** Crear una forma amigable para que los usuarios interactúen con el bot.
- **Pasos:**
    - [ ] Desarrollar una interfaz web sencilla (usando Streamlit o un framework similar).
    - [ ] Implementar componentes de chat (entrada de texto, burbujas de diálogo).
    - [ ] Visualización de fuentes/referencias utilizadas por el RAG.

[⬆️ Volver al índice](#índice-de-fases)

---

<a id="fase-6"></a>
## Fase 6: Pruebas, Refinamiento y Despliegue
- **Estado:** ⚪ Pendiente
- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Pasos:**
    - [ ] Realizar pruebas de "Prompt Engineering" para evitar alucinaciones.
    - [ ] Pruebas de integración para verificar que todos los módulos funcionan juntos.
    - [ ] Configurar el despliegue automático (CI/CD) y el alojamiento en la nube.

[⬆️ Volver al índice](#índice-de-fases)
