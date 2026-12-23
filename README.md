# Programación Orientada a la Web (POW) — UCAB

> **Repositorio Académico:** Período 2024-15 | **NRC / Sección:** 17041  
> **Stack Base:** SvelteKit + TypeScript + Vite + pnpm + Dev Containers (Docker)

---

## 📌 Acerca del Proyecto

Este repositorio contiene el desarrollo y las prácticas de la materia **Programación Orientada a la Web (POW)** de la **Universidad Católica Andrés Bello (UCAB)**. 

El proyecto implementa una arquitectura moderna de aplicación web basada en **SvelteKit**, estructurada con tipado estricto en **TypeScript**, empaquetada mediante **Vite**, gestionada exclusivamente con **pnpm** y preparada para entornos de desarrollo consistentes utilizando **VS Code Dev Containers**.

---

## 🚀 Inicio Rápido

### Requisitos previos
- Node.js `>= 18.x`
- **pnpm** `>= 8.x` (uso mandatorio)

```bash
# 1. Clonar el repositorio
git clone https://github.com/Jrgil20/ucab-pow-sveltekit.git
cd ucab-pow-sveltekit

# 2. Instalar dependencias con pnpm
pnpm install

# 3. Iniciar el servidor de desarrollo local
pnpm run dev -- --open
```

El servidor iniciará por defecto en `http://localhost:5173`.

---

## 📚 Documentación Técnica Detallada

Para mayor información técnica, consultar las guías modulares dentro del directorio [`docs/`](./docs/):

- 🛠️ [**Guía de Entorno y Configuración (`docs/setup.md`)**](./docs/setup.md): Requisitos detallados, scripts de compilación/verificación y pasos para ejecutar con **VS Code Dev Containers / Docker**.
- 🏛️ [**Arquitectura del Proyecto (`docs/architecture.md`)**](./docs/architecture.md): Tecnologías empleadas, estructura de carpetas de SvelteKit y convenciones para crear nuevos módulos.
- 📜 [**Historial y Evolución (`docs/history.md`)**](./docs/history.md): Cronología del proyecto desde el Taller 1 (Kahoot en HTML/CSS) hasta la implementación del módulo de autenticación en la rama `dev`.

---

## 🛠️ Comandos Principales

```bash
pnpm run dev      # Servidor de desarrollo Vite
pnpm run build    # Compilación para producción
pnpm run preview  # Previsualizar el build productivo
pnpm run check    # Verificación de tipos con svelte-check
pnpm run lint     # Validación de estilo con ESLint y Prettier
pnpm run format   # Formateo automático de código
```

---

## ⚠️ Políticas de Contribución y Código

- **Gestor de paquetes:** Solo se permite `pnpm`. No utilizar `npm` ni `yarn` para evitar conflictos en `pnpm-lock.yaml`.
- **Estandarización:** Todo nuevo módulo debe cumplir con las reglas de linting (`pnpm run lint`) y pasar el chequeo de tipos estáticos (`pnpm run check`).

---

## 📄 Licencia

Este proyecto se distribuye bajo la licencia [MIT](LICENSE).
