# 👕 WAXERO — Streetwear

Tienda en línea (landing + catálogo) de la marca de streetwear **WAXERO**, Colección 2025. Ropa urbana hecha para los que se mueven, con envíos a todo México.

## ✨ Contenido del sitio

- **Hero** con la identidad de la marca.
- **Marquee animado:** "ENVÍOS A TODO MÉXICO ✦ WAXERO ✦ STREETWEAR ✦".
- **Quiénes Somos** con video de presentación.
- **Catálogo** con 7 productos:
  | Producto | Precio |
  |---|---|
  | Sudadera estampada | $1,000 |
  | Sudadera bordada | $1,500 |
  | Playera básica | $300 |
  | Canguro grande | $800 |
  | Pans básico | $850 |
  | Mariconera | $450 |
  | Mochila básica | $600 |
- **Contacto** para pedidos por WhatsApp.

> Nota: el sitio es un catálogo con contacto; no incluye carrito ni checkout.

## 🛠️ Tecnologías

- **Framework:** Astro 7.1.0
- **Lenguaje:** Astro / TypeScript / HTML / CSS / JavaScript
- **Datos:** catálogo en `src/data/productos.ts`
- **Tipografías:** Anton + Montserrat (Google Fonts)
- **Node.js:** 22.12.0 o superior

## 📋 Requisitos

- Node.js 22.12.0 o superior
- npm

## 🚀 Instalación y ejecución

```bash
# Clona el repositorio
git clone https://github.com/Bernrevill22/waxeroshop.git
cd waxeroshop

# Instala las dependencias
npm install

# Servidor de desarrollo (http://localhost:4321)
npm run dev

# Compila el sitio para producción (salida en ./dist/)
npm run build

# Previsualiza la versión compilada
npm run preview
```

## 📁 Estructura del proyecto

```
├── public/            # Imágenes de producto (.jfif) y portada
├── src/
│   ├── components/    # Catalogo, Contacto, QuienesSomos, VideoPresentacion
│   ├── data/
│   │   └── productos.ts   # Catálogo de productos (7 artículos)
│   ├── layouts/       # Layout.astro
│   └── pages/
│       └── index.astro
├── astro.config.mjs
└── package.json
```

## 👤 Autor

**Bernardo Hernández Bernal** — Ingeniero en Sistemas Computacionales

- GitHub: https://github.com/Bernrevill22
