# 03. Estimación del Proyecto

## Suposiciones de la Estimación
* **Metodología:** Se utilizará un enfoque iterativo simple.
* **Recursos:** Un solo desarrollador (Full Stack) con experiencia media en el stack tecnológico seleccionado (Python/Flask o PHP/Laravel).
* **Dedicación:** Se calculan horas efectivas de desarrollo, excluyendo reuniones o investigación inicial.

## Descomposición Funcional y Esfuerzo

| Módulo | Descripción Funcional | Complejidad | Estimación (Horas) | Justificación |
| :--- | :--- | :--- | :--- | :--- |
| **1. Arquitectura Base** | Configuración de DB, Repo y Login | Media | 12 hrs | Requiere seguridad desde el inicio. |
| **2. Gestión de Usuarios** | CRUD Alumnos, Docentes, Admins | Baja | 10 hrs | Lógica estándar repetitiva. |
| **3. Gestión Académica** | CRUD Materias y Asignación Grupos | Media | 16 hrs | Relaciones muchos a muchos (Docente-Materia). |
| **4. Módulo Calificaciones** | Captura, validación y cierre de acta | Alta | 24 hrs | Reglas de negocio complejas y validaciones estrictas. |
| **5. Consultas y Reportes** | Vista de alumno y generación PDF | Alta | 20 hrs | Diseño de UI y librerías de PDF. |
| **6. Testing y Despliegue** | Pruebas unitarias y puesta en prod. | Media | 14 hrs | Aseguramiento de calidad. |
| **TOTAL** | | | **96 Horas** | ~2.5 semanas full-time |

## Nivel de Incertidumbre: Medio (±20%)
La mayor incertidumbre reside en el **Módulo de Reportes**, ya que el formato exacto de las boletas oficiales puede requerir ajustes pixel-perfect que consumen mucho tiempo de maquetación.

![Diagrama de Módulos](/diagrams/modulos.png)