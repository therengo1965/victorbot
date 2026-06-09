[🏠 Inicio](README.md) | [📅 Hoja de Ruta](ROADMAP.md)

# Guía de Implementación: VictorBot

Esta guía detalla los pasos técnicos necesarios para implementar los módulos restantes de VictorBot y lograr un sistema funcional.

## 📍 Contenido
1. [Módulo LLM (El Cerebro)](#1-módulo-llm-el-cerebro)
2. [Gestión de Memoria (El Recuerdo)](#2-gestión-de-memoria-el-recuerdo)
3. [RAG - Recuperación de Información (El Conocimiento)](#3-rag---recuperación-de-información-el-conocimiento)
4. [Interfaz de Usuario (La Cara)](#4-interfaz-de-usuario-la-cara)
5. [Próximos Pasos Técnicos](#próximos-pasos-técnicos)

---

## 1. Módulo LLM (El Cerebro)
**Estado:** ⏳ Pendiente (Requisito para funcionamiento básico)
- **Tecnología Sugerida:** LangChain o cliente directo de OpenAI/Gemini.
- **Implementación:**
  - Crear `src/llm_client.py`.
  - Configurar el "System Prompt" en un archivo de configuración o constante.
  - Asegurar el manejo de errores (timeouts, límites de cuota).
- **Meta:** Lograr que el bot responda un "Hola" de forma coherente a través de la terminal.

[⬆️ Volver al contenido](#-contenido)

## 2. Gestión de Memoria (El Recuerdo)
**Estado:** ⏳ Pendiente
- **Tecnología Sugerida:** Redis o persistencia en archivo local para MVP.
- **Implementación:**
  - Implementar una ventana deslizante de tokens para no exceder el límite del modelo.
  - Almacenar los últimos N mensajes en un buffer circular para mantener el hilo de la charla.
- **Meta:** Que el bot pueda responder a "¿Cómo me llamo?" si ya se lo dijiste antes.

[⬆️ Volver al contenido](#-contenido)

## 3. RAG - Recuperación de Información (El Conocimiento)
**Estado:** ⏳ Pendiente
- **Tecnología Sugerida:** ChromaDB o FAISS.
- **Implementación:**
  - Crear un script de ingesta en `src/ingest.py`.
  - Convertir documentos técnicos en vectores (Embeddings).
  - Integrar la búsqueda semántica en el flujo de respuesta del bot.
- **Meta:** Que el bot responda basándose en manuales o PDFs cargados en la carpeta `docs/`.

[⬆️ Volver al contenido](#-contenido)

## 4. Interfaz de Usuario (La Cara)
**Estado:** ⏳ Pendiente (Requisito para experiencia de usuario)
- **Tecnología Sugerida:** Streamlit.
- **Implementación:**
  - Crear `src/app.py`.
  - Diseñar una interfaz limpia con entrada de texto y visualización de historial.
  - Mostrar las fuentes utilizadas por el RAG para mayor transparencia.
- **Meta:** Poder acceder a una dirección web local (ej. localhost:8501) y ver la ventana de chat.

[⬆️ Volver al contenido](#-contenido)

---

## Próximos Pasos Técnicos

1. **Finalizar Fase 1:** Configurar `package.json` para scripts de pnpm y definir dependencias de Python (requirements.txt).
2. **Configuración de Secretos:** Crear un `.env.template` para que el usuario sepa qué claves de API (OpenAI/Gemini) necesita.
3. **Primer Prototipo:** Implementar el cliente LLM más básico para validar la conexión.

---
[Regresar al README](README.md) | [Ver Hoja de Ruta](ROADMAP.md)
