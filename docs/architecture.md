# Arquitectura del Proyecto

Este documento detalla la estructura técnica, componentes fundamentales y decisiones de diseño adoptadas en el proyecto.

---

## 1. Stack Tecnológico

El proyecto está estructurado como una aplicación web moderna utilizando las siguientes tecnologías clave:

| Tecnología | Rol / Propósito |
|---|---|
| **SvelteKit** (`^1.27.4`) | Framework fullstack para aplicaciones web con soporte para SSR (Server-Side Rendering) y CSR (Client-Side Rendering). |
| **Svelte** (`^4.2.7`) | Compilador reactivo de interfaz de usuario enfocado en alto rendimiento y mínima huella en tiempo de ejecución. |
| **TypeScript** (`^5.0.0`) | Tipado estático estricto para JavaScript, garantizando robustez y prevención de errores en desarrollo. |
| **Vite** (`^4.4.2`) | Herramienta de compilación rápida y servidor de desarrollo con HMR instantáneo. |
| **@sveltejs/adapter-auto** | Adaptador automático para despliegue en entornos soportados (Vercel, Netlify, Node, Cloudflare, etc.). |
| **ESLint & Prettier** | Reglas de linting y formateo de código con configuración para Svelte y TypeScript. |

---

## 2. Estructura de Directorios

La estructura del código fuente sigue el estándar del sistema de archivos de SvelteKit:

```text
├── .devcontainer/        # Configuración de Docker y Dev Containers para VS Code
├── docs/                 # Documentación técnica y bitácora del proyecto
│   ├── architecture.md   # Especificación de arquitectura y stack
│   ├── history.md        # Bitácora de evolución y contexto de ramas
│   └── setup.md          # Guía de instalación, dependencias y ejecución
├── src/
│   ├── lib/              # Código reutilizable: componentes, utilidades, stores
│   │   └── index.ts      # Punto de exportación de la librería interna
│   ├── routes/           # Enrutamiento basado en el sistema de archivos
│   │   └── +page.svelte  # Vista raíz principal de la aplicación
│   ├── app.d.ts          # Definiciones y tipos globales de la aplicación SvelteKit
│   └── app.html          # Plantilla base HTML del servidor
├── static/               # Activos estáticos públicos (imágenes, favicon, fuentes)
├── .eslintrc.cjs         # Configuración de ESLint
├── .prettierrc           # Configuración de Prettier
├── package.json          # Declaración de dependencias y scripts de ejecución
├── pnpm-lock.yaml        # Árbol exacto de dependencias resueltas
├── svelte.config.js      # Configuración de SvelteKit y preprocesadores
├── tsconfig.json         # Configuración estricta de TypeScript
└── vite.config.ts        # Configuración del bundler Vite
```

---

## 3. Enrutamiento y Convenciones de SvelteKit

El proyecto implementa el sistema de enrutamiento basado en directorios introducido en SvelteKit 1.0:

- **`+page.svelte`**: Define la interfaz de usuario de una ruta determinada.
- **`+page.server.ts`**: Ejecuta lógica exclusiva del lado del servidor (carga de datos y `Server Actions`).
- **`+layout.svelte`**: Provee envolturas y componentes compartidos entre rutas anidadas.
- **Ruta raíz (`/`)**: Implementada en `src/routes/+page.svelte`.

---

## 4. Guía para Nuevos Módulos

Al incorporar nuevas funcionalidades:
1. Mantener componentes reutilizables y atómicos dentro de `src/lib/components/`.
2. Mantener la lógica de negocio y llamadas a APIs separadas de la capa de presentación.
3. Usar `Server Actions` en archivos `+page.server.ts` para mutaciones seguras de datos.
4. Asegurar que las variables de entorno sensibles se mantengan en archivos `.env` y nunca se incluyan en el control de versiones.
