# AJM Fragancias - Landing Page

Landing page para AJM Fragancias, local de perfumes originales en Mendoza, Argentina.

## 🚀 Desarrollo

```bash
# Iniciar servidor de desarrollo
npm run dev
```

El servidor estará disponible en: **http://localhost:4321/**

## 📦 Build para producción

```bash
npm run build
```

Los archivos estarán en la carpeta `dist/`

## 🌐 preview

```bash
npm run preview
```

## Estructura del Proyecto

```
src/
├── components/
│   ├── HeaderNavbar.astro
│   ├── Hero.astro
│   ├── Catalogo.astro
│   ├── Resenas.astro
│   ├── Contacto.astro
│   ├── FloatingCTA.astro
│   └── Footer.astro
├── layouts/
│   └── Layout.astro
├── pages/
│   └── index.astro
└── styles/
    └── global.css
```

## Personalización

- **Logo**: Editar `src/components/HeaderNavbar.astro` línea 12
- **Imágenes productos**: Editar `src/components/Catalogo.astro`
- **Email**: Editar `src/components/Contacto.astro`

## Colores

- Principal: #fef9f3 (cream)
- Secundario: #5a6b61 (sage)
- Acento: #32352c (forest)