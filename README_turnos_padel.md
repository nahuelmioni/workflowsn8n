# Automatización de gestión de turnos vía WhatsApp

Sistema de reservas automatizado para un predio deportivo de 3 canchas de pádel. Recibe los mensajes de los clientes por WhatsApp, valida la disponibilidad y confirma el turno sin intervención humana.

---

## El problema

El predio gestionaba sus reservas de forma manual: una persona leía cada mensaje de WhatsApp, consultaba una planilla para ver qué horarios estaban libres, respondía, y recién ahí anotaba el turno. Con **3 canchas y hasta 30 turnos diarios**, esto generaba tres problemas concretos:

- Demoras en la respuesta cuando el encargado estaba ocupado atendiendo el predio.
- Turnos duplicados por errores de carga en la planilla.
- Tiempo administrativo consumido en responder siempre las mismas consultas (precios, horarios, disponibilidad).

## La solución

Un flujo automatizado en **n8n** que gestiona todo el ciclo de la reserva de punta a punta:

```
Mensaje de WhatsApp
        ↓
Interpretación del pedido (fecha, horario, cancha)
        ↓
Consulta de disponibilidad
        ↓
   ¿Está libre?
    ├── Sí  → Registra el turno → Envía confirmación
    └── No  → Propone horarios alternativos disponibles
```

Además responde automáticamente las consultas frecuentes (precios, horarios de apertura, ubicación) sin derivar al encargado.

## Cómo funciona

| Etapa | Qué hace |
|---|---|
| **Recepción** | Un webhook capta los mensajes entrantes de WhatsApp y los normaliza. |
| **Interpretación** | Se extraen del mensaje los datos clave: fecha, franja horaria y cancha solicitada. |
| **Validación** | Se consulta la disponibilidad contra los turnos ya registrados. |
| **Resolución** | Si hay lugar, se registra la reserva; si no, se devuelven alternativas cercanas. |
| **Respuesta** | Se envía la confirmación o la alternativa al cliente por el mismo canal. |

## Stack

- **n8n** — orquestación del flujo
- **WhatsApp** — canal de entrada y salida de mensajes
- **{{ Base de datos / Google Sheets — completar con lo que usaste }}** — persistencia de turnos
- **Integración de APIs** y lógica condicional

## Resultados

- Gestión automática de hasta **30 turnos diarios** en 3 canchas.
- Eliminación de la coordinación manual de reservas.
- Respuesta inmediata al cliente, sin depender de la disponibilidad del encargado.
- Reducción de turnos duplicados por error de carga.

## Estructura del repositorio

```
{{ completar: por ejemplo }}
workflow.json      # Flujo exportado de n8n, importable directamente
/docs              # Capturas del flujo y ejemplos de conversación
README.md
```

## Cómo probarlo

1. Importar `workflow.json` en una instancia de n8n (`Workflows` → `Import from File`).
2. Configurar las credenciales de WhatsApp y de la base de datos.
3. Activar el workflow.

---

## Próximos pasos

- {{ Ej: panel web para que el encargado vea la agenda del día }}
- {{ Ej: recordatorio automático al cliente 2 horas antes del turno }}
- {{ Ej: cancelación de turnos por el mismo canal }}

---

**Nahuel Mioni Armonía** — Estudiante de Licenciatura en Informática (UADE)
[LinkedIn](https://www.linkedin.com/in/nahuel-mioni) · nahuel2002.mioni@gmail.com
