# Terreno 4 Hectáreas — Landing Page

Landing page para promocionar la venta de un **terreno de 4 hectáreas (40,000 m²) en Yucatán, México**, con ubicación entre Kimbila y Citikum (a espaldas del estadio de béisbol, a 5 minutos del Tren Maya y 9 minutos de Izamal). El objetivo es captar interesados y llevarlos a **WhatsApp** o correo electrónico.

---

## 1. Explicación no técnica

### ¿Qué es y para qué sirve?

Es una **página web de una sola pantalla** que presenta el terreno como oportunidad de inversión: muestra el precio, las ventajas de la ubicación, un tour virtual 360°, las características del predio y los botones de contacto directo. No tiene carrito de compra ni formulario: quien se interesa escribe por **WhatsApp** o **correo**.

### ¿Qué incluye la página?

| Sección | Para qué sirve |
|---|---|
| **Pantalla de carga (splash)** | Muestra "¡Oportunidad Única!" durante ~1.5 segundos al abrir la página |
| **Barra de navegación** | Logo "Terreno Premium", enlaces a Inicio, Ubicación, Detalles y Contacto, e íconos de WhatsApp y correo |
| **Portada (Hero)** | "4 Hectáreas de Inversión", precio **$400 MXN por m²** (comparado con $2,000–$2,500 de otros terrenos) y botón **CONTACTAR AHORA** por WhatsApp |
| **Ventajas de ubicación** | 6 tarjetas: Tren Maya (5 min), Izamal (9 min), Estadio de Béisbol, Kimbila–Citikum, Plusvalía en alza y Zona en desarrollo |
| **Tour virtual 360°** | 6 vistas panorámicas incrustadas desde **Kuula** |
| **Características del terreno** | Lista de beneficios (40,000 m², papelería a la mano, libre de gravamen, fácil acceso…), precio destacado e imagen |
| **Llamado a la acción** | Banda oscura con botón **Contactar por WhatsApp** |
| **Contacto** | Datos de contacto (WhatsApp 999 602 5033 y correo arturobarreiro75@hotmail.com), botón de WhatsApp y mapa de Google centrado en Izamal |
| **Pie de página** | Correo, WhatsApp y aviso de derechos reservados |
| **Botones flotantes** | En móvil, botón circular con WhatsApp y correo; se ocultan al llegar a la sección de contacto |

### Detalles importantes

- El precio publicado es **$400 MXN por m²**; el total implícito para 40,000 m² es **$16,000,000 MXN** (dato declarado en los metadatos SEO).
- Todos los enlaces de WhatsApp abren una conversación con el número configurado; los botones principales incluyen el mensaje *"Hola, me interesa el terreno de 4 hectáreas"*.
- Los textos de "última oportunidad" y "el valor sube cada semana" son mensajes promocionales del sitio.
- La vista 4 y la vista 5 del tour 360° apuntan actualmente al mismo enlace de Kuula.

### ¿Cómo se edita?

- **Datos de contacto, textos, ventajas, tours y características:** en los archivos de `data/` (`contact_section.js`, `details_section.js`, `data_renders.js`).
- **Diseño y estilos:** en `css/style.css`.
- **Estructura fija de la página:** en `index.html`.

No hace falta instalar nada para cambiar el contenido: son archivos de texto que se suben tal cual al servidor.

---

## 2. Resumen técnico

### Stack

| Capa | Tecnología |
|---|---|
| Sitio | **HTML5 + CSS3 + JavaScript vanilla** (sin framework, sin build, sin dependencias npm) |
| Renderizado | JavaScript del lado del cliente que inyecta las secciones dinámicas desde archivos de datos |
| Iconos | **Font Awesome 6.5.1** vía CDN (cdnjs) |
| Tipografías | **Playfair Display** y **DM Sans** vía Google Fonts |
| Imágenes | Unsplash (hero y detalle) |
| Tours 360° | Iframes de **Kuula** (`kuula.co`) |
| Mapa | Iframe embebido de **Google Maps** (Izamal, Yucatán) |
| Servidor | **Nginx** (`nginx:alpine`) en Docker |
| Despliegue | **Fly.io** (`inmobiliaria-gvreia`, región `dfw`) |

### Estructura del proyecto

```
.
├── index.html              # Página única (navbar, hero, secciones contenedoras, footer, splash, botones flotantes)
├── css/
│   └── style.css           # Estilos, variables CSS, animaciones y responsive
├── data/
│   ├── data_renders.js     # tourData: 6 vistas 360° (URLs de Kuula)
│   ├── details_section.js  # featuresData (6 ventajas) y detailsData (características y precio)
│   ├── contact_section.js  # contactData: WhatsApp, email, textos, botón y URL del mapa
│   └── schema.js           # JSON-LD Schema.org (RealEstateAgent/Offer) — no cargado en index.html
├── js/
│   ├── features.js         # Renderiza todas las secciones y enlaza contactos + animaciones/scroll/splash
│   └── main.js             # Versión duplicada/antigua de la lógica de contacto y scroll — no cargada en index.html
├── Dockerfile              # nginx:alpine + copia de estáticos y nginx.conf
├── nginx.conf              # Configuración del servidor
├── fly.toml                # Configuración de despliegue en Fly.io
└── .dockerignore
```

**Orden de scripts en `index.html`:** `data_renders.js` → `details_section.js` → `contact_section.js` → `js/features.js`. Los archivos `js/main.js` y `data/schema.js` existen en el repositorio pero **no se incluyen** en la página, por lo que su lógica (incluido el JSON-LD SEO) no se ejecuta actualmente.

### Cómo funciona el renderizado

1. `index.html` define los contenedores vacíos: `#featuresContainer`, `#toursContainer`, `#detailsContainer`, `#contactContainer`, `#footerEmail`, `#footerWhatsApp`.
2. Los archivos de `data/` declaran constantes globales (`tourData`, `featuresData`, `detailsData`, `contactData`).
3. `js/features.js` espera `DOMContentLoaded` y ejecuta:
   - `renderFeatures()` → tarjetas de ventajas (estilos `featured`, `highlight` o normal, con badge e icono Font Awesome).
   - `renderTours()` → tarjetas con `<iframe>` de Kuula.
   - `renderDetails()` → lista de características, bloque de precio e imagen.
   - `renderContact()` → datos de contacto, botón WhatsApp y mapa embebido.
   - `renderContactLinks()` → asigna los `href` de WhatsApp (`wa.me/...` con mensaje codificado con `encodeURIComponent`) y correo (`mailto:`), y rellena el footer.
4. Interacciones y efectos: splash que se oculta a los 1.5 s + fade de 0.5 s; sombra del navbar al hacer scroll; parallax suave del hero; animaciones de entrada con `IntersectionObserver` (`animate-in` con retardos escalonados); botones flotantes visibles solo en móvil (`≤768px`) que se ocultan al entrar en la sección `#contacto`; toggle del botón flotante con `onclick` inline.

### Datos y configuración

- **Contacto (`data/contact_section.js`):** WhatsApp `999 602 5033` (`https://wa.me/529996025033`), correo `arturobarreiro75@hotmail.com`, mensaje por defecto y URL del iframe de Google Maps.
- **Ventajas (`details_section.js`):** Tren Maya (5 min), Izamal (9 min), Estadio de Béisbol, Kimbila–Citikum, Plusvalía en Alza y Zona en Desarrollo.
- **Detalles (`details_section.js`):** 4 ha / 40,000 m², libre de gravamen, papelería a la mano, precio `$400 MXN/m²` frente a `$2,000–$2,500`.
- **Tour (`data_renders.js`):** 6 entradas `{ id, title, url }` con enlaces de Kuula.
- **SEO:** `data/schema.js` genera JSON-LD `RealEstateAgent` con `Offer` (`price: 16000000 MXN`, `UnitPriceSpecification: 400 MXN/m²`), pero al no cargarse en `index.html` hoy no se inyecta. El `<title>` y el `lang="es"` sí están en el HTML.

### Estilos y responsive

- Variables CSS: `--gold: #c9a962`, `--gold-light: #e8d5a3`, `--gold-dark: #9a7b3c`, `--dark: #1a1a1a`.
- Paleta blanco/gris/dorado con acentos azul oscuro (`#2c3e50`) y verde WhatsApp (`#25d366`).
- `scroll-behavior: smooth`, grid de ventajas 6 columnas en escritorio → 3 → 2 → 1; tours 3 → 2 → 1 columnas; detalles y contacto en 2 columnas → 1 columna; breakpoints en `1100px`, `900px`, `768px`, `600px` y `500px`.
- Sin build ni minificación: los archivos se sirven tal cual.

### Ejecución local

Al ser estáticos, basta abrir `index.html` en el navegador o servirlo con cualquier servidor estático. Con Docker:

```bash
docker build -t inmobiliaria .
docker run --rm -p 8080:80 inmobiliaria
# Abrir http://localhost:8080
```

### Despliegue

- **Docker:** `Dockerfile` basado en `nginx:alpine`; copia el proyecto a `/usr/share/nginx/html` y `nginx.conf` a `/etc/nginx/conf.d/default.conf`; expone el puerto `80`. `.dockerignore` excluye `.git`, `*.md`, `node_modules`, etc.
- **Nginx (`nginx.conf`):** gzip para texto/CSS/JS/JSON; caché inmutable de 1 año para imágenes, CSS, JS y fuentes; fallback a `index.html`; cabeceras `X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `X-XSS-Protection`; sin logs de favicon.
- **Fly.io (`fly.toml`):** app `inmobiliaria-gvreia`, región `dfw`, `internal_port = 80`, HTTPS forzado, auto-stop/auto-start con 0 máquinas mínimas, VM de 1 GB compartida/1 CPU. Despliegue manual con `fly deploy` (no hay workflow de GitHub Actions en el repo).
- **Dependencias externas:** el sitio carga recursos de cdnjs, Google Fonts, Unsplash, Kuula y Google Maps; requiere HTTPS y conexión a internet para verse completo.

### Notas de mantenimiento

- `js/main.js` duplica funciones de `js/features.js` (contacto, splash, scroll, observer) y no está referenciado; conviene eliminarlo o unificarlo.
- `data/schema.js` tampoco está referenciado; si se quiere SEO estructurado, añadir `<script src="data/schema.js"></script>` después de `contact_section.js`.
- Los enlaces de WhatsApp, el correo y el número son datos reales de contacto del anuncio; si cambian, actualizar solo `data/contact_section.js`.
- Las vistas 4 y 5 del tour comparten URL de Kuula; reemplazar una si se quiere una vista distinta.

**Licencia:** el repositorio no incluye archivo de licencia; es un proyecto privado de uso comercial.
