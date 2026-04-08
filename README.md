# Logistrans - Sistema de Gestión de Entregas Rápidas S.A.

## 1. Descripción del Proyecto
Logistrans es una plataforma logística integral desarrollada para optimizar el ciclo de vida de los envíos. Permite la administración de flota, la asignación inteligente de rutas y el seguimiento satelital de mercancías en tiempo real.

## 2. Estructura de Módulos
El sistema se organiza en dos módulos centrales:

* **Módulo de Seguridad y Administración:** Controla el acceso basado en roles y la integridad de la información mediante procesos de autenticación.
* **Módulo de Operaciones Logísticas:** Gestiona el registro de guías, el seguimiento (tracking) y la confirmación de entregas en campo.

## 3. Diagrama de Casos de Uso (UML)
Se ha diseñado un modelo que identifica las interacciones de los tres actores principales: Administrador, Conductor y Cliente.

### Lógica de Relaciones Aplicada:
* **Include (Inclusión):** Se utiliza para procesos obligatorios. Por ejemplo, no se puede realizar una consulta de seguimiento sin antes **Validar el Número de Guía**, ni finalizar una entrega sin **Capturar la Firma Digital**.
* **Extend (Extensión):** Se utiliza para funcionalidades opcionales o excepcionales. Por ejemplo, el conductor puede **Reportar un Incidente** solo si ocurre una novedad en vía, o el administrador puede decidir **Exportar un Reporte a PDF** si así lo requiere.

## 4. Actores y Responsabilidades
1.  **Administrador:** Responsable de la gestión de usuarios, flota y generación de reportes gerenciales.
2.  **Conductor:** Encargado de la ejecución de rutas, actualización de estados de entrega y reporte de novedades.
3.  **Cliente:** Usuario externo con permisos para consultar la trazabilidad de sus envíos y calificar la experiencia.

## 5. Herramientas Utilizadas
* **Modelado:** UML 2.0 (Casos de Uso).
* **Diagramación:** Diagrams.net (Draw.io).
* **Documentación:** Markdown.# Loguitrans_UML
