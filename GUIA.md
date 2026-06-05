# Guía de Desarrollo para VictorBot 🛠️

Esta guía proporciona una visión técnica de los módulos necesarios para que VictorBot esté operativo.

## 🧱 Módulos Faltantes y Pasos Técnicos

### 1. Módulo LLM (El Cerebro)
- **Estado:** Pendiente.
- **Acción:** Configurar un cliente de API (ej. `google-generativeai` o `openai`).
- **Archivo sugerido:** `src/llm/client.py`.
- **Tarea:** Implementar una función `get_response(prompt: str) -> str` que gestione la llamada al modelo.

### 2. Módulo de Memoria (El Contexto)
- **Estado:** Pendiente.
- **Acción:** Implementar una clase que almacene una lista de mensajes (historial).
- **Archivo sugerido:** `src/memory/chat_history.py`.
- **Tarea:** Asegurar que los mensajes se pasen al LLM en cada interacción para mantener el hilo de la conversación.

### 3. Módulo RAG (El Conocimiento Específico)
- **Estado:** Pendiente.
- **Acción:** Configurar una base de datos vectorial local.
- **Archivo sugerido:** `src/rag/vector_store.py`.
- **Tarea:** Implementar la lógica para leer archivos locales, convertirlos en fragmentos (chunks), generar embeddings y buscar la información relevante antes de consultar al LLM.

### 4. Interfaz de Usuario (El Rostro)
- **Estado:** Pendiente.
- **Acción:** Crear un script de frontend ligero.
- **Archivo sugerido:** `src/ui/app.py`.
- **Tarea:** Usar Streamlit para crear un chat interactivo donde el usuario pueda escribir y ver las respuestas en tiempo real.

## 🛠️ Cómo empezar
1. Asegúrate de tener instalado Python 3.9+.
2. Instala las dependencias necesarias (ver `requirements.txt` cuando esté disponible).
3. Configura tu `.env` con las API Keys requeridas.

---
[Volver al Inicio](README.md)
