# 🚀 GUÍA RÁPIDA DE INICIO - TEFFIT

## 📦 Lo que tienes

Una página web moderna, responsiva y profesional completamente funcional con:

✅ HTML5 semántico
✅ CSS3 responsive (mobile-first)
✅ JavaScript vanilla puro
✅ Animaciones suaves con GSAP
✅ Scroll tracking con ScrollTrigger
✅ Smooth scroll con Lenis
✅ Formulario con validación
✅ FAQ interactivo
✅ Contadores animados
✅ Efectos 3D en tarjetas

## 🎯 Primeros Pasos

### 1️⃣ Agregar los Assets (IMPORTANTE)

Descarga o crea estos 3 archivos y colócalos en la carpeta `/assets/`:

**USAR.png** (Logo)
- Tamaño: 200x200px mínimo
- Formato: PNG con fondo transparente
- Uso: Header + Overlay inicial

**Logo.png** (Favicon)
- Tamaño: 64x64px
- Formato: PNG
- Uso: Ícono de navegador

**video.mp4** (Video Hero)
- Resolución: 1920x1080px
- Duración: 15-30 segundos
- Formato: MP4 H.264
- Recomendación: Video con naturaleza/frutas/yogurt

### 2️⃣ Abrir la Página

Simplemente:
```
1. Abre el archivo index.html en tu navegador
2. ¡Listo! La página carga automáticamente
```

Alternativa con servidor local:
```bash
# En VS Code
1. Instala extensión "Live Server"
2. Click derecho en index.html
3. Selecciona "Open with Live Server"
```

## ⚙️ Personalizar

### 🎨 Cambiar Colores

Abre `css/styles.css` y busca las variables:

```css
:root {
    --color-green: #10b981;           /* Verde principal */
    --color-green-dark: #059669;      /* Verde oscuro */
    --color-green-darker: #0d8659;    /* Verde muy oscuro */
    --color-bg-light: #f0fdf4;        /* Fondo claro */
    --color-text: #6b7280;            /* Gris texto */
    --color-black: #1f2937;           /* Negro */
}
```

### 📝 Cambiar Textos

Abre `index.html` y edita directamente:

```html
<!-- Título Hero -->
<h1 class="hero-title">Tu nuevo título aquí</h1>

<!-- Email de contacto -->
<p>Email: tu@email.com</p>

<!-- Etc... -->
```

### 📧 Cambiar Email de Contacto

Abre `js/script.js` y busca:

```javascript
fetch('https://formsubmit.co/contacto@teffit.com', {
```

Reemplaza con tu email:

```javascript
fetch('https://formsubmit.co/tumail@ejemplo.com', {
```

### 📱 Cambiar Redes Sociales

Abre `index.html` footer y actualiza URLs:

```html
<a href="https://facebook.com/tupagina">
<a href="https://instagram.com/tupagina">
<a href="https://wa.me/51XXXXXXXXX">
```

## 🎬 Cómo Funciona

### Overlay Inicial (3 segundos)
1. Aparece gradiente verde
2. Logo sube/baja (bounce)
3. Logo brilla (pulse)
4. Se desvanece automáticamente

### Header
1. Aparece después del overlay
2. Tiene navegación en desktop
3. Links tienen subrayado animado

### Hero Section
1. Video de fondo fullscreen
2. Botón "Descubre Más" scroll suave
3. Contenido responsivo

### Productos
1. 6 tarjetas con gradientes
2. Al pasar el mouse: suben y cambian sombra
3. Grid responsivo (3 columnas → 1 en móvil)

### Beneficios
1. Números contadores animados
2. Se animan cuando ves la sección
3. Fondo degradado suave

### FAQ
1. Click en pregunta abre respuesta
2. Solo 1 respuesta abierta a la vez
3. Animación suave

### Formulario
1. Valida campos completos
2. Valida email correcto
3. Envía a FormSubmit.co
4. Mensaje de éxito/error

### Footer
1. 3 columnas de info
2. Links a redes sociales
3. Información de contacto

## 🔧 Troubleshooting

### ❌ No aparece el logo
- Verifica que USAR.png esté en `/assets/`
- Verifica el nombre del archivo (mayúsculas/minúsculas)
- Recarga la página (Ctrl+F5)

### ❌ El video no carga
- Verifica que video.mp4 esté en `/assets/`
- Verifica que sea un archivo MP4 válido
- Intenta convertirlo a H.264

### ❌ Las animaciones no funcionan
- Abre consola (F12)
- Revisa si hay errores rojo
- Verifica conexión a CDN GSAP

### ❌ El formulario no envía
- Verifica que el email esté correcto
- Revisa consola (F12) para errores
- Asegúrate conexión a internet

### ❌ Se ve raro en móvil
- Recarga la página
- Verifica que viewport esté en HTML (ya está)
- Prueba en diferentes dispositivos

## 📚 Estructura de Archivos Explicada

```
WebTeffit/
├── index.html           ← Contenido (estructura)
├── css/
│   └── styles.css       ← Estilos (apariencia)
├── js/
│   └── script.js        ← Funcionalidad (interacción)
├── assets/
│   ├── USAR.png         ← Logo (AGREGAR)
│   ├── Logo.png         ← Favicon (AGREGAR)
│   ├── video.mp4        ← Video (AGREGAR)
│   └── README.md        ← Instrucciones assets
├── config.json          ← Configuración
├── README.md            ← Documentación completa
└── QUICK_START.md       ← Este archivo
```

## 💡 Tips Útiles

### Cambiar velocidad de animaciones
En `css/styles.css` busca:
```css
animation: slideInUp 0.8s var(--transition-smooth) forwards;
                        ^^^^
```
Cambia 0.8s por tu duración

### Agregar más productos
Copia una tarjeta en `index.html`:
```html
<div class="product-card animate-slideInUp">
    <!-- Copia y modifica -->
</div>
```

### Agregar más preguntas FAQ
Copia un item en `index.html`:
```html
<div class="faq-item">
    <!-- Copia y modifica -->
</div>
```

### Cambiar cantidad de columnas
En `css/styles.css` busca:
```css
grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
```

## 🌐 Navegadores Soportados

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile Safari (iOS 14+)
- ✅ Chrome Mobile

## 📱 Responsividad

- 📱 Mobile (320px - 767px)
- 📱 Tablet (768px - 1199px)
- 💻 Desktop (1200px+)

Prueba redimensionando tu navegador o usa F12 (DevTools).

## 🎨 Personalización Avanzada

### Cambiar fuente
En `index.html` busca:
```html
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&display=swap" rel="stylesheet">
```

Reemplaza "Poppins" por otra fuente de Google Fonts.

### Cambiar gradientes
En `css/styles.css` busca:
```css
background: linear-gradient(135deg, #10b981 0%, #059669 100%);
```

Cambia los colores y ángulo (135deg).

### Agregar efectos de scroll
Ya está integrado ScrollTrigger. En `js/script.js` puedes agregar más animaciones con GSAP.

## 📞 Soporte

Si algo no funciona:
1. Abre la consola (F12)
2. Revisa los errores (rojo)
3. Verifica que los archivos estén en la carpeta correcta
4. Intenta recargar la página (Ctrl+F5)

## 🎉 ¿Listo?

1. ✅ Agrega los 3 archivos en `/assets/`
2. ✅ Personaliza los textos y colores
3. ✅ Abre index.html
4. ✅ ¡Disfruta tu página web!

¡Éxito! 🚀
