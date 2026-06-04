# Guía de Desarrollo: Camino hacia VictorBot Funcional

Esta guía detalla los módulos que faltan y los pasos técnicos necesarios para que puedas ver a VictorBot en acción.

## 1. Módulo de Inteligencia Central (LLM)
Este es el "cerebro" del bot. Actualmente falta conectar el código con un proveedor de IA.
- **Qué falta:** Crear un archivo (ej. `src/llm_client.ts`) que use la API de Google Gemini o OpenAI.
- **Resultado esperado:** Podrás enviar un texto por consola y recibir una respuesta coherente del bot.

## 2. Gestión de Dependencias
Para que el bot funcione, necesitamos instalar las librerías necesarias.
- **Qué falta:** Crear un `package.json` y ejecutar `pnpm install`.
- **Librerías clave:** `dotenv` (seguridad), `langchain` o SDKs oficiales de IA.

## 3. Sistema de Memoria
Sin esto, el bot olvidará lo que dijiste en el mensaje anterior.
- **Qué falta:** Implementar una lista o base de datos temporal que guarde los últimos 10-20 mensajes de la conversación.
- **Resultado esperado:** El bot podrá responder a preguntas como "¿Qué te dije hace un momento?".

## 4. RAG (Conocimiento Específico)
Para que el bot no "alucine" y responda con datos reales de tus documentos.
- **Qué falta:** Integrar una base de datos vectorial.
- **Proceso:** Subir un PDF/TXT -> Convertirlo a vectores -> El bot busca en esos vectores antes de responder.

## 5. Interfaz de Usuario (UI)
Actualmente el bot solo viviría en el código.
- **Qué falta:** Crear una pequeña aplicación web (Frontend).
- **Opción recomendada:** Streamlit (muy rápido para Python) o una web sencilla en React/Next.js si prefieres TypeScript.

---

### ¿En qué orden proceder?
1. **Inmediato:** Configurar `package.json` y el cliente de LLM básico.
2. **Corto plazo:** Añadir la memoria para que la charla sea fluida.
3. **Medio plazo:** Implementar la interfaz para que sea visual.
4. **Final:** Añadir el RAG para darle "superpoderes" de conocimiento.
