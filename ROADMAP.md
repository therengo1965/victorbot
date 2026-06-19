🏠 [Inicio](README.md) | 📘 [Guía Técnica](GUIA.md)

# Hoja de Ruta para VictorBot (Roadmap)

Este documento detalla los pasos y módulos necesarios para llevar a VictorBot desde su concepción hasta un estado funcional y operativo.

## 📊 Resumen Ejecutivo
Para ver al bot funcionando, faltan implementar **5 módulos principales** distribuidos en 5 fases adicionales. Actualmente estamos al **10% del progreso total** del proyecto.

---

## 📋 Índice de Fases
1. [Fase 1: Configuración del Entorno](#fase-1) (En curso - 60%)
2. [Fase 2: Integración del Núcleo de IA (LLM)](#fase-2) (Pendiente)
3. [Fase 3: Gestión de Memoria y Contexto](#fase-3) (Pendiente)
4. [Fase 4: Implementación de RAG](#fase-4) (Pendiente)
5. [Fase 5: Interfaz de Usuario (UI)](#fase-5) (Pendiente)
6. [Fase 6: Pruebas y Despliegue](#fase-6) (Pendiente)

---

## Fase 1: Configuración del Entorno y Estructura Base
<a id="fase-1"></a>

- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Pasos:**
    - [x] Inicializar el repositorio.
    - [ ] Definir la estructura de carpetas (`src`, `tests`, `docs`).
    - [ ] Configurar archivos de gestión de dependencias (`requirements.txt`).
    - [ ] Configurar variables de entorno (.env).

[⬆️ Volver al índice](#índice-de-fases)

## Fase 2: Integración del Núcleo de IA (LLM)
<a id="fase-2"></a>

- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Pasos:**
    - Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
    - Crear un módulo de procesamiento de mensajes.
    - Definir el "System Prompt" inicial.

[⬆️ Volver al índice](#índice-de-fases)

## Fase 3: Gestión de Memoria y Contexto
<a id="fase-3"></a>

- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente.
- **Pasos:**
    - Implementar un sistema de historial de chat.
    - Gestionar el límite de tokens.
    - Añadir persistencia básica.

[⬆️ Volver al índice](#índice-de-fases)

## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
<a id="fase-4"></a>

- **Objetivo:** Darle al bot acceso a información específica.
- **Pasos:**
    - Configurar una base de datos vectorial.
    - Implementar el proceso de ingesta de documentos y embeddings.
    - Conectar la búsqueda semántica con el LLM.

[⬆️ Volver al índice](#índice-de-fases)

## Fase 5: Interfaz de Usuario (UI)
<a id="fase-5"></a>

- **Objetivo:** Crear una forma amigable para interactuar con el bot.
- **Pasos:**
    - Desarrollar una interfaz web (Streamlit).
    - Implementar componentes de chat.
    - Visualización de fuentes/referencias.

[⬆️ Volver al índice](#índice-de-fases)

## Fase 6: Pruebas, Refinamiento y Despliegue
<a id="fase-6"></a>

- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Pasos:**
    - Pruebas de "Prompt Engineering".
    - Pruebas de integración.
    - Configurar el despliegue automático.

[⬆️ Volver al índice](#índice-de-fases)
