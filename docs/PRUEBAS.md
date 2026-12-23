# Validación y alcance del prototipo

Resultados de ensayos funcionales registrados en el proyecto académico hasta el 23/12/2026. No son resultados de una ejecución de los exports saneados del repositorio.

| Área | Evidencia histórica |
|---|---|
| Asincronía | Recepción HTTP 202 en 0,57 s en una prueba; el procesamiento continuó tras el acuse y finalizó correctamente. |
| Autorización | Se bloqueó un contacto no habilitado antes de invocar herramientas de negocio. |
| QA | Rúbrica de exactitud, tono, completitud, seguridad y criticidad; veredictos APROBADO, CORREGIR, RECHAZADO y ERROR. |
| Self-healing | Se habilitó un intento de corrección automática de respuestas. Al agotarse, el circuito deriva a revisión humana. |
| HITL | Se verificó una operación rechazada y la notificación de revisión en Slack. |
| Idempotencia | IDEM-01 a IDEM-04 (Tickets), COM-03 (Comercial), ESC-03/04 (Escalamiento): recuperación de registros y prevención de efectos repetidos en casos ensayados. |
| Error Handling | Una solicitud incompleta recibió acuse HTTP 202 y luego activó el workflow de error; la alerta técnica se recibió en Slack. |
| RAG | Consulta sobre planes de soporte, fuente documental con página y respuesta ante cobertura insuficiente. |
| Audio y texto | Se verificó una respuesta de voz breve y explicación ampliada por texto. |

## Límites observados

- El acuse inmediato confirma recepción, no resolución.
- La prevención de duplicados se verificó en operaciones concretas y no constituye garantía ante fallos parciales, envíos concurrentes o duplicación de cualquier canal.
- El alcance del QA previo cubre operaciones sensibles; existen registros auxiliares y circuitos comerciales manuales con otra secuencia de revisión.
- Los proveedores pueden imponer cuotas y costos adicionales. El rendimiento no constituye un SLA.
- Las pruebas originales y el informe DMSA se conservan para la defensa académica; no se publican datos personales ni capturas de la cuenta.

## Comprobaciones al reimportar

- Confirmar usuario autorizado y no autorizado.
- Enviar solicitud de prueba al webhook y medir independientemente acuse y duración del procesamiento.
- Verificar recuperación con fuente y ausencia de evidencia.
- Probar aprobación y rechazo QA sin escrituras productivas.
- Repetir el mismo identificador de solicitud y comprobar que no se duplica el efecto.
- Provocar un error controlado y comprobar la alerta de Slack.
- Verificar salida y trazabilidad en las tablas de prueba.
