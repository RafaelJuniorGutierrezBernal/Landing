# Denti Smile

Landing del consultorio odontológico Denti Smile (Barranquilla). Hecha con React, TypeScript, Vite, TanStack Router y Tailwind CSS.

## Instalación

Requiere Node.js 20.19 o superior (o 22.12 o superior) y npm.

```bash
npm ci
npm run dev
```

## Scripts

| Comando | Qué hace |
| --- | --- |
| `npm run dev` | Servidor de desarrollo |
| `npm run build` | Compilación de producción en `dist/` |
| `npm run build:dev` | Compilación en modo desarrollo |
| `npm run preview` | Sirve localmente la compilación |
| `npm run lint` | Revisa el código con ESLint |
| `npm run format` | Formatea el código con Prettier |

## Variables de entorno

El proyecto no usa variables de entorno. Los textos y datos de contacto están en `src/config/site.ts`
(la dirección del mapa está en `src/components/sections/Contact.tsx`).

## Despliegue

La configuración de Vercel está en `vercel.json`:

- Instalación: `npm install`
- Compilación: `npm run build`
- Carpeta de salida: `dist`
- Todas las rutas se redirigen a `index.html`
