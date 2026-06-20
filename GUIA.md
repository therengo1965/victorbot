[🏠 Inicio](README.md) | [📅 Hoja de Ruta](ROADMAP.md)

# Guía de Implementación: VictorBot

Esta guía detalla los pasos técnicos necesarios para implementar los módulos restantes de VictorBot.

## 📍 Contenido
1. <a href="#llm">Módulo LLM (El Cerebro)</a>
2. <a href="#memoria">Gestión de Memoria (El Recuerdo)</a>
3. <a href="#rag">RAG - Recuperación de Información (El Conocimiento)</a>
4. <a href="#ui">Interfaz de Usuario (La Cara)</a>
5. [Próximos Pasos Técnicos](#próximos-pasos-técnicos)

---

<a id="llm"></a>
## 1. Módulo LLM (El Cerebro)
**Estado:** Pendiente
- **Tecnología Sugerida:** LangChain o cliente directo de OpenAI/Gemini.
- **Implementación:**
  - Crear `src/llm_client.py`.
  - Configurar el "System Prompt" en un archivo de configuración o constante.
  - Asegurar el manejo de errores (timeouts, límites de cuota).

[⬆️ Volver al contenido](#contenido)

<a id="memoria"></a>
## 2. Gestión de Memoria (El Recuerdo)
**Estado:** Pendiente
- **Tecnología Sugerida:** Redis o persistencia en archivo local para MVP.
- **Implementación:**
  - Implementar una ventana deslizante de tokens para no exceder el límite del modelo.
  - Almacenar los últimos N mensajes en un buffer circular.

[⬆️ Volver al contenido](#contenido)

<a id="rag"></a>
## 3. RAG - Recuperación de Información (El Conocimiento)
**Estado:** Pendiente
- **Tecnología Sugerida:** ChromaDB o FAISS.
- **Implementación:**
  - Crear un script de ingesta en `src/ingest.py`.
  - Convertir documentos técnicos en vectores (Embeddings).
  - Integrar la búsqueda semántica en el flujo de respuesta del bot.

[⬆️ Volver al contenido](#contenido)

<a id="ui"></a>
## 4. Interfaz de Usuario (La Cara)
**Estado:** Pendiente
- **Tecnología Sugerida:** Streamlit.
- **Implementación:**
  - Crear `src/app.py`.
  - Diseñar una interfaz limpia con entrada de texto y visualización de historial.
  - Mostrar las fuentes utilizadas por el RAG para mayor transparencia.

[⬆️ Volver al contenido](#contenido)

---

<a id="próximos-pasos-técnicos"></a>
## Próximos Pasos Técnicos

1. Completar la **Fase 1** configurando `package.json` y dependencias de Python.
2. Obtener y configurar las claves de API necesarias en un archivo `.env`.
3. Comenzar el desarrollo del cliente LLM.

---
[Regresar al README](README.md) | [Ver Hoja de Ruta](ROADMAP.md)
