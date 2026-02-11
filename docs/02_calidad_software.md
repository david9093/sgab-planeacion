# 02. Atributos de Calidad de Software

A continuación se detallan los atributos de calidad arquitectónicos que regirán el desarrollo del SGAB.

## 1. Seguridad (Integridad de Datos)
**Justificación:**
En un sistema académico, la integridad de la información es el activo más valioso. Es inaceptable que una calificación sea modificada por un actor no autorizado o por un error del sistema. Se deben implementar mecanismos de autenticación robustos y roles estrictos (RBAC).

**Consecuencias de no cumplirlo:**
La vulneración de calificaciones destruiría la confianza en la institución, podría derivar en problemas legales y anularía la validez oficial de los documentos emitidos por el sistema.

## 2. Usabilidad (Facilidad de Aprendizaje)
**Justificación:**
La planta docente puede tener una brecha tecnológica amplia. El sistema debe ser intuitivo, permitiendo que un profesor con conocimientos básicos de computación pueda cargar calificaciones sin necesidad de un manual extenso o capacitación dedicada.

**Consecuencias de no cumplirlo:**
Si la interfaz es compleja o confusa, los docentes rechazarán el sistema, regresando a métodos manuales (resistencia al cambio), lo que convertiría al proyecto en un fracaso de implementación ("shelfware").

## 3. Mantenibilidad
**Justificación:**
Como proyecto universitario y profesional, se espera que el sistema evolucione. El código debe ser modular y documentado para permitir que futuros desarrolladores (o el mismo equipo) agreguen módulos (ej. Pagos, Biblioteca) sin romper la funcionalidad existente.

**Consecuencias de no cumplirlo:**
Un código "espagueti" o monolítico hará que cualquier corrección de errores sea costosa y riesgosa, llevando eventualmente a la necesidad de reescribir todo el sistema desde cero ante cambios menores.