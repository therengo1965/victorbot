# Hoja de Ruta para VictorBot (Roadmap) 🧭

Este documento detalla los pasos y módulos necesarios para llevar a VictorBot desde su concepción hasta un estado funcional y operativo.

## 📋 Resumen de Módulos Pendientes

Para que VictorBot esté completamente operativo, faltan los siguientes **5 módulos clave**:

1.  **🧠 Núcleo de IA (Fase 2):** Integración con el LLM (Gemini/OpenAI).
2.  **💾 Memoria Contextual (Fase 3):** Capacidad para recordar la conversación.
3.  **🔍 Recuperación RAG (Fase 4):** Acceso a documentos y base de conocimientos.
4.  **🎨 Interfaz de Usuario (Fase 5):** Chat web amigable (Streamlit).
5.  **⚙️ Operaciones y Despliegue (Fase 6):** Pruebas finales y puesta en producción.

---

## Fase 1: Configuración del Entorno y Estructura Base
- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Pasos:**
    - Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
    - Configurar archivos de gestión de dependencias (`requirements.txt` o `pyproject.toml`).
    - Configurar variables de entorno (.env) para claves de API de forma segura.

## Fase 2: Integración del Núcleo de IA (LLM)
- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Pasos:**
    - Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
    - Crear un módulo de procesamiento de mensajes que envíe prompts y reciba respuestas básicas.
    - Definir el "System Prompt" inicial para establecer la personalidad y el propósito de VictorBot.

## Fase 3: Gestión de Memoria y Contexto
- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente en la conversación.
- **Pasos:**
    - Implementar un sistema de historial de chat (Chat History).
    - Gestionar el límite de tokens para asegurar que el contexto no exceda la capacidad del modelo.
    - Añadir persistencia básica para sesiones de usuario.

## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
- **Objetivo:** Darle al bot acceso a información específica y autoritativa (documentos técnicos, manuales).
- **Pasos:**
    - Configurar una base de datos vectorial (como ChromaDB, Pinecone o FAISS).
    - Implementar el proceso de ingesta de documentos (PDF, texto, etc.) y su conversión a embeddings.
    - Conectar la búsqueda semántica con el LLM para que las respuestas se basen en datos reales.

## Fase 5: Interfaz de Usuario (UI)
- **Objetivo:** Crear una forma amigable para que los usuarios interactúen con el bot.
- **Pasos:**
    - Desarrollar una interfaz web sencilla (usando Streamlit o un framework similar).
    - Implementar componentes de chat (entrada de texto, burbujas de diálogo).
    - Visualización de fuentes/referencias utilizadas por el RAG.

## Fase 6: Pruebas, Refinamiento y Despliegue
- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Pasos:**
    - Realizar pruebas de "Prompt Engineering" para evitar alucinaciones.
    - Pruebas de integración para verificar que todos los módulos funcionan juntos.
    - Configurar el despliegue automático (CI/CD) y el alojamiento en la nube.

---
[🏠 Volver al Inicio](README.md) | [📘 Guía Técnica](GUIA.md)
