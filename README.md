# NovaDesk AI

**Sistema agéntico empresarial para soporte técnico y gestión comercial en entornos ERP.**

Proyecto final integrador de IA Automation Avanzado · Alexis Varela · Cohorte 2026.

NovaDesk AI reduce tareas repetitivas de soporte mediante agentes especializados, recuperación de conocimiento documental y supervisión independiente de calidad. El objetivo es liberar capacidad del equipo humano sin delegar de forma irrestricta las decisiones sensibles.

## Arquitectura

```mermaid
flowchart TD
  U[Telegram / Webhook / Gmail] --> M[Manager: recepción, autorización y contexto]
  M --> T[Worker Tickets]
  M --> C[Worker Comercial]
  M --> E[Worker Escalamiento L2]
  M --> R[Worker RAG]
  R --> D[Recuperación documental]
  I[Ingesta de documentos] --> V[(Qdrant)]
  D --> V
  T --> Q[Supervisor QA]
  C --> Q
  E --> Q
  M --> Q
  Q -->|Respuesta evaluada| M
  Q -->|Rechazo / revisión| H[Revisión humana en Slack]
  M --> N[Respuesta / canal externo]
  M --> B[(Airtable: datos y memoria)]
  M --> L[(Google Sheets: auditoría)]
  F[Error Handler] --> H
```

Diagrama conceptual: las llamadas, retornos y rutas de aprobación se detallan en los workflows. La supervisión previa incluye operaciones sensibles de tickets, escalamiento y cotización automática; los registros auxiliares y el circuito comercial manual tienen un alcance diferente.

## Workflows

| Archivo | Responsabilidad |
|---|---|
| [01-manager.json](workflows/01-manager.json) | Recepción asíncrona, identidad de prueba, memoria, orquestación, audio/texto y QA de respuesta. |
| [02-worker-comercial.json](workflows/02-worker-comercial.json) | Cotizaciones, consultas de catálogo, registro y sincronización comercial. |
| [03-worker-tickets.json](workflows/03-worker-tickets.json) | Crear, buscar y actualizar tickets con controles por contacto y solicitud. |
| [04-worker-escalamiento.json](workflows/04-worker-escalamiento.json) | Escalamiento técnico L2, QA operativo y notificación. |
| [05-worker-rag.json](workflows/05-worker-rag.json) | Consultas documentales respaldadas por fuentes. |
| [05-1-recuperacion-documental.json](workflows/05-1-recuperacion-documental.json) | Recuperación vectorial, reranking y filtrado. |
| [05-2-ingesta-documental.json](workflows/05-2-ingesta-documental.json) | Carga, segmentación, metadatos e indexación documental. |
| [06-supervisor-qa.json](workflows/06-supervisor-qa.json) | AI-as-a-Judge, rúbrica estructurada, guardrails y decisión de supervisión. |
| [07-error-handler.json](workflows/07-error-handler.json) | Recepción de fallos y alerta técnica en Slack. |

## Stack

- Orquestación: n8n.
- Datos y memoria persistente: Airtable.
- Auditoría: Google Sheets.
- IA: DeepSeek, Groq (servicios de voz/transcripción), Cohere.
- RAG: Qdrant, recuperación documental y LlamaParse para ingesta.
- Canales e integraciones: Telegram, Slack, Gmail, ElevenLabs, HubSpot.

## Validación funcional

En la instancia académica se probaron recepción HTTP 202 y procesamiento posterior, bloqueo de usuarios no habilitados, QA con corrección limitada, revisión humana, error técnico notificado, recuperación documental y escenarios de idempotencia. Ver [evidencias y alcance](docs/PRUEBAS.md).

Las copias incluidas en este repositorio se anonimizaron para compartir la arquitectura. No se volvieron a ejecutar después de eliminar las credenciales, los datos de prueba y las referencias de la cuenta original. Requieren configuración propia y pruebas antes de cualquier activación.

## Implementación

1. Leer [configuración y orden de importación](docs/CONFIGURACION.md).
2. Importar los nueve JSON desactivados en una instancia de prueba.
3. Configurar las conexiones y credenciales propias. Consultar [referencias a reemplazar](docs/REFERENCIAS.md).
4. Ejecutar las pruebas de forma controlada, sin operar sobre datos productivos.
5. Publicar únicamente tras validar la identidad de entrada, autorizaciones, rutas de error y capacidad de proveedores.

## Caso económico

Escenario proyectado de cinco operadores: 670 solicitudes elegibles/mes, 55,89 horas recuperadas por mes y USD 450,47 de valor de capacidad. Propuesta comercial: USD 1.500 de puesta en marcha, USD 180 mensuales y USD 0,10 por resolución automatizada. Recupero estimado del cliente: 6,71 meses; ROI estimado del primer año: 28%.

Los valores son supuestos de planificación del proyecto, no ahorros de nómina ni resultados de una operación comercial real. El informe DMSA completo se entrega por separado en el canal académico; no se publica aquí para evitar divulgar capturas y datos de la instancia de pruebas.

## Seguridad y alcance

Este repositorio no incluye credenciales, tokens reales, registros de negocio, documentos empresariales de origen ni datos fijados de ejecuciones. No garantiza idempotencia bajo carreras concurrentes, entrega exactamente una vez, disponibilidad industrial ni aislamiento multicliente. El webhook del prototipo utiliza una identidad de demostración fija; debe mantenerse restringido a pruebas autorizadas.

**Autor:** Alexis Varela.
