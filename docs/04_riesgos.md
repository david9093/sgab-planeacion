# 04. Análisis de Riesgos

## Matriz de Riesgos

| ID | Riesgo | Tipo | Probabilidad | Impacto | Estrategia de Mitigación |
|:---|:---|:---|:---|:---|:---|
| **R01** | **Scope Creep (Alcance no controlado)** | Gestión | Alta | Crítico | Definir y firmar el documento de alcance (05_alcance.md) antes de tirar la primera línea de código. Cualquier cambio requiere re-estimación. |
| **R02** | **Pérdida de información en BD** | Técnico | Baja | Crítico | Implementar scripts automáticos de respaldo (dump) cada 24 horas y antes de cada despliegue. |
| **R03** | **Fallas en la generación de PDFs** | Técnico | Media | Alto | Prototipar el módulo de reportes en la semana 1 para validar la librería gráfica seleccionada. |
| **R04** | **Interfaz incompatible en móviles** | Usabilidad| Alta | Medio | Utilizar un framework CSS responsivo (Bootstrap/Tailwind) desde el inicio, aunque no sea el foco principal. |
| **R05** | **Abandono por complejidad** | Usuario | Media | Alto | Realizar sesiones de prueba con un usuario real (tipo "Docente") al finalizar el módulo de captura. |

## Análisis del Riesgo Principal (R01)
El riesgo de que el cliente (la escuela) pida "pequeños cambios" (ej. agregar fotos, foros, pagos) es el más peligroso. La estrategia es **documentar** esos cambios como "Versión 2.0" y no aceptarlos en la fase actual para no comprometer la entrega.
