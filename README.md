# Academy Experience

## Descripción del proyecto

Academy Experience es una plataforma educativa desarrollada como proyecto web. 
El sitio permite visualizar cursos y acceder a diferentes secciones informativas 
como Nosotros, Contacto e Inicio de sesión.

El proyecto fue desarrollado utilizando HTML y CSS, aplicando un sistema visual 
común para mantener la consistencia entre todas las pantallas.

---

## Tecnologías utilizadas

- HTML5
- CSS3
- Git
- GitHub
- GitHub Pages
- Figma

---

## Pantallas implementadas

El proyecto cuenta con las siguientes pantallas:

### 1. Inicio
Página principal de Academy Experience. Incluye:

- Navegación principal
- Presentación de la plataforma
- Botón "Explorar cursos"
- Cursos destacados
- Tarjetas de cursos
- Pie de página

### 2. Cursos
Página donde se presentan los cursos disponibles:

- Desarrollo Web
- Programación
- Diseño
- Botones para acceder al curso

### 3. Nosotros
Página informativa sobre Academy Experience y su propuesta educativa.

### 4. Contacto
Página con formulario de contacto que incluye:

- Nombre
- Correo electrónico
- Mensaje
- Botón para enviar

### 5. Iniciar sesión
Página de acceso que incluye:

- Correo electrónico
- Contraseña
- Botón de inicio de sesión

---

## Componentes utilizados

Para mantener la consistencia visual entre las pantallas se utilizaron componentes reutilizables definidos en `styles.css`.

### Navegación

- `.header`
- `.navbar`
- `.logo`
- `.nav-links`

### Botones

- `.btn`

### Formularios

- `.contact`
- `.contact-form`
- `.login`
- `.login-form`
- `.form-group`

### Tarjetas

- `.cards`
- `.card`
- `.card-content`
- `.card-link`

### Otros componentes

- `.hero`
- `.page-header`
- `.about`
- `.footer`

---

## Sistema visual

El proyecto utiliza variables CSS para mantener un sistema visual consistente.

### Colores principales

- Color primario: `#2563eb`
- Color primario oscuro: `#1d4ed8`
- Fondo: `#ffffff`
- Superficie: `#f8fafc`
- Texto: `#1e293b`
- Texto secundario: `#64748b`
- Bordes: `#e2e8f0`

### Tipografía

La tipografía principal utilizada es:

`Arial, sans-serif`

### Radio

Se utiliza un radio general de:

`12px`

### Espaciado

Se definieron variables para mantener un sistema de espaciado:

- 8px
- 16px
- 24px
- 48px

---

## Accesibilidad

Se implementaron diferentes aspectos de accesibilidad:

- Foco visible mediante `:focus-visible`
- Contraste entre texto y fondos
- Etiquetas asociadas correctamente a los campos mediante `label` y `for`
- Campos obligatorios mediante `required`
- Imágenes configuradas para evitar deformaciones mediante `object-fit`
- Navegación mediante enlaces funcionales

---

## Estructura del proyecto

```text
Proyecto Academy Experience/
│
├── css/
│   └── styles.css
│
├── img/
│
├── pages/
│   ├── contacto.html
│   ├── cursos.html
│   ├── login.html
│   └── nosotros.html
│
├── index.html
└── README.md
## Enlace de despliegue

La aplicación se encuentra desplegada mediante GitHub Pages:

https://alex-234-lgtm.github.io/trabajo-final-de-academy-experience/