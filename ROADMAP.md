[🏠 Inicio](README.md) | [📅 Hoja de Ruta](ROADMAP.md) | [📘 Guía](GUIA.md)

# Hoja de Ruta para VictorBot (Roadmap) 📅

## Resumen Ejecutivo
VictorBot se encuentra actualmente en su fase inicial de desarrollo. Para alcanzar una funcionalidad mínima operativa (MVP), se requiere completar los siguientes módulos clave:

1. **Módulo LLM:** El motor de razonamiento del bot.
2. **Módulo de Memoria:** Persistencia del contexto de la conversación.
3. **Módulo RAG:** Acceso a base de conocimientos externa.
4. **Módulo UI:** Interfaz de usuario para interacción.

**Progreso Total Estimado: 17%**

<svg width="200" height="20" viewBox="0 0 200 20" xmlns="http://www.w3.org/2000/svg" role="img" aria-label="Progreso: 17%"><rect width="200" height="20" fill="#eee" rx="4"/><rect width="34" height="20" fill="#4caf50" rx="4"/><text x="100" y="15" fill="#333" font-size="12" font-family="sans-serif" text-anchor="middle">17%</text></svg>

*Nota: Fase 1 al 100%. El progreso total (17%) se calcula de forma ponderada sobre las 6 fases del proyecto.*

---

<a id="camino-al-mvp"></a>
## 🚀 Camino al MVP (Producto Mínimo Viable)
Para que puedas ver a VictorBot funcionando, debemos completar estos 5 pasos críticos:

1.  **Conexión del Cerebro (Fase 2):** Implementar el cliente de IA (Gemini) para que el bot pueda responder.
2.  **Personalidad y Reglas (Fase 2):** Configurar el *System Prompt* para que sepa quién es y cómo actuar.
3.  **Memoria de Corto Plazo (Fase 3):** Hacer que el bot recuerde el mensaje anterior dentro de la misma sesión.
4.  **Cuerpo del Bot - Interfaz (Fase 5):** Crear la ventana de chat en Streamlit para poder escribirle.
5.  **Conexión UI-IA (Fase 5):** Enlazar la interfaz con el cerebro para recibir respuestas en tiempo real.

> **Meta:** Al finalizar estos 5 pasos, VictorBot será capaz de mantener una conversación básica contigo a través de una web, aunque aún no tendrá acceso a documentos específicos (RAG).

---

<a id="índice-de-fases"></a>
## 📋 Índice de Fases
1. <a href="#fase-1">Fase 1: Configuración del Entorno</a> - ✅ 100%
2. <a href="#fase-2">Fase 2: Integración del LLM</a> - ⏳ Pendiente
3. <a href="#fase-3">Fase 3: Gestión de Memoria</a> - ⏳ Pendiente
4. <a href="#fase-4">Fase 4: Implementación de RAG</a> - ⏳ Pendiente
5. <a href="#fase-5">Fase 5: Interfaz de Usuario (UI)</a> - ⏳ Pendiente
6. <a href="#fase-6">Fase 6: Pruebas y Despliegue</a> - ⏳ Pendiente

---

<a id="fase-1"></a>
## Fase 1: Configuración del Entorno y Estructura Base
- **Objetivo:** Preparar el espacio de trabajo y las dependencias iniciales.
- **Estado:** ✅ Completado (100%)
- [x] Inicializar el repositorio y definir la estructura de carpetas (`src`, `tests`, `docs`).
- [x] Configurar diarios del agente (`.jules/`).
- [x] Configurar archivos de gestión de dependencias (`requirements.txt`).
- [x] Configurar estructura para variables de entorno (`.env.example`).

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-2"></a>
## Fase 2: Integración del Núcleo de IA (LLM)
- **Objetivo:** Establecer la comunicación con el cerebro del bot.
- **Estado:** ⏳ Pendiente
- [ ] Implementar el cliente para el modelo de lenguaje (Gemini, OpenAI, etc.).
- [ ] Crear un módulo de procesamiento de mensajes que envíe prompts y reciba respuestas básicas.
- [ ] Definir el "System Prompt" inicial para establecer la personalidad y el propósito de VictorBot.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-3"></a>
## Fase 3: Gestión de Memoria y Contexto
- **Objetivo:** Permitir que el bot "recuerde" lo que se dijo anteriormente en la conversación.
- **Estado:** ⏳ Pendiente
- [ ] Implementar un sistema de historial de chat (Chat History).
- [ ] Gestionar el límite de tokens para asegurar que el contexto no exceda la capacidad del modelo.
- [ ] Añadir persistencia básica para sesiones de usuario.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-4"></a>
## Fase 4: Implementación de RAG (Generación Aumentada por Recuperación)
- **Objetivo:** Darle al bot acceso a información específica y autoritativa (documentos técnicos, manuales).
- **Estado:** ⏳ Pendiente
- [ ] Configurar una base de datos vectorial (como ChromaDB, Pinecone o FAISS).
- [ ] Implementar el proceso de ingesta de documentos (PDF, texto, etc.) y su conversión a embeddings.
- [ ] Conectar la búsqueda semántica con el LLM para que las respuestas se basen en datos reales.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-5"></a>
## Fase 5: Interfaz de Usuario (UI)
- **Objetivo:** Crear una forma amigable para que los usuarios interactúen con el bot.
- **Estado:** ⏳ Pendiente
- [ ] Desarrollar una interfaz web sencilla (usando Streamlit o un framework similar).
- [ ] Implementar componentes de chat (entrada de texto, burbujas de diálogo).
- [ ] Visualización de fuentes/referencias utilizadas por el RAG.

[⬆️ Volver al índice](#índice-de-fases)

<a id="fase-6"></a>
## Fase 6: Pruebas, Refinamiento y Despliegue
- **Objetivo:** Asegurar la calidad y poner el bot a disposición de los usuarios.
- **Estado:** ⏳ Pendiente
- [ ] Realizar pruebas de "Prompt Engineering" para evitar alucinaciones.
- [ ] Pruebas de integración para verificar que todos los módulos funcionan juntos.
- [ ] Configurar el despliegue automático (CI/CD) y el alojamiento en la nube.

[⬆️ Volver al índice](#índice-de-fases)
