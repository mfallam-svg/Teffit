# TEFFIT - Documentación de Desarrollo

## 📋 Descripción del Proyecto

Página web moderna y profesional para TEFFIT, marca de yogurt natural premium peruano. Desarrollada con HTML5 semántico, CSS3 responsive y JavaScript vanilla.

## 🎯 Características Principales

### 1. Overlay Inicial
- Animación de 3 segundos con logo
- Gradiente verde vibrante (14ca0d → 059669)
- Efectos: FadeIn, Bounce, Scale, Pulse

### 2. Header Fijo
- Navegación suave con subrayado animado
- Blur + semi-transparencia
- Aparece después del overlay (delay 3.5s)

### 3. Hero Section
- Video fullscreen con overlay gradiente
- Contenido centrado y responsivo
- CTA Button con efecto ripple

### 4. Sección Productos
- Grid responsivo (3 columnas → 1 en mobile)
- 6 productos con gradientes únicos
- Efecto hover: translateY + shadow verde

### 5. Sección Beneficios
- Contador animado con Intersection Observer
- Fondo gradiente suave
- 6 tarjetas con borde verde izquierdo

### 6. FAQ Accordion
- Solo una respuesta abierta a la vez
- Animación suave max-height
- Estilo activo con gradiente verde

### 7. Formulario Contacto
- Validación en cliente
- Envío por FormSubmit.co
- Mensajes success/error dinámicos

### 8. Footer
- Gradiente oscuro elegante
- Links sociales con hover effect
- 3 columnas de información

## 🛠️ Stack Tecnológico

```
Frontend:
- HTML5 semántico
- CSS3 con gradientes y animaciones
- JavaScript vanilla (ES6+)

Librerías Externas:
- GSAP 3.12.2 (animaciones avanzadas)
- ScrollTrigger (scroll-based animations)
- Lenis 0.2.24 (smooth scrolling)
- Three.js (preparado para 3D futuro)

Fuentes:
- Poppins (300, 400, 600, 700) desde Google Fonts

CDNs:
- Google Fonts
- jsDelivr (GSAP, Three.js)
- Lenis (GitHub CDN)
```

## 🎨 Paleta de Colores

| Uso | Color | Código |
|-----|-------|--------|
| Principal | Verde | #10b981 |
| Oscuro | Verde Oscuro | #059669 |
| Muy Oscuro | Verde Muy Oscuro | #0d8659 |
| Fondo | Blanco | #ffffff |
| Fondo Claro | Verde Claro | #f0fdf4 |
| Texto | Gris | #6b7280 |
| Negro | Negro | #1f2937 |

## 📱 Responsive Design

```
Desktop: 1200px+ (3 columnas)
Tablet: 768px - 1199px (2 columnas)
Mobile: 320px - 767px (1 columna)

Breakpoint Principal: 768px
```

## 📁 Estructura de Carpetas

```
WebTeffit/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── script.js
├── assets/
│   ├── USAR.png (requerido)
│   ├── Logo.png (requerido)
│   ├── video.mp4 (requerido)
│   └── README.md
└── README.md
```

## 🚀 Cómo Empezar

### 1. Requerimientos
- Navegador moderno (Chrome 90+, Firefox 88+, Safari 14+, Edge 90+)
- Conexión a internet (para CDNs)
- Assets: USAR.png, Logo.png, video.mp4

### 2. Instalación
```bash
# 1. Clonar o descargar el proyecto
# 2. Agregar assets en la carpeta /assets/
# 3. Abrir index.html en el navegador
```

### 3. Desarrollo Local
```bash
# Para desarrollo con live reload (opcional)
# Usar VS Code con Live Server extension
# O cualquier servidor HTTP local
```

## 🔧 Configuración

### Email de Contacto
Cambiar en `js/script.js`:
```javascript
fetch('https://formsubmit.co/contacto@teffit.com', {
```

Reemplazar con tu email.

### Redes Sociales
Actualizar en `index.html` footer:
```html
<a href="https://facebook.com/teffitperu" target="_blank">
```

### Datos de Contacto
Actualizar en `index.html` footer:
- Teléfono
- WhatsApp
- Email

## ✨ Funcionalidades JavaScript

### Smooth Scroll
- Scroll suave con Lenis (opcional)
- Scroll suave en links internos

### Contadores
- Animación al entrar en viewport
- Intersection Observer API
- Sin librerías adicionales

### FAQ Accordion
- Toggle con máximo 1 abierto
- Animación smooth max-height
- Estilos activos con gradiente

### Validación de Formulario
- Email válido con regex
- Campos requeridos
- Mensajes dinámicos

### Parallax
- GSAP ScrollTrigger
- Overlay hero suave

### 3D Tilt
- Product cards con perspective
- MouseMove listener
- Efecto sutíl en hover

## 🎬 Animaciones Disponibles

```css
fadeIn - Aparición suave
fadeOut - Desaparición suave
fadeInDown - Slide down + fade
slideInUp - Slide up + fade
logoBounce - Rebote del logo
logoScale - Escala del logo
logoPulse - Glow pulsante
counterPulse - Escala del contador
ripple - Efecto onda
shine - Brillo
waveMove - Onda en movimiento
subtleGlow - Glow sutil
```

## 📊 SEO y Meta Tags

Ya incluidos:
- Meta description
- Og tags (preparados)
- Favicon
- Structured data (listo para implementar)

## ♿ Accesibilidad

Implementado:
- Semántica HTML5 correcta
- Aria-labels en links
- Contraste de colores
- Navegación por teclado

## ⚡ Performance

Optimizaciones:
- CSS crítico inline (considerado)
- Lazy loading de imágenes (JavaScript preparado)
- Debounce en eventos
- Hardware acceleration en transforms

## 🐛 Troubleshooting

### Los videos no cargan
- Verificar ruta de video.mp4
- Verificar codec H.264
- Aumentar tamaño de buffer

### Las animaciones no funcionan
- Verificar que GSAP carga correctamente
- Revisar consola del navegador
- Verificar navegador compatible

### El formulario no envía
- Verificar email en script.js
- Permitir pop-ups en navegador
- Verificar conexión a internet

## 📝 Notas de Desarrollo

### Cambios Futuros Sugeridos
- [ ] Agregar galería con lightbox real
- [ ] Implementar carrito de compras
- [ ] Agregar blog de recetas
- [ ] Implementar chatbot
- [ ] Integrar pago en línea
- [ ] Multi-idioma
- [ ] PWA (Progressive Web App)

### Mejoras de Performance
- [ ] Implementar service workers
- [ ] Comprimir imágenes
- [ ] Minificar CSS/JS
- [ ] Implementar critical CSS
- [ ] Usar modern image formats (WebP)

## 📞 Soporte

Para soporte técnico o modificaciones:
- Contactar a: contacto@teffit.com
- Revisar console del navegador para errores
- Validar en: https://validator.w3.org/

## 📄 Licencia

© 2025 TEFFIT - Todos los derechos reservados.

## 🎉 Versión

Versión: 1.0.0
Fecha: Noviembre 2025
Estado: Producción ✅
