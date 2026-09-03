# Guía de Despliegue, CI/CD y Contenedores

Este documento describe la arquitectura de Integración y Entrega Continua (**CI/CD**), la política de protección de ramas (**Branch Protection Rulesets**), la construcción y publicación de contenedores en **GitHub Packages (GHCR)** y el protocolo automatizado de **Releases** para el proyecto **MANI-Flutter**.

---

## Tabla de Contenidos

1. [Visión General del Ciclo CI/CD](#1-visión-general-del-ciclo-cicd)
2. [Validación de Integridad en Pull Requests (CI)](#2-validación-de-integridad-en-pull-requests-ci)
   - 2.1 [Workflow `ci.yml`](#21-workflow-ciyml)
   - 2.2 [Comprobaciones Ejecutadas](#22-comprobaciones-ejecutadas)
3. [Políticas de Protección de Rama (Branch Protection Rulesets)](#3-políticas-de-protección-de-rama-branch-protection-rulesets)
   - 3.1 [Estado de Aplicación y Configuración en `main`](#31-estado-de-aplicación-y-configuración-en-main)
   - 3.2 [Checks de Estado Obligatorios (Required Checks)](#32-checks-de-estado-obligatorios-required-checks)
   - 3.3 [Requisito de Sincronización Previa (`Up to Date`)](#33-requisito-de-sincronización-previa-up-to-date)
4. [Empaquetado en Docker y GitHub Container Registry (GHCR)](#4-empaquetado-en-docker-y-github-container-registry-ghcr)
   - 4.1 [Arquitectura Multi-Stage de la Imagen](#41-arquitectura-multi-stage-de-la-imagen)
   - 4.2 [Configuración de Nginx para Flutter Web SPA](#42-configuración-de-nginx-para-flutter-web-spa)
   - 4.3 [Workflow `docker-publish.yml`](#43-workflow-docker-publishyml)
   - 4.4 [Descarga y Ejecución Local del Contenedor](#44-descarga-y-ejecución-local-del-contenedor)
5. [Estrategia y Publicación de Releases](#5-estrategia-y-publicación-de-releases)
   - 5.1 [Workflow `release.yml`](#51-workflow-releaseyml)
   - 5.2 [Flujo de Lanzamiento Paso a Paso](#52-flujo-de-lanzamiento-paso-a-paso)
   - 5.3 [Artefactos Generados](#53-artefactos-generados)

---

## 1. Visión General del Ciclo CI/CD

El repositorio implementa un flujo automatizado mediante **GitHub Actions** orientado a preservar la estabilidad del código en `main`, garantizar que ningún cambio rompa funcionalidades existentes y empaquetar versiones estables en contenedores y artefactos descargables.

```mermaid
flowchart TD
    subgraph Desarrollo
        Dev([Desarrollador]) -->|git push| PR[Pull Request a main]
    end

    subgraph CI [Integración Continua: ci.yml]
        PR --> Lint[dart format]
        Lint --> Analyze[flutter analyze]
        Analyze --> Test[flutter test]
        Test --> BuildCheck[flutter build web]
    end

    subgraph Protección [Branch Protection Ruleset]
        BuildCheck --> Gate{¿Pasan todos los checks y rama sincronizada?}
        Gate -->|No| Block[Merge Bloqueado]
        Gate -->|Sí| Allow[Merge Habilitado]
    end

    subgraph CD [Entrega Continua / Publicación]
        Allow --> Merge[Merge a main]
        Merge --> DockerPublish[docker-publish.yml\nPush ghcr.io:latest]
        Tag([git push tag v*]) --> ReleaseFlow[release.yml\nCrea Release + Zip Web]
        Tag --> DockerTag[docker-publish.yml\nPush ghcr.io:v*]
    end
```

---

## 2. Validación de Integridad en Pull Requests (CI)

### 2.1 Workflow `ci.yml`

Ubicado en `.github/workflows/ci.yml`, este flujo actúa como el guardián de calidad del proyecto.

* **Disparadores (Triggers):**
  * Todo `pull_request` con destino a la rama `main`.
  * Todo `push` directo sobre la rama `main`.
* **Entorno:** `ubuntu-latest` configurado con Flutter (`channel: 'stable'`) y soporte de caché para acelerar ejecuciones sucesivas.

### 2.2 Comprobaciones Ejecutadas

El job `Flutter Lint, Test & Build Check` ejecuta secuencialmente las siguientes validaciones:

| Paso | Comando | Propósito |
| :--- | :--- | :--- |
| **1. Dependencias** | `flutter pub get` | Resuelve y descarga las dependencias declaradas en `pubspec.yaml`. |
| **2. Formato de Código** | `dart format --output=none --set-exit-if-changed .` | Verifica que todos los archivos `.dart` cumplan con las reglas estándar de formateo. Falla si algún archivo no está formateado. |
| **3. Análisis Estático (Linter)** | `flutter analyze` | Inspecciona el código fuente en busca de errores sintácticos, advertencias de tipo y violaciones de linter configuradas en `analysis_options.yaml`. |
| **4. Pruebas Automatizadas** | `flutter test` | Ejecuta las suites de pruebas unitarias y de widgets (`test/widget_test.dart`). |
| **5. Verificación de Compilación** | `flutter build web --release` | Valida que la aplicación compile sin fallas en modo producción para Web. |

> [!IMPORTANT]
> Si cualquiera de estos pasos falla, el workflow se marca en rojo (`Failed`) y GitHub bloquea automáticamente la posibilidad de fusionar el Pull Request.

---

## 3. Políticas de Protección de Rama (Branch Protection Rulesets)

Para blindar la rama `main`, el repositorio cuenta con una regla de protección activa (**Ruleset / Branch Protection Rule**) configurada desde GitHub Settings.

### 3.1 Estado de Aplicación y Configuración en `main`

* **Targeting:** Rama `main` (por patrón o asignación directa).
* **Enforcement Status:** **Active** (la regla es de cumplimiento estricto y no se puede omitir).

### 3.2 Checks de Estado Obligatorios (Required Checks)

Está habilitada la opción **"Require status checks to pass"** con el siguiente check exacto registrado:

* **`Flutter Lint, Test & Build Check`** (proveído por GitHub Actions).

> [!WARNING]
> No deben añadirse checks genéricos o huérfanos que no existan en los workflows activos (como nombres genéricos sin prefijo), ya que de lo contrario GitHub esperará permanentemente una señal que nunca llegará y bloqueará los PRs de manera indefinida.

### 3.3 Requisito de Sincronización Previa (`Up to Date`)

Está activada la opción **"Require branches to be up to date before merging"**.

#### ¿Qué garantiza esta opción?
Evita el error silencioso de integración cruzada:
1. Si mientras trabajas en tu PR otro desarrollador fusiona cambios en `main`, tu rama queda desactualizada respecto a la base.
2. Sin este requisito, tus pruebas solo habrían corrido con el código viejo de `main`.
3. Al estar activado, GitHub inhabilita el botón de Merge hasta que hagas clic en **"Update branch"** (o ejecutes `git merge main` / `git rebase main` en local).
4. GitHub Actions re-evalúa el pipeline con el código combinado; si todo sigue en verde, se habilita el merge de forma 100% segura.

---

## 4. Empaquetado en Docker y GitHub Container Registry (GHCR)

La distribución web de la aplicación se empaqueta como una imagen de contenedor OCI lista para producción y se aloja en el registro de paquetes de GitHub (**GitHub Packages / GHCR**).

### 4.1 Arquitectura Multi-Stage de la Imagen

Definida en el archivo `Dockerfile` en la raíz del proyecto:

```dockerfile
# Etapa 1: Compilación de la aplicación Flutter Web
FROM ghcr.io/cirruslabs/flutter:stable AS builder
WORKDIR /app
COPY pubspec.yaml pubspec.lock ./
RUN flutter pub get
COPY . .
RUN flutter build web --release

# Etapa 2: Servidor web ligero de producción
FROM nginx:alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/build/web /usr/share/nginx/html
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

* **Etapa Builder:** Utiliza el entorno oficial de Flutter para resolver dependencias y compilar los archivos HTML, JavaScript y WebAssembly en `build/web`.
* **Etapa Runner:** Emplea una imagen mínima `nginx:alpine` (pesa menos de 25 MB) que solo incluye el servidor y los binarios estáticos ya generados, eliminando por completo el SDK de Flutter del contenedor final.

### 4.2 Configuración de Nginx para Flutter Web SPA

El archivo `nginx.conf` proporciona soporte para aplicaciones de una sola página (Single Page Applications):
* **Fallback a `index.html`:** Permite que las rutas de navegación interna de Flutter funcionen directamente desde la barra de direcciones del navegador sin retornar un error `404 Not Found`.
* **Cabeceras de Caché:** Optimiza la entrega de archivos estáticos (`.js`, `.css`, `.png`, `.svg`, `.wasm`).

### 4.3 Workflow `docker-publish.yml`

Ubicado en `.github/workflows/docker-publish.yml`, se encarga de:
1. Autenticarse contra `ghcr.io` utilizando el token nativo `GITHUB_TOKEN` con permisos `packages: write` (sin necesidad de crear secretos manuales).
2. Construir la imagen con soporte de caché de GitHub Actions (`cache-from: type=gha`).
3. Publicar la imagen en el registro del repositorio:
   ```text
   ghcr.io/trama-as/mani-flutter:<tag>
   ```

* **Estrategia de Tags generados:**
  * `latest`: Cada merge exitoso a la rama `main`.
  * `vX.Y.Z` y `vX.Y`: Cuando se sube un tag de versión de Git.
  * `<nombre-rama>`: Para seguimiento de ramas específicas.

### 4.4 Descarga y Ejecución Local del Contenedor

Cualquier miembro del equipo o sistema de despliegue puede consumir la imagen directamente:

```bash
# 1. Iniciar sesión en GitHub Container Registry (si el paquete es privado)
echo $GITHUB_TOKEN | docker login ghcr.io -u TU_USUARIO --password-stdin

# 2. Descargar la versión más reciente
docker pull ghcr.io/trama-as/mani-flutter:latest

# 3. Ejecutar el contenedor en el puerto local 8080
docker run -d -p 8080:80 --name mani-web ghcr.io/trama-as/mani-flutter:latest
```

Una vez levantado, la aplicación estará disponible en `http://localhost:8080`.

---

## 5. Estrategia y Publicación de Releases

El proyecto implementa lanzamientos automatizados mediante el workflow `.github/workflows/release.yml`.

### 5.1 Workflow `release.yml`

* **Disparador:** Se activa cuando se crea y empuja un tag con la convención de versionado semántico:
  `v[0-9]+.[0-9]+.[0-9]+*` (por ejemplo: `v1.0.0`, `v1.0.1`, `v1.1.0`).
* **Permisos:** Requiere `contents: write` para crear la Release en la interfaz de GitHub y adjuntar archivos binarios.

### 5.2 Flujo de Lanzamiento Paso a Paso

Cuando una versión esté lista para salir a producción:

```bash
# 1. Asegurarse de estar en main con la última versión probada y aprobada
git checkout main
git pull origin main

# 2. Crear la etiqueta semántica correspondiente
git tag v1.0.0

# 3. Empujar la etiqueta al repositorio remoto
git push origin v1.0.0
```

### 5.3 Artefactos Generados

Al recibir el tag, el pipeline:
1. Valida las pruebas unitarias.
2. Compila el paquete para Web en modo release (`flutter build web --release`).
3. Empaqueta el bundle en `flutter-web-release.zip`.
4. Crea la entrada en la sección **Releases** de GitHub:
   * Genera automáticamente las notas de la versión (**Release Notes / Changelog**) a partir de los Pull Requests y commits fusionados.
   * Adjunta el archivo `flutter-web-release.zip` como binario descargable.
5. De forma concurrente, el pipeline `docker-publish.yml` publica la imagen de contenedor con el tag `v1.0.0`.
