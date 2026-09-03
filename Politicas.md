# Políticas de Desarrollo: Gitflow, Conventional Commits y Pull Requests

Este documento consolida y establece las políticas, normativas y estándares obligatorios de desarrollo de software para el proyecto **MANI-Flutter**. Centraliza el modelo de ramificación (**Gitflow Workflow**), la convención de confirmaciones (**Conventional Commits**) y el protocolo para la preparación, revisión e integración de **Pull Requests (PR)**.

---

## Tabla de Contenidos

1. [Modelo de Ramificación: Gitflow Workflow](#1-modelo-de-ramificacion-gitflow-workflow)
   - 1.1 [Introducción al Flujo Gitflow](#11-introduccion-al-flujo-gitflow)
   - 1.2 [Estructura de Ramas](#12-estructura-de-ramas)
   - 1.3 [Guías de Trabajo y Comandos Paso a Paso](#13-guias-de-trabajo-y-comandos-paso-a-paso)
   - 1.4 [Diagrama Visual del Flujo Completo](#14-diagrama-visual-del-flujo-completo)
2. [Estándar de Conventional Commits](#2-estandar-de-conventional-commits)
   - 2.1 [Estructura del Mensaje](#21-estructura-del-mensaje)
   - 2.2 [Tipos de Commit Permitidos](#22-tipos-de-commit-permitidos)
   - 2.3 [Ámbitos (Scopes) Recomendados para MANI-Flutter](#23-ambitos-scopes-recomendados-para-mani-flutter)
   - 2.4 [Cambios de Ruptura (Breaking Changes)](#24-cambios-de-ruptura-breaking-changes)
   - 2.5 [Ejemplos Prácticos y Comparativa](#25-ejemplos-practicos-de-commits)
3. [Protocolo de Creación y Revisión de Pull Requests (PR)](#3-protocolo-para-la-creacion-y-revision-de-pull-requests-pr)
   - 3.1 [Preparación Previa a la Apertura del PR](#31-preparacion-previa-a-la-apertura-del-pr)
   - 3.2 [Convención de Título del Pull Request](#32-convencion-de-titulo-del-pull-request)
   - 3.3 [Plantilla Estándar de Descripción de Pull Request](#33-plantilla-estandar-de-descripcion-de-pull-request)
   - 3.4 [Proceso de Revisión de Código (Code Review)](#34-proceso-de-revision-de-codigo-code-review)
   - 3.5 [Criterios de Aprobación y Fusión](#35-criterios-de-aprobacion-y-fusion)
4. [Reglas y Buenas Prácticas del Equipo](#4-reglas-y-buenas-practicas-del-equipo)
5. [Referencias y Enlaces de Interés](#5-referencias-y-enlaces-de-interes)

---

## 1. Modelo de Ramificación: Gitflow Workflow

Esta sección describe el modelo de ramificación **Gitflow Workflow** adoptado como estándar de desarrollo para el proyecto **MANI-Flutter**. La metodología se basa en el diseño original de Vincent Driessen y en las directrices técnicas de Atlassian.

### 1.1 Introducción al Flujo Gitflow

Gitflow es un modelo estricto de gestión de ramas diseñado en torno al ciclo de vida de lanzamientos programados de software. Proporciona una estructura clara y un marco de trabajo aislado para:

* Desarrollar nuevas características en paralelo sin interferir con la estabilidad del proyecto.
* Preparar, estabilizar y auditar releases de producción.
* Implementar correcciones urgentes de errores críticos (*hotfixes*) en producción de forma controlada y sin comprometer el trabajo en curso.

---

### 1.2 Estructura de Ramas

Gitflow divide las ramas en dos categorías principales: **Ramas Principales (Históricas)** y **Ramas de Soporte (Temporales)**.

![Estructura general de ramas historicas main y develop](https://dam-cdn.atl.orangelogic.com/AssetLink/3we6dfk04vp4y2f0f2188t6j13n4424h.svg)

#### A. Ramas Principales (Históricas)

Tienen una duración indefinida y permanecen a lo largo de toda la vida útil del repositorio:

* **`main`:**
  * Almacena el historial oficial de lanzamientos y código puesto en producción.
  * Todo commit en `main` representa una versión estable y operable.
  * Cada integración en `main` se acompaña de una etiqueta de versión semántica (`vX.Y.Z`).
  * **Regla estricta:** No se realizan commits directos en `main`. Las únicas modificaciones provienen de integraciones de ramas `release/*` o `hotfix/*`.

* **`develop`:**
  * Rama de integración continua para el desarrollo de nuevas funcionalidades.
  * Sirve como base para iniciar todas las ramas de características (`feature/*`).
  * Contiene el código completo que conformará el próximo lanzamiento.
  * **Regla estricta:** No se realizan commits directos en `develop`. El código se integra mediante Pull Requests desde ramas `feature/*`, `release/*` o `hotfix/*`.

#### B. Ramas de Soporte (Temporales)

Tienen un propósito específico y un ciclo de vida limitado. Se eliminan tras ser integradas:

| Tipo de Rama | Rama Origen | Rama Destino de Integración | Convención de Nombre | Propósito |
| :--- | :--- | :--- | :--- | :--- |
| **Feature** | `develop` | `develop` | `feature/<nombre-descriptivo>` o `feature/MANI-<ticket>` | Desarrollo de nuevas funcionalidades o mejoras técnicas. |
| **Release** | `develop` | `main` **y** `develop` | `release/v<version>` (ej: `release/v1.1.0`) | Estabilización de versión, corrección de errores menores, actualización de metadata/changelog. |
| **Hotfix** | `main` | `main` **y** `develop` | `hotfix/v<version>` (ej: `hotfix/v1.0.1`) | Resolución inmediata de bugs críticos detectados en el entorno de producción. |

---

### 1.3 Guías de Trabajo y Comandos Paso a Paso

#### A. Inicialización del Repositorio

Para comenzar con la estructura Gitflow, la rama `develop` se crea a partir de `main` y se publica en el repositorio remoto:

```bash
# Asegurarse de estar en main con la ultima version
git checkout main
git pull origin main

# Crear la rama develop a partir de main
git checkout -b develop

# Publicar develop en el remoto
git push -u origin develop
```

---

#### B. Ciclo de Vida de una Rama Feature

Las ramas `feature` contienen el desarrollo de funcionalidades individuales. Cada nueva característica debe residir en su propia rama aislada y nacer siempre desde `develop`.

![Diagrama de ramas Feature](https://dam-cdn.atl.orangelogic.com/AssetLink/7yu4h3oai315s158nq6t313p25e82o32.svg)

##### 1. Creación de la Feature
```bash
# Actualizar develop local
git checkout develop
git pull origin develop

# Crear y cambiar a la rama feature
git checkout -b feature/login-autenticacion
```

##### 2. Desarrollo y Confirmaciones
Realizar confirmaciones frecuentes y atómicas siguiendo el estándar Conventional Commits:
```bash
git add lib/features/auth/
git commit -m "feat(auth): implementacion de formulario de inicio de sesion"
```

##### 3. Publicación y Creación de Pull Request
```bash
# Publicar rama feature en el remoto
git push -u origin feature/login-autenticacion
```
* Abrir un **Pull Request (PR)** en GitHub con destino hacia la rama `develop`.
* Solicitar revisión de código al equipo y verificar que pasen las pruebas automatizadas de integración continua.

##### 4. Finalización e Integración
Una vez aprobado el Pull Request, la rama se integra en `develop` y se elimina la rama local y remota:
```bash
# Integracion manual mediante CLI (si no se realiza directamente via GitHub PR merge):
git checkout develop
git pull origin develop
git merge --no-ff feature/login-autenticacion
git push origin develop

# Eliminar rama local y remota
git branch -d feature/login-autenticacion
git push origin --delete feature/login-autenticacion
```

> [!NOTE]
> La bandera `--no-ff` (*no fast-forward*) conserva el historial documental y la agrupación de los commits que integraron la característica.

---

#### C. Ciclo de Vida de una Rama Release

Cuando `develop` ha acumulado suficientes funcionalidades para un lanzamiento planificado, se genera una rama `release`.

![Diagrama de ramas Release](https://dam-cdn.atl.orangelogic.com/AssetLink/le16ot34d0e862mba18e7j7i502585eb.svg)

* **Permitido en release:** Pruebas de aceptación, correcciones de errores menores surgidos de la estabilización, actualización de número de versión en `pubspec.yaml` y redacción de notas de lanzamiento (`CHANGELOG.md`).
* **Prohibido en release:** Incorporar nuevas funcionalidades o cambios de arquitectura de gran envergadura.

##### 1. Creación de la Release
```bash
git checkout develop
git pull origin develop

# Crear la rama release con la version correspondiente
git checkout -b release/v1.0.0
git push -u origin release/v1.0.0
```

##### 2. Finalización de la Release
Una vez validada la versión, se integra en `main` (con su etiqueta de versión) y de regreso en `develop` para propagar los ajustes de release:

```bash
# 1. Integracion en main
git checkout main
git pull origin main
git merge --no-ff release/v1.0.0

# 2. Creacion del Tag de version
git tag -a v1.0.0 -m "Release version 1.0.0"

# 3. Integracion de retorno hacia develop
git checkout develop
git pull origin develop
git merge --no-ff release/v1.0.0

# 4. Publicacion de cambios y tags en el remoto
git push origin main
git push origin develop
git push origin --tags

# 5. Eliminacion de la rama release
git branch -d release/v1.0.0
git push origin --delete release/v1.0.0
```

---

#### D. Ciclo de Vida de una Rama Hotfix

Las ramas de mantenimiento urgente (`hotfix`) son las únicas ramas de soporte que se derivan directamente de `main`. Permiten solucionar un error crítico de producción sin tener que esperar a la siguiente release programada ni arrastrar cambios en desarrollo de `develop`.

![Diagrama de ramas Hotfix](https://dam-cdn.atl.orangelogic.com/AssetLink/t8b1bnptx6bn40wc43g83j02u5b61064.svg)

##### 1. Creación del Hotfix
```bash
git checkout main
git pull origin main

# Crear la rama hotfix a partir de main
git checkout -b hotfix/v1.0.1
```

##### 2. Resolución y Commit
```bash
git add lib/core/network/api_client.dart
git commit -m "fix(network): solucion de timeout en conexion con backend"
```

##### 3. Finalización e Integración del Hotfix
El hotfix debe integrarse en `main` con un nuevo tag de versión y simultáneamente en `develop` (o en la rama `release` activa si existiera):

```bash
# 1. Integracion en main
git checkout main
git pull origin main
git merge --no-ff hotfix/v1.0.1
git tag -a v1.0.1 -m "Hotfix version 1.0.1"

# 2. Integracion de retorno en develop
git checkout develop
git pull origin develop
git merge --no-ff hotfix/v1.0.1

# 3. Publicacion en remoto
git push origin main
git push origin develop
git push origin --tags

# 4. Eliminacion de la rama hotfix
git branch -d hotfix/v1.0.1
git push origin --delete hotfix/v1.0.1
```

---

### 1.4 Diagrama Visual del Flujo Completo

```mermaid
gitGraph
   commit id: "Initial Commit"
   branch develop
   checkout develop
   commit id: "Setup develop"
   branch feature/login
   checkout feature/login
   commit id: "feat: login UI"
   commit id: "feat: auth provider"
   checkout develop
   merge feature/login id: "Merge feature/login"
   branch release/v1.0.0
   checkout release/v1.0.0
   commit id: "bump version 1.0.0"
   checkout main
   merge release/v1.0.0 id: "Merge release v1.0.0" tag: "v1.0.0"
   checkout develop
   merge release/v1.0.0 id: "Sync release v1.0.0"
   checkout main
   branch hotfix/v1.0.1
   checkout hotfix/v1.0.1
   commit id: "fix: crash on start"
   checkout main
   merge hotfix/v1.0.1 id: "Merge hotfix v1.0.1" tag: "v1.0.1"
   checkout develop
   merge hotfix/v1.0.1 id: "Sync hotfix v1.0.1"
```

---

## 2. Estándar de Conventional Commits

El proyecto adopta la especificación [Conventional Commits v1.0.0](https://www.conventionalcommits.org/), una convención sobre los mensajes de confirmación que aporta legibilidad humana y facilita la automatización de versiones semánticas ([SemVer](https://semver.org/)) y la generación automática de notas de lanzamiento (`CHANGELOG.md`).

### 2.1 Estructura del Mensaje

Todo mensaje de commit debe estructurarse de la siguiente manera:

```text
<tipo>[ambito opcional]: <descripcion corta y concisa en imperativo o infinitivo>

[cuerpo opcional: explicacion detallada del contexto, motivacion y solucion]

[pie(s) de pagina opcional: referencias a tickets o aviso de cambios de ruptura]
```

---

### 2.2 Tipos de Commit Permitidos

| Tipo | Propósito | Incremento SemVer |
| :--- | :--- | :--- |
| **`feat`** | Incorpora una nueva funcionalidad para el usuario o sistema. | MINOR (`0.X.0`) |
| **`fix`** | Soluciona un bug o comportamiento erróneo. | PATCH (`0.0.X`) |
| **`docs`** | Cambios exclusivos en documentación (Markdown, comentarios de código). | Ninguno |
| **`style`** | Cambios de formato que no alteran el significado del código (espaciado, comas, linter). | Ninguno |
| **`refactor`** | Reestructuración del código fuente sin añadir características ni corregir bugs. | Ninguno |
| **`perf`** | Modificación orientada a mejorar el rendimiento o consumo de recursos. | PATCH (`0.0.X`) |
| **`test`** | Adición o corrección de pruebas unitarias, de widgets o integración. | Ninguno |
| **`build`** | Cambios que afectan el sistema de construcción o dependencias (`pubspec.yaml`, Gradle, Pods). | Ninguno / PATCH |
| **`ci`** | Modificaciones en pipelines de integración y despliegue continuo (GitHub Actions, workflows). | Ninguno |
| **`chore`** | Tareas auxiliares de mantenimiento y configuración que no modifican código fuente. | Ninguno |
| **`revert`** | Revierte una confirmación previa registrada en el historial. | Según cambio revertido |

---

### 2.3 Ámbitos (Scopes) Recomendados para MANI-Flutter

El ámbito delimita la sección de la aplicación afectada por la modificación:

* **`auth`**: Módulo de autenticación, login, registro y gestión de sesiones.
* **`core`**: Configuraciones base, clientes HTTP, utilitarios y constantes globales.
* **`navigation`**: Enrutamiento, navegación profunda y guards de pantalla.
* **`ui`**: Componentes visuales reutilizables, widgets del sistema de diseño y pantallas.
* **`theme`**: Estilos, paleta de colores, tipografías y modos claro/oscuro.
* **`state`**: Gestión de estado (Riverpod, Bloc, Provider, etc.).
* **`api`**: Servicios de red, endpoints, DTOs y mapeadores de datos.
* **`assets`**: Imágenes, fuentes, iconos o archivos estáticos.

---

### 2.4 Cambios de Ruptura (Breaking Changes)

Un cambio de ruptura es aquel que introduce incompatibilidad con versiones previas (por ejemplo, modificación del contrato de un endpoint o reestructuración radical de una interfaz pública).

Se señala de dos formas:

1. **Agregando un signo de exclamación `!` antes de los dos puntos:**
   ```text
   feat(api)!: reestructurar el modelo de respuesta del usuario autenticado
   ```

2. **Indicando `BREAKING CHANGE:` en el pie del commit:**
   ```text
   feat(auth): migrar almacenamiento de tokens a Keychain seguro

   BREAKING CHANGE: las sesiones existentes almacenadas en SharedPreferences quedaran invalidadas y requeriran nuevo login.
   ```

---

### 2.5 Ejemplos Prácticos de Commits

#### Ejemplo 1: Nueva Funcionalidad Simple
```text
feat(ui): anadir boton de recuperacion de contrasena en login
```

#### Ejemplo 2: Corrección con Cuerpo y Referencia a Issue
```text
fix(navigation): corregir redireccion infinita al cerrar sesion

Al disparar el evento de logout, el estado global no reseteaba la ruta activa,
provocando un bucle de navegacion entre splash y login.

Closes #45
```

#### Ejemplo 3: Tarea de Mantenimiento / Build
```text
build(deps): actualizar version de flutter_bloc a 8.1.3
```

#### Comparativa: Commits Correctos vs Incorrectos

| Correcto | Incorrecto (No utilizar) |
| :--- | :--- |
| `feat(auth): anadir validacion de longitud en campo password` | `cambios en el login` |
| `fix(core): solucionar excepcion de timeout en peticiones HTTP` | `fix bug` |
| `docs(wiki): actualizar diagrama de arquitectura` | `docs` |
| `refactor(ui): extraer widget de tarjeta de balance` | `refactorizacion general` |

---

## 3. Protocolo para la Creación y Revisión de Pull Requests (PR)

Los Pull Requests son el mecanismo central de integración de código y control de calidad. Ningún cambio entra en las ramas principales (`main` o `develop`) sin pasar por un Pull Request aprobado.

![Flujo de trabajo de Pull Requests](https://dam-cdn.atl.orangelogic.com/AssetLink/5luw31730l4vxnyx65f7w1j58bt447k4.svg)

---

### 3.1 Preparación Previa a la Apertura del PR

Antes de abrir un Pull Request, el desarrollador debe verificar localmente:

1. **Sincronización con la rama destino:**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout feature/mi-funcionalidad
   git pull --rebase origin develop
   ```
2. **Análisis estático y formateo:**
   ```bash
   dart format --output=none --set-exit-if-changed .
   flutter analyze
   ```
3. **Ejecución de pruebas:**
   ```bash
   flutter test
   ```

---

### 3.2 Convención de Título del Pull Request

El título del Pull Request debe seguir el mismo estándar de **Conventional Commits**:

* `feat(auth): implementacion de flujo de autenticacion biometrica`
* `fix(network): manejo de error 401 y refresco de tokens`
* `refactor(database): migracion a nuevo esquema de persistencia local`

---

### 3.3 Plantilla Estándar de Descripción de Pull Request

Al abrir un PR en GitHub, se debe completar la siguiente plantilla estructurada:

```markdown
## Descripcion del Cambio
Breve resumen que explique el contexto del cambio, el problema que resuelve y las decisiones tecnicas relevantes adoptadas.

## Tipo de Cambio
- [ ] Nueva funcionalidad (`feat`)
- [ ] Correccion de error (`fix`)
- [ ] Refactorizacion de codigo (`refactor`)
- [ ] Actualizacion de documentacion (`docs`)
- [ ] Cambio en dependencias o build (`build` / `ci`)

## Issue o Ticket Vinculado
Closes #NUMERO_ISSUE (o MANI-123)

## Plan de Pruebas y Verificacion
- [ ] Pruebas unitarias ejecutadas exitosamente (`flutter test`).
- [ ] Analisis estatico sin advertencias (`flutter analyze`).
- [ ] Verificacion manual en simulador / dispositivo real (Android / iOS).

## Capturas de Pantalla / Grabaciones (Si aplica)
Adjuntar evidencia visual para cambios de interfaz de usuario.
```

---

### 3.4 Proceso de Revisión de Código (Code Review)

![Actividad y revision en un Pull Request](https://dam-cdn.atl.orangelogic.com/AssetLink/2m2f0va847wynn058ov4i3j514ang2m5.svg)

#### Responsabilidades del Revisor
* Verificar que el código respete los principios de Clean Architecture y las guías de estilo de Dart.
* Asegurar que no existan fugas de memoria (controladores no cerrados, *listeners* no desechados en `dispose`).
* Comprobar que se hayan incluido pruebas automatizadas cuando corresponda.
* Proporcionar retroalimentación constructiva, clara y accionable.

#### Responsabilidades del Autor
* Responder oportunamente a las observaciones del revisor.
* Realizar los ajustes solicitados mediante nuevos commits en la misma rama del PR.
* Solicitar una re-evaluación una vez solventadas las observaciones.

---

### 3.5 Criterios de Aprobación y Fusión

Para que un Pull Request pueda ser fusionado:

1. Debe contar con al menos **1 aprobación formal** de un revisor.
2. Todas las conversaciones de revisión deben estar marcadas como **Resueltas**.
3. Todos los checks automatizados del pipeline de CI/CD deben haber finalizado en estado **Exitoso** (específicamente el check obligatorio `Flutter Lint, Test & Build Check` para `main`).
4. La rama debe estar estrictamente sincronizada con la base (**`Require branches to be up to date before merging`**).
5. La integración debe realizarse mediante **Merge Commit (`--no-ff`)** para conservar la trazabilidad histórica definida en el modelo Gitflow.

> [!NOTE]
> Para conocer a detalle la configuración del pipeline, reglas de protección, contenedores y releases, consultar [[Guía de Despliegue y CI/CD|Despliegue-y-CICD]].

---

## 4. Reglas y Buenas Prácticas del Equipo

1. **Protección de ramas:** Las ramas `main` y `develop` deben contar con reglas de protección en GitHub que exijan al menos una aprobación en Pull Request y la aprobación de los checks de CI/CD antes de permitir la mezcla.
2. **Atomicidad de commits:** Cada confirmación de cambios debe representar una unidad de trabajo coherente y verificable.
3. **Estándar de mensajes de commit ([Conventional Commits](https://www.conventionalcommits.org/)):**
   * `feat(modulo): nueva funcionalidad`
   * `fix(modulo): correccion de error`
   * `docs(modulo): cambios en documentacion`
   * `refactor(modulo): reestructuracion de codigo sin alterar comportamiento`
   * `test(modulo): adicion o modificacion de pruebas`
   * `chore(modulo): mantenimiento, configuracion o actualizacion de dependencias`
4. **Sincronización frecuente:** Actualizar las ramas de desarrollo local mediante `git pull --rebase origin develop` antes de someter un Pull Request para prevenir conflictos complejos de integración.

---

## 5. Referencias y Enlaces de Interés

* **Gitflow Workflow:** [Atlassian Git Tutorial - Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* **Comparativa de flujos de trabajo:** [Atlassian Git Tutorial - Comparing Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)
* **Artículo original de Vincent Driessen:** [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)
* **Especificación de Conventional Commits:** [Conventional Commits Specification v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
* **Guía de Pull Requests de Atlassian:** [Atlassian Git Tutorial - Making a Pull Request](https://www.atlassian.com/git/tutorials/making-a-pull-request)
* **Documentación oficial de GitHub sobre PRs:** [GitHub Docs - About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
* **Versionado Semántico:** [Semantic Versioning 2.0.0 (SemVer)](https://semver.org/)
