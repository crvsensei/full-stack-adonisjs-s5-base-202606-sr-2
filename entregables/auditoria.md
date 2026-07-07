# Auditoría de documentación

Auditoría realizada sobre el repositorio `full-stack-adonisjs-s5-base-202606-sr-2` (julio 2026).

| Tipo de documentación | Estado | Ubicación | Observaciones |
|---|---|---|---|
| README de proyecto | Parcial | `README.md`, `backend/README.md`, `frontend/.env.example`, `backend/.env.example` | El README raíz cubre requisitos, variables de entorno, migraciones y arranque de backend y frontend. No existe `frontend/README.md` ni guía de build/producción del SPA. |
| Descripción de la arquitectura general | Parcial | `README.md`, `backend/README.md`, `docs/PRD.md`, `docs/README.md` | Hay esquema de carpetas del monorepo y estructura del backend, pero no hay documento de arquitectura técnica ni diagramas (C4, secuencia, etc.). `docs/README.md` indica que ADRs y diagramas se añadirán en sesiones posteriores. |
| Documentación de la API o de los Endpoints | Parcial | `README.md`, `openspec/specs/authentication/spec.md`, `openspec/specs/users/spec.md` | Existe tabla de endpoints en el README y specs OpenSpec con escenarios GIVEN/WHEN/THEN. No hay OpenAPI/Swagger ni documentación formal de payloads, códigos de error y contratos de respuesta fuera de las specs. |
| Docstrings y comentarios significativos en código | Parcial | `backend/app/controllers/`, `backend/app/validators/`, `backend/app/transformers/`, `backend/app/middleware/` | Los controllers, validators y transformers del backend incluyen JSDoc con ruta HTTP y propósito. El frontend (`frontend/src/`) no tiene docstrings ni comentarios significativos en servicios, páginas ni componentes. |
| Decisiones técnicas registradas (ADRs) | Ausente | — | No hay carpeta ni archivos ADR en el repositorio. `docs/README.md` menciona ADRs como material futuro, pero ningún registro justifica decisiones como SQLite, access tokens o el flujo OpenSpec. |
| Guía operacional | Ausente | — | Solo hay instrucciones de desarrollo local en `README.md`. No existe documentación de despliegue, variables de producción, monitorización ni troubleshooting de incidencias típicas. |
| Convenciones de código del proyecto | Parcial | `CLAUDE.md`, `backend/README.md`, `openspec/config.yaml` | Convenciones del backend (controllers, VineJS, transformers, subpath imports) están documentadas. No existe `AGENTS.md` (referenciado en `CLAUDE.md` como pendiente de S3) ni convenciones explícitas del frontend. |
| Especificación OpenSpec | Desactualizada | `openspec/specs/users/spec.md`, `openspec/specs/authentication/spec.md`, `openspec/config.yaml` | `users/spec.md` declara implementado `GET /api/v1/users/active`, pero no hay ruta en `backend/start/routes.ts` ni método en `users_controller.ts`. La spec de `authentication` está alineada; `GET /api/v1/health` existe en código pero no tiene spec OpenSpec. |

## Top 3 carencias que más duelen

1. **Divergencia OpenSpec ↔ código (`GET /api/v1/users/active`).** La spec afirma que el endpoint está implementado, pero no existe en rutas ni controller. En un flujo spec-driven esto rompe la confianza en la fuente de verdad y puede llevar a implementar, testear o integrar algo que no está disponible.
2. **Ausencia de ADRs.** Decisiones como access tokens, SQLite, transformers o el propio flujo OpenSpec no tienen registro de contexto ni alternativas descartadas. Sin ADRs, cada incorporación al equipo repite debates ya resueltos y el “por qué” se pierde con el tiempo.
3. **Sin guía operacional.** El repo permite arrancar en local, pero no documenta despliegue, variables de producción ni incidencias típicas. Eso bloquea la operación real del sistema y deja al equipo dependiente de conocimiento tácito cuando algo falla fuera de desarrollo.

## Top 3 cosas que ya están bien

1. **README raíz de arranque.** Cubre requisitos, `.env`, migraciones y comandos de backend y frontend con suficiente detalle para que alguien nuevo levante el proyecto sin preguntar. Tocarlo con poco valor añadido arriesga romper un onboarding que ya funciona.
2. **Specs OpenSpec de autenticación.** `openspec/specs/authentication/spec.md` está alineada con el código y usa escenarios verificables (GIVEN/WHEN/THEN). Es una base sólida del contrato de la API; conviene extender ese patrón antes que reescribir lo que ya cuadra.
3. **Convenciones y docstrings del backend.** `CLAUDE.md`, `backend/README.md` y los JSDoc de controllers/validators/transformers dejan claro dónde va la lógica, cómo validar y cómo serializar. El código backend ya sigue esas reglas de forma consistente; documentar el frontend puede esperar sin frenar el trabajo actual.


##Qué aportan los distintos formatos de documentación?
1. **C4** Aporta una vista de mayor a menor nivel de especificidad sobre el objetivo de un proyecto y sus decisiones de arquitectura
2. **ADR** Genera una bitácora ordenada de las decisiones tomadas en un proyecto. Salva vidas.
3. **spec openAPI** Aporta un contrato claro a quienes van a consumier una API sobre cómo opearla y qué recibirán de ella.