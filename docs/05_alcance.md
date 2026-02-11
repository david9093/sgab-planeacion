# 05. Definición del Alcance

## Funcionalidades Incluidas (In Scope)
* Gestión de usuarios (Admin, Profe, Alumno).
* Alta, baja y modificación de materias.
* Captura de calificaciones por parciales.
* Consulta de historial académico (Kardex).

## Funcionalidades Excluidas (Out of Scope)
* Pagos de colegiaturas en línea.
* Facturación electrónica.
* Aplicación móvil nativa (iOS/Android).
* Integración con bancos.

## Ejemplo de Scope Creep
**Situación:** A mitad del desarrollo, el cliente solicita que el sistema envíe SMS a los padres cuando el alumno falta.
**Impacto:** Esto requiere contratar una API de terceros (costo extra) y programar nuevos módulos de notificación, retrasando la entrega 2 semanas.
**Decisión:** Se rechaza para la versión 1.0 y se documenta para una futura actualización.
## Ejemplo de Scope Creep (Esquema Visual)

Este esquema representa cómo una funcionalidad no planificada ("Notificaciones") crece descontroladamente, poniendo en riesgo la fecha de entrega original.

```text
LÍNEA DE TIEMPO DEL PROYECTO (4 Semanas)
----------------------------------------

[ INICIO ] ---------------------------------------------------------> [ ENTREGA FINAL ]
    |
    |   Semana 1: Solicitud Inicial
    |   "Solo queremos que el sistema envíe un correo
    |    cuando se suba una calificación."
    |   (Impacto: Bajo - 2 horas de trabajo)
    |
    v
    |   Semana 2: Primer "Scope Creep"
    |   "Ya que envía correos... ¿podría enviar también
    |    un SMS al celular de los padres?"
    |   (Impacto: Medio - Requiere contratar API externa + 10 horas)
    |
    v
    |   Semana 3: Segundo "Scope Creep" (Punto crítico)
    |   "¿Y si mejor hacemos una App móvil para que les llegue
    |    la notificación push directa?"
    |   (Impacto: CRÍTICO - Requiere desarrollo móvil completo)
    |
    v
[ RESULTADO ]
El proyecto se retrasa 2 meses o se entrega incompleto por intentar
abarcar funcionalidades no definidas en el alcance original.