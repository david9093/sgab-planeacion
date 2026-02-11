# 01. Descripción del Proyecto

## Objetivo del Sistema
Proveer una herramienta web que garantice la **integridad y disponibilidad** de los datos académicos, facilitando la carga de calificaciones para los docentes y la consulta de historial para los alumnos en tiempo real.

## Usuarios Principales
1.  **Administrador:** Responsable de la configuración global, gestión de usuarios (altas/bajas) y apertura de ciclos escolares.
2.  **Docente:** Usuario encargado de evaluar a los alumnos y registrar calificaciones en las materias asignadas.
3.  **Alumno:** Usuario final que consulta su situación académica, boletas y kardex.

## Problema que Resuelve
La institución objetivo actualmente gestiona sus procesos mediante hojas de cálculo dispersas y archivos físicos. Esto ocasiona:
* **Inconsistencia de datos:** Duplicidad de información de alumnos.
* **Retrasos operativos:** Lentitud en la generación de boletas finales.
* **Vulnerabilidad:** Falta de respaldos y control de acceso a las calificaciones históricas.

## Suposiciones Iniciales
* La infraestructura de la escuela soporta un servidor web básico (Linux/Apache).
* El acceso al sistema será exclusivamente a través de la intranet de la escuela (o VPN) por seguridad inicial.
* Los navegadores utilizados serán versiones modernas de Chrome o Firefox.

## Diagrama de Contexto
El siguiente esquema ilustra las interacciones externas con el sistema:

```mermaid
      +-----------------+          +-----------------+
      |                 |          |                 |
      |  Administrador  |          |     Docente     |
      |                 |          |                 |
      +-------+---------+          +--------+--------+
              |                             |
              | (Gestiona)                  | (Captura)
              v                             v
      +----------------------------------------------+
      |                                              |
      |       SISTEMA DE GESTIÓN ACADÉMICA (SGAB)    |
      |                                              |
      +-------+-----------------------------+--------+
              ^                             |
              | (Consulta)                  | (Persistencia)
              |                             v
      +-------+---------+          +-----------------+
      |                 |          |                 |
      |     Alumno      |          |  Base de Datos  |
      |                 |          |                 |
      +-----------------+          +-----------------+