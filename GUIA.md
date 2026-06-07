# Guía de Desarrollo de VictorBot 📖

Esta guía detalla los pasos técnicos y módulos necesarios para completar la construcción de VictorBot y llevarlo a un estado operativo.

## 🔗 Índice
1. [Módulo de IA (LLM)](#1-módulo-de-ia-llm)
2. [Gestión de Memoria](#2-gestión-de-memoria)
3. [Implementación de RAG](#3-implementación-de-rag)
4. [Interfaz de Usuario (UI)](#4-interfaz-de-usuario-ui)
5. [Pruebas y Verificación](#5-pruebas-y-verificación)

---

## 1. Módulo de IA (LLM)
El "cerebro" del bot. Necesitamos establecer la conexión con un proveedor de servicios de IA.

- **Tareas:**
    - Crear un cliente en `src/llm_client.py` (o `.ts`).
    - Configurar el `System Prompt` que define la personalidad de VictorBot.
    - Manejar las llamadas asíncronas para evitar bloqueos en la interfaz.

## 2. Gestión de Memoria
Para que VictorBot no "olvide" el contexto de la conversación actual.

- **Tareas:**
    - Implementar una estructura de datos para el historial de mensajes.
    - Desarrollar un mecanismo de "ventana deslizante" o resumen de tokens para no exceder los límites del modelo.
    - (Opcional) Persistencia en base de datos para recordar usuarios entre sesiones.

## 3. Implementación de RAG (Retrieval-Augmented Generation)
Permite al bot consultar documentos específicos (PDFs, manuales) para dar respuestas precisas.

- **Tareas:**
    - Configurar una base de datos vectorial (ej. ChromaDB).
    - Implementar el "Ingestor": un script que lea archivos de `docs/`, los fragmente y genere embeddings.
    - Modificar el flujo de mensajes para que el LLM reciba el contexto recuperado antes de responder.

## 4. Interfaz de Usuario (UI)
La cara visible de VictorBot.

- **Tareas:**
    - Usar un framework ligero (Streamlit es ideal para prototipos rápidos).
    - Crear el componente de chat con entrada de texto y visualización de historial.
    - Añadir indicadores de carga mientras el bot procesa la respuesta.

## 5. Pruebas y Verificación
Antes de considerar que el bot "funciona", debemos asegurar su estabilidad.

- **Ejecutar:**
    ```bash
    pnpm test
    pnpm lint
    ```
- **Verificación Manual:** Probar diferentes prompts para asegurar que la personalidad se mantiene y que el RAG recupera la información correcta.

---
[⬅️ Volver al README](README.md) | [🗺️ Ver Hoja de Ruta](ROADMAP.md)
