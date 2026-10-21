# Historial y Evolución del Proyecto

Este documento resume la cronología, origen académico y evolución técnica del repositorio.

---

## 1. Contexto Académico

- **Materia:** Programación Orientada a la Web (POW)
- **Institución:** Universidad Católica Andrés Bello (UCAB)
- **Período Académico:** 2024-15
- **NRC / Sección:** 17041
- **Identificador de Repositorio:** `pow-202415-17041`

---

## 2. Línea de Tiempo y Fases de Desarrollo

```text
+-------------------------+      +-------------------------------+      +------------------------------+
|  Fase 1: Taller 1 HTML  | ---> | Fase 2: Migración a SvelteKit | ---> | Fase 3: Módulo Auth (dev)    |
|  - Prototipo Kahoot     |      | - SvelteKit 1.x + Vite        |      | - /login + Server Actions    |
|  - Roles Admin/Usuario  |      | - Dev Containers + pnpm       |      | - Componentes interactivos   |
+-------------------------+      +-------------------------------+      +------------------------------+
```

### Fase 1: Prototipo Inicial (Taller 1 - Noviembre 2023)
El proyecto comenzó como una entrega académica orientada a interfaces web básicas:
- Implementación de páginas en HTML5 y CSS puro dentro del directorio `Taller1/` (`index.html`, `administrador.html`, `usuario.html`).
- La temática inicial planteaba un flujo de inicio y selección de roles estilo **Kahoot** (Administrador vs. Usuario).

### Fase 2: Migración a Framework Moderno (Noviembre - Diciembre 2023)
Para incorporar prácticas profesionales de desarrollo web y arquitectura fullstack:
- Se removió el código estático de `Taller1/`.
- Se inicializó una aplicación moderna mediante **SvelteKit** con **TypeScript** y **Vite**.
- Se incorporó soporte para contenedores de desarrollo con **Docker** en `.devcontainer/`.
- Se adoptó **pnpm** como el gestor de paquetes estricto del proyecto.

---

## 3. Estado de Ramas

El repositorio cuenta con dos ramas principales de trabajo:

### Rama `main` (Producción / Estable)
- Contiene la base limpia y configurada de la aplicación SvelteKit.
- Incluye el tooling completo: compilación con Vite, verificación de tipos con TypeScript, linting/formato con ESLint y Prettier, y soporte para Dev Containers.

### Rama `origin/dev` (Desarrollo Activo)
En la rama remota `dev` se avanzó en la implementación de un módulo de autenticación:
- **`src/routes/login/+page.svelte`**: Vista de inicio de sesión.
- **`src/routes/login/+page.server.ts`**: Lógica de backend mediante SvelteKit Server Actions (`login`) con validación de credenciales vacías (`fail(400)`).
- **`src/lib/components/login.svelte`**: Componente desacoplado y estilizado para el formulario de login.

> [!NOTE]
> Si se desea continuar el desarrollo del módulo de autenticación, se recomienda sincronizar y mergear los cambios de `origin/dev` hacia la rama de trabajo local.
