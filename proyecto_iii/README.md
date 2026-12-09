# Proyecto III — Energy Forecast (Trabajo Final)

Previsión de la demanda eléctrica horaria de España para las próximas 24 horas. Una API FastAPI la sirve, un
dashboard Streamlit la muestra, y está desplegada en Render. Amplía el Proyecto II de esta misma entrega
([`../proyecto_ii/`](../proyecto_ii/)): mismo dominio, mismos datos, mismo modelo sklearn y mismo cliente de IA.

**El código del Proyecto III está en su propio repositorio:**
**[github.com/pelayosl/energy_forecast](https://github.com/pelayosl/energy_forecast)**, versión entregada
**[`v1.0.0`](https://github.com/pelayosl/energy_forecast/tree/v1.0.0)**.

| | |
|---|---|
| Dashboard | https://energy-forecast-dashboard-6n6k.onrender.com (la primera visita tarda ~1 min: Render despierta el servicio) |
| API | https://energy-forecast-api-6n6k.onrender.com (documentación interactiva en `/docs`, salud en `/health`) |
| README | [Inicio rápido, ejecución, API, despliegue y limitaciones](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/README.md) |
| Arquitectura | [`ARCHITECTURE.md`](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/ARCHITECTURE.md) y [diagrama del sistema](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/docs/arquitectura_sistema.svg) |
| Versión | [`RELEASE.md`](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/RELEASE.md): contenido y problemas conocidos |
| Uso de IA | [`AI_USAGE.md`](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/AI_USAGE.md) (aceptado y rechazado por paso) y [`AGENTS.md`](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/AGENTS.md) |
| Plan | [`DEVELOPMENT_PLAN.md`](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/DEVELOPMENT_PLAN.md): pasos, decisiones y criterio de cierre de cada uno |

## Por qué un repositorio aparte

El enunciado pide entregar en el mismo repositorio del Proyecto II. El Proyecto III se desarrolló en un repositorio
propio, que parte de una copia de `proyecto_ii/` (commit base
[`591a240`](https://github.com/pelayosl/energy_forecast/commit/591a240)), con su propio CI, su despliegue en Render y
una rama y una PR por fase. El historial de cada paso está en ese repositorio.

## Requisitos del enunciado

| # | Requisito | Dónde se cumple |
|---|---|---|
| 1 | Arquitectura modular y README claro | Capas `domain` / `services` / `infrastructure` / `api` / `cli` y `dashboard` aparte, que solo habla HTTP con la API; [ARCHITECTURE](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/ARCHITECTURE.md) |
| 2 | Procesamiento de datos real | El CSV completo de `dsia-dataset` (2019 en adelante), validado y con las filas rechazadas en cuarentena; en producción se ingiere cada día |
| 3 | Modelo sklearn y/o IA generativa | `HistGradientBoostingRegressor` con *lags* y tiempo previsto (Open-Meteo); explicación con NVIDIA API Catalog detrás de una interfaz, con mock por defecto y como respaldo |
| 4 | Tests y CI | 987 tests (cobertura 98,9 %) y [GitHub Actions](https://github.com/pelayosl/energy_forecast/actions/workflows/ci.yml): tests con cobertura ≥ 80 %, contratos contra Postgres e integración |
| 5 | Dashboard | Streamlit con vista de **producto** (previsión, histórico, explicación) y de **operación** (`/health`, error en vivo frente al de test, deriva, ejecuciones del pipeline) |
| 6 | Despliegue accesible | Render (API + dashboard) con Postgres en Neon, `render.yaml`, smoke test, ensayo de *rollback* y Docker Compose como alternativa local |
| 7 | Exposición | Hecha el 2 de diciembre de 2026 |
| 8 | Política de uso de IA | [`AI_USAGE.md`](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/AI_USAGE.md): herramientas, flujo de trabajo con el agente y, en cada paso, lo aceptado, lo rechazado y los errores del agente |

**Entrega.** El [README](https://github.com/pelayosl/energy_forecast/blob/v1.0.0/README.md) explica cómo entrenar
y predecir, arrancar la API y el dashboard, y da la URL del despliegue. La prueba de que el dashboard usa el backend
real son las líneas del log de la API con el `User-Agent` y el `request_id` del dashboard (sección *API y dashboard*).

## Ejecución diaria

GitHub Actions lanza el pipeline cada día a las 05:00 UTC contra la API desplegada: ingesta del CSV publicado,
reentrenamiento si falta modelo y previsión con explicación. Si falla, lo reintenta a las 08:00 UTC.
