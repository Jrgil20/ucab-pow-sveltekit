# Guía de Entorno y Configuración (Setup)

Este documento describe los requisitos y pasos necesarios para inicializar, ejecutar y construir el proyecto tanto en un entorno local nativo como utilizando contenedores de desarrollo (**Dev Containers**).

---

## 1. Requisitos Previos

- **Node.js**: Versión `>= 18.x` recomendada.
- **Gestor de Paquetes**: **pnpm** (versión `>= 8.x`).
- **Docker y VS Code** *(opcional)*: Requerido únicamente si se utiliza el flujo de trabajo con Dev Containers.

> [!IMPORTANT]
> **Uso estricto de PNPM:**  
> Este proyecto utiliza exclusivamente `pnpm` como gestor de paquetes y su respectivo `pnpm-lock.yaml`. Queda estrictamente prohibido el uso de `npm` o `yarn` (`npm install`, `npx`, `yarn`), ya que generan inconsistencias en el árbol de dependencias y lockfiles incompatibles.

---

## 2. Configuración en Entorno Local

### 2.1 Instalación de dependencias

Clonar el repositorio y ejecutar dentro del directorio raíz:

```bash
pnpm install
```

### 2.2 Scripts disponibles

| Comando | Descripción |
|---|---|
| `pnpm run dev` | Inicia el servidor de desarrollo Vite con Hot Module Replacement (HMR). |
| `pnpm run dev -- --open` | Inicia el servidor de desarrollo y abre automáticamente el navegador. |
| `pnpm run build` | Compila y empaqueta la aplicación para producción. |
| `pnpm run preview` | Previsualiza localmente el build de producción generado. |
| `pnpm run check` | Ejecuta la sincronización de SvelteKit y verificación estática de tipos con `svelte-check`. |
| `pnpm run check:watch` | Verificación de tipos en modo continuo (watch). |
| `pnpm run lint` | Ejecuta validaciones de formato y estilo con Prettier y ESLint. |
| `pnpm run format` | Corrige automáticamente el formateo de código con Prettier. |

---

## 3. Uso con VS Code Dev Containers (Docker)

El proyecto cuenta con una configuración completa en el directorio `.devcontainer/` basada en Docker y Docker Compose para proporcionar un entorno de desarrollo aislado, reproducible e idéntico para todos los colaboradores.

### 3.1 Requisitos para Dev Containers
- Docker Desktop (en macOS/Windows) o Docker Engine con Docker Compose v2 (en Linux).
- Visual Studio Code con la extensión oficial **Dev Containers** (`ms-vscode-remote.remote-containers`).

### 3.2 Pasos para iniciar el contenedor
1. Abrir la carpeta del proyecto en VS Code.
2. Presionar `F1` (o `Ctrl+Shift+P` / `Cmd+Shift+P`) para desplegar la paleta de comandos.
3. Seleccionar **Dev Containers: Reopen in Container** (o *Reabrir en contenedor*).
4. VS Code construirá la imagen definida en `.devcontainer/Dockerfile` y configurará el entorno automáticamente.
5. Una vez dentro de la terminal integrada del contenedor, instalar dependencias e iniciar el servidor:

```bash
pnpm install
pnpm run dev -- --host
```

El servidor estará accesible en el navegador en `http://localhost:5173`.
