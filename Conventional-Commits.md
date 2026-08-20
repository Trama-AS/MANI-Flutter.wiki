# Conventional Commits y Guia de Pull Requests

Esta guia establece el estandar obligatorio para la redaccion de mensajes de confirmacion (**Conventional Commits**) y el protocolo para la creacion, revision e integracion de **Pull Requests (PR)** en el proyecto **MANI-Flutter**.

---

## 1. Estandar de Conventional Commits

El proyecto adopta la especificacion [Conventional Commits v1.0.0](https://www.conventionalcommits.org/), una convencion sobre los mensajes de commit que aporta legibilidad humana y facilita la automatizacion de versiones semanticas ([SemVer](https://semver.org/)) y la generacion automatica de notas de lanzamiento (`CHANGELOG.md`).

### 1.1 Estructura del Mensaje

Todo mensaje de commit debe estructurarse de la siguiente manera:

```text
<tipo>[ambito opcional]: <descripcion corta y concisa en imperativo o infinitivo>

[cuerpo opcional: explicacion detallada del contexto, motivacion y solucion]

[pie(s) de pagina opcional: referencias a tickets o aviso de cambios de ruptura]
```

---

### 1.2 Tipos de Commit Permitidos

| Tipo | Proposito | Incremento SemVer |
| :--- | :--- | :--- |
| **`feat`** | Incorpora una nueva funcionalidad para el usuario o sistema. | MINOR (`0.X.0`) |
| **`fix`** | Soluciona un bug o comportamiento erroneo. | PATCH (`0.0.X`) |
| **`docs`** | Cambios exclusivos en documentacion (Markdown, comentarios de codigo). | Ninguno |
| **`style`** | Cambios de formato que no alteran el significado del codigo (espaciado, comas, linter). | Ninguno |
| **`refactor`** | Reestructuracion del codigo fuente sin anadir caracteristicas ni corregir bugs. | Ninguno |
| **`perf`** | Modificacion orientada a mejorar el rendimiento o consumo de recursos. | PATCH (`0.0.X`) |
| **`test`** | Adicion o correccion de pruebas unitarias, de widgets o integracion. | Ninguno |
| **`build`** | Cambios que afectan el sistema de construccion o dependencias (`pubspec.yaml`, Gradle, Pods). | Ninguno / PATCH |
| **`ci`** | Modificaciones en pipelines de integracion y despliegue continuo (GitHub Actions, workflows). | Ninguno |
| **`chore`** | Tareas auxiliares de mantenimiento y configuracion que no modifican codigo fuente. | Ninguno |
| **`revert`** | Revierte una confirmacion previa registrada en el historial. | Segun cambio revertido |

---

### 1.3 Ambitos (Scopes) Recomendados para MANI-Flutter

El ambito delimita la seccion de la aplicacion afectada por la modificacion:

* **`auth`**: Modulo de autenticacion, login, registro y gestion de sesiones.
* **`core`**: Configuraciones base, clientes HTTP, utilitarios y constantes globales.
* **`navigation`**: Enrutamiento, navegacion profunda y guards de pantalla.
* **`ui`**: Componentes visuales reutilizables, widgets del sistema de diseno y pantallas.
* **`theme`**: Estilos, paleta de colores, tipografias y modos claro/oscuro.
* **`state`**: Gestion de estado (Riverpod, Bloc, Provider, etc.).
* **`api`**: Servicios de red, endpoints, DTOs y mapeadores de datos.
* **`assets`**: Imagenes, fuentes, iconos o archivos estaticos.

---

### 1.4 Cambios de Ruptura (Breaking Changes)

Un cambio de ruptura es aquel que introduce incompatibilidad con versiones previas (por ejemplo, modificacion del contrato de un endpoint o reestructuracion radical de una interfaz publica).

Se senala de dos formas:

1. **Agregando un signo de exclamacion `!` antes de los dos puntos:**
   ```text
   feat(api)!: reestructurar el modelo de respuesta del usuario autenticado
   ```

2. **Indicando `BREAKING CHANGE:` en el pie del commit:**
   ```text
   feat(auth): migrar almacenamiento de tokens a Keychain seguro

   BREAKING CHANGE: las sesiones existentes almacenadas en SharedPreferences quedaran invalidadas y requeriran nuevo login.
   ```

---

### 1.5 Ejemplos Practicos de Commits

#### Ejemplo 1: Nueva Funcionalidad Simple
```text
feat(ui): anadir boton de recuperacion de contrasena en login
```

#### Ejemplo 2: Correccion con Cuerpo y Referencia a Issue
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

## 2. Guia para la Creacion y Revision de Pull Requests (PR)

Los Pull Requests son el mecanismo central de integracion de codigo y control de calidad. Ningun cambio entra en las ramas principales (`main` o `develop`) sin pasar por un Pull Request aprobado.

![Flujo de trabajo de Pull Requests](https://dam-cdn.atl.orangelogic.com/AssetLink/5luw31730l4vxnyx65f7w1j58bt447k4.svg)

---

### 2.1 Preparacion Previa a la Apertura del PR

Antes de abrir un Pull Request, el desarrollador debe verificar localmente:

1. **Sincronizacion con la rama destino:**
   ```bash
   git checkout develop
   git pull origin develop
   git checkout feature/mi-funcionalidad
   git pull --rebase origin develop
   ```
2. **Analisis estatico y formateo:**
   ```bash
   flutter format .
   flutter analyze
   ```
3. **Ejecucion de pruebas:**
   ```bash
   flutter test
   ```

---

### 2.2 Convencion de Titulo del Pull Request

El titulo del Pull Request debe seguir el mismo estandar de **Conventional Commits**:

* `feat(auth): implementacion de flujo de autenticacion biometrica`
* `fix(network): manejo de error 401 y refresco de tokens`
* `refactor(database): migracion a nuevo esquema de persistencia local`

---

### 2.3 Plantilla Estandar de Descripcion de Pull Request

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

### 2.4 Proceso de Revision de Codigo (Code Review)

![Actividad y revision en un Pull Request](https://dam-cdn.atl.orangelogic.com/AssetLink/2m2f0va847wynn058ov4i3j514ang2m5.svg)

#### Responsabilidades del Revisor
* Verificar que el codigo respete los principios de Clean Architecture y las guias de estilo de Dart.
* Asegurar que no existan fugas de memoria (controllers no cerrados, listeners no desechados en `dispose`).
* Comprobar que se hayan incluido pruebas automatizadas cuando corresponda.
* Proporcionar retroalimentacion constructiva, clara y accionable.

#### Responsabilidades del Autor
* Responder oportunamente a las observaciones del revisor.
* Realizar los ajustes solicitados mediante nuevos commits en la misma rama del PR.
* Solicitar una re-evaluacion una vez solventadas las observaciones.

---

### 2.5 Criterios de Aprobacion y Fusion

Para que un Pull Request pueda ser fusionado:

1. Debe contar con al menos **1 aprobacion formal** de un revisor.
2. Todas las conversaciones de revision deben estar marcadas como **Resueltas**.
3. Todos los checks automatizados del pipeline de CI/CD deben haber finalizado en estado **Exitoso**.
4. La integracion debe realizarse mediante **Merge Commit (`--no-ff`)** para conservar la trazabilidad historica definida en el modelo Gitflow.

---

## 3. Referencias y Enlaces de Interes

* Especificacion oficial de mensajes de commit: [Conventional Commits Specification v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)
* Guia de creacion y gestion de Pull Requests: [Atlassian Git Tutorial - Making a Pull Request](https://www.atlassian.com/git/tutorials/making-a-pull-request)
* Documentacion de GitHub sobre Pull Requests: [GitHub Docs - About pull requests](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
* Versionado Semantico: [Semantic Versioning 2.0.0](https://semver.org/)
