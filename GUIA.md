🏠 [Inicio](README.md) | 📅 [Hoja de Ruta](ROADMAP.md) | 📔 **Guía Técnica**

---

# Guía Técnica de VictorBot 📘

Esta guía proporciona detalles técnicos para la implementación de los módulos de VictorBot.

## 🧠 Módulo LLM (Fase 2)
<a id="llm"></a>
El "cerebro" del bot. Se recomienda usar LangChain o el SDK directo de Google Generative AI (Gemini).

- **Archivo:** `src/brain.py`
- **Configuración:** Requiere `API_KEY`.
- **System Prompt:** Definir la identidad de VictorBot como un experto técnico.

## 💾 Módulo de Memoria (Fase 3)
<a id="memoria"></a>
Gestión del historial de conversaciones.

- **Estrategia:** `ChatMessageHistory` para sesiones cortas.
- **Persistencia:** SQLite o Redis para almacenamiento a largo plazo.

## 🔍 Módulo RAG (Fase 4)
<a id="rag"></a>
Recuperación de información externa.

- **Vector DB:** ChromaDB (local) o Pinecone (cloud).
- **Embeddings:** `text-embedding-004` (Google) o `text-embedding-3-small` (OpenAI).
- **Proceso:** Ingesta -> Chunking -> Embeddings -> Almacenamiento.

## 🎨 Módulo UI (Fase 5)
<a id="ui"></a>
Interfaz de interacción.

- **Framework:** Streamlit para prototipado rápido.
- **Componentes:** Chat input, message area, y visualizador de fuentes.

---

[🏠 Volver al Inicio](README.md) | [📅 Ver Hoja de Ruta](ROADMAP.md)
