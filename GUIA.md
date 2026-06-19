🏠 [Inicio](README.md) | 📅 [Hoja de Ruta](ROADMAP.md)

# Guía de Implementación: VictorBot

Esta guía detalla los pasos técnicos necesarios para implementar los módulos restantes de VictorBot.

## 📍 Contenido
1. [Módulo LLM (El Cerebro)](#1-módulo-llm-el-cerebro)
2. [Gestión de Memoria (El Recuerdo)](#2-gestión-de-memoria-el-recuerdo)
3. [RAG - Recuperación de Información (El Conocimiento)](#3-rag---recuperación-de-información-el-conocimiento)
4. [Interfaz de Usuario (La Cara)](#4-interfaz-de-usuario-la-cara)
5. [Próximos Pasos Técnicos](#próximos-pasos-técnicos)

---

## 1. Módulo LLM (El Cerebro)
<a id="1-módulo-llm-el-cerebro"></a>
**Estado:** Pendiente
- **Tecnología Sugerida:** LangChain o cliente directo de OpenAI/Gemini.
- **Implementación:**
  - Crear `src/llm_client.py`.
  - Configurar el "System Prompt" en un archivo de configuración o constante.
  - Asegurar el manejo de errores (timeouts, límites de cuota).

[⬆️ Volver al contenido](#contenido)

## 2. Gestión de Memoria (El Recuerdo)
<a id="2-gestión-de-memoria-el-recuerdo"></a>
**Estado:** Pendiente
- **Tecnología Sugerida:** Redis o persistencia en archivo local para MVP.
- **Implementación:**
  - Implementar una ventana deslizante de tokens para no exceder el límite del modelo.
  - Almacenar los últimos N mensajes en un buffer circular.

[⬆️ Volver al contenido](#contenido)

## 3. RAG - Recuperación de Información (El Conocimiento)
<a id="3-rag---recuperación-de-información-el-conocimiento"></a>
**Estado:** Pendiente
- **Tecnología Sugerida:** ChromaDB o FAISS.
- **Implementación:**
  - Crear un script de ingesta en `src/ingest.py`.
  - Convertir documentos técnicos en vectores (Embeddings).
  - Integrar la búsqueda semántica en el flujo de respuesta del bot.

[⬆️ Volver al contenido](#contenido)

## 4. Interfaz de Usuario (La Cara)
<a id="4-interfaz-de-usuario-la-cara"></a>
**Estado:** Pendiente
- **Tecnología Sugerida:** Streamlit.
- **Implementación:**
  - Crear `src/app.py`.
  - Diseñar una interfaz limpia con entrada de texto y visualización de historial.
  - Mostrar las fuentes utilizadas por el RAG para mayor transparencia.

[⬆️ Volver al contenido](#contenido)

## Próximos Pasos Técnicos
<a id="próximos-pasos-técnicos"></a>

1. Completar la **Fase 1** configurando `requirements.txt` y dependencias de Python.
2. Obtener y configurar las claves de API necesarias en un archivo `.env`.
3. Comenzar el desarrollo del cliente LLM.

---
[🏠 Inicio](README.md) | [📅 Hoja de Ruta](ROADMAP.md)
