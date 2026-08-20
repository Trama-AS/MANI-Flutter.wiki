# Comandos Basicos de Git

Esta guia proporciona una referencia rapida y estructurada de los conceptos fundamentales y comandos esenciales de Git necesarios para el desarrollo diario en el proyecto **MANI-Flutter**, fundamentada en la documentacion y tutoriales tecnicos de [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials).

---

## 1. Arquitectura y Estados de Archivos en Git

Git administra los archivos a traves de tres areas principales en el entorno local antes de su publicacion en el repositorio remoto:

1. **Directorio de Trabajo (Working Directory):** Archivos en su estado actual editados en el editor o IDE.
2. **Area de Preparacion (Staging Area / Index):** Espacio intermedio donde se seleccionan y organizan los cambios que formaran parte del proximo commit.
3. **Repositorio Local (Local Repository):** Historial permanente de confirmaciones (commits) almacenado localmente en el directorio `.git`.
4. **Repositorio Remoto (Remote Repository):** Version del proyecto alojada en un servidor compartido (GitHub).

![Estados de preparacion y confirmacion de cambios en Git](https://dam-cdn.atl.orangelogic.com/AssetLink/7e8edfi01sepid8h42rvet12826hit6x.svg)

---

## 2. Configuracion Inicial de Usuario

Antes de realizar confirmaciones, es indispensable contar con la identidad configurada a nivel global o local:

```bash
# Configuracion global de nombre y correo electronico
git config --global user.name "Nombre Apellido"
git config --global user.email "correo@dominio.com"

# Verificacion de la configuracion activa
git config --list --show-origin
```

---

## 3. Comandos Esenciales de Trabajo Diario

### 3.1 Inspeccion y Estado

```bash
# Consultar el estado del arbol de trabajo y del area de preparacion
git status

# Comparar cambios no preparados contra el ultimo commit
git diff

# Comparar cambios preparados (en Staging Area) contra el ultimo commit
git diff --staged

# Visualizar el historial cronologico de commits
git log --oneline --graph --decorate -n 15
```

### 3.2 Preparacion y Confirmacion de Cambios

```bash
# Agregar archivos individuales o directorios al area de preparacion
git add ruta/al/archivo.dart
git add lib/features/

# Agregar todos los archivos modificados y nuevos del proyecto
git add .

# Registrar los cambios preparados en el repositorio local con un mensaje explicativo
git commit -m "feat(modulo): descripcion concisa del cambio"

# Modificar el ultimo commit local (mensaje o archivos omitidos) antes de publicar
git commit --amend
```

### 3.3 Gestion de Ramas (Branching)

![Aislamiento y bifurcacion de ramas en Git](https://dam-cdn.atl.orangelogic.com/AssetLink/t6mv38ub0shhig70ptw2570lt8jk75v5.svg)

```bash
# Listar todas las ramas locales
git branch

# Listar ramas locales y remotas
git branch -a

# Crear una nueva rama sin cambiarse a ella
git branch nombre-de-rama

# Crear y cambiarse inmediatamente a la nueva rama
git checkout -b nombre-de-rama
# O utilizando la sintaxis moderna:
git switch -c nombre-de-rama

# Cambiar entre ramas existentes
git checkout develop
git switch develop

# Eliminar una rama local integrada
git branch -d nombre-de-rama

# Forzar la eliminacion de una rama local no integrada
git branch -D nombre-de-rama
```

### 3.4 Sincronizacion con el Repositorio Remoto

```bash
# Descargar referencias y objetos del remoto sin alterar la rama de trabajo
git fetch origin

# Descargar e integrar los cambios del remoto en la rama local activa
git pull origin develop

# Descargar e integrar aplicando rebase (mantiene un historial lineal)
git pull --rebase origin develop

# Publicar una nueva rama local en el repositorio remoto
git push -u origin nombre-de-rama

# Publicar confirmaciones en una rama ya rastreada
git push origin nombre-de-rama
```

---

## 4. Almacenamiento Temporal de Cambios (Git Stash)

El comando `git stash` permite guardar temporalmente modificaciones no confirmadas del directorio de trabajo para cambiar de rama o realizar otras tareas sin perder el avance:

```bash
# Guardar cambios locales en el stash con una descripcion
git stash save "trabajo en progreso: refactorizacion de ui"

# Listar los elementos almacenados en el stash
git stash list

# Restaurar el ultimo stash y eliminarlo de la lista
git stash pop

# Restaurar un stash especifico por su indice sin eliminarlo
git stash apply stash@{0}

# Eliminar un stash especifico
git stash drop stash@{0}

# Limpiar todos los stashes guardados
git stash clear
```

---

## 5. Resolucion Basica de Conflictos

Cuando dos ramas modifican las mismas lineas en un archivo y se intenta una fusion (`merge` o `rebase`), Git senala un conflicto:

1. **Identificar los archivos en conflicto:**
   ```bash
   git status
   ```
2. **Abrir los archivos afectados y resolver los delimitadores de conflicto:**
   ```text
   <<<<<<< HEAD
   // Codigo existente en la rama actual
   =======
   // Codigo entrante de la rama que se esta integrando
   >>>>>>> feature/nueva-funcionalidad
   ```
3. **Marcar los conflictos como resueltos y completar la integracion:**
   ```bash
   git add archivo_resuelto.dart
   git commit -m "fix(merge): resolucion de conflicto de integracion"
   ```

---

## 6. Referencias y Recursos de Aprendizaje

* Guia de inicio y configuracion: [Atlassian Git Tutorial - Setting up a repository](https://www.atlassian.com/git/tutorials/setting-up-a-repository)
* Guardado de cambios e historial: [Atlassian Git Tutorial - Saving Changes](https://www.atlassian.com/git/tutorials/saving-changes)
* Sincronizacion de repositorios: [Atlassian Git Tutorial - Syncing](https://www.atlassian.com/git/tutorials/syncing)
* Uso de ramas y fusiones: [Atlassian Git Tutorial - Using Branches](https://www.atlassian.com/git/tutorials/using-branches)
* Uso avanzado de Stash: [Atlassian Git Tutorial - Git Stash](https://www.atlassian.com/git/tutorials/saving-changes/git-stash)
