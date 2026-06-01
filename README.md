## AI Customer Triage System - n8n

El flujo automatiza la recepción, clasificación y respuesta de correos electrónicos. Utiliza Inteligencia Artificial para determinar si un correo es una **Venta**, un **Reclamo** o una **Consulta**, ejecutando acciones específicas para cada caso.

## Tecnologías utilizadas
- **n8n**: Orquestador de la automatización.
- **Google Gemini 1.5 Flash**: Modelo de lenguaje (LLM) para clasificación.
- **Gmail API**: Ingesta y respuesta de correos.
- **Google Sheets API**: Registro y auditoría de datos.
- **Slack API**: Notificaciones push de alta prioridad.

## Arquitectura del Workflow
1. **Trigger**: Monitoreo de Gmail (Polling).
2. **AI Agent**: Clasificación semántica con memoria.
3. **Router**: Bifurcación lógica basada en la salida de la IA.
4. **Persistencia**: Registro de todos los casos en Google Sheets.
5. **Escalamiento**: Envío de alertas a Slack solo para Reclamos.
6. **Feedback**: Respuesta automática personalizada al cliente.
