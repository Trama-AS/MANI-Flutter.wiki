# Wiki de MANI-Flutter

Bienvenido a la base de conocimiento y documentacion tecnica del repositorio **MANI-Flutter**.

El proposito de esta Wiki es centralizar los lineamientos de arquitectura, directrices de desarrollo, flujos de trabajo colaborativo y estandares tecnicos del equipo para asegurar un proceso de ingenieria estructurado y escalable.

---

## Tabla de Contenidos

1. [Políticas de Desarrollo](Politicas): Documento consolidado que unifica el modelo de ramificación Gitflow, el estándar Conventional Commits y el protocolo de Pull Requests.
2. [Gitflow Workflow](Gitflow-Workflow): Metodologia oficial de ramificacion (branching model), gestion del ciclo de vida de versiones (`main`, `develop`, `feature`, `release`, `hotfix`), comandos paso a paso y reglas de integracion.
3. [Conventional Commits y Pull Requests](Conventional-Commits): Estandar obligatorio para la redaccion de confirmaciones (Conventional Commits v1.0.0), ambitos, breaking changes y protocolo de creacion y revision de Pull Requests (PRs).
4. [Comandos Basicos de Git](Comandos-Basicos-Git): Guia de referencia para la configuracion inicial, estados de archivos, comandos fundamentales y resolucion basica de conflictos.
5. [Arquitectura y Estructura del Proyecto](Arquitectura): Definición del rol como cliente Frontend en la arquitectura SOA, integración con NGINX API Gateway (`MANI-APIGateway`), enrutamiento hacia microservicios (`Node`, `Java`, `.NET`) y Clean Architecture.
6. [Estrategia de Pruebas y Calidad](Pruebas-y-Calidad): *(En construccion)*
7. [Guia de Despliegue y CI/CD](Despliegue-y-CICD): Arquitectura del pipeline de GitHub Actions, validaciones en Pull Requests, proteccion activa de rama (Rulesets), empaquetado Docker en GitHub Packages (GHCR) y generacion automatizada de Releases.

---

## Buenas Practicas para el Uso y Mantenimiento de la Wiki

Con el fin de preservar la precision, legibilidad y utilidad de esta documentacion, todos los colaboradores deben observar los siguientes principios:

### 1. Claridad, Estilo y Formato
* **Estructura jerarquica:** Emplear encabezados estandarizados (`#`, `##`, `###`) para segmentar el contenido de manera logica.
* **Bloques de codigo:** Incluir siempre el identificador del lenguaje de programacion o consola (`dart`, `bash`, `yaml`, `json`) en los bloques de codigo para habilitar el resaltado de sintaxis adecuado.
* **Diagramas tecnicos:** Utilizar diagramas de secuencia y flujo mediante [Mermaid](https://mermaid.js.org/) o diagramas vectoriales para ilustrar procesos complejos y arquitecturas.
* **Llamadas de atencion (Alerts):** Hacer uso de la sintaxis oficial de GitHub (`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`) para enfatizar avisos criticos.

### 2. Enlaces Internos y Navegacion
* Conectar conceptos relacionados mediante enlaces directos a otras paginas de la Wiki:
  * Sintaxis wiki: `[[Nombre-De-La-Pagina]]` o `[[Texto Personalizado|Nombre-De-La-Pagina]]`
  * Sintaxis Markdown relativa: `[Texto Personalizado](Nombre-De-La-Pagina)`
* Mantener sincronizada la barra de navegacion lateral (`_Sidebar.md`) con cada nueva seccion o pagina incorporada.

### 3. Convencion de Nomenclatura de Archivos y Paginas
* Utilizar nombres en formato **Kebab-Case** o **PascalCase** separados por guiones (por ejemplo: `Gitflow-Workflow`, `Conventional-Commits`, `Comandos-Basicos-Git`).
* Evitar nombres genericos, ambiguos o con caracteres especiales que dificulten el enrutamiento web.

### 4. Mantenimiento y Actualizacion Continua ("Document as you build")
* **Sincronizacion obligatoria:** Toda modificacion en la arquitectura, dependencias, variables de entorno o flujos de trabajo debe reflejarse en la Wiki en la misma iteracion de desarrollo.
* **Control de obsolescencia:** Marcar explicitamente con una advertencia `> [!WARNING]` cualquier procedimiento o seccion en proceso de migracion o deprecacion antes de su retiro definitivo.

### 5. Versionado y Colaboracion
* La Wiki de GitHub funciona como un repositorio Git independiente. Se recomienda clonarla localmente para revisiones extensas y realizar commits con mensajes descriptivos.
