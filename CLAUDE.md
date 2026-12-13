# CLAUDE.md — ConsorcioTrust

Guía para trabajar en este repo con Claude Code. Leé también `README.md` (qué es el producto) y `docs/LANZAMIENTO.md` (estado y pendientes).

## Qué es

SaaS de gestión de consorcios para Argentina. React 19 + Vite + Tailwind (PWA), Supabase (Postgres/RLS/Storage/Edge Functions en Deno), Vercel, Sentry. Un solo desarrollador; priorizar cambios chicos, verificables y que no rompan producción.

## Comandos

```bash
npm run dev            # Vite
npm run lint           # eslint (0 errores; warnings de react-refresh son conocidos)
npm run typecheck      # tsc --noEmit (allowJs; migración gradual a TS)
npm run test:run       # vitest (jsdom)
npm run build          # vite build
```

CI (`.github/workflows/ci.yml`) corre lint + typecheck + test + build en cada push a `main`. Vercel despliega `main` automáticamente.

## Reglas del repo

1. **Migraciones**: `supabase/migrations/NNN_nombre.sql`, numeradas y consecutivas. **Nunca editar una migración ya aplicada**; crear una nueva. Toda migración se versiona en el repo y se aplica a la DB (`kldgbgxycmvywvvftuvi`) desde el archivo. Datos demo (037–043) no se aplican en un reset de producción.
2. **RLS siempre**: toda tabla nueva con `ENABLE ROW LEVEL SECURITY` y policies scopeadas por `consortium_id` (o por unidad → consorcio). Usar `is_consortium_admin(cid)` / `is_super_admin()`. Nada de `USING (true)`.
3. **Plata**: los montos se derivan en el servidor (edge function / trigger), nunca del cliente. Estados de pago con guard (`.eq('status', ...)`) para evitar dobles aprobaciones.
4. **Lógica pura en `src/lib/`** (TS) con tests en `src/lib/__tests__/`. Los componentes y servicios solo orquestan. Archivos nuevos en `.ts/.tsx`.
5. **Servicios**: un archivo por dominio en `src/services/`, re-exportados por `data.service.js`. Errores → `throw`; la UI muestra `toast.error`.
6. **Storage privado**: guardar `path`, nunca `publicUrl`; firmar con `getSignedComprobanteUrl` al mostrar.
7. **Edge functions**: fail-closed si falta un secret; validar rol server-side (`verifyAdmin` en `mp-config` es el patrón); no devolver errores crudos de terceros al cliente.
8. **Commits**: conventional commits en español (`feat(expensas): ...`, `fix(rls): ...`).

## Mapa rápido

- Residente: `ExpensesView` (mi expensa, mora, pagar online / informar pago, multas), `Dashboard`, `ClaimsView`, `AmenitiesView`, ...
- Admin: `AdminView` → `admin/LiquidacionTab` (publicar, distribuir, aprobar, PDF Ley 941), `admin/LedgerTab` (cuenta corriente, certificado/intimación), `admin/ConsorcioTab` (datos, marca, RPA/CUIT, medios de pago, mora, MercadoPago, recordatorios), `admin/InformedPaymentsCard` (bandeja de pagos).
- Lógica: `lib/liquidacion.ts` (prorrateo por coeficiente), `lib/mora.ts` (interés), `services/pdf.service.js` (PDFs).
- DB: `expense_periods` / `expense_period_items` / `payments` / `fines` / `expenses_log` / `consortia` / `units` / `profiles`. Triggers clave: `protect_period_items` (069), `reconcile_payment` + `protect_payments_insert` (077).

## Antes de dar por terminado un cambio

`npm run lint && npm run typecheck && npm run test:run && npm run build` en verde, y si tocaste DB: migración nueva en el repo + aplicada + `docs/LANZAMIENTO.md` actualizado si cambia el estado.

## Contexto de trabajo e histórico

Agregado el 13/12/2026 a pedido de Tolma, para que quien retome el trabajo (Claude incluido)
entienda los motivos, la forma de trabajo y el histórico, y no solo el código. Lo de arriba se
conserva como estaba. El estado detallado y los pendientes siguen en `docs/LANZAMIENTO.md`:
esta sección lo resume y explica el porqué, no lo reemplaza.

Cómo leer las marcas: sin marca = verificado el 13/12/2026 contra el código, el historial de
git o Vercel. **(notas)** = viene de notas de sesiones anteriores o de lo que contó Tolma; no
se volvió a verificar.

**Este repositorio es público.** Acá no van claves, datos de consorcios ni de vecinos, ni nada
que no pueda leer cualquiera.

### Cómo trabajamos

1. Tolma decide; Claude hace el trabajo operativo. Producción no cambia sin su sí.
2. `main` es producción: cada push lo publica Vercel y corre el CI. No hay ramas de prueba
   permanentes.
3. Toda migración nueva espera el sí de Tolma, se aplica desde el archivo y queda anotada en
   `docs/LANZAMIENTO.md`. Lo mismo para desplegar una edge function.
4. Las claves van solo en Vercel (las `VITE_*`) o en los secretos de Supabase (las de las edge
   functions). Nunca en el repo ni en un chat.
5. Antes de dar algo por hecho se prueba como lo usaría un consorcio real: alta, unidades,
   liquidación, pago informado, aprobación. La simulación del 26/11/2026 encontró errores que
   los tests no veían.
6. **(notas)** Las guías para administradores y vecinos llevan la estética de ConsorcioTrust y
   la leyenda "Powered by Desarrollo Sin Fronteras".
7. **(notas)** La landing no promete nada gratis (ni plan gratuito ni prueba gratis) y el
   contacto es por Desarrollo Sin Fronteras, hasta que Tolma diga otra cosa.

### Dónde vive cada cosa

- Código: GitHub `ganech88/consorcio-trust`, público, rama `main`.
- Hosting: Vercel, proyecto `consorcio-trust`, Vite, Node 24.x. Dominios:
  `www.consorciotrust.com`, `consorciotrust.com` y `consorcio-trust.vercel.app`.
- Base, auth, storage y edge functions: Supabase. 79 migraciones en `supabase/migrations`, la
  última es la 080. **(notas)** Plan gratis: el proyecto se pausa solo por inactividad y hay
  que restaurarlo antes de correr SQL.
- Correo de registro y recuperación **(notas)**: SMTP propio vía Resend, con las plantillas de
  `email-templates/`.
- Respaldo: `.github/workflows/backup.yml` corre todos los días a las 06:00 UTC (ver
  `docs/BACKUP.md`).
- Copia en la computadora de Tolma **(notas)**: dentro de `C:\Desarrollo Sin Fronteras`. Puede
  estar atrasada respecto de `main`.

### Variables y secretos (solo nombres)

- Vercel: `VITE_SUPABASE_URL`, `VITE_SUPABASE_ANON_KEY`, `VITE_SENTRY_DSN` (opcional).
- Secretos de las edge functions en Supabase: `SUPABASE_URL`, `SUPABASE_ANON_KEY`,
  `SUPABASE_SERVICE_ROLE_KEY`, `APP_URL`, `MP_WEBHOOK_SECRET`, `WHATSAPP_ACCESS_TOKEN`,
  `WHATSAPP_APP_SECRET`, `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_VERIFY_TOKEN`.
  `debt-reminders` acepta además los nombres viejos `WHATSAPP_TOKEN` y `WHATSAPP_PHONE_ID`.
- El `access_token` de MercadoPago de cada consorcio no es una variable: lo carga su
  administrador y vive en la tabla `mp_config`, que no se expone al cliente.

### Decisiones y motivos

- **Una sola base con RLS por `consortium_id`.** Es lo que permite vender a varios consorcios
  sin una base por cliente. Por eso la regla 2: una tabla sin RLS acotada es una fuga entre
  consorcios. La auditoría del 05/07/2026 (`docs/AUDITORIA-COMPLETA-2026-07-05.md`) encontró y
  cerró una: un usuario podía cambiarse su propio `consortium_id`.
- **Los montos y los estados de pago se deciden en el servidor.** Un cliente manipulado no
  puede saldar un cargo ni cambiar lo que debe.
- **Modelo canónico de expensas (09/2026):** `expense_periods` → `expense_period_items` (cargo
  por unidad) + `payments` (pago conciliable). `expenses` y `expense_payments` quedan como
  legado de solo lectura, a retirar en una migración futura.
- **El vecino ve primero su parte por coeficiente,** no el total del edificio. El total queda
  como detalle.
- **Pago por fuera e "Informar un pago" como camino principal.** El administrador carga sus
  medios de pago, el vecino transfiere y sube el comprobante, el administrador aprueba.
  MercadoPago es opcional: cada administrador lo prende desde su panel.
- **Webhooks cerrados si falta el secreto.** Antes aceptaban notificaciones sin firma.
- **`mp_config` sin políticas y vista `mp_config_safe`:** es intencional. El aviso de los
  advisors de Supabase sobre esto es un falso positivo; no "arreglarlo".
- **Comprobantes en storage privado con URL firmada.** El bucket era público.
- **PDF de liquidación según la Ley 941** (matrícula, CUIT, egresos con comprobante, prorrateo):
  es lo que un administrador de CABA tiene que entregar.
- **Espacios comunes y secciones configurables por consorcio (11/2026).** Antes todos veían
  los mismos cuatro espacios; un edificio sin pileta veía una pileta.
- **Migración gradual a TypeScript.** Archivo nuevo en `.ts`/`.tsx`; lo viejo se pasa de a
  poco, sin una reescritura.
- **El service worker no guarda comprobantes ni documentos,** y la caché se borra al cerrar
  sesión, pensando en dispositivos compartidos.

### Trampas conocidas

- `new Date('AAAA-MM-DD')` corre el vencimiento un día en Argentina. Usar `parseLocalDate` y
  `formatShortDate` de `src/lib/utils.ts`.
- Patrón de error repetido: al administrador "no le llega" algo porque falta la política de
  lectura para su rol. Mirar RLS antes que la pantalla.
- Las migraciones 037 a 043 son datos de demostración: no aplicarlas en una base real.
- `pg_cron` no está habilitado **(notas, 10/11/2026)**: el vencimiento de checkouts de
  MercadoPago corre solo cuando alguien inicia un pago online.
- `database.types.ts` quedó atrás de las migraciones 079 y 080.
- Si el proyecto de Supabase está pausado, todo falla con errores que parecen de código.

### Histórico por etapas

- Enero 2026: primera versión subida.
- Febrero y marzo 2026: arquitectura modular, PWA, bot de WhatsApp, modo oscuro, multi-consorcio
  con RLS y códigos de invitación, panel de administración, expensas y documentos.
- Abril 2026: multas, proveedores, recordatorios de deuda, MercadoPago inicial, super admin,
  primera auditoría de código.
- Junio 2026: auditoría antes del lanzamiento, roles y onboarding seguro, CI, Sentry, rediseño
  completo ("sistema A"), expensas por coeficiente, cuenta corriente, certificados, pólizas,
  presupuestos, respaldo diario, base de TypeScript.
- Julio 2026: auditoría multi-consorcio, confirmación de correo, plantillas de email, dominio
  propio.
- Septiembre 2026: cobranza conciliable, mora, MercadoPago real, liquidación Ley 941, webhooks
  cerrados sin secreto.
- 11/11/2026: checkouts abandonados fuera de la bandeja, reembolsos y contracargos, headers de
  seguridad.
- 26/11/2026: usabilidad para salir al mercado (primeros pasos del administrador, carga masiva
  de unidades, errores en castellano) y correcciones de la simulación de punta a punta. Último
  commit de código: `7b5cc85`.
- 13/12/2026: se agrega esta sección.

### Pendientes

La lista viva está en `docs/LANZAMIENTO.md`. Lo principal al 26/11/2026, a confirmar antes de
encarar:

- Pasar Supabase a un plan que no se pause, antes de abrir a consorcios reales.
- Cobro de suscripciones (hoy manual).
- `npm audit fix` y reemplazo de `xlsx`.
- Content-Security-Policy y CORS de las edge functions acotado a `APP_URL`.
- Subir logo y firma como archivo (hoy van por URL).
- Separar "Datos del consorcio" en pestañas.
- Un usuario que cambia de consorcio sigue viendo sus expensas del anterior.
- Regenerar `database.types.ts`.
- Borrar las cuentas de demostración dejando una sola de prueba **(notas)**.

### Cómo mantener esta sección

Actualizarla en el mismo commit que cambie algo de lo que cuenta: una decisión nueva con su
motivo, una trampa que aparece, una etapa que se cierra. El estado fino sigue yendo a
`docs/LANZAMIENTO.md`. Poner la fecha y sacar la marca **(notas)** cuando algo se verifique.
