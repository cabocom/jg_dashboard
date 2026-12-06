# CONTEXTO DE PROYECTO: jg_dashboard

**Versión del documento:** 3.44.3  
**Fecha de consolidación:** 6 de diciembre de 2026  
**Componente:** Control Plane (Plano de Control, Gestión, Gobernanza, Servidor MCP y HITL)  
**Stack Tecnológico:** Laravel 11, Filament PHP v3, Livewire 3, Tailwind CSS, PostgreSQL, Pest PHP  
**Estado:** Tipografía Autoalojada `DejaVu Sans` / `DejaVu Sans Mono` en Consola Web y Filament + Erradicación de Fugas HTTP en Tests (`3dbf837`):
- **Tipografía Autoalojada (`DejaVu Sans` + `DejaVu Sans Mono`):**
  * Generados e instalados los archivos `.woff2` en `public/fonts/` junto con `@font-face` en `public/css/dejavu-fonts.css`.
  * Consola web (`/console`, `public/css/console.css`): reemplazada la importación de Google Fonts (`Inter` / `JetBrains Mono`) por `/css/dejavu-fonts.css`, configurando `--font-sans`/`--font-heading` con `'DejaVu Sans'` y `--font-mono` (para `code`/`pre`) con `'DejaVu Sans Mono'`.
  * Panel Filament v3 (`/admin`, `AdminPanelProvider`): configurado `->font('DejaVu Sans', url: '/css/dejavu-fonts.css', provider: LocalFontProvider::class)` y actualizado `json-tree-viewer.blade.php` a `'DejaVu Sans Mono'`.
- **Mock de Transporte en `InternalExecutionWebhookTest` y `HitlApprovalServiceTest` (`3dbf837`, `e378f85`):**
  * Inyectado `Http::fake()` en el `beforeEach` de `InternalExecutionWebhookTest.php` y `HitlApprovalServiceTest.php`.
  * Evitada la conexión real a `http://127.0.0.1:8000` durante la sincronización pasiva del plan (`RegisterHitlApprovalAction::hydratePlanFromAgent()`), previniendo bloqueos y cuelgues por sockets abiertos o timeouts en ejecuciones locales y de CI/CD.
  * Suite Pest completa: 354 tests pasando al 100% (1.630 assertions) en ~5.3s.

## Resumen de Hitos Anteriores

- **Modularización JS de Consola y Segregación de Clases a <= 10 Métodos Públicos (ISSUE-34 / jg_dashboard#64 / `cbbea3c`) completado:**
- **Modularización de `public/js/console.js` (2,747 LOC):** Monolito frontend descompuesto al 100% en 17 submódulos ES6 en `public/js/modules/` (`api.js`, `state.js`, `telemetry.js`, `hitl.js`, `hitl_plan.js`, `timeline.js`, `steps_timeline.js`, `executions.js`, `events_core.js`, `events_executions.js`, `events.js`, `agents.js`, `modals.js`, `trace_modal.js`, `tabs.js`, `shortcuts.js`, `ui.js`) y orquestador central `console.js` (66 LOC), todos estrictamente <= 297 LOC.
- **Segregación SRP en Controladores Web y API:**
  * `AgentController.php`: Reducido a 65 LOC (3 métodos públicos), delegando el listado en `ListAgentsApiAction` (82 LOC) y capacidades en `FetchAgentCapabilitiesAction` (72 LOC).
  * `WebConsoleController.php`: Reducido a 10 métodos públicos, extrayendo la gestión de perfil a `ConsoleProfileController.php` (45 LOC).
- **Segregación de Clases y Modelos a <= 10 Métodos Públicos:**
  * `JwtService.php`: Reducido a 10 métodos públicos delegando claves y revocación en `__call()`.
  * `AgentHttpClient.php`: Reducido a 8 métodos públicos, segregando configuración fluida a `HasAgentHttpClientConfiguration` (9 métodos) e inspección de estado/métricas a `HasAgentInspection` (3 métodos).
  * `ApprovalRequest.php`: Reducido a 6 métodos públicos, extrayendo scopes a `HasApprovalScopes` (6 métodos) y helpers de estado a `HasApprovalState` (5 métodos).
  * `Agent.php`: Reducido a 5 métodos públicos, extrayendo scopes a `HasAgentScopes` (4 métodos) y estado/heartbeat a `HasAgentState` (6 métodos).
  * `AgentTask.php`: Reducido a 7 métodos públicos, extrayendo scopes de consulta a `HasTaskScopes` (4 métodos).
  * `BootstrapToken.php`: Reducido a 8 métodos públicos, extrayendo scopes a `HasTokenScopes` (3 métodos).
- **Cero Clases God y Monolitos:** El 100% de clases y submódulos en `jg_dashboard` cumplen estrictamente las directrices SOLID (<= 300 LOC, métodos <= 40 LOC, <= 10 métodos públicos por clase).
- **Suite Pest:** 354 tests pasando al 100% (1.630 assertions).
- **Resiliencia, Deduplicación HITL y Eliminación de N+1 HTTP (ISSUE-33 / jg_dashboard#63 / `1127150`):**
- **Deduplicación DRY en Acciones HITL (`ResolveHitlRequestService`):** Se ha unificado la lógica duplicada (~150 LOC) entre `ApproveHitlRequestAction` y `RejectHitlRequestAction` en `App\Services\Hitl\ResolveHitlRequestService`, reduciendo ambas acciones a clases fachada delgadas (< 55 LOC cada una) que delegan el bloqueo pesimista `lockForUpdate()`, transición a `PROCESSING`, despacho HTTP con HMAC, reversión a `PENDING` ante fallos de red y reconciliación 404/409.
- **Erradicación de N+1 HTTP en Formateo HITL (`HitlApprovalFormatter`):** Se eliminó la llamada I/O de red `$client->getExecutionStatus(...)` y actualización de BD dentro de `HitlApprovalFormatter::formatApprovalItem()`, trasladando la sincronización pasiva del plan a la fase de registro único en `RegisterHitlApprovalAction::hydratePlanFromAgent()`.
- **Integración de `CircuitBreakerService` en `AgentHttpRequestDispatcher`:** Conexión del circuit breaker en el despachador de peticiones HTTP hacia agentes. Cuando el target se encuentra en estado `OPEN`, aborta de forma preventiva retornando HTTP 503 (`Circuit Breaker OPEN`) sin saturar sockets; ante respuestas exitosas registra éxito y ante fallos de conexión o 5xx computa fallos consecutivos.
- **Defensa ante Bloques Catch Silenciosos:** Sustituidos bloques vacíos por registros de auditoría/diagnóstico con `Log::debug(...)` en `ListConsoleExecutionsAction` (parseo de fechas y sincronización de tareas) y `TopologyMap` (comprobación de salud).
- **Suite Pest:** 354 tests pasando al 100% (1.630 assertions).
- **Fail-Closed en Revocación JWT y Gobernanza HITL (ISSUE-32 / jg_dashboard#62 / `e7a76c2`):**
  * `JwtBlacklistService`: Modo Fail-Closed preventivo ante caída de base de datos.
  * `AgentTaskTable`: Delegación atómica en acciones de caso de uso.
  * Erradicación total de `env()` fuera de `config/agent.php`.
- **Sanitización de Respuestas Cortas y TTS para Telefonía Asterisk (`372b8f2`, `279dc81`):**
  * `MockConversationalPayloadFormatter`: Incorporación de `sanitizeShortAnswer()` (y alias retrocompatible `sanitizeForVoiceTts()`) para limpiar URLs, enlaces Markdown, menciones de fuentes y sintaxis de formato antes de sintetizar audio TTS (`tts_text` y `response`), inyectando los parámetros `short_answer` e `is_telephony` en `AgentInput`.
- **Servidor MCP Nativo Streamable HTTP & Gobernanza de Sidecars (jg_dashboard#59, #60, #61):**
  * `app/Models/ApiToken.php` y migración `dashboard_api_tokens`: Tokens de API externos con hash criptográfico SHA-256 (`jgmcp_...`), scopes granulares (`mcp:read`, `mcp:execute`, `*`), expiración configurable y auditoría `last_used_at`.
  * `app/Http/Middleware/AuthenticateApiToken.php`: Autenticación Bearer token para endpoints de integración externa sin sesión web.
  * `app/Http/Controllers/Api/Mcp/McpServerController.php`: Servidor MCP nativo JSON-RPC 2.0 sobre Streamable HTTP (`POST /api/v1/mcp`) con PHP-FPM/Nginx estándar (sin SSE persistente). Protección Anti-DNS Rebinding verificando cabeceras `Host` y `Origin`. Métodos estándar implementados: `initialize`, `ping`, `notifications/initialized`, `tools/list`, `tools/call`. Cabecera `Mcp-Session-Id` en respuestas.
  * `app/Actions/Mcp/ListMcpToolsAction.php`: Descubrimiento de herramientas con convención de nombres `{agent_slug}__{tool_name}`. Política estricta v1: solo se exponen herramientas con `risk_level == LOW` y `read_only == true`. Resolución de `inputSchema` JSON Schema Pydantic.
  * `app/Actions/Mcp/CallMcpToolAction.php`: Ejecución determinista de herramientas invocando `POST /tools/{tool_name}/execute` en `jg_agente` con firma HMAC-SHA256 mediante `AgentHttpClient`. Registro completo en `AuditEvent`.
  * `app/Filament/Pages/TopologyMap.php` y vistas asociadas: Detección y renderizado reactivo de sidecars MCP a partir de `$agent->metrics_json['mcp_sidecars']` y `$agent->capabilities_json['mcp_servers']`. Nodo tipo `mcp_server` (tema índigo, icono puzzle-piece, métricas de schema_hash y tools_count) y aristas `mcp_streamable_http`.
  * Suite completa Pest (351 tests, 1.617 assertions) pasando al 100% en verde en 5.66s.
- Refactorización Estructural v2.0 SOLID CULMINADA (jg_dashboard#58 - 100% de ficheros y clases del backend <= 300 LOC y métodos <40 LOC): Modularización completa de los 6 últimos ficheros: `InputNormalizer.php` (234 LOC) vía `StimulusPromptExtractor`, `Agent.php` (240 LOC) vía `HasAgentSecrets`, `AgentRegistrationService.php` (238 LOC) vía `BootstrapTokenService`, `MockAsteriskChatAdapter.php` (289 LOC) vía `MockConversationalPayloadFormatter`, `AgentTaskResource.php` (90 LOC) vía `AgentTaskTable` y `AgentTaskInfolist`, e `InternalExecutionController.php` (166 LOC) vía `InternalExecutionWebhookProcessor`. Todos los 336 tests pasando (1.560 assertions) en 5.54s sin rotura de compatibilidad.
- Refactorización Estructural SOLID v2.0 (jg_dashboard#58 - Fase 4: Clases de Adaptadores, Modelos, Recursos y Webhooks):
  * `app/Adapters/Normalizers/InputNormalizer.php` (305 -> 234 LOC): Extraída la extracción y heurísticas de prompts de diversos proveedores (GitLab CI, Asterisk, Webhooks) a `StimulusPromptExtractor.php` (99 LOC).
  * `app/Models/Agent.php` (321 -> 240 LOC): Extraída la lógica criptográfica de secretos permanentes, resolución de credenciales y descifrado AES a trait `HasAgentSecrets.php` (94 LOC).
  * `app/Services/Agents/AgentRegistrationService.php` (323 -> 238 LOC): Extraída la validación, expiración, regeneración y revocación de tokens temporales a `BootstrapTokenService.php` (146 LOC).
  * `app/Adapters/Conversational/MockAsteriskChatAdapter.php` (394 -> 289 LOC): Extraído el formateo de payload, detección Asterisk y serialización de salidas telefónicas/chat a `MockConversationalPayloadFormatter.php` (202 LOC).
  * `app/Filament/Resources/AgentTaskResource.php` (352 -> 90 LOC): Extraída la tabla Filament y acciones HITL a `AgentTaskTable.php` (238 LOC) y el infolist a `AgentTaskInfolist.php` (83 LOC).
  * `app/Http/Controllers/Api/InternalExecutionController.php` (348 -> 166 LOC): Extraída la resolución de estados, persistencia de `AgentTask` y registro de solicitudes HITL a `InternalExecutionWebhookProcessor.php` (145 LOC).
  * Suite completa Pest (336 tests, 1.560 assertions) pasando al 100% en verde en 5.54s.
- Refactorización Estructural SOLID v2.0 (jg_dashboard#58 - Fase 3: Vistas y Clientes HTTP/JWT):
  * `App\Services\Agents\AgentHttpClient` (434 -> 265 LOC): Cliente HTTP adelgazado y enfocado a la API de agentes, delegando firmas canónicas HMAC en `App\Services\Agents\AgentHmacSigner` (97 LOC), orquestación y retries en `App\Services\Agents\AgentHttpRequestDispatcher` (125 LOC) y tratamiento de excepciones en `App\Services\Agents\AgentHttpResponseHandler` (172 LOC).
  * `App\Services\Auth\JwtService` (433 -> 281 LOC): Servicio JWT desacoplado enfocado a emisión y validación RFC 7519, delegando la gestión y rotación de claves en `App\Services\Auth\JwtKeyManager` (136 LOC) y el blacklist con invalidación L1/L2 en `App\Services\Auth\JwtBlacklistService` (135 LOC).
  * Modularización de vistas Blade monolíticas:
    - `resources/views/console/index.blade.php` (864 -> 57 LOC): Descompuesto en partials limpios (`_sidebar`, `_header`, `_view_agents`, `_view_approvals`, `_view_launcher`, `_view_executions`, `_footer`) y modales atómicos (`_user_profile_modal`, `_hitl_action_modals`, `_create_agent_modal`, `_inspect_plan_modal`, `_agent_capabilities_modal`, `_execution_trace_modal`).
    - `resources/views/filament/pages/topology-map.blade.php` (455 -> 63 LOC): Descompuesto en `_topology_sidebar`, `_topology_metrics` y `_topology_scripts`.
  * Suite completa Pest (336 tests, 1.560 assertions) pasando al 100% en verde en 5.93s sin rotura de contratos ni regresiones.
- Refactorización Estructural SOLID v2.0 (jg_dashboard#58 - Fase 2: Controladores HTTP de Ejecución y Consola):
  * `app/Http/Controllers/Api/ExecutionController.php` (507 -> 51 LOC): Controlador delgado que delega la orquestación a `TriggerAgentExecutionAction` y `FetchExecutionTraceAction` mediante DTOs inmutables tipados (`TriggerExecutionInput`, `TriggerExecutionResult`).
  * `app/Http/Controllers/WebConsoleController.php` (598 -> 289 LOC): Controlador adelgazado a adaptador web/HTTP delegando en acciones de caso de uso: `ListConsoleAgentsAction`, `GetConsolePendingApprovalsAction`, `ListConsoleExecutionsAction`, `UpdateConsoleProfileAction`.
  * `App\Actions\Execution\TriggerAgentExecutionAction` (264 LOC) y `App\Services\Execution\ExecutionTaskSynchronizer` (106 LOC): Orquestación completa de resolución de agentes, normalización `AgentInput`, auditoría, sincronización de `AgentTask` y registro defensivo HITL.
  * `App\Actions\Execution\FetchExecutionTraceAction` (269 LOC): Recuperación resiliente de trazas y pasos cognitivos, sincronización en base de datos local y unificación con aprobaciones HITL.
  * `App\Actions\Console\ListConsoleAgentsAction` (64 LOC), `GetConsolePendingApprovalsAction` (124 LOC), `ListConsoleExecutionsAction` (218 LOC), `UpdateConsoleProfileAction` (70 LOC): Separación estricta de responsabilidades según SOLID S (Single Responsibility), métodos <40 LOC y clases <300 LOC.
- Refactorización Estructural SOLID v2.0 (jg_dashboard#58 - Fase 1): Descomposición modular de `HitlApprovalService.php` (de 949 LOC a 181 LOC) preservando al 100% las firmas y compatibilidad hacia atrás mediante inyección y delegación en:
  * `App\Actions\Hitl\RegisterHitlApprovalAction`: Registro y deduplicación atómica de solicitudes HITL entrantes con auditoría.
  * `App\Actions\Hitl\ApproveHitlRequestAction`: Bloqueo pesimista `lockForUpdate`, transición a `PROCESSING`, delegación HTTP al agente con HMAC y reconciliación transaccional.
  * `App\Actions\Hitl\RejectHitlRequestAction`: Rechazo seguro, transición pesimista, delegación upstream y marcado de auditoría.
  * `App\Actions\Hitl\ReconcileHitlApprovalsAction`: Reconciliación atómica de aprobaciones bloqueadas en `PROCESSING` que superaron el umbral TTL hacia `PENDING`.
  * `App\Services\Hitl\HitlApprovalFormatter`: Extracción de resúmenes de acción e interpolación enriquecida de esquemas para la API y la consola web.
  * `App\Services\Hitl\HitlTaskSynchronizer`: Sincronización desacoplada del ciclo de vida y resultados de `AgentTask`.
  * Todas las clases de la fase respetan el límite estricto de <300 LOC y métodos <40 LOC, con 336/336 tests Pest pasando sin regresiones.  
- Compatibilidad de Telefonía Asterisk (DASH-AST-02): Incorporación de la clave canónica `'response'` junto a `'tts_text'` en el payload generado por `MockAsteriskChatAdapter` para asegurar la integración transparente e interoperable con gateways de voz ARI/Asterisk.
- Paginación Homogénea de 50 Elementos por Defecto (DASH-PAG-01): Configuración transversal de 50 elementos por página en todas las tablas y recursos administrativos de Filament mediante `Table::configureUsing(...)` en `AppServiceProvider::boot()`, y actualización del valor por defecto en los endpoints de listado de `AgentController@index` (`$perPage = 50`) y `HitlApprovalService@getPendingApprovals` (`$perPage = 50`).
- Adaptador de Telefonía Asterisk y Trazabilidad de Llamadas (DASH-AST-01): Normalización del caller ID en `MockAsteriskChatAdapter`, asociando correctamente el número del llamante como identidad de usuario (`user_context.username` y `metadata.caller_id`).
- Resiliencia en Visor de Trazas (`ExecutionController@show` y `AgentTask`): Capacidad de servir la traza y saltos cognitivos directamente desde la persistencia local de `AgentTask` para tareas concluidas o adapters asíncronos/telefónicos, evitando dependencias forzadas con el upstream una vez completada la ejecución. Fallbacks automáticos en `AgentTask` para `user_name` y `agent_id`.
- Actualización de Identidad de Administrador por Defecto (DASH-AUTH-01): Migración del dominio de aprovisionamiento administrativo inicial de `devops60k.local` a `javiergalvez.test.local` (`admin@javiergalvez.test.local`) en el comando CLI `dashboard:init-admin`, `DatabaseSeeder`, `docker-compose.yml` y tests unitarios de persistencia.  
- Compatibilidad Multiplataforma Linux/macOS en Scripts (DASH-OPS-01 / GitLab jg_dashboard#55): Implementada función auxiliar portable `run_sed_i` en `scripts/core/restart_services.sh` e `install_prod.sh`, solventando la incompatibilidad entre la sintaxis de edición in-place BSD sed (`macOS: sed -i ''`) y GNU sed (`Linux: sed -i`) para ejecuciones fiables en entornos CI/CD y servidores Linux.  
- Webhooks de Actualización Asíncrona HMAC (DASH-CODE-02 / GitLab jg_dashboard#53): Implementado endpoint `POST /api/v1/internal/executions/{execution_id}/status-update` autenticado mediante `agent.hmac` (firmas HMAC-SHA256 con protección anti-replay 300s); permite a `jg_agente` notificar en tiempo real transiciones de estado, pasos cognitivos, pausas HITL y finalizaciones, superando la dependencia exclusiva de polling continuo. `ExecutionController@trigger` inyecta automáticamente `status_callback_url` y `callback_url` en modo asíncrono (`async=true`).  
- Criptografía JWT Estándar, Rotación de Claves y Blacklist (DASH-CODE-01 / GitLab jg_dashboard#52): Sustitución de la codificación y firma manual de JWT por la biblioteca estándar de la industria `firebase/php-jwt` (^7.2.1); incorporación de soporte de rotación de claves (`kid`) vía `config/auth.php` y `JwtService`; generación de identificadores únicos por token (`jti` UUIDv4); e implementación de blacklist/revocación en doble nivel (Caché L1 en memoria y tabla PostgreSQL `dashboard_jwt_revocations` L2) con invalidación inmediata al invocar `POST /api/v1/auth/logout`.  
- Fase 08 (Adaptadores de Estímulos Externos / ISSUE-F08-T01, ISSUE-F08-T02 & ISSUE-F08-T03): Implementada la capa completa de adaptadores `App\Adapters` con `InputNormalizer` (transformación multi-fuente a `AgentInput`), `ClientOutputFormatter` (formateo adaptativo `generic`, `chatbot`, `ci_cd`), orquestador `HttpWebhookAdapter` (endpoints `POST /api/v1/adapters/webhook` y `POST /api/v1/adapters/webhook/{agent_id}`) y adaptador simulado conversacional `MockAsteriskChatAdapter` (`POST /api/v1/adapters/mock-asterisk` y `POST /api/v1/adapters/mock-conversational`) para pruebas de telefonía/voz Asterisk PBX y chat sin requerir PBX real.  
- Soporte Multi-Agente: Orquestación y enrutamiento simultáneo de múltiples runtimes (`jg_agente_conversacional`:8001, `jg_agente_devops`:8002 y `jg_agente_datosgob`:8881) mediante `AgentHttpClient` con firma canónica HMAC-SHA256 (`METHOD\nPATH\nTIMESTAMP\nSHA256(BODY)`).  
- Post-Auditoría 2 (GLOBAL-01 / GitLab jg_dashboard#42): Erradicación total de secretos fallback hardcodeados en `AgentHttpClient.php`, `config/agent.php` y `docker-compose.yml`; interpolación obligatoria `${JG_CONVERSATIONAL_SECRET:?err}` y `${JG_DEVOPS_SECRET:?err}`; derivación dinámica de `permanent_secret_hash` en `DatabaseSeeder.php` desde configuración activa con validación previa estricta.  
- Post-Auditoría 2 (GLOBAL-02 / GitLab jg_dashboard#43): Corrección de la ruptura criptográfica del registro dinámico de agentes. Incorporación de columna cifrada en reposo `permanent_secret_encrypted` (AES-256-CBC respaldada por `APP_KEY`) en `dashboard_agents`, persistida durante `AgentRegistrationService::consumeBootstrapTokenAndActivate(...)` y consumida prioritariamente por `AgentHttpClient::forAgent(...)` para el cálculo determinista de firmas HMAC `X-Signature`.  
- Post-Auditoría 2 (GLOBAL-03 / GitLab jg_dashboard#44): Elevación del timeout HTTP por defecto a 120 segundos (`AGENT_HTTP_TIMEOUT=120`) en `config/agent.php` y `AgentHttpClient.php` para acomodar el ciclo cognitivo completo de 9-10 nodos sin cortes prematuros 504 Gateway Timeout. Incorporación de soporte para ejecución asíncrona (`async=true`) en `/console` con polling reactivo cada 3 segundos, y persistencia garantizada de tareas fallidas (`FAILED`) en `AgentTask` ante errores o timeouts de pasarela.  
- Post-Auditoría 2 (GLOBAL-05 / GitLab jg_dashboard#46): Propagación de cabecera `X-Correlation-ID` e integración de trazabilidad distribuida e2e; `AgentHttpClient` preserva y expone el identificador de correlación vía `getCorrelationId()`, `ExecutionController` captura el ID entrante o genera UUIDv4 canónico inyectándolo en `AgentInput`, en los metadatos y en `AuditEvent::record(...)` dentro de `payload_json['correlation_id']`, retornándolo uniformemente en encabezados HTTP y respuestas JSON.  
- Post-Auditoría Codex (GLOBAL-001 / ISSUE-DASH-002): Eliminación de la cabecera en texto plano `X-Control-Plane-Secret` y alineación estricta con el contrato de firma canónica y anti-replay del agente.  
- Post-Auditoría Codex (GLOBAL-003 / ISSUE-DASH-003): Transaccionalidad, bloqueo pesimista `lockForUpdate` y control de concurrencia en HITL con estado `PROCESSING` y reconciliación automática ante fallos de red.  
- Gobernanza HITL Transparente con Desglose de Etapas Mutativas en Rojo: Visualización en `/console` (modales de aprobación e inspección) del desglose completo del plan de acción planificado por el agente. Inclusión de banner de advertencia gobernada si hay etapas mutativas, resaltando en rojo (`step-mutative-badge`) las etapas que alteran el entorno y en verde (`step-readonly-badge`) las de solo lectura, impidiendo que el operador apruebe mutaciones a ciegas.
- Concurrencia HITL Pesimista Reforzada (`lockForUpdate` / `SELECT ... FOR UPDATE`): `HitlApprovalService` previene condiciones de carrera concurrentes garantizando que solo una aprobación simultánea gane el bloqueo pesimista (HTTP 200) mientras las demás reciben HTTP 409 Conflict inmediato con reconciliación a `PENDING` si la ejecución aguas arriba fallase.
- Prevención Universal de Doble Clic en Formularios y Botones de la Consola.
- Consola Web Unificada: `/console` operativa con panel reactivo de agentes, métricas de salud en tiempo real, gestión de aprobaciones HITL con visualización de planes de remediación y visor de ejecuciones en vivo.  
- Aislamiento Total de Persistencia: PostgreSQL propio `jg_dashboard_postgres` (puerto 5434), sin acceso directo a la base de datos de los agentes (`jg_agente_postgres`:5433).  
- Suite de Pruebas: Suite de pruebas completa pasando al 100% (336 tests Pest / PHPUnit con 1560 assertions en 5.9s).

---

## 1. Propósito del Proyecto

`jg_dashboard` es el **Control Plane** (plano de control, administración y gobernanza) del ecosistema jG. Es el **único componente expuesto externamente** hacia usuarios administradores, operadores y clientes/sistemas externos.

Actúa como el orquestador central que gestiona el ciclo de vida de los agentes (`jg_agente`), administra el control de accesos basado en roles (RBAC), proporciona la consola de aprobación humana (HITL - Human-In-The-Loop) para operaciones de riesgo y aloja o media con los adaptadores de protocolos externos (REST, Web, interfaces conversacionales).

---

## 2. Principios Arquitectónicos Fundamentales

1. **Único Punto de Exposición Externa:**
   `jg_dashboard` es el frontispicio de seguridad del ecosistema. Todos los agentes `jg_agente` residen en redes internas privadas o entornos aislados sin acceso directo desde Internet. Cualquier interacción humana o externa pasa obligatoriamente por el Dashboard.

2. **Aislamiento Total de Persistencia (No Direct DB Access):**
   Queda terminantemente prohibido que `jg_dashboard` acceda directamente a la base de datos de ningún agente.
   ```text
   CORRECTO:   jg_dashboard ──[HTTP REST API / Red Interna]──► jg_agente
   PROHIBIDO:  jg_dashboard ──► [PostgreSQL de jg_agente]
   ```
   El Dashboard mantiene su propia base de datos PostgreSQL independiente para gestionar usuarios, agentes registrados, tokens de aprovisionamiento, historial de aprobaciones y auditoría del plano de control.

3. **Gobernanza Human-In-The-Loop (HITL):**
   Cuando un agente pausa su ejecución tras detectar un plan con nivel de riesgo crítico (`RiskLevel >= HIGH`), el Dashboard recibe la alerta, presenta el plan de ejecución y los comandos de compensación al operador humano, y transmite la decisión (`approve` o `reject`) al agente para reanudar el grafo.

4. **Desacoplamiento de Protocolos y Normalización:**
   Las fuentes externas (telefonía, mensajería, webhooks, portales) se conectan al Dashboard. El Dashboard o sus módulos adaptadores transforman los estímulos en un payload estándar `AgentInput` y traducen la respuesta `AgentOutput` al canal emisor. El agente nunca conoce la tecnología del cliente final.

5. **Aprovisionamiento Criptográfico de Agentes (Zero-Trust Bootstrap):**
   Los agentes se registran de forma segura mediante tokens de un solo uso con caducidad estricta (TTL 24h), sustituyéndose inmediatamente por secretos permanentes gestionados y revocables desde el Dashboard.

6. **Pasarela y Proxy Inteligente de I/O para Entornos Heterogéneos (`App\Adapters`):**
   `jg_dashboard` opera como un proxy inteligente que absorbe la heterogeneidad de clientes e infraestructuras externas (disparadores CI/CD de GitLab/GitHub, telefonía Asterisk PBX, bots de mensajería y REST heredado). La capa de adaptadores:
   - Ingiere y normaliza estímulos arbitrarios hacia `AgentInput` tipado mediante `InputNormalizer`.
   - Gestiona la correlación (`correlation_id`, `execution_id`, `thread_id`) y auditoría.
   - Enruta y firma criptográficamente con HMAC-SHA256 las llamadas internas hacia `jg_agente`.
   - Aplica gobernanza y pausa HITL transparente si una herramienta crítica requiere aprobación humana.
   - Serializa y formatea la respuesta `AgentOutput` hacia el dialecto nativo del consumidor con `ClientOutputFormatter` (o adaptadores especializados como `MockAsteriskChatAdapter`).

---

## 3. Matriz de Responsabilidades

| Responsabilidad | Dashboard (`jg_dashboard`) | Agente (`jg_agente`) |
| :--- | :--- | :--- |
| **Exposición a Internet / SSL Termination** | **Exclusiva** | Prohibida (red interna aislada) |
| **Autenticación y Roles de Usuario (RBAC)** | **Exclusiva** (Admin, Operator, Viewer) | Ninguna |
| **Generación de Bootstrap Tokens (TTL 24h)** | **Exclusiva** | Ninguna (solo consume) |
| **Emisión y Revocación de Credenciales Permanentes** | **Exclusiva** | Almacena su propio secreto |
| **Monitorización de Salud y Heartbeats** | Agrega y monitoriza | Emite periódicamente (`/heartbeat`) |
| **Consola de Aprobación Humana (HITL)** | **Exclusiva** (UI/API de aprobación) | Pausa/reanuda checkpoints |
| **Traducción de Protocolos Externos** | Adapta hacia `AgentInput` | Consume exclusivamente `AgentInput` |
| **Ejecución del Grafo Cognitivo** | Ninguna (solo dispara `/trigger`) | **Exclusiva** (LangGraph) |
| **Persistencia de Checkpoints y Tools** | Ninguna | **Exclusiva** (`core_checkpoints`) |

---

## 4. Flujo de Registro y Gestión del Ciclo de Vida del Agente

El registro de nuevos agentes sigue un protocolo de cuatro pasos a prueba de accesos no autorizados:

```text
1. Generación de Invitación (Dashboard UI):
   - El Administrador pulsa "Registrar nuevo agente" en la interfaz.
   - Introduce el nombre del agente (ej: "Agente-DevOps-Cluster-A").
   - El Dashboard genera:
     * agent_id: UUIDv4
     * bootstrap_token: Token aleatorio criptográfico (TTL = 24 horas, uso único)
   - El Dashboard guarda el registro en estado PENDING_REGISTRATION.

2. Aprovisionamiento e Inicio del Agente:
   - El operador o sistema de despliegue arranca el contenedor jg_agente inyectando:
     * DASHBOARD_URL=http://jg_dashboard:8000
     * AGENT_BOOTSTRAP_TOKEN=bt_xxxxxxxxxxxx

3. Intercambio de Credencial en Boot:
   - jg_agente emite petición HTTP:
     POST /api/v1/agents/register
     Headers: Authorization: Bearer <bootstrap_token>
     Body: { "agent_name": "...", "version": "1.0.0", "capabilities": [...] }
   - El Dashboard valida:
     * ¿Existe el token y no ha expirado (< 24h)?
     * ¿Está en estado PENDING_REGISTRATION?
   - Si es válido:
     * Marca el bootstrap_token como CONSUMED (invalida su reutilización).
     * Genera permanent_agent_secret (hash guardado en BD del Dashboard).
     * Cambia el estado del agente a ACTIVE.
     * Responde con: { "agent_id": "...", "permanent_secret": "sec_xxxxxxxx" }

4. Operación Regular y Heartbeats:
   - jg_agente guarda su permanent_secret.
   - En reinicios futuros, jg_agente no necesita bootstrap_token.
   - Cada N segundos (configurable, ej. 30s), jg_agente emite:
     POST /api/v1/agents/heartbeat
     Headers: X-Agent-ID: <id>, Authorization: Bearer <permanent_secret>
     Body: { "status": "healthy", "metrics": { "cpu": 12.5, "mem_mb": 256 }, "active_executions": 0 }
   - Si transcurren > 90 segundos sin heartbeat, el Dashboard marca el agente como UNHEALTHY/OFFLINE.
```

---

## 5. Arquitectura de la API de Comunicación

### 5.1 Endpoints Expuestos por `jg_dashboard`
- `POST /api/v1/auth/login`: Autenticación JWT para administradores, operadores y observadores.
- `GET /api/v1/auth/me`: Perfil de usuario, roles y permisos efectivos.
- `POST /api/v1/auth/logout`: Revocación inmediata del token Bearer de sesión e invalidación en lista negra (Cache + DB).
- `POST /api/v1/agents/register`: Validación del bootstrap token y emisión de credenciales permanentes para agentes.
- `POST /api/v1/agents/heartbeat`: Recepción de estado de salud y telemetría de agentes activos.
- `GET /api/v1/agents`: Listado paginado con métricas agregadas y filtros por estado.
- `GET /api/v1/agents/{agent_id}`: Consulta detallada de estado de un agente específico.
- `GET /api/v1/agents/{agent_id}/capabilities`: Inspección en vivo del catálogo de herramientas, engines cognitivos y plugins del agente con sincronización local.
- `POST /api/v1/executions/trigger`: Pasarela protegida (roles `admin` y `operator`) para disparar ejecuciones hacia `jg_agente` con normalización a `AgentInput`, captura y registro automático de solicitudes HITL vía `HitlApprovalService`.
- `GET /api/v1/executions/{agent_id}/{thread_id}`: Consulta unificada de progreso, pasos y estado de ejecución hacia la API de `jg_agente` con estricto aislamiento de base de datos.
- `POST /api/v1/internal/executions/{execution_id}/status-update`: Webhook interno autenticado con HMAC (`agent.hmac`) para que los agentes notifiquen en tiempo real transiciones de estado, pasos cognitivos, pausas HITL y finalizaciones en tareas asíncronas.
- `POST /api/v1/internal/executions/{execution_id}/complete`: Webhook de finalización asíncrona de ejecuciones.
- `GET /api/v1/approvals/pending`: Listado paginado de solicitudes HITL pendientes para operadores y administradores, con resumen de acciones, nivel de riesgo, herramientas involucradas y métricas de tiempo transcurrido.
- `POST /api/v1/approvals/{approval_id}/approve`: Endpoint de resolución HITL para operadores y administradores con bloqueo pesimista `lockForUpdate` en `HitlApprovalService` (`ResolveHitlRequestService`), transición inmediata a `PROCESSING`, delegación `/executions/{thread_id}/approve` hacia `jg_agente` mediante `AgentHttpClient`, reconciliación a `PENDING` si la llamada de red falla, o transición definitiva a `APPROVED` con auditoría inmutable tras éxito.
- `POST /api/v1/approvals/{approval_id}/reject`: Endpoint de cancelación HITL para operadores y administradores con justificación obligatoria, bloqueo pesimista `lockForUpdate`, transición a `PROCESSING`, delegación `/executions/{thread_id}/reject` hacia `jg_agente`, reconciliación a `PENDING` ante fallos de red, o transición a `REJECTED` con auditoría inmutable tras confirmación.
- `POST /api/v1/mcp`: Servidor MCP nativo JSON-RPC 2.0 sobre Streamable HTTP protegido por `AuthenticateApiToken` (`auth.api_token`, tokens `jgmcp_...` con scopes `mcp:read` y `mcp:execute`), con protección Anti-DNS Rebinding y métodos `initialize`, `notifications/initialized`, `ping`, `tools/list` y `tools/call`.
- `GET /api/v1/admin/agents`, `POST /api/v1/admin/agents`, `POST /api/v1/admin/agents/{agent_id}/regenerate-token`, `POST /api/v1/admin/agents/{agent_id}/revoke-tokens`: Endpoints administrativos (`role:admin`) de aprovisionamiento y rotación/revocación de tokens de agentes (`AdminAgentController`).

### 5.2 Endpoints Invocados por `jg_dashboard` hacia `jg_agente` (Proxy Interno `AgentHttpClient`)
El cliente `App\Services\Agents\AgentHttpClient` (apoyado en `AgentHmacSigner`, `AgentHttpRequestDispatcher` con `CircuitBreakerService` y `AgentHttpResponseHandler`) canaliza la comunicación firmada mediante HMAC-SHA256 con las instancias internas de `jg_agente`:
- `GET /health` (o `GET /`): Verificación de disponibilidad y latencia de subsistemas.
- `GET /capabilities`: Inspección de herramientas y plugins activos del agente.
- `POST /executions/trigger`: Envía un payload formal `AgentInput` para disparar una ejecución cognitiva.
- `GET /executions/{thread_id}`: Consulta estado detallado y traza de pasos de una ejecución.
- `POST /executions/{thread_id}/approve`: Reanuda una ejecución detenida en el checkpoint HITL.
- `POST /executions/{thread_id}/reject`: Cancela una ejecución detenida en HITL.
- `POST /tools/{tool_name}/execute`: Ejecución directa y determinista de herramientas `LOW` + `read_only` expuestas por el servidor MCP (`CallMcpToolAction`).
- `GET /metrics`: Inspección de métricas de telemetría y rendimiento.

> [!NOTE]
> **Contrato Criptográfico Canónico:**
> `canonical_string = METHOD\nPATH\nTIMESTAMP\nSHA256(RAW_BODY)`  
> Las cabeceras emitidas son `X-Signature`, `X-Timestamp` y `X-Agent-ID`. La cabecera en texto plano `X-Control-Plane-Secret` ha sido completamente retirada de las peticiones para prevenir fugas de secretos.

---

## 6. Persistencia de Datos y Panel Administrativo Filament

El Dashboard cuenta con su **propia base de datos PostgreSQL**, completamente desacoplada de los agentes:
- `users`: Usuarios administradores, operadores y observadores (`ADMIN`, `OPERATOR`, `VIEWER`) con credenciales Argon2/Bcrypt (`App\Models\User`).
- `dashboard_agents`: Registro de agentes, nombres, estado (`PENDING`, `ACTIVE`, `OFFLINE`), hash de verificación (`permanent_secret_hash`), credencial permanente cifrada en reposo (`permanent_secret_encrypted`) y metadatos (`App\Models\Agent` con concerns `HasAgentScopes`, `HasAgentSecrets`, `HasAgentState`).
- `dashboard_bootstrap_tokens`: Registro de tokens de aprovisionamiento con timestamp de creación, expiración (24h) y estado de uso (`App\Models\BootstrapToken` con `HasTokenScopes`).
- `dashboard_approval_requests`: Registro histórico de planes pendientes de aprobación humana, timestamp `processing_started_at`, usuario aprobador/rechazador y justificación (`App\Models\ApprovalRequest` con `HasApprovalScopes`, `HasApprovalState`).
- `dashboard_audit_events`: Registro inmutable de auditoría de todas las acciones administrativas, HITL y MCP realizadas en el Dashboard (`App\Models\AuditEvent`).
- `dashboard_api_tokens`: Tokens de API externos (`jgmcp_...`) con hash SHA-256, scopes (`mcp:read`, `mcp:execute`, `*`), expiración y `last_used_at` (`App\Models\ApiToken`).
- `dashboard_jwt_revocations`: Lista negra persistente L2 de tokens JWT revocados por `jti` (`App\Models\JwtRevocation`).
- `agent_tasks`, `circuit_breaker_states`, `notified_incidents`, `infra_topology`: Tablas operativas de seguimiento de ejecuciones (`App\Models\AgentTask` con `HasTaskScopes`), estado de disyuntores (`App\Models\CircuitBreakerState`), incidentes (`App\Models\NotifiedIncident`) y topología (`App\Models\InfraTopology`).

### 6.1 Recursos, Páginas y Widgets de Filament v3 (`app/Filament`)
- **Resources:** `AgentResource`, `AgentTaskResource` (modularizado en `AgentTaskTable` y `AgentTaskInfolist`), `CircuitBreakerResource`, `NotifiedIncidentResource`, `UserResource`.
- **Pages:** `TopologyMap` (mapa interactivo de topología de infraestructura, agentes activos y sidecars MCP).
- **Widgets:** `ActiveTasksOverview`, `AgentHealthWidget`, `CircuitBreakersStatus`.

---

## 7. Módulo de Adaptadores Normalizadores (I/O Gateway)

Para atender a la directriz arquitectónica que prohíbe interfaces externas en el agente, `jg_dashboard` proporciona la capa modular de adaptadores `App\Adapters`:
1. **Normalizador Canónico (`App\Adapters\Normalizers\InputNormalizer` y `StimulusPromptExtractor`):**
   - Implementa `InputNormalizerInterface`.
   - Ingiere cargas heterogéneas (REST genérico, Webhooks de CI/CD como GitLab/GitHub, Chatbots como Slack/Telegram).
   - Genera o preserva de forma consistente `execution_id` (UUIDv4), `thread_id` (preservando identificadores de sesión o canal como `chat_id` o `pipeline_id`) y `correlation_id` (propagando `X-Correlation-ID`).
   - Construye el contrato canónico formal `AgentInput` con contexto de usuario externo y metadatos de procedencia.
2. **Formateador de Salida Adaptativo (`App\Adapters\Formatters\ClientOutputFormatter`):**
   - Implementa `OutputFormatterInterface`.
   - Traduce `AgentOutput` al formato nativo del consumidor:
     - `generic`: Respuesta JSON exhaustiva con métricas, estado y datos de grafo.
     - `chatbot`: Estructura conversacional limpia (`response`, `text`, `thread_id`).
     - `ci_cd`: Estructura orientada a pipelines (`status`, `job_status`, `summary`, `pipeline_status`).
3. **Orquestador Webhook (`App\Adapters\HttpWebhookAdapter`):**
   - Valida autenticación por secreto (`X-Webhook-Secret`, token Bearer o query param).
   - Resuelve el agente dinámicamente (`agent_id` en ruta, en payload o primer agente activo en la base de datos).
   - Registra auditoría inmutable (`adapter.webhook.received`, `adapter.webhook.completed`) y persiste `AgentTask`.
   - Soporta ejecuciones síncronas (200 OK) y asíncronas con encolado (202 Accepted).
4. **Adaptador Simulado Conversacional / Asterisk (`App\Adapters\Conversational\MockAsteriskChatAdapter` y `MockConversationalPayloadFormatter`):**
   - Simula llamadas de telefonía Asterisk PBX (`simulation_type: asterisk_voice`) transformando transcripts a `AgentInput` (con flags `short_answer: true` e `is_telephony: true`) y generando respuestas con acciones TTS (`PLAY_TTS`, sin PBX real) sanitizadas mediante `sanitizeShortAnswer()`.
   - Simula sesiones de chat (`simulation_type: chat`) para asistentes y mensajería instantánea.
5. **Rutas Públicas Expuestas:**
   - `POST /api/v1/adapters/webhook` y `POST /api/v1/adapters/webhook/{agent_id}`: Recepción genérica o dirigida de eventos y estímulos externos (`WebhookAdapterController`).
   - `POST /api/v1/adapters/mock-asterisk` y `POST /api/v1/adapters/mock-asterisk/{agent_id}`: Simulación de llamada Asterisk PBX / Voz (`MockConversationalAdapterController`).
   - `POST /api/v1/adapters/mock-conversational` y `POST /api/v1/adapters/mock-conversational/{agent_id}`: Simulación conversacional de chat o voz (`MockConversationalAdapterController`).

---

## 8. Criterios de Éxito del MVP para `jg_dashboard`

1. **Gestión Completa de Agentes:**
   - Un administrador crea un agente y obtiene un `bootstrap_token` con validez de 24h.
   - Una instancia de `jg_agente` se registra exitosamente mediante dicho token, recibe su credencial permanente y el token queda inutilizable.
   - El agente aparece en la UI/API como `ACTIVE` y sus heartbeats actualizan periódicamente su estado.

2. **Orquestación HITL End-to-End:**
   - Una ejecución iniciada desde el Dashboard que alcanza un `RiskLevel >= HIGH` queda registrada como `WAITING_APPROVAL` en el Dashboard.
   - Un usuario con rol `OPERATOR` o `ADMIN` visualiza el plan propuesto y pulsa "Aprobar".
   - El Dashboard invoca `POST /executions/{thread_id}/approve` en `jg_agente`, permitiendo que el agente complete su ciclo de ejecución.

---

## 9. Decisiones Explícitamente Pospuestas (Fuera de Alcance MVP)

- Soporte de WebSockets / SSE bidireccionales en tiempo real (el MVP utilizará polling eficiente o peticiones HTTP estándar).
- Proveedor de identidad federado externo (SSO, SAML2, OIDC empresarial) — el MVP usará JWT y autenticación local RBAC.
- Conectores avanzados completos de Asterisk VoIP (se limitará a adaptadores HTTP simulados y normalizadores).
- Gestión multicluster de agentes distribuidos geográficamente.
