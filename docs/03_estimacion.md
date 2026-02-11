# 03. Estimación del Proyecto

**Suposiciones de la estimación:** Se cuenta con un desarrollador Full-Stack (Junior/Mid) trabajando medio tiempo.

## Tabla de Estimación

| Módulo | Funcionalidad | Esfuerzo (Horas) | Incertidumbre |
| :--- | :--- | :--- | :--- |
| **Autenticación** | Login, Logout, Recuperar contraseña | 12 hrs | Baja |
| **Gestión Usuarios** | CRUD de Alumnos y Profesores | 20 hrs | Media |
| **Académico** | Alta de Materias y asignación a grupos | 15 hrs | Media |
| **Calificaciones** | Captura de notas y cálculo de promedios | 25 hrs | Alta |
| **Reportes** | Generación de boletas en PDF | 18 hrs | Alta |
| **Total Estimado** | | **90 hrs** | |

*Nota: La incertidumbre es alta en reportes debido a la complejidad de las librerías de generación de PDF.*

## Descomposición del Sistema
Aquí se muestra la estructura modular del sistema SGAB que sirve como base para la estimación de esfuerzo:

![Diagrama de Módulos](/diagrams/modulos.png)