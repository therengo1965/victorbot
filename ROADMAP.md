# Hoja de Ruta para VictorBot (Roadmap)

## 📋 Resumen Ejecutivo
VictorBot se encuentra actualmente en la **Fase 1 (10% de progreso)**.
Faltan **5 módulos principales** para alcanzar la funcionalidad completa:
1. **Cerebro (LLM):** Integración con el modelo de lenguaje.
2. **Memoria:** Gestión del contexto de la conversación.
3. **Conocimiento (RAG):** Recuperación de información de documentos.
4. **Cara (UI):** Interfaz amigable para el usuario.
5. **Refinamiento:** Pruebas y despliegue final.

---

## 🧭 Navegación
[🏠 Inicio](README.md) | [📘 Guía Técnica](GUIA.md)

---

## 📋 Índice de Fases
- [Fase 1: Configuración del Entorno](#fase-1)
- [Fase 2: Integración del Núcleo de IA (LLM)](#fase-2)
- [Fase 3: Gestión de Memoria y Contexto](#fase-3)
- [Fase 4: Implementación de RAG](#fase-4)
- [Fase 5: Interfaz de Usuario (UI)](#fase-5)
- [Fase 6: Pruebas y Despliegue](#fase-6)

---

## <a id="fase-1"></a>Fase 1: Configuración del Entorno y Estructura Base ✅
- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Pasos:**
    - Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
    - Configurar archivos de gestión de dependencias (`requirements.txt`).
    - Configurar variables de entorno (.env) para claves de API.

## <a id="fase-2"></a>Fase 2: Integración del Núcleo de IA (LLM) ⏳
- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Pasos:**
    - Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
    - Crear un módulo de procesamiento de mensajes básico.
    - Definir el "System Prompt" inicial.

## <a id="fase-3"></a>Fase 3: Gestión de Memoria y Contexto ⏳
- **Objetivo:** Permitir que el bot "recuerde" la conversación.
- **Pasos:**
    - Implementar un sistema de historial de chat.
    - Gestionar el límite de tokens.
    - Añadir persistencia básica.

## <a id="fase-4"></a>Fase 4: Implementación de RAG ⏳
- **Objetivo:** Darle al bot acceso a información específica.
- **Pasos:**
    - Configurar base de datos vectorial (ChromaDB).
    - Implementar proceso de ingesta y embeddings.
    - Conectar búsqueda semántica con el LLM.

## <a id="fase-5"></a>Fase 5: Interfaz de Usuario (UI) ⏳
- **Objetivo:** Crear una interfaz amigable.
- **Pasos:**
    - Desarrollar interfaz web con Streamlit.
    - Implementar componentes de chat.

## <a id="fase-6"></a>Fase 6: Pruebas, Refinamiento y Despliegue ⏳
- **Objetivo:** Asegurar la calidad y ponerlo en producción.
- **Pasos:**
    - Pruebas de integración y Prompt Engineering.
    - Configurar despliegue automático.

---

[⬆️ Volver al índice](#índice-de-fases) | [🏠 Inicio](README.md)
