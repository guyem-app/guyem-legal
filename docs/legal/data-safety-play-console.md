# Google Play Data Safety Draft — GUYEM

Fase 0 · Paso 0.4 · Agente Legal/Privacidad  
Fecha: 2026-07-06  
Responsable: Frank Axel Quispe  
Contacto: `guyem.app@gmail.com`  
URL política de privacidad: `https://guyem-app.github.io/guyem-legal/legal/privacidad.html`

Este documento es el borrador para completar el formulario **Data Safety** de Google Play en Fase 6.1. Debe revisarse contra la implementación real antes de enviar la app a revisión.

## Resumen recomendado

| Categoría Play Console | Recopilado | Compartido | Obligatorio | Cifrado en tránsito | Eliminación solicitable |
|---|---|---|---|---|---|
| Ubicación precisa | Sí | No | Sí, para descubrimiento automático | Sí | Sí, por email |
| IDs de usuario / otros IDs | Sí | Sí, con proveedores técnicos | Sí, para progreso y compras | Sí | Sí, por email |
| Compras | Sí | Sí, con Google Play y RevenueCat | No, solo si compra | Sí | Gestionado por Google Play; eliminación por email para datos internos |
| Actividad en la app | Sí | Sí, con PostHog | No | Sí | Sí, por email |
| Diagnóstico / registros de fallos | Sí | Sí, con Sentry | No | Sí | Sí, por email |
| Archivos y documentos | No, salvo contenido offline descargado localmente | No | No | N/A | El usuario puede borrar descargas desde la app o sistema |

## Preguntas generales de Data Safety

### ¿La app recopila o comparte datos de usuario?

**Sí.**

GUYEM recopila datos mínimos para operar una audioguía geolocalizada: ubicación precisa para geocercas, identificador anónimo, progreso, compras, eventos de uso y registros de fallos.

### ¿Todos los datos se cifran en tránsito?

**Sí.**

La app debe usar HTTPS/TLS para Supabase, Cloudflare R2, RevenueCat, Sentry, PostHog y Google Play.

### ¿El usuario puede solicitar eliminación de datos?

**Sí.**

Canal: `guyem.app@gmail.com`.  
La política debe mantenerse publicada en `https://guyem-app.github.io/guyem-legal/legal/privacidad.html`.

### ¿La app permite crear cuenta?

**No en el MVP.**

La app usa autenticación anónima de Supabase para progreso y compras. Si Google Play exige una respuesta sobre cuentas, indicar que no hay registro con email/contraseña ni perfil público.

## Detalle por tipo de dato

### Location → Precise location

- **Collected:** Sí.
- **Shared:** No para venta ni publicidad. La detección de geocercas ocurre principalmente en el dispositivo. Si la implementación futura guarda coordenadas de eventos, debe actualizarse este borrador.
- **Purpose:** App functionality.
- **Required:** Sí para descubrimiento automático por proximidad. El usuario puede usar mapa manual con funcionalidad limitada si niega el permiso.
- **Processed ephemerally:** Parcialmente. La ubicación se usa para activar geocercas; no debe almacenarse como historial continuo.
- **Notes for Play Console:** Explicar que la ubicación en segundo plano se usa para notificar historias cercanas con la app cerrada.

### App activity → App interactions

- **Collected:** Sí.
- **Shared:** Sí, con PostHog como proveedor de analítica.
- **Purpose:** Analytics and app functionality.
- **Required:** No.
- **Examples:** `onboarding_completo`, `historia_reproducida`, `historia_completada`, `paywall_visto`, `museo_abierto`, `museo_punto_reproducido`.
- **User-facing explanation:** Ayuda a entender qué historias funcionan, mejorar el producto y priorizar contenido.

### App info and performance → Crash logs / diagnostics

- **Collected:** Sí.
- **Shared:** Sí, con Sentry.
- **Purpose:** App functionality and analytics.
- **Required:** No.
- **Examples:** crash stack traces, device model, OS version, app version, error context.
- **User-facing explanation:** Ayuda a corregir errores y mantener la app estable.

### Financial info → Purchase history

- **Collected:** Sí, si el usuario compra.
- **Shared:** Sí, con Google Play y RevenueCat.
- **Purpose:** App functionality.
- **Required:** No, solo para desbloquear contenido de pago.
- **Examples:** producto comprado (`cusco_full`, `qorikancha_full`), estado de entitlement, fecha de compra o restauración.
- **Notes:** GUYEM no procesa tarjetas ni datos bancarios directamente. Google Play gestiona el pago.

### Device or other IDs

- **Collected:** Sí.
- **Shared:** Sí, con Supabase, RevenueCat, PostHog y Sentry según la función.
- **Purpose:** App functionality, analytics, fraud prevention, diagnostics.
- **Required:** Sí para progreso, restauración de compras y control de acceso premium.
- **Examples:** ID anónimo de Supabase, RevenueCat app user ID, IDs de instalación o sesión de analítica.

### Personal info

- **Collected:** No en el MVP.
- **Shared:** No.
- **Notes:** GUYEM no exige nombre, email, teléfono ni cuenta personal para usar la app. Si en una fase futura se agrega login con email, este formulario debe actualizarse.

### Photos and videos

- **Collected:** No desde usuarios finales en el MVP.
- **Shared:** No.
- **Notes:** La app muestra fotos y videos editoriales creados o autorizados por GUYEM. No solicita al turista subir fotos o videos.

### Audio files

- **Collected:** No desde usuarios finales en el MVP.
- **Shared:** No.
- **Notes:** La app reproduce audios editoriales. No graba audio del usuario.

### Messages

- **Collected:** No.
- **Shared:** No.

### Contacts

- **Collected:** No.
- **Shared:** No.

### Browsing history

- **Collected:** No.
- **Shared:** No.

### Health and fitness

- **Collected:** No.
- **Shared:** No.

## Background location disclosure draft

Google Play suele revisar con especial atención la ubicación en segundo plano. Texto recomendado para la declaración:

> GUYEM uses background location to notify users when they are near a historical point in Cusco, even when the app is closed. This is the core feature of the app: users discover stories automatically while walking, without needing to keep the phone screen on or manually search the map. Location is not used for advertising and museum interiors use manual mini-map navigation instead of indoor GPS.

## Privacy policy URL for Play Console

Use:

```text
https://guyem-app.github.io/guyem-legal/legal/privacidad.html
```

If Play Console requests an English URL as well:

```text
https://guyem-app.github.io/guyem-legal/legal/privacy.html
```

## Pre-launch review checklist

- [ ] Confirm final app does not store continuous location history.
- [ ] Confirm PostHog event payloads do not include precise coordinates, names, emails, phone numbers or free-text personal data.
- [ ] Confirm Sentry is configured to avoid sending secrets, tokens or excessive user data.
- [ ] Confirm RevenueCat app user ID maps to the anonymous Supabase user and not to an email.
- [ ] Confirm the in-app permission screens use `docs/legal/consent-strings.json`.
- [ ] Confirm privacy policy URL is live before submitting Google Play.
- [ ] Confirm Data Safety answers match the shipped build, not only this draft.

---

This draft is not legal advice. It is an implementation-ready compliance artifact for the GUYEM MVP and should be reviewed before public launch.
