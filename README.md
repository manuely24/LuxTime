# LuxTime - Sitio Web Corporativo

Maqueta web estática desarrollada exclusivamente con **HTML5 semántico y CSS3 nativo**, diseñada para presentar el catálogo, la historia y la información comercial de la marca de alta relojería **LuxTime**.

---

## 📌 Características del Proyecto

- **100% Nativo (Sin JavaScript):** Desarrollado sin librerías, frameworks externos (sin Bootstrap ni Tailwind) ni código JS.
- **Diseño Adaptativo (Responsive Design):** Adaptado mediante `@media` queries a un mínimo de 3 breakpoints para móviles, tabletas y computadores de escritorio.
- **Componentes Interactivos Simulados en CSS Puro:**
  - **Banner Principal:** Rotación automática de 3 imágenes mediante animaciones `@keyframes`.
  - **Zoom de Producto:** Efecto de amplificación al pasar el cursor (`:hover`) sobre la imagen principal del detalle.
  - **Opciones de Personalización:** Selección simulada de grabado y cambio de correa mediante componentes nativos HTML.
  - **Carrusel Relacionado:** Desplazamiento horizontal fluido usando `overflow-x: auto` y `scroll-snap-type`.
  - **Validación de Formulario:** Indicadores visuales de campos obligatorios e incorrectos mediante pseudo-clases CSS (`:invalid`, `:valid`).
  - **Línea de Tiempo y Galería:** Estructuración cronológica y mosaico de imágenes con CSS Grid.
  - **Footer Flexbox:** Pie de página maquetado con Flexbox que contiene únicamente los datos requeridos por la marca.

---

## 📁 Estructura del Repositorio

```text
LuxTime/
├── css/
│   └── styles.css         # Hoja de estilos globales
├── assets/
│   ├── img/                # Recursos gráficos e imágenes
│   └── wireframes/         # Planificación UI/UX (Bocetos del sitio)
├── index.html              # Inicio (Banner animado, 6 destacados y resumen)
├── catalogo.html           # Catálogo general (Grid con 20 modelos)
├── producto.html           # Detalle de Producto (Zoom, personalización y carrusel)
├── historia.html           # Historia corporativa, línea de tiempo y mosaico
├── contacto.html           # Formulario con validación CSS e información directa
└── README.md               # Documentación del proyecto