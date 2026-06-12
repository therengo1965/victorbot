[🏠 Inicio](README.md) | [📘 Guía de Desarrollo](GUIA.md)

# Hoja de Ruta para VictorBot (Roadmap)

Este documento detalla los pasos y módulos necesarios para llevar a VictorBot desde su concepción hasta un estado funcional y operativo.

## 📋 Índice de Fases
1. [Fase 1: Configuración del Entorno](#fase-1-configuración-del-entorno-y-estructura-base) - 🚧 50%
2. [Fase 2: Integración del Núcleo de IA (LLM)](#fase-2-integración-del-núcleo-de-ia-llm) - ⏳ Pendiente
3. [Fase 3: Gestión de Memoria y Contexto](#fase-3-gestión-de-memoria-y-contexto) - ⏳ Pendiente
4. [Fase 4: Implementación de RAG](#fase-4-implementación-de-rag-generación-aumentada-por-recuperación) - ⏳ Pendiente
5. [Fase 5: Interfaz de Usuario (UI)](#fase-5-interfaz-de-usuario-ui) - ⏳ Pendiente
6. [Fase 6: Pruebas, Refinamiento y Despliegue](#fase-6-pruebas-refinamiento-y-despliegue) - ⏳ Pendiente

---

## Fase 1: Configuración del Entorno y Estructura Base
- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Estado:** 🚧 En Progreso (50%)
- [x] Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
- [x] Configurar diarios del agente (`.Jules/`).
- [ ] Configurar archivos de gestión de dependencias (`requirements.txt` o `pyproject.toml`).
- [ ] Configurar variables de entorno (.env) para claves de API de forma segura.

[⬆️ Volver al índice](#-índice-de-fases)

## Fase 2: Integración del Núcleo de IA (LLM)
- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Estado:** ⏳ Pendiente
- [ ] Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
- [ ] Crear un módulo de procesamiento de mensajes que envíe prompts y reciba respuestas básicas.
- [ ] Definir el "System Prompt" inicial para establecer la personalidad y el propósito de VictorBot.

[⬆️ Volver al índice](#-índice-de-fases)

## Fase 3: Gestión de Memoria y Contexto
- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente en la conversación.
- **Estado:** ⏳ Pendiente
- [ ] Implementar un sistema de historial de chat (Chat History).
- [ ] Gestionar el límite de tokens para asegurar que el contexto no exceda la capacidad del modelo.
- [ ] Añadir persistencia básica para sesiones de usuario.

[⬆️ Volver al índice](#-índice-de-fases)

## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
- **Objetivo:** Darle al bot acceso a información específica y autoritativa (documentos técnicos, manuales).
- **Estado:** ⏳ Pendiente
- [ ] Configurar una base de datos vectorial (como ChromaDB, Pinecone o FAISS).
- [ ] Implementar el proceso de ingesta de documentos (PDF, texto, etc.) y su conversión a embeddings.
- [ ] Conectar la búsqueda semántica con el LLM para que las respuestas se basen en datos reales.

[⬆️ Volver al índice](#-índice-de-fases)

## Fase 5: Interfaz de Usuario (UI)
- **Objetivo:** Crear una forma amigable para que los usuarios interactúen con el bot.
- **Estado:** ⏳ Pendiente
- [ ] Desarrollar una interfaz web sencilla (usando Streamlit o un framework similar).
- [ ] Implementar componentes de chat (entrada de texto, burbujas de diálogo).
- [ ] Visualización de fuentes/referencias utilizadas por el RAG.

[⬆️ Volver al índice](#-índice-de-fases)

## Fase 6: Pruebas, Refinamiento y Despliegue
- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Estado:** ⏳ Pendiente
- [ ] Realizar pruebas de "Prompt Engineering" para evitar alucinaciones.
- [ ] Pruebas de integración para verificar que todos los módulos funcionan juntos.
- [ ] Configurar el despliegue automático (CI/CD) y el alojamiento en la nube.

[⬆️ Volver al índice](#-índice-de-fases)

---

## 🚀 Resumen de Módulos Pendientes
Para que VictorBot sea funcional y puedas verlo en acción, aún faltan por completar los siguientes 5 grandes módulos:

1. **Integración LLM (Fase 2):** Establecer la conexión con el modelo de lenguaje para procesar y responder mensajes.
2. **Sistema de Memoria (Fase 3):** Implementar el historial de chat para que el bot tenga contexto de la conversación.
3. **Motor RAG (Fase 4):** Configurar la base de datos vectorial para que el bot pueda consultar documentos específicos.
4. **Interfaz de Usuario (Fase 5):** Desarrollar la aplicación web (Streamlit) para interactuar visualmente con el bot.
5. **Ajuste y Despliegue (Fase 6):** Pruebas de integración, corrección de errores y subida a la nube.

---
[Regresar al README](README.md)
