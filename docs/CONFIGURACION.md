# Configuración de una instancia de prueba

Las exportaciones están desactivadas y no incluyen credenciales. Los marcadores REEMPLAZAR_* y los dominios example.invalid son intencionales. No ejecutar contra una base comercial real.

## Orden sugerido de importación

1. Error Handler (07) y Supervisor QA (06).
2. Recuperación documental (05-1) e ingesta (05-2).
3. Worker RAG (05).
4. Workers Tickets (03), Escalamiento (04), Comercial (02).
5. Manager (01).

Una vez importados, volver a seleccionar los sub-workflows correspondientes en cada nodo Execute Workflow / Call Workflow Tool. No usar los IDs de la instancia exportada. Configurar Error Handler como workflow de error de los otros ocho workflows.

## Servicios y parámetros a configurar

| Servicio | Configuración en cuenta propia |
|---|---|
| n8n | Credenciales del webhook mediante Header Auth, acceso a sub-workflows, URLs de prueba y producción, desactivar datos fijados. |
| Airtable | Base y tablas de empresas, contactos, tickets, memoria, servicios, cotizaciones y detalles. Volver a seleccionar tablas y verificar campos, tipos y enlaces de registros. |
| Sheets | Libro de auditoría y pestañas de entrada, salida y evaluación. Verificar mapeo de solicitud, sesión, fecha, acción, herramienta, estado y QA. |
| Telegram | Bot y contacto/chat de prueba autorizado. Verificar canal, identidad y salida de audio/texto. |
| Slack | Canales de revisión QA/comercial y de errores; credenciales OAuth y permisos. |
| Gmail | Cuenta y destinatarios de prueba; borradores de respuesta y correo de escalamiento L2. |
| HubSpot | Credenciales OAuth/HTTP, propiedades para contactos, empresas, operaciones y correlación. |
| DeepSeek | Generador y juez configurados en los nodos correspondientes. |
| Groq y ElevenLabs | Credenciales Header Auth; transcripción y síntesis de voz de prueba. |
| Qdrant y Cohere | Endpoint propio, colección y credenciales de recuperación, embeddings y reranking. |
| LlamaParse | Credencial Bearer Auth para análisis documental; cargar solo archivos de prueba sobre los que se tenga autorización. |

Los contratos y nombres de campos están presentes en los nodos Set, Code y mapeos de los propios workflows. Los esquemas de Airtable, Google Sheets y HubSpot no se crean automáticamente al importar. Consultar [REFERENCIAS.md](REFERENCIAS.md) para ubicar las referencias sustituidas.

## Precauciones

- El webhook de demostración acepta un mensaje y un identificador de solicitud. El nodo de preparación usa un contacto/chat de prueba fijo. No convertirlo en acceso público de producción sin autenticación y asociación de identidad por petición.
- La ingesta incluye operaciones de reemplazo de la carga documental anterior. Utilizar una colección nueva de pruebas.
- Las autorizaciones y notificaciones deben apuntar exclusivamente a registros y canales de prueba.
- Revisar las ramas de escritura y modo prueba; no habilitar automatización sobre CRM o tickets reales hasta validar resultados.
- Guardar los secretos en el almacén de credenciales de n8n; nunca agregarlos al repositorio.
