# Referencias que deben reconfigurarse

Los nueve JSON son copias de publicación, no backups ejecutables sin configuración. Las referencias REEMPLAZAR_* se sustituyen seleccionando el recurso correspondiente de la cuenta de prueba. Los valores y nombres originales de credenciales no forman parte de la distribución.

## Nodos que referencian recursos externos o sub-workflows

### 01-manager

| Nodo | Parámetro | Marcador |
|---|---|---|
| Call Worker_tickets | workflowId | `REEMPLAZAR_WORKFLOW_03_WORKER_TICKETS` |
| Call Worker_escalar_soporte_L2 | workflowId | `REEMPLAZAR_WORKFLOW_04_WORKER_ESCALAMIENTO` |
| Buscar contacto en telegram | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar contacto en telegram | table | `REEMPLAZAR_AIRTABLE_TABLA_CONTACTOS` |
| Buscar empresa | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar empresa | table | `REEMPLAZAR_AIRTABLE_TABLA_EMPRESAS` |
| Buscar Memoria | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar Memoria | table | `REEMPLAZAR_AIRTABLE_TABLA_MEMORIA_SESIONES` |
| Crear Memoria | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Crear Memoria | table | `REEMPLAZAR_AIRTABLE_TABLA_MEMORIA_SESIONES` |
| Actualizar Memoria | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Actualizar Memoria | table | `REEMPLAZAR_AIRTABLE_TABLA_MEMORIA_SESIONES` |
| Actualizar resumen consolidado | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Actualizar resumen consolidado | table | `REEMPLAZAR_AIRTABLE_TABLA_MEMORIA_SESIONES` |
| Worker comercial | workflowId | `REEMPLAZAR_WORKFLOW_02_WORKER_COMERCIAL` |
| Buscar contacto Airtable | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar contacto Airtable | table | `REEMPLAZAR_AIRTABLE_TABLA_CONTACTOS` |
| Buscar empresa Airtable | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar empresa Airtable | table | `REEMPLAZAR_AIRTABLE_TABLA_EMPRESAS` |
| Aviso de draft equipo de gmail | channelId | `REEMPLAZAR_SLACK_CANAL_NOVADESK_DRAFT_MAIL` |
| Call Worker_consulta_RAG | workflowId | `REEMPLAZAR_WORKFLOW_05_WORKER_RAG` |
| Ejecutar Supervisor QA | workflowId | `REEMPLAZAR_WORKFLOW_06_SUPERVISOR_QA` |
| registrar log entrada | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| registrar log salida | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| Notificar error técnico QA | channelId | `REEMPLAZAR_SLACK_CANAL_NOVADESK_RECHAZO_QA` |
| Escalado slack-qa | channelId | `REEMPLAZAR_SLACK_CANAL_NOVADESK_RECHAZO_QA` |
| Registro fecha escalamiento | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID_2` |
| Registro fecha escalamiento | sheetName | `REEMPLAZAR_SHEETS_PESTANA_AUDITORIA_QA` |

### 02-worker-comercial

| Nodo | Parámetro | Marcador |
|---|---|---|
| Buscar empresa Airtable | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar empresa Airtable | table | `REEMPLAZAR_AIRTABLE_TABLA_EMPRESAS` |
| Actualizar empresa Hubspot_ID | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Actualizar empresa Hubspot_ID | table | `REEMPLAZAR_AIRTABLE_TABLA_EMPRESAS` |
| Acatualizar empresa Hubspot_ID desde Hubspot | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Acatualizar empresa Hubspot_ID desde Hubspot | table | `REEMPLAZAR_AIRTABLE_TABLA_EMPRESAS` |
| Actualizar Contacto_Hubspot_ID1 | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Actualizar Contacto_Hubspot_ID1 | table | `REEMPLAZAR_AIRTABLE_TABLA_CONTACTOS` |
| Actualizar Contacto_Hubspot_ID2 | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Actualizar Contacto_Hubspot_ID2 | table | `REEMPLAZAR_AIRTABLE_TABLA_CONTACTOS` |
| Buscar usuario Airtable | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar usuario Airtable | table | `REEMPLAZAR_AIRTABLE_TABLA_CONTACTOS` |
| Buscar cotizacion | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar cotizacion | table | `REEMPLAZAR_AIRTABLE_TABLA_COTIZACIONES` |
| Crear cotizacion manual | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Crear cotizacion manual | table | `REEMPLAZAR_AIRTABLE_TABLA_COTIZACIONES` |
| Notificar revision comercial | channelId | `REEMPLAZAR_SLACK_CANAL_NOVADESK_COTIZACIONES` |
| Notificacion comercial enviada | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Notificacion comercial enviada | table | `REEMPLAZAR_AIRTABLE_TABLA_COTIZACIONES` |
| Crear detalle cotizacion manual | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Crear detalle cotizacion manual | table | `REEMPLAZAR_AIRTABLE_TABLA_COTIZACION_DETALLE` |
| Crear cotizacion automatica | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Crear detalle cotizacion automatica | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Crear detalle cotizacion automatica | table | `REEMPLAZAR_AIRTABLE_TABLA_COTIZACION_DETALLE` |
| Update record | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Update record | table | `REEMPLAZAR_AIRTABLE_TABLA_COTIZACIONES` |
| Buscar servicio Airtable1 | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar servicio Airtable1 | table | `REEMPLAZAR_AIRTABLE_TABLA_SERVICIOS` |
| Listar servicios activos | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Listar servicios activos | table | `REEMPLAZAR_AIRTABLE_TABLA_SERVICIOS` |
| buscar cotizaciones | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| buscar cotizaciones | table | `REEMPLAZAR_AIRTABLE_TABLA_COTIZACIONES` |
| registrar log entrada | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| registrar log salida | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| Ejecutar QA comercial | workflowId | `REEMPLAZAR_WORKFLOW_06_SUPERVISOR_QA` |

### 03-worker-tickets

| Nodo | Parámetro | Marcador |
|---|---|---|
| Actualizar_ticket_AT | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Actualizar_ticket_AT | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |
| Buscar_empresa_CUIT | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_empresa_CUIT | table | `REEMPLAZAR_AIRTABLE_TABLA_EMPRESAS` |
| Buscar_contacto_empresa | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_contacto_empresa | table | `REEMPLAZAR_AIRTABLE_TABLA_CONTACTOS` |
| Crear_ticket | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Crear_ticket | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |
| Buscar_ticket_por_codigo | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_ticket_por_codigo | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |
| Buscar_empresa_listado | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_empresa_listado | table | `REEMPLAZAR_AIRTABLE_TABLA_EMPRESAS` |
| Buscar_contacto_listado | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_contacto_listado | table | `REEMPLAZAR_AIRTABLE_TABLA_CONTACTOS` |
| listar_tickets_contacto | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| listar_tickets_contacto | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |
| Buscar_ticket | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_ticket | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |
| Buscar_empresa_actualizar | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_empresa_actualizar | table | `REEMPLAZAR_AIRTABLE_TABLA_EMPRESAS` |
| Buscar_contacto_actualizar | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_contacto_actualizar | table | `REEMPLAZAR_AIRTABLE_TABLA_CONTACTOS` |
| registrar log entrada | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| registrar log salida | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| Ejecutar QA crear ticket | workflowId | `REEMPLAZAR_WORKFLOW_06_SUPERVISOR_QA` |
| Buscar ticket por Trace_ID | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar ticket por Trace_ID | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |
| Ejecutar QA actualizar ticket  | workflowId | `REEMPLAZAR_WORKFLOW_06_SUPERVISOR_QA` |

### 04-worker-escalamiento

| Nodo | Parámetro | Marcador |
|---|---|---|
| Buscar_info | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Buscar_info | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |
| Actualizar_ticket_AT | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Actualizar_ticket_AT | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |
| registrar log entrada | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| registrar log salida | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| Ejecutar QA escalamiento | workflowId | `REEMPLAZAR_WORKFLOW_06_SUPERVISOR_QA` |
| Registrar inicio escalamiento | base | `REEMPLAZAR_AIRTABLE_BASE_NOVADESK_AI` |
| Registrar inicio escalamiento | table | `REEMPLAZAR_AIRTABLE_TABLA_TICKETS` |

### 05-worker-rag

| Nodo | Parámetro | Marcador |
|---|---|---|
| Buscar manual NovaDesk | workflowId | `REEMPLAZAR_WORKFLOW_05_1_RECUPERACION_DOCUMENTAL` |
| registrar log entrada | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| registrar log salida | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |

### 06-supervisor-qa

| Nodo | Parámetro | Marcador |
|---|---|---|
| Registrar respuesta | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID_2` |
| Registrar respuesta | sheetName | `REEMPLAZAR_SHEETS_PESTANA_AUDITORIA_QA` |
| registrar log entrada | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |
| registrar log salida | documentId | `REEMPLAZAR_SHEETS_DOCUMENTO_DOCUMENTID` |

### 07-error-handler

| Nodo | Parámetro | Marcador |
|---|---|---|
| Notificar error técnico - Slack | channelId | `REEMPLAZAR_SLACK_CANAL_ERROR_HANDLER` |

## Otros ajustes obligatorios

- Elegir las credenciales por tipo de nodo (incluidos autenticación del webhook, Groq STT, ElevenLabs TTS, HubSpot, LlamaParse y Qdrant).
- En el nodo `Preparar entrada Webhook` del Manager, configurar el identificador de un contacto de prueba autorizado y su chat. La implementación original utiliza una identidad de demostración fija; no es un mecanismo multicliente para producción. No activar el webhook para usuarios externos hasta diseñar una identidad verificable por petición.
- En Worker Escalamiento y Manager configurar las direcciones de correo de prueba en nodos, filtros, prompts y propuestas QA que contienen `example.invalid`.
- Ajustar la URL de Qdrant y la colección en recuperación/ingesta. Mantener desactivada la ingesta hasta validar la colección de prueba; incluye limpieza de la carga anterior.
- Reasignar Error Handler en Settings → Error workflow de los ocho workflows restantes. Revisar políticas de acceso de sub-workflows, nombres de pestañas, IDs de campos y mapeos de Airtable/CRM antes de una ejecución real.
- Seleccionar credenciales y recursos desde el editor en vez de rellenar secretos en los JSON. Activar únicamente tras pruebas en modo controlado.
