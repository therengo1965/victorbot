# 🗺️ Hoja de Ruta para VictorBot (Roadmap)

Este documento detalla los pasos y módulos necesarios para llevar a VictorBot desde su concepción hasta un estado funcional y operativo.

## 📊 Progreso Actual: 8%
<svg width="100%" height="20" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Barra de progreso al 8%">
  <rect width="100%" height="20" fill="#eee" rx="10" />
  <rect width="8%" height="20" fill="#4caf50" rx="10" />
  <text x="50%" y="15" font-family="Arial" font-size="12" text-anchor="middle" fill="#333">8% Completado</text>
</svg>

> *Nota: El progreso del 8% representa el 50% de la Fase 1 completado en un proyecto de 6 fases.*

## 📋 Índice de Fases
- [Fase 1: Configuración del Entorno](#fase-1)
- [Fase 2: Integración del LLM](#fase-2)
- [Fase 3: Gestión de Memoria](#fase-3)
- [Fase 4: Implementación de RAG](#fase-4)
- [Fase 5: Interfaz de Usuario](#fase-5)
- [Fase 6: Despliegue](#fase-6)

<a id="fase-1"></a>
## Fase 1: Configuración del Entorno y Estructura Base
- [x] Inicializar el repositorio y definir la estructura de carpetas.
- [x] Crear documentación base (`README.md`, `GUIA.md`, `ROADMAP.md`).
- [ ] Configurar archivos de gestión de dependencias (`requirements.txt`).
- [ ] Configurar variables de entorno (`.env`).

<a id="fase-2"></a>
## Fase 2: Integración del Núcleo de IA (LLM)
- [ ] Implementar el cliente para el modelo (Gemini/OpenAI).
- [ ] Crear módulo de procesamiento de mensajes.
- [ ] Definir el "System Prompt" inicial.

<a id="fase-3"></a>
## Fase 3: Gestión de Memoria y Contexto
- [ ] Implementar sistema de historial de chat.
- [ ] Gestionar límite de tokens.
- [ ] Añadir persistencia básica.

<a id="fase-4"></a>
## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
- [ ] Configurar base de datos vectorial (ChromaDB).
- [ ] Implementar ingesta de documentos y embeddings.
- [ ] Conectar búsqueda semántica con el LLM.

<a id="fase-5"></a>
## Fase 5: Interfaz de Usuario (UI)
- [ ] Desarrollar interfaz web con Streamlit.
- [ ] Implementar componentes de chat.
- [ ] Visualización de fuentes/referencias.

<a id="fase-6"></a>
## Fase 6: Pruebas, Refinamiento y Despliegue
- [ ] Pruebas de integración.
- [ ] Configurar CI/CD.
- [ ] Despliegue en la nube.

---
[⬅️ Volver al README](README.md) | [📖 Ver Guía Técnica](GUIA.md) | [⬆️ Volver al índice](#índice-de-fases)
