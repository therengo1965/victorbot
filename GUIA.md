[🏠 Inicio](README.md) | [📅 Hoja de Ruta](ROADMAP.md)

# Guía de Implementación: VictorBot

Esta guía detalla los pasos técnicos necesarios para implementar los módulos restantes de VictorBot.

## 📍 Contenido
1. [Módulo LLM (El Cerebro)](#1-módulo-llm-el-cerebro)
2. [Gestión de Memoria (El Recuerdo)](#2-gestión-de-memoria-el-recuerdo)
3. [RAG - Recuperación de Información (El Conocimiento)](#3-rag---recuperación-de-información-el-conocimiento)
4. [Interfaz de Usuario (La Cara)](#4-interfaz-de-usuario-la-cara)
5. [Próximos Pasos Técnicos](#próximos-pasos-técnicos)

---

## <a id="1-módulo-llm-el-cerebro"></a>1. Módulo LLM (El Cerebro) 🧠
**Estado:** 🔴 Pendiente
- **Tecnología Sugerida:** LangChain o cliente directo de OpenAI/Gemini.
- **Implementación:**
  - Crear `src/llm_client.py`.
  - Configurar el "System Prompt" en un archivo de configuración o constante.

[⬆️ Volver al inicio](#guía-de-implementación-victorbot)

---

## <a id="2-gestión-de-memoria-el-recuerdo"></a>2. Gestión de Memoria (El Recuerdo) 💾
**Estado:** 🔴 Pendiente
- **Tecnología Sugerida:** Buffer circular o persistencia en archivo para MVP.
- **Implementación:**
  - Implementar una ventana deslizante de tokens.
  - Almacenar los últimos mensajes en un historial.

[⬆️ Volver al inicio](#guía-de-implementación-victorbot)

---

## <a id="3-rag---recuperación-de-información-el-conocimiento"></a>3. RAG - Recuperación de Información (El Conocimiento) 📚
**Estado:** 🔴 Pendiente
- **Tecnología Sugerida:** ChromaDB o FAISS.
- **Implementación:**
  - Crear script de ingesta de documentos.
  - Convertir textos en embeddings vectoriales.

[⬆️ Volver al inicio](#guía-de-implementación-victorbot)

---

## <a id="4-interfaz-de-usuario-la-cara"></a>4. Interfaz de Usuario (La Cara) 💻
**Estado:** 🔴 Pendiente
- **Tecnología Sugerida:** Streamlit.
- **Implementación:**
  - Crear `src/app.py`.
  - Diseñar interfaz con chat e historial.

[⬆️ Volver al inicio](#guía-de-implementación-victorbot)

---

## <a id="próximos-pasos-técnicos"></a>Próximos Pasos Técnicos 🛠️

1. Completar la **Fase 1** configurando el entorno de Python.
2. Obtener y configurar las claves de API en `.env`.
3. Comenzar el desarrollo del cliente LLM (Fase 2).

---
[Regresar al README](README.md) | [Ver Hoja de Ruta](ROADMAP.md)
