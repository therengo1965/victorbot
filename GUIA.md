# 📘 Guía Técnica de Implementación: VictorBot

Esta guía detalla los pasos técnicos y los módulos que faltan para que VictorBot esté completamente funcional. Actualmente nos encontramos al inicio de la **Fase 2**.

---

## 📋 Resumen de Módulos Faltantes

Para ver al bot funcionando, necesitamos implementar los siguientes 5 grandes bloques:

1.  **Cerebro (Módulo LLM):** La conexión con la IA.
2.  **Memoria (Módulo de Contexto):** Capacidad de recordar la charla.
3.  **Conocimiento (Módulo RAG):** Acceso a tus documentos.
4.  **Cara (Interfaz de Usuario):** Donde escribirás y leerás.
5.  **Refinamiento y Pruebas:** Ajustes finales para que no invente cosas (alucinaciones).

---

## 🛠️ Detalle Paso a Paso

### 1. Conexión del Cerebro (Fase 2)
Este es el primer paso crítico. Sin esto, el bot no puede responder nada.
- **Acción:** Crear `src/brain.py`.
- **Tarea:** Configurar una API Key (Gemini o OpenAI) y escribir la función que envía el texto del usuario y devuelve la respuesta de la IA.
- **Resultado:** Podrás escribirle algo por consola y la IA te responderá.

### 2. Memoria de Corto Plazo (Fase 3)
Por defecto, la IA olvida cada mensaje anterior. Necesitamos que "recuerde".
- **Acción:** Crear un gestor de historial de chat.
- **Tarea:** Almacenar los últimos 5-10 mensajes en una lista y enviarlos de nuevo a la IA en cada turno.
- **Resultado:** El bot sabrá de qué están hablando sin que se lo repitas.

### 3. El Sistema de Documentos - RAG (Fase 4)
Aquí es donde VictorBot se vuelve experto en tus temas.
- **Acción:** Instalar una base de datos vectorial (ChromaDB).
- **Tarea:** Crear un script que lea tus PDFs/TXTs, los convierta en números (embeddings) y los guarde.
- **Resultado:** Cuando preguntes algo específico, el bot buscará en tus documentos antes de responder.

### 4. La Interfaz de Usuario - UI (Fase 5)
Nadie quiere usar una consola negra para chatear.
- **Acción:** Usar Streamlit.
- **Tarea:** Crear una página web simple con una caja de texto y burbujas de chat.
- **Resultado:** Un link que abres en tu navegador para hablar con VictorBot.

### 5. Pruebas y Despliegue (Fase 6)
- **Acción:** "Stress test".
- **Tarea:** Probar que el bot no se confunda con preguntas raras y subirlo a la nube (Hugging Face o Streamlit Cloud).

---

## 🚀 Próximo Paso Inmediato
Para avanzar ahora mismo, necesitamos:
1. Crear el archivo `requirements.txt` con: `langchain`, `google-generativeai`, `python-dotenv`.
2. Crear un archivo `.env` para tu API Key.

---
[🏠 Volver al Inicio](README.md) | [📅 Ver Hoja de Ruta](ROADMAP.md)
