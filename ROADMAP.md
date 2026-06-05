# 🗺️ Hoja de Ruta para VictorBot (Roadmap)

Este documento detalla los pasos y módulos necesarios para llevar a VictorBot desde su concepción hasta un estado funcional y operativo.

## 📋 Tabla de Contenidos
- [Fase 1: Configuración Base](#fase-1-configuración-del-entorno-y-estructura-base)
- [Fase 2: Integración LLM](#fase-2-integración-del-núcleo-de-ia-llm)
- [Fase 3: Gestión de Memoria](#fase-3-gestión-de-memoria-y-contexto)
- [Fase 4: Implementación de RAG](#fase-4-implementación-de-rag-generación-aumentada-por-recuperación)
- [Fase 5: Interfaz de Usuario](#fase-5-interfaz-de-usuario-ui)
- [Fase 6: Despliegue](#fase-6-pruebas-refinamiento-y-despliegue)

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
[⬅️ Volver al Inicio](./README.md)
