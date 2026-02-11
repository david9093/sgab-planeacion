# 05. Definición del Alcance

## Funcionalidades Incluidas (In Scope)
El sistema **SGAB v1.0** incluirá estrictamente:
1.  **Autenticación:** Inicio de sesión seguro para 3 roles.
2.  **Administración:** Gestión de ciclos escolares, materias, alumnos y docentes.
3.  **Operación Docente:** Listado de grupos asignados y captura de calificaciones parciales/finales.
4.  **Operación Alumno:** Consulta de historial académico (Kardex) y boleta del ciclo actual.
5.  **Cálculos:** Promedio automático por materia y general.

## Funcionalidades Excluidas (Out of Scope)
Las siguientes características **NO** se desarrollarán en esta fase:
1.  Módulo de Finanzas (Pagos, colegiaturas, facturación).
2.  Control de Asistencia diaria.
3.  Trámites en línea (Constancias, inscripciones automáticas).
4.  Aplicación Móvil Nativa (Android/iOS).

## Suposiciones
* La carga inicial de datos (migración de Excel a BD) no es parte del software, es un servicio aparte.
* El sistema será monolingüe (Español).

## Ejemplo de "Scope Creep" y su Impacto
**Escenario:**
A mitad del desarrollo, el coordinador solicita: *"¿Podríamos agregar un módulo para que los alumnos suban sus comprobantes de pago escaneados?"*

**Análisis de Impacto:**
* **Almacenamiento:** Requiere gestionar archivos binarios (imágenes/PDFs), impactando el espacio en servidor.
* **Seguridad:** Requiere validación de archivos para evitar virus.
* **Tiempo:** Añade aproximadamente **18 horas** de desarrollo y pruebas.
* **Decisión:** **RECHAZADO** para la v1.0. Se agenda para v2.0.