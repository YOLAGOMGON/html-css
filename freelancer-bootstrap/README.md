# 🚀 Template Freelancer - Bootstrap 5

Réplica completa del template **Freelancer** de Start Bootstrap, implementado con Bootstrap 5 y documentado paso a paso para facilitar el aprendizaje y la personalización.

## 📋 Tabla de Contenidos

- [Descripción](#-descripción)
- [Características](#-características)
- [Instalación](#-instalación)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Uso](#-uso)
- [Personalización](#-personalización)
- [Componentes Principales](#-componentes-principales)
- [Despliegue](#-despliegue)
- [Documentación Técnica](#-documentación-técnica)
- [Troubleshooting](#-troubleshooting)
- [Contribuir](#-contribuir)
- [Licencia](#-licencia)

## 🎯 Descripción

Este proyecto es una réplica completa del template **Freelancer** de Start Bootstrap, diseñado específicamente para portfolios de freelancers y profesionales creativos. El template incluye:

- ✅ Navbar fija con smooth scroll
- ✅ Hero section con avatar y CTA
- ✅ Sección de portfolio con 6 proyectos
- ✅ Sección "Sobre Mí"
- ✅ Formulario de contacto con validación HTML5
- ✅ Footer con información y redes sociales
- ✅ Modales para detalles de proyectos
- ✅ Diseño 100% responsive
- ✅ Variables CSS personalizables

## ✨ Características

### 🎨 Diseño
- **Bootstrap 5.3.0**: Framework CSS más reciente
- **Font Awesome 6.4.0**: Iconos vectoriales profesionales
- **Google Fonts (Montserrat)**: Tipografía moderna y legible
- **Paleta de colores personalizable**: Variables CSS para fácil modificación

### 📱 Responsive
- **Mobile First**: Diseño optimizado para móviles
- **Breakpoints**: Adaptación automática a tablets y desktop
- **Navbar colapsable**: Menú hamburguesa en móviles

### ♿ Accesibilidad
- **ARIA labels**: Etiquetas para lectores de pantalla
- **Navegación por teclado**: Totalmente accesible
- **Contraste adecuado**: Cumple estándares WCAG

### 🚀 Performance
- **CDN**: Carga rápida de recursos externos
- **Imágenes optimizadas**: Placeholders listos para reemplazar
- **CSS minificado**: Listo para producción

## 📦 Instalación

### Opción 1: Clonar el Repositorio

```bash
# Clonar el repositorio
git clone https://github.com/tu-usuario/freelancer-bootstrap.git

# Navegar al directorio
cd freelancer-bootstrap

# Abrir en el navegador
# Simplemente abre index.html en tu navegador
```

### Opción 2: Descarga Directa

1. Descarga el proyecto como ZIP
2. Extrae los archivos
3. Abre `index.html` en tu navegador

### Opción 3: Instalación Local con Servidor

```bash
# Usando Python (si está instalado)
python -m http.server 8000

# Usando Node.js (si está instalado)
npx http-server

# Luego abre http://localhost:8000 en tu navegador
```

## 📁 Estructura del Proyecto

```
freelancer-bootstrap/
│
├── index.html              # Página principal (estructura completa)
├── css/
│   └── custom.css          # Estilos personalizados y variables CSS
├── img/                    # Carpeta para imágenes (crear si es necesario)
│   └── (imágenes del portfolio)
└── README.md               # Este archivo
```

### Descripción de Archivos

#### `index.html`
- Estructura HTML completa del template
- Integración de Bootstrap 5 vía CDN
- Font Awesome para iconos
- Google Fonts para tipografía
- Comentarios detallados en cada sección

#### `css/custom.css`
- Variables CSS personalizadas
- Sobrescritura de estilos de Bootstrap
- Estilos específicos del template
- Media queries para responsive
- Comentarios explicativos

## 🎮 Uso

### Uso Básico

1. **Abrir el proyecto**: Abre `index.html` en tu navegador
2. **Navegar**: Usa el menú para navegar entre secciones
3. **Ver portfolio**: Haz clic en cualquier proyecto para ver detalles
4. **Contacto**: Completa el formulario (validación HTML5)

### Navegación

- **Navbar fija**: Siempre visible al hacer scroll
- **Smooth scroll**: Desplazamiento suave entre secciones
- **Enlaces internos**: Todos los enlaces usan anclas (#)

### Secciones

1. **Hero**: Banner principal con avatar y título
2. **Portfolio**: Grid de 6 proyectos con modales
3. **Sobre Mí**: Información personal y botón CTA
4. **Contacto**: Formulario con validación
5. **Footer**: Información adicional y redes sociales

## 🎨 Personalización

### Cambiar Colores

Edita las variables CSS en `css/custom.css`:

```css
:root {
    --bs-primary: #1abc9c;      /* Color primario (verde turquesa) */
    --bs-secondary: #2c3e50;    /* Color secundario (azul oscuro) */
    --color-dark: #1a252f;     /* Color oscuro para footer */
}
```

**Ejemplo**: Cambiar a un tema azul
```css
:root {
    --bs-primary: #3498db;      /* Azul */
    --bs-secondary: #2c3e50;   /* Mantener oscuro */
}
```

### Cambiar Tipografía

```css
:root {
    --bs-font-sans-serif: 'Tu-Fuente', sans-serif;
}
```

Luego agrega el enlace a Google Fonts en `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=Tu-Fuente&display=swap" rel="stylesheet">
```

### Personalizar Contenido

#### Hero Section
```html
<!-- En index.html, busca: -->
<h1 class="masthead-heading">Freelancer</h1>
<p class="masthead-subheading">Desarrollador Web - Diseñador Gráfico - Artista</p>
```

#### Portfolio
```html
<!-- Reemplaza las imágenes placeholder: -->
<img src="https://via.placeholder.com/400x300" alt="Proyecto 1">
<!-- Por: -->
<img src="img/mi-proyecto.jpg" alt="Mi Proyecto">
```

#### Información de Contacto
```html
<!-- En el footer, busca: -->
<p class="lead mb-0">
    2215 John Daniel Drive
    <br>
    Clark, MO 65243
</p>
```

### Agregar Más Proyectos

1. **Duplica una tarjeta de portfolio**:
```html
<div class="col-lg-4 col-sm-6">
    <div class="portfolio-item">
        <!-- Contenido del proyecto -->
    </div>
</div>
```

2. **Crea el modal correspondiente**:
```html
<div class="portfolio-modal modal fade" id="portfolioModal7">
    <!-- Contenido del modal -->
</div>
```

3. **Actualiza el enlace**:
```html
<a class="portfolio-link" data-bs-toggle="modal" href="#portfolioModal7">
```

## 🧩 Componentes Principales

### 1. Navbar Fija

```html
<nav class="navbar navbar-expand-lg bg-dark navbar-dark fixed-top">
```

**Características**:
- `fixed-top`: Fija en la parte superior
- `navbar-expand-lg`: Se expande en pantallas grandes
- Smooth scroll automático

### 2. Hero Section

```html
<header class="masthead bg-primary text-white text-center">
```

**Elementos**:
- Avatar circular con borde
- Título principal
- Separador decorativo
- Subtítulo

### 3. Portfolio Grid

```html
<div class="row g-0">
    <div class="col-lg-4 col-sm-6">
        <!-- Proyecto -->
    </div>
</div>
```

**Características**:
- Grid responsive (3 columnas desktop, 2 tablet, 1 móvil)
- Overlay hover con efecto
- Modales para detalles

### 4. Formulario de Contacto

```html
<form id="contactForm">
    <div class="form-floating mb-3">
        <input class="form-control" type="text" required>
        <label>Nombre</label>
    </div>
</form>
```

**Validación HTML5**:
- `required`: Campo obligatorio
- `type="email"`: Validación de email
- `type="tel"`: Validación de teléfono
- Estados `:valid` y `:invalid` automáticos

## 🚀 Despliegue

### GitHub Pages

1. **Sube el proyecto a GitHub**:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/tu-usuario/freelancer-bootstrap.git
git push -u origin main
```

2. **Activa GitHub Pages**:
   - Ve a Settings → Pages
   - Selecciona la rama `main`
   - Selecciona la carpeta `/root`
   - Guarda

3. **Tu sitio estará en**: `https://tu-usuario.github.io/freelancer-bootstrap/`

### Netlify

1. **Arrastra y suelta** la carpeta del proyecto en [Netlify Drop](https://app.netlify.com/drop)
2. **O conecta tu repositorio** de GitHub
3. **Deploy automático** en cada push

### Vercel

1. **Instala Vercel CLI**:
```bash
npm i -g vercel
```

2. **Despliega**:
```bash
vercel
```

3. **Sigue las instrucciones** en la terminal

## 📚 Documentación Técnica

### Variables CSS Personalizadas

#### Colores
```css
--bs-primary: #1abc9c;        /* Verde turquesa */
--bs-secondary: #2c3e50;      /* Azul oscuro */
--color-dark: #1a252f;        /* Negro para footer */
--color-light: #ecf0f1;       /* Gris claro */
```

#### Tipografía
```css
--bs-font-sans-serif: 'Montserrat', sans-serif;
--bs-body-font-size: 1rem;    /* 16px */
--bs-body-line-height: 1.75;  /* 28px */
```

#### Espaciado
```css
--section-padding: 5rem 0;    /* 80px vertical, 0 horizontal */
```

### Clases de Bootstrap Utilizadas

#### Grid System
- `.container`: Contenedor con ancho máximo
- `.row`: Fila del grid
- `.col-lg-4`: 4 de 12 columnas en pantallas grandes
- `.col-sm-6`: 6 de 12 columnas en pantallas pequeñas

#### Utilidades
- `.text-center`: Texto centrado
- `.text-uppercase`: Texto en mayúsculas
- `.mb-0`, `.mb-3`, `.mb-5`: Márgenes inferiores
- `.d-flex`: Display flexbox
- `.justify-content-center`: Centra horizontalmente

#### Componentes
- `.navbar`: Barra de navegación
- `.card`: Tarjeta (no usado directamente, pero disponible)
- `.modal`: Ventana modal
- `.form-control`: Input de formulario
- `.btn`: Botón

### Smooth Scroll

El smooth scroll se implementa con JavaScript vanilla:

```javascript
document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function (e) {
        e.preventDefault();
        const target = document.querySelector(this.getAttribute('href'));
        if (target) {
            target.scrollIntoView({
                behavior: 'smooth',
                block: 'start'
            });
        }
    });
});
```

### Validación de Formularios

Bootstrap 5 usa validación HTML5 nativa:

```html
<input type="email" required>
```

**Estados CSS automáticos**:
- `:valid`: Campo válido (verde)
- `:invalid`: Campo inválido (rojo)
- `.invalid-feedback`: Mensaje de error

## 🔧 Troubleshooting

### Problema: Los estilos no se aplican

**Solución**:
1. Verifica que `custom.css` esté enlazado después de Bootstrap
2. Revisa la consola del navegador por errores
3. Asegúrate de que las rutas sean correctas

### Problema: El navbar no es fijo

**Solución**:
1. Verifica que tenga la clase `fixed-top`
2. Asegúrate de que Bootstrap JS esté cargado
3. Revisa que no haya conflictos de z-index

### Problema: Los modales no funcionan

**Solución**:
1. Verifica que Bootstrap JS esté cargado
2. Asegúrate de que los IDs coincidan (`data-bs-target` y `id` del modal)
3. Revisa la consola por errores JavaScript

### Problema: El smooth scroll no funciona

**Solución**:
1. Verifica que el script esté al final del `<body>`
2. Asegúrate de que los enlaces usen `href="#id"`
3. Verifica que los elementos tengan los IDs correspondientes

### Problema: Las imágenes no se ven

**Solución**:
1. Reemplaza los placeholders con imágenes reales
2. Verifica las rutas de las imágenes
3. Asegúrate de que las imágenes existan

## 🤝 Contribuir

Las contribuciones son bienvenidas. Para contribuir:

1. **Fork** el proyecto
2. **Crea** una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. **Push** a la rama (`git push origin feature/AmazingFeature`)
5. **Abre** un Pull Request

### Guías de Contribución

- Sigue el estilo de código existente
- Documenta tus cambios
- Agrega comentarios explicativos
- Prueba en diferentes navegadores

## 📄 Licencia

Este proyecto está basado en el template Freelancer de Start Bootstrap, que está bajo la licencia MIT.

**Start Bootstrap License**:
```
The MIT License (MIT)

Copyright (c) 2013-2024 Start Bootstrap LLC

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

## 📞 Soporte

Para soporte, abre un issue en GitHub o contacta al mantenedor del proyecto.

## 🙏 Agradecimientos

- [Start Bootstrap](https://startbootstrap.com/) por el template original
- [Bootstrap](https://getbootstrap.com/) por el framework CSS
- [Font Awesome](https://fontawesome.com/) por los iconos
- [Google Fonts](https://fonts.google.com/) por la tipografía

## 📝 Changelog

### v1.0.0 (2025-01-XX)
- ✅ Implementación inicial
- ✅ Navbar fija con smooth scroll
- ✅ Hero section completa
- ✅ Portfolio con 6 proyectos y modales
- ✅ Sección "Sobre Mí"
- ✅ Formulario de contacto con validación
- ✅ Footer completo
- ✅ Diseño responsive
- ✅ Variables CSS personalizables
- ✅ Documentación completa

---

**Hecho con ❤️ usando Bootstrap 5**

