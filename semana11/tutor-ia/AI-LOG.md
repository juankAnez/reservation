# 🤖 Registro de Auditoría de IA (AI-LOG) — Versión 2.0.0

**Universidad de La Guajira**  
**Facultad de Ingeniería · Programa de Ingeniería de Sistemas**  
**Asignatura:** Programación Móvil Avanzada  
**Estudiante:** Juan Carlos Áñez Ahumada  
**Semana / Actividad:** Semana 11 — Tutor IA y Retos de Producto C1-C6  
**Versión del Entregable:** `v2.0.0`  
**Fecha:** Noviembre de 2026  

---

## 📋 1. Prompts Utilizados en el Desarrollo

Durante la evolución del asistente desde demo hacia producto (`v2.0.0`), se emplearon prompts estructurados para arquitectura, depuración y experiencia de usuario:

1. *"Analiza el proyecto tutor-ia en semana11, identifica posibles fallos o bugs en el transporte, los polyfills de Hermes y la Edge Function de Supabase, y déjalo 100% funcional y listo para probar."*
2. *"Actualiza la versión de Expo en el proyecto a SDK 58 para coincidir con la versión de Expo Go instalada en el dispositivo móvil de pruebas, resolviendo dependencias de React 19 y React Native 0.88."*
3. *"Rediseña la interfaz de usuario para que sea moderna, fresca, intuitiva y profesional, incorporando @expo/vector-icons, burbujas de chat con formateador de bloques de código markdown, chips de sugerencias interactivas, selector multimodal (cámara/galería) con previsualización y vista de autenticación elegante con la identidad de Uniguajira."*
4. *"Verifica la compatibilidad de modelos de Google Gemini en la Edge Function para evitar errores 404 por modelos inexistentes o discontinuados y añade soporte CORS y mensajes de error amigables para cuotas (429)."*
5. *"Corrige el comportamiento del teclado en Android: cuando se despliegue el teclado, la casilla de chat debe quedar justo arriba del teclado para poder escribir y enviar sin necesidad de cerrarlo, y los mensajes deben auto-desplazarse."*

---

## 🛠️ 2. Código Generado vs. Código Modificado / Auditado

### A. Lo que generó la IA (Asistente)
* **Pantalla de Chat Principal (`app/index.tsx`):**
  - Barra de estado superior con badge verde de conexión activa.
  - Estado vacío dinámico con tarjeta de bienvenida e interactivos *chips* de preguntas frecuentes.
  - Indicador de estado de pensamiento ("El tutor está analizando tu consulta…").
  - Barra de entrada flotante con botones nativos para cámara, galería, entrada multilínea y botón dinámico enviar/detener (■).
* **Componente de Mensajes (`components/Burbuja.tsx`):**
  - Avatares diferenciados para el Tutor y el Estudiante.
  - Parser integrado para bloques de código markdown (```` ``` ````) con estilo oscuro, cabecera de lenguaje y tipografía monoespaciada seleccionable.
  - Renderizado mejorado de imágenes adjuntas con badge informativo.
* **Pantalla de Autenticación (`app/login.tsx`):**
  - Diseño con tarjeta elevada y acentos verde esmeralda institucional.
  - Toggle de visibilidad de contraseña (icono de ojo).
  - Pestañas fluidas para alternar entre "Iniciar Sesión" y "Crear Cuenta".

### B. Lo que se auditó y corrigió manualmente / técnicamente
* **Actualización a Expo SDK 58 (`package.json`):**
  - Se sincronizó `expo@~58.0.0` (instalado `58.0.23`), `react@19.3.0`, `react-native@0.88.1`, `expo-router@~58.0.30`, `expo-secure-store@~58.0.2`, `expo-image-picker@~58.0.10`, `expo-font@~58.0.11` y `@expo/vector-icons@^15.1.1`.
* **Polyfills de Hermes (`polyfills.ts`):**
  - Asignación síncrona inmediata en `globalThis.structuredClone = structuredClone` para erradicar la condición de carrera (*race condition*) al iniciar Hermes.
* **Transporte con Fallback Inteligente (`lib/chatTransport.ts`):**
  - Implementación de un interceptor en `fetchConFallback`: si la Edge Function responde 404 en `/tutor`, automáticamente redirige en milisegundos hacia `/tutor-` (y viceversa).
* **Adaptador de Almacenamiento Seguro (`lib/supabase.ts`):**
  - Limpieza previa de chunks obsoletos en `removeItem(key)` antes de guardar una nueva sesión en `SecureStore`, eliminando la corrupción de sesiones en Android.
* **Comportamiento del Teclado en Android (`app/index.tsx`):**
  - Cambio de `behavior={undefined}` a `behavior="height"` en Android y `"padding"` en iOS en `KeyboardAvoidingView`.
  - Inclusión de `keyboardShouldPersistTaps="handled"` y `keyboardDismissMode="on-drag"` en el `FlatList` para permitir enviar sin cerrar el teclado.
  - Ajuste reactivo de `SafeAreaView` (`edges={tecladoVisible ? [] : ['bottom']}`) para eliminar espacios muertos sobre el teclado.

---

## 🚨 3. Alucinaciones, Bugs Detectados y Soluciones Aplicadas

| # | Problema / Alucinación Detectada | Causa Raíz Técnica | Solución Implementada |
| :--- | :--- | :--- | :--- |
| **1** | **Modelo inexistente / descontinuado (`gemini-2.0-flash` y `gemini-3.8-flash`)** | Google AI Studio discontinuó `gemini-2.0-flash` (responde 404) y `gemini-3.8-flash` no estaba disponible en la cuenta. | Se auditó la API v1beta directamente y se configuró **`gemini-3.5-flash`** como modelo operativo predeterminado de alta velocidad. |
| **2** | **Riesgo de exponer API Keys en el cliente** | Sugerencia tradicional de colocar `EXPO_PUBLIC_GEMINI_API_KEY` en `.env`. | Se mantuvo el aislamiento estricto: la API Key vive **únicamente en los Secrets de la Edge Function** en Supabase, resguardada tras autenticación JWT. |
| **3** | **Bloqueo de Streaming en Hermes** | El `fetch` estándar de React Native acumula el buffer antes de disparar eventos. | Se utilizó exclusivamente `expo/fetch` dentro de `crearTransporte()`, garantizando streaming en tiempo real palabra por palabra. |
| **4** | **Fallo 429 (`over_email_send_rate_limit`) en Registro** | Supabase activa por defecto "Confirm email", limitando a 3 correos por hora en el plan gratuito. | Se diagnosticó el error, se documentó desactivar "Confirm email" en Supabase Auth y se añadieron alertas guiadas en `app/login.tsx`. |
| **5** | **Error 404 `"Requested function was not found"`** | Supabase generó la función con un guion final (`tutor-`) mientras el cliente invocaba `/tutor`. | Se creó un wrapper con fallback automático en `lib/chatTransport.ts` que resuelve bidireccionalmente la URL. |
| **6** | **Teclado cubriendo el Input en Android** | `KeyboardAvoidingView` tenía `behavior={undefined}` en Android, lo que desactiva el componente en edge-to-edge. | Se implementó `behavior="height"`, `keyboardShouldPersistTaps="handled"`, `SafeAreaView` dinámico y scroll automático al escribir. |

---

## 🏆 4. Cumplimiento de los 6 Retos de Producto (C1 a C6)

Los seis retos que transforman el asistente de un demo a una pieza de producto se implementaron en esta versión `v2.0.0`:

### 🔹 Reto C1 — Interacción y Streaming en Tiempo Real
* **Implementación:** Integración de Vercel AI SDK v7 (`useChat`) con `streamText` en la Edge Function y `toUIMessageStream`.
* **Resultado:** La respuesta se renderiza progresivamente en pantalla sin latencia perceptible, con control dinámico para detener la generación (botón ■).

### 🔹 Reto C2 — Capacidad Multimodal (Visión por Computadora)
* **Implementación:** Módulo `lib/foto.ts` con `expo-image-picker` y `expo-image-manipulator` que redimensiona fotos a 1024px JPEG (0.7) en base64.
* **Resultado:** El usuario puede tomar una foto a su código o interfaz con errores y el Tutor IA analiza la imagen detalladamente.

### 🔹 Reto C3 — Arquitectura de Seguridad y Cero Exposición de Secretos
* **Implementación:** Separación arquitectónica donde la app cliente no contiene credenciales de IA. La Edge Function valida la sesión mediante `@supabase/server` (`withSupabase({ auth: 'user' })`).
* **Resultado:** Peticiones no autenticadas son rechazadas con `401 Unauthorized`. La clave de Gemini nunca sale de la infraestructura de Supabase.

### 🔹 Reto C4 — Persistencia Robusta y Almacenamiento Seguro
* **Implementación:** Adaptador `SecureStoreAdapter` en `lib/supabase.ts` con almacenamiento fragmentado en bloques de 1000 caracteres con limpieza atómica previa (`removeItem`).
* **Resultado:** Supera la limitación de 2048 bytes de Android Keystore sin corromper tokens ni cerrar sesiones abruptamente.

### 🔹 Reto C5 — Resiliencia y Manejo Proactivo de Errores
* **Implementación:** Detección de errores de cuota (429), captura de modelos inválidos (404), y fallback automático de endpoints en el transporte.
* **Resultado:** La app informa al usuario con alertas pedagógicas y comprensibles en lugar de congelarse o fallar silenciosamente.

### 🔹 Reto C6 — Experiencia de Usuario (UX) de Nivel Comercial
* **Implementación:** Paleta institucional de Uniguajira (verde esmeralda `#059669`, pizarra `#0f172a`), chips de preguntas rápidas, parser de bloques de código markdown con syntax highlighting, y control adaptativo del teclado.
* **Resultado:** Interfaz fluida, agradable y ergonómica que no requiere ocultar el teclado para enviar consultas.

---

## 🔄 5. Comparativa Técnica: Streaming (`streamText`) vs. Respuesta Única (`generateText`)

La actividad establece la dualidad entre dos grandes patrones de IA en desarrollo móvil:

```
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                               PATRONES DE ARQUITECTURA IA                              │
├───────────────────────────────────────────┬────────────────────────────────────────────┤
│   Patrón A: Streaming Conversacional     │     Patrón B: Tarea Única / Batch          │
│   (Implementado en Tutor IA)              │     (Patrón GeoCam "Describir con IA")     │
├───────────────────────────────────────────┼────────────────────────────────────────────┤
│ • Primitiva: `streamText()`               │ • Primitiva: `generateText()`              │
│ • Cliente: `useChat()` + `expo/fetch`     │ • Cliente: `supabase.functions.invoke()`   │
│ • Formato: Stream SSE / Chunks progresivos│ • Formato: Objeto JSON estructurado        │
│ • Caso de Uso: Asistentes conversacionales│ • Caso de Uso: Clasificación, tags,       │
│   interactivos y explicaciones largas.    │   descripción de fotos, guardado en SQLite │
│ • Almacenamiento: Memoria del chat        │ • Almacenamiento: SQLite local (offline)   │
│   en el cliente durante la sesión.        │   y sincronización en background a DB.     │
└───────────────────────────────────────────┴────────────────────────────────────────────┘
```

---

## 📦 6. Información de Entrega y Tag Git

* **Repositorio GitHub:** [https://github.com/juankAnez/desarrolloMovil.git](https://github.com/juankAnez/desarrolloMovil.git)
* **Rama:** `main`
* **Git Tag de Entrega:** **`v2.0.0`**
* **Comandos de Verificación:**
  ```bash
  git fetch --tags
  git checkout v2.0.0
  cd semana11/tutor-ia
  npm install
  npx expo start -c
  ```
