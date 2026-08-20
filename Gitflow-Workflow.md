# Gitflow Workflow

Esta guia describe el modelo de ramificacion **Gitflow Workflow** adoptado como estandar de desarrollo para el proyecto **MANI-Flutter**. La metodologia se basa en el diseno original de Vincent Driessen y en las directrices tecnicas detalladas por [Atlassian Gitflow Workflow Tutorial](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).

---

## 1. Introduccion al Flujo Gitflow

Gitflow es un modelo estricto de gestion de ramas disenado en torno al ciclo de vida de lanzamientos programados de software. Proporciona una estructura clara y un marco de trabajo aislado para:

* Desarrollar nuevas caracteristicas en paralelo sin interferir con la estabilidad del proyecto.
* Preparar, estabilizar y auditar releases de produccion.
* Implementar correcciones urgentes de errores criticos (hotfixes) en produccion de forma controlada y sin comprometer el trabajo en curso.

---

## 2. Estructura de Ramas

Gitflow divide las ramas en dos categorias principales: **Ramas Principales (Historicas)** y **Ramas de Soporte (Temporales)**.

![Estructura general de ramas historicas main y develop](https://dam-cdn.atl.orangelogic.com/AssetLink/3we6dfk04vp4y2f0f2188t6j13n4424h.svg)

### 2.1 Ramas Principales (Historicas)

Tienen una duracion indefinida y permanecen a lo largo de toda la vida util del repositorio:

* **`main`:**
  * Almacena el historial oficial de lanzamientos y codigo puesto en produccion.
  * Todo commit en `main` representa una version estable y operable.
  * Cada integracion en `main` se acompana de una etiqueta de version semantica (`vX.Y.Z`).
  * **Regla estricta:** No se realizan commits directos en `main`. Las unicas modificaciones provienen de integraciones de ramas `release/*` o `hotfix/*`.

* **`develop`:**
  * Rama de integracion continua para el desarrollo de nuevas funcionalidades.
  * Sirve como base para iniciar todas las ramas de caracteristicas (`feature/*`).
  * Contiene el codigo completo que conformara el proximo lanzamiento.
  * **Regla estricta:** No se realizan commits directos en `develop`. El codigo se integra mediante Pull Requests desde ramas `feature/*`, `release/*` o `hotfix/*`.

---

### 2.2 Ramas de Soporte (Temporales)

Tienen un proposito especifico y un ciclo de vida limitado. Se eliminan tras ser integradas:

| Tipo de Rama | Rama Origen | Rama Destino de Integracion | Convencion de Nombre | Proposito |
| :--- | :--- | :--- | :--- | :--- |
| **Feature** | `develop` | `develop` | `feature/<nombre-descriptivo>` o `feature/MANI-<ticket>` | Desarrollo de nuevas funcionalidades o mejoras tecnicas. |
| **Release** | `develop` | `main` **y** `develop` | `release/v<version>` (ej: `release/v1.1.0`) | Estabilizacion de version, correccion de errores menores, actualizacion de metadata/changelog. |
| **Hotfix** | `main` | `main` **y** `develop` | `hotfix/v<version>` (ej: `hotfix/v1.0.1`) | Resolucion inmediata de bugs criticos detectados en el entorno de produccion. |

---

## 3. Guias de Trabajo y Comandos Paso a Paso

### 3.1 Inicializacion del Repositorio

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

### 3.2 Ciclo de Vida de una Rama Feature

Las ramas `feature` contienen el desarrollo de funcionalidades individuales. Cada nueva caracteristica debe residir en su propia rama aislada y nacer siempre desde `develop`.

![Diagrama de ramas Feature](https://dam-cdn.atl.orangelogic.com/AssetLink/7yu4h3oai315s158nq6t313p25e82o32.svg)

#### A. Creacion de la Feature
```bash
# Actualizar develop local
git checkout develop
git pull origin develop

# Crear y cambiar a la rama feature
git checkout -b feature/login-autenticacion
```

#### B. Desarrollo y Confirmaciones
Realizar confirmaciones frecuentes y atomicas:
```bash
git add lib/features/auth/
git commit -m "feat(auth): implementacion de formulario de inicio de sesion"
```

#### C. Publicacion y Creacion de Pull Request
```bash
# Publicar rama feature en el remoto
git push -u origin feature/login-autenticacion
```
* Abrir un **Pull Request (PR)** en GitHub con destino hacia la rama `develop`.
* Solicitar revision de codigo al equipo y verificar que pasen las pruebas automatizadas de integracion continua.

#### D. Finalizacion e Integracion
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
> La bandera `--no-ff` (no fast-forward) conserva el historial documental y la agrupacion de los commits que integraron la caracteristica.

---

### 3.3 Ciclo de Vida de una Rama Release

Cuando `develop` ha acumulado suficientes funcionalidades para un lanzamiento planificado, se genera una rama `release`.

![Diagrama de ramas Release](https://dam-cdn.atl.orangelogic.com/AssetLink/le16ot34d0e862mba18e7j7i502585eb.svg)

* **Permitido en release:** Pruebas de aceptacion, correcciones de errores menores surgidos de la estabilizacion, actualizacion de numero de version en `pubspec.yaml` y redaccion de notas de lanzamiento (`CHANGELOG.md`).
* **Prohibido en release:** Incorporar nuevas funcionalidades o cambios de arquitectura de gran envergadura.

#### A. Creacion de la Release
```bash
git checkout develop
git pull origin develop

# Crear la rama release con la version correspondiente
git checkout -b release/v1.0.0
git push -u origin release/v1.0.0
```

#### B. Finalizacion de la Release
Una vez validada la version, se integra en `main` (con su etiqueta de version) y de regreso en `develop` para propagar los ajustes de release:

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

### 3.4 Ciclo de Vida de una Rama Hotfix

Las ramas de mantenimiento urgente (`hotfix`) son las unicas ramas de soporte que se derivan directamente de `main`. Permiten solucionar un error critico de produccion sin tener que esperar a la siguiente release programada ni arrastrar cambios en desarrollo de `develop`.

![Diagrama de ramas Hotfix](https://dam-cdn.atl.orangelogic.com/AssetLink/t8b1bnptx6bn40wc43g83j02u5b61064.svg)

#### A. Creacion del Hotfix
```bash
git checkout main
git pull origin main

# Crear la rama hotfix a partir de main
git checkout -b hotfix/v1.0.1
```

#### B. Resolucion y Commit
```bash
git add lib/core/network/api_client.dart
git commit -m "fix(network): solucion de timeout en conexion con backend"
```

#### C. Finalizacion e Integracion del Hotfix
El hotfix debe integrarse en `main` con un nuevo tag de version y simultaneamente en `develop` (o en la rama `release` activa si existiera):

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

## 4. Diagrama Visual del Flujo Completo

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

## 5. Reglas y Buenas Practicas del Equipo

1. **Proteccion de ramas:** Las ramas `main` y `develop` deben contar con reglas de proteccion en GitHub que exijan al menos una aprobacion en Pull Request y la aprobacion de los checks de CI/CD antes de permitir la mezcla.
2. **Atomicidad de commits:** Cada confirmacion de cambios debe representar una unidad de trabajo coherente y verificable.
3. **Estandar de mensajes de commit ([Conventional Commits](https://www.conventionalcommits.org/)):**
   * `feat(modulo): nueva funcionalidad`
   * `fix(modulo): correccion de error`
   * `docs(modulo): cambios en documentacion`
   * `refactor(modulo): reestructuracion de codigo sin alterar comportamiento`
   * `test(modulo): adicion o modificacion de pruebas`
   * `chore(modulo): mantenimiento, configuracion o actualizacion de dependencias`
4. **Sincronizacion frecuente:** Actualizar las ramas de desarrollo local mediante `git pull --rebase origin develop` antes de someter un Pull Request para prevenir conflictos complejos de integracion.

---

## 6. Referencias y Lecturas Complementarias

* Tutorial principal de referencia: [Atlassian Git Tutorial - Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
* Comparativa de flujos de trabajo en Git: [Atlassian Git Tutorial - Comparing Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)
* Articulo original de Vincent Driessen: [A successful Git branching model](https://nvie.com/posts/a-successful-git-branching-model/)
* Estandar de mensajes de confirmacion: [Conventional Commits Specification](https://www.conventionalcommits.org/en/v1.0.0/)
* Versionado Semantico: [Semantic Versioning 2.0.0](https://semver.org/)
