# Postes Libres

Landing page cívica sin ánimo de lucro para el proyecto ciudadano Postes Libres.

Slogan principal:

> Los postes de mi ciudad no son para tu publicidad

El objetivo del sitio es informar de forma rápida, accesible y sencilla, sin backend,
CMS, formularios ni servicios externos en esta fase.

## Requisitos

- Node.js 18.14.1 o superior.
- npm, incluido normalmente con Node.js.

## Instalación

```sh
npm install
```

## Desarrollo local

```sh
npm run dev
```

Astro mostrará la URL local en la terminal, normalmente `http://localhost:4321`.

## Build de producción

```sh
npm run build
```

El resultado se genera en `dist/` y puede desplegarse como sitio estático en
Cloudflare Pages.

## Vista previa del build

```sh
npm run preview
```

## Deploy en Cloudflare Pages

Configuración recomendada al conectar este repositorio desde el panel de
Cloudflare Pages:

- Framework preset: `Astro`
- Build command: `npm run build`
- Output directory: `dist`
- Root directory: dejar vacío si el proyecto está en la raíz del repositorio.

No hacen falta variables de entorno para esta fase. Si en el futuro se añaden,
deben configurarse desde el panel de Cloudflare Pages y no escribirse en archivos
reales como `.env`, `.env.local` o `.dev.vars` dentro del repositorio.

No subas tokens de Cloudflare, claves de API, credenciales ni secretos a Git.

## Seguridad

No subas secretos al repositorio. Los archivos `.env`, `.env.local`, `.dev.vars`,
tokens, claves y credenciales reales deben quedarse fuera de Git. Usa
`.env.example` solo como plantilla sin valores sensibles.
