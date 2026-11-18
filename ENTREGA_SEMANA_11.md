# 📱 INFORME DE ENTREGA DE ACTIVIDAD — SEMANA 11

## Asignatura: Programación Móvil Avanzada
**Universidad de La Guajira · Facultad de Ingeniería**  
**Docente:** M.Sc. Docente Asignado  
**Estudiante:** Juan Carlos Áñez Ahumada  
**Fecha:** Noviembre de 2026  
**Versión de Entrega:** `v2.0.0` (Git Tag Oficial)  
**Repositorio GitHub:** [https://github.com/juankAnez/desarrolloMovil.git](https://github.com/juankAnez/desarrolloMovil.git)  

---

## 🎯 1. Resumen Ejecutivo del Proyecto

La actividad de la **Semana 11** comprende el desarrollo, despliegue y auditoría de una aplicación móvil con Inteligencia Artificial Generativa denominada **"Tutor IA"**, diseñada para asistir a los estudiantes en temas de React Native, Expo, TypeScript y Supabase. 

El proyecto cumple con los **seis retos de producto (C1 a C6)**, garantizando que el asistente pase de ser una simple prueba de concepto a una pieza de software lista para producción:

1. **Streaming en tiempo real:** Renderizado de tokens palabra por palabra con `expo/fetch` y Vercel AI SDK v7.
2. **Capacidad multimodal:** Captura y selección de imágenes con redimensionamiento optimizado para análisis visual de código o errores con Google Gemini.
3. **Seguridad estricta:** Aislamiento total de la API Key en Supabase Edge Functions con autorización JWT (`auth: 'user'`).
4. **Almacenamiento y persistencia en trozos:** Adaptador `SecureStoreAdapter` para sesiones de Supabase que supera la cuota nativa de 2 KB de Android sin corrupción.
5. **Resiliencia de conexión:** Fallback automático entre endpoints de funciones y manejo preventivo de cuotas (429).
6. **Experiencia de usuario refinada:** Manejo preciso del teclado en Android (`KeyboardAvoidingView`), syntax highlighting en bloques de código y diseño institucional Uniguajira.

---

## 🏗️ 2. Arquitectura de la Solución

```text
┌────────────────────────────────────────────────────────────────────────────────────────┐
│                                 ARQUITECTURA POR CAPAS                                 │
└────────────────────────────────────────────────────────────────────────────────────────┘

    [ Teléfono Móvil - Expo SDK 58 ]
      │
      ├── UI / Chat: FlatList + KeyboardAvoidingView (behavior="height")
      ├── Multimedia: expo-image-picker + expo-image-manipulator (1024px base64)
      ├── Estado & Chat: useChat() (Vercel AI SDK v7)
      ├── Transporte: DefaultChatTransport + expo/fetch (Streaming SSE)
      └── Auth Storage: SecureStoreAdapter (Chunks de 1000 caracteres)
            │
            │  HTTPS + Authorization: Bearer <JWT_ESTUDIANTE>
            ▼
    [ Supabase Cloud (hiadaadhgkjyjmtfexxh) ]
      │
      ├── Auth Engine: GoTrue (auth.users)
      │     └── Autenticación por correo y contraseña sin necesidad de tablas manuales.
      │
      └── Edge Function (Deno Runtime): "tutor" / "tutor-"
            ├── Validación de Seguridad: @supabase/server (withSupabase({ auth: 'user' }))
            ├── Secreto Protegido: Deno.env.get('GEMINI_API_KEY')
            └── Orquestación: streamText() con Google Generative AI (gemini-3.5-flash)
                  │
                  │  Google AI Studio API (v1beta)
                  ▼
            [ Google Gemini 3.5 Flash ] (Streaming Tokens & Vision)
```

---

## 📊 3. Tabla Comparativa de Patrones de Inteligencia Artificial

De acuerdo con las instrucciones de la clase, se contrastan los dos grandes modelos de integración de IA:

| Criterio | Patrón A: Asistente Conversacional (Tutor IA) | Patrón B: Tarea Única / Batch (GeoCam con IA) |
| :--- | :--- | :--- |
| **Primitiva AI SDK** | `streamText()` | `generateText()` |
| **Protocolo de Entrega** | Server-Sent Events (SSE) en Streaming | Respuesta JSON convencional (`{ "descripcion": "..." }`) |
| **Invocación en Cliente** | `useChat()` con `DefaultChatTransport` | `supabase.functions.invoke('nombre-funcion', { body })` |
| **Token de Sesión** | Inyectado dinámicamente en cada chunk vía header | Enviado automáticamente por el cliente Supabase JS |
| **Persistencia** | En memoria del dispositivo durante la conversación | Guardado en **SQLite local** y sincronizado a PostgreSQL |
| **Objetivo Pedagógico** | Diálogo interactivo, retroalimentación formativa y código | Clasificación automática, generación de metadatos o tags |

---

## 🛠️ 4. Ficha Técnica y Dependencias Principales

| Componente | Versión | Propósito |
| :--- | :--- | :--- |
| **Expo Framework** | `~58.0.0` (instalado `58.0.23`) | Plataforma base móvil compatible con Expo Go v58 |
| **React Native** | `0.88.1` | Motor nativo con arquitectura New Architecture / Hermes |
| **React** | `19.3.0` | Biblioteca de componentes declarativos |
| **Vercel AI SDK** | `ai@^7.0.166` / `@ai-sdk/react@^4.0.170` | Gestión de estado conversacional y streaming |
| **Google Generative AI** | `gemini-3.5-flash` | Modelo de lenguaje y visión multimodal |
| **Supabase Client** | `@supabase/supabase-js@^2.119.0` | Autenticación y gestión de sesiones |
| **Expo Secure Store** | `~58.0.2` | Almacenamiento cifrado de tokens en Android Keystore |
| **Expo Vector Icons** | `^15.1.1` | Simbología e iconografía de la interfaz de usuario |

---

## 🔍 5. Registro de Auditoría de IA (Resumen de AI-LOG.md)

El archivo [`AI-LOG.md`](file:///C:/Proyectos/desarrolloMovil/semana11/tutor-ia/AI-LOG.md) contiene la bitácora completa de auditoría. Entre los aspectos más relevantes destacan:

* **Eliminación de condiciones de carrera en Hermes:** Se forzó la asignación síncrona `globalThis.structuredClone = structuredClone` en `polyfills.ts` antes de la carga de librerías externas.
* **Ajuste de modelos descontinuados:** Se corrigió el uso de `gemini-2.0-flash` (retirado por Google) sustituyéndolo por `gemini-3.5-flash`, el cual fue auditado y respondió en menos de 2 segundos.
* **Resolución de problemas de teclado:** Se implementó `behavior="height"` en `KeyboardAvoidingView` para Android junto con `edges` dinámicos en `SafeAreaView`, garantizando que la caja de texto flote sobre el teclado sin requerir su cierre para enviar.
* **Fallback bidireccional de funciones:** Se incorporó un interceptor que conmuta fluidamente entre `/tutor` y `/tutor-` ante respuestas 404 del gateway de Supabase.

---

## 🚀 6. Instrucciones de Ejecución y Pruebas

### Paso 1: Clonar e instalar
```bash
git clone https://github.com/juankAnez/desarrolloMovil.git
cd desarrolloMovil/semana11/tutor-ia
git checkout v2.0.0
npm install
```

### Paso 2: Variables de Entorno
El archivo `.env` en la raíz de `tutor-ia` debe contener:
```env
EXPO_PUBLIC_SUPABASE_URL=https://hiadaadhgkjyjmtfexxh.supabase.co
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_jKAVqy86_bic_WfeLBqjXg_ACUKArt9
EXPO_PUBLIC_FUNCTION_NAME=tutor-
```

### Paso 3: Iniciar Servidor
```bash
npx expo start -c
```
* Escanear el código QR con **Expo Go v58** en el teléfono móvil.
* Ingresar credenciales de estudiante o registrarse con correo y contraseña.
* Realizar consultas en texto o enviar fotos de código/errores para recibir la asistencia de la IA.

---

## 📌 7. Verificación de Entrega Git

* **Tag de Versión:** `v2.0.0`
* **Commit Hash de Entrega:** `git rev-parse v2.0.0`
* **Archivos entregados:**
  - [`semana11/tutor-ia/AI-LOG.md`](file:///C:/Proyectos/desarrolloMovil/semana11/tutor-ia/AI-LOG.md)
  - [`semana11/tutor-ia/ENTREGA_SEMANA_11.md`](file:///C:/Proyectos/desarrolloMovil/semana11/tutor-ia/ENTREGA_SEMANA_11.md)
  - [`semana11/tutor-ia/supabase/functions/tutor/index.ts`](file:///C:/Proyectos/desarrolloMovil/semana11/tutor-ia/supabase/functions/tutor/index.ts)
  - [`semana11/tutor-ia/app/index.tsx`](file:///C:/Proyectos/desarrolloMovil/semana11/tutor-ia/app/index.tsx)
  - [`semana11/tutor-ia/lib/chatTransport.ts`](file:///C:/Proyectos/desarrolloMovil/semana11/tutor-ia/lib/chatTransport.ts)
