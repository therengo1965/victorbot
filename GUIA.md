[🏠 Inicio](README.md) | [📅 Hoja de Ruta](ROADMAP.md)

# Guía de Implementación: VictorBot

Esta guía detalla los pasos técnicos necesarios para implementar los módulos restantes de VictorBot.

## 📍 Contenido
1. [Módulo LLM (El Cerebro)](#llm)
2. [Gestión de Memoria (El Recuerdo)](#memoria)
3. [RAG - Recuperación de Información (El Conocimiento)](#rag)
4. [Interfaz de Usuario (La Cara)](#ui)
5. [Próximos Pasos Técnicos](#pasos)

---

<a name="llm"></a>
## 1. Módulo LLM (El Cerebro)
**Estado:** Pendiente
- **Tecnología Sugerida:** LangChain o cliente directo de OpenAI/Gemini.
- **Implementación:**
  - Crear `src/llm_client.py`.
  - Configurar el "System Prompt" en un archivo de configuración o constante.
  - Asegurar el manejo de errores (timeouts, límites de cuota).

<a name="memoria"></a>
## 2. Gestión de Memoria (El Recuerdo)
**Estado:** Pendiente
- **Tecnología Sugerida:** Redis o persistencia en archivo local para MVP.
- **Implementación:**
  - Implementar una ventana deslizante de tokens para no exceder el límite del modelo.
  - Almacenar los últimos N mensajes en un buffer circular.

<a name="rag"></a>
## 3. RAG - Recuperación de Información (El Conocimiento)
**Estado:** Pendiente
- **Tecnología Sugerida:** ChromaDB o FAISS.
- **Implementación:**
  - Crear un script de ingesta en `src/ingest.py`.
  - Convertir documentos técnicos en vectores (Embeddings).
  - Integrar la búsqueda semántica en el flujo de respuesta del bot.

<a name="ui"></a>
## 4. Interfaz de Usuario (La Cara)
**Estado:** Pendiente
- **Tecnología Sugerida:** Streamlit.
- **Implementación:**
  - Crear `src/app.py`.
  - Diseñar una interfaz limpia con entrada de texto y visualización de historial.
  - Mostrar las fuentes utilizadas por el RAG para mayor transparencia.

---

<a name="pasos"></a>
## Próximos Pasos Técnicos

1.  **Estructura de Carpetas:** Crear el directorio `src/` si aún no existe para organizar el código fuente.
2.  **Dependencias:** Configurar `package.json` para scripts de pnpm y `requirements.txt` para dependencias de Python (ej. `google-generativeai`, `python-dotenv`).
3.  **Variables de Entorno:** Crear un archivo `.env` en la raíz con la clave `API_KEY` necesaria.
4.  **Configuración Inicial:** Implementar la carga de variables de entorno usando `python-dotenv` en el punto de entrada del bot.
5.  **Desarrollo del Núcleo:** Iniciar la implementación del cliente LLM en el directorio `src/`.

---
[Regresar al README](README.md) | [Ver Hoja de Ruta](ROADMAP.md)
