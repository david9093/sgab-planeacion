# 01. Descripción del Proyecto

## Objetivo del Sistema
Desarrollar una plataforma web centralizada que permita la gestión eficiente de la información académica, asegurando la integridad de los datos de los alumnos y facilitando la labor administrativa.

## Usuarios Principales
* **Administradores:** Gestionan usuarios, materias y ciclos escolares.
* **Profesores:** Asignan calificaciones y consultan listas de alumnos.
* **Alumnos:** Consultan su historial académico y calificaciones.

## Problema que Resuelve
Actualmente, el control de calificaciones se lleva en hojas de cálculo dispersas, lo que ocasiona pérdida de información, errores de captura y falta de transparencia para los alumnos.

## Suposiciones Iniciales
* La institución cuenta con infraestructura de red estable.
* Los usuarios tienen conocimientos básicos de navegación web.

```text
       +-----------------+
       |  Administrador  |
       +--------+--------+
                | Gestiona usuarios/materias
                v
      +-------------------+
      |                   |
      |   SISTEMA SGAB    |
      | (Gestión Escolar) |
      |                   |
      +--------+-----+----+
               ^     ^
 Captura notas |     | Consulta kardex
               |     |
      +--------+     +---------+
      |                        |
+-----+------+          +------+-----+
|  Profesor  |          |   Alumno   |
+------------+          +------------+