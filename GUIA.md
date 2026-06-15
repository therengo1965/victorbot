[🏠 Inicio](README.md) | [📘 Guía de Desarrollo](GUIA.md)

# Guía de Implementación: VictorBot 📘

Esta guía detalla los pasos técnicos necesarios para implementar los módulos restantes de VictorBot y lograr un bot funcional.

<a id="contenido"></a>
## 📋 Contenido
1. <a href="#llm">Módulo LLM (El Cerebro)</a>
2. <a href="#memoria">Gestión de Memoria (El Recuerdo)</a>
3. <a href="#rag">RAG - Recuperación de Información (El Conocimiento)</a>
4. <a href="#ui">Interfaz de Usuario (La Cara)</a>

---

<a id="llm"></a>
## 1. Módulo LLM (El Cerebro)
**Estado:** Pendiente
- **Objetivo:** Establecer la comunicación con modelos de lenguaje.
- **Implementación:**
  - Crear `src/llm_client.py` para manejar peticiones a la API (Gemini/OpenAI).
  - Configurar el "System Prompt" en un archivo de configuración.

[⬆️ Volver al contenido](#contenido)

---

<a id="memoria"></a>
## 2. Gestión de Memoria (El Recuerdo)
**Estado:** Pendiente
- **Objetivo:** Mantener el contexto de la conversación.
- **Implementación:**
  - Utilizar `ChatMessageHistory` de LangChain o una estructura de datos personalizada.
  - Implementar poda de tokens para no exceder los límites del modelo.

[⬆️ Volver al contenido](#contenido)

---

<a id="rag"></a>
## 3. RAG - Recuperación de Información (El Conocimiento)
**Estado:** Pendiente
- **Objetivo:** Consultar documentos locales para responder preguntas específicas.
- **Implementación:**
  - Integrar una base de datos vectorial (ChromaDB o FAISS).
  - Crear un pipeline de ingesta en `src/ingestion.py`.

[⬆️ Volver al contenido](#contenido)

---

<a id="ui"></a>
## 4. Interfaz de Usuario (La Cara)
**Estado:** Pendiente
- **Objetivo:** Interacción amigable con el usuario final.
- **Implementación:**
  - Desarrollar la aplicación principal en `src/app.py` usando **Streamlit**.
  - Configurar los estados de sesión para el chat.

[⬆️ Volver al contenido](#contenido)
