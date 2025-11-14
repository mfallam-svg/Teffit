# 📦 INSTRUCCIONES PARA INSTALAR ASSETS

## 🎯 Objetivo

Reemplazar los placeholders con tus archivos reales: logo, favicon y video de fondo.

## 📋 Archivos Necesarios

### 1. 📷 **USAR.png** (Logo Principal)

**Especificaciones:**
- **Nombre exacto:** `USAR.png` (respeta mayúsculas)
- **Tamaño recomendado:** 200x200px (mínimo 100x100px)
- **Formato:** PNG transparente
- **Peso:** < 100KB
- **Uso:** Logo en header fijo + Logo en overlay inicial

**Cómo obtenerlo:**
- Descarga el logo de la marca TEFFIT
- Si no tienes, crea uno con:
  - Canva: https://www.canva.com
  - Adobe Express: https://www.adobe.com/express
  - Figma: https://www.figma.com

**Cómo guardar:**
1. Abre tu imagen en cualquier programa (Photoshop, Paint.NET, GIMP)
2. Redimensiona a 200x200px
3. Exporta como PNG transparente
4. Guarda con nombre: `USAR.png`

### 2. 🔖 **Logo.png** (Favicon)

**Especificaciones:**
- **Nombre exacto:** `Logo.png` (respeta mayúsculas)
- **Tamaño:** 64x64px o 32x32px
- **Formato:** PNG
- **Peso:** < 50KB
- **Uso:** Ícono en la pestaña del navegador

**Cómo obtenerlo:**
- Usa el mismo logo que USAR.png, pero más pequeño
- O descarga un favicon preexistente

**Cómo guardar:**
1. Abre tu imagen
2. Redimensiona a 64x64px
3. Exporta como PNG
4. Guarda con nombre: `Logo.png`

### 3. 🎬 **video.mp4** (Video de Fondo)

**Especificaciones:**
- **Nombre exacto:** `video.mp4`
- **Resolución:** 1920x1080px mínimo (Full HD)
- **Duración:** 15-30 segundos
- **Codec de video:** H.264
- **Codec de audio:** AAC o MP3
- **Peso:** < 20MB (recomendado < 10MB)
- **Frames:** 24-30 FPS
- **Aspect ratio:** 16:9
- **Uso:** Fondo animado en hero section

**Cómo obtenerlo:**

**Opción 1: Videos libres**
- Pexels: https://www.pexels.com/videos/
- Pixabay: https://pixabay.com/videos/
- Unsplash: https://unsplash.com/videos (solo imágenes, pero tienen recursos)
- Mixkit: https://mixkit.co/free-stock-video/

**Opción 2: Grabación propia**
1. Graba video con tu teléfono o cámara
2. Debe ser naturaleza, frutas, o yogurt
3. Duración 15-30 segundos

**Opción 3: Crear con software**
- DaVinci Resolve (gratuito): https://www.blackmagicdesign.com/products/davinciresolve/
- HitFilm Express (gratuito): https://www.hitfilm.com/
- Shotcut (gratuito): https://shotcut.org/

**Cómo preparar el video:**

Si ya tienes un video en otro formato, conviértelo a MP4:

**Windows:**
1. Descarga FFmpeg: https://ffmpeg.org/download.html
2. Abre PowerShell en la carpeta del video
3. Ejecuta:
```powershell
ffmpeg -i video_original.mov -c:v libx264 -preset medium -crf 23 -c:a aac video.mp4
```

**Online (sin instalar nada):**
1. Visita: https://convertio.co/es/
2. Sube tu video
3. Selecciona formato MP4
4. Descarga el resultado

## 📁 Instalación de Assets

### Paso 1: Descarga/Crea tus archivos
- ✅ USAR.png (logo 200x200px)
- ✅ Logo.png (favicon 64x64px)
- ✅ video.mp4 (video 1920x1080, <20MB)

### Paso 2: Coloca en la carpeta correcta

```
WebTeffit/
├── index.html
├── css/
├── js/
└── assets/
    ├── USAR.png          👈 AQUÍ
    ├── Logo.png          👈 AQUÍ
    ├── video.mp4         👈 AQUÍ
    └── README.md
```

### Paso 3: Verifica los nombres

⚠️ **IMPORTANTE:** Respeta mayúsculas y minúsculas

- ✅ USAR.png (no usar.png)
- ✅ Logo.png (no logo.png)
- ✅ video.mp4 (no VIDEO.mp4)

### Paso 4: Recarga la página

1. Abre `index.html` en tu navegador
2. Presiona `Ctrl+F5` (recarga completa)
3. ¡Listo! Ya deberías ver tu logo y video

## 🎨 Dimensiones de Referencia

```
Logo principal (USAR.png):
┌─────────────────┐
│                 │
│      Logo       │  200x200px
│                 │
└─────────────────┘

Favicon (Logo.png):
┌──────┐
│ Logo │  64x64px
└──────┘

Video (video.mp4):
┌──────────────────────────────────┐
│                                  │
│          1920x1080px             │
│          Aspecto 16:9            │
│          15-30 segundos          │
│                                  │
└──────────────────────────────────┘
```

## 🐛 Troubleshooting

### ❌ No aparece el logo en el header
**Solución:**
- Verifica que el archivo sea `USAR.png` (con mayúsculas)
- Recarga la página con Ctrl+F5
- Abre consola (F12) y revisa errores
- Comprueba que esté en `/assets/`

### ❌ No aparece favicon en pestaña
**Solución:**
- Favicon puede tardar en actualizar
- Recarga con Ctrl+F5
- Cierra y abre el navegador
- Intenta con Ctrl+Mayús+Del (borrar caché)

### ❌ El video no carga / está en blanco
**Solución:**
- Verifica que sea `.mp4` (no .mov, .avi, etc.)
- Asegúrate que sea válido: https://www.online-convert.com/
- Verifica codec H.264 con MediaInfo
- Intenta convertir de nuevo con FFmpeg
- Verifica peso < 20MB

### ❌ El video va en cámara lenta o acelerado
**Solución:**
- Verifica que FPS sea 24 o 30
- Convierte nuevamente:
```powershell
ffmpeg -i video.mp4 -c:v libx264 -r 30 -preset medium -crf 23 video.mp4
```

### ❌ El logo se ve pixelado
**Solución:**
- Redimensiona a 200x200px o mayor
- Asegúrate que sea PNG vector si es posible
- Usa herramienta de upscaling: https://upscayl.github.io/

## 📊 Checklist Final

Antes de considerar completado:

- [ ] Archivo `USAR.png` en `/assets/` con nombre exacto
- [ ] Archivo `Logo.png` en `/assets/` con nombre exacto
- [ ] Archivo `video.mp4` en `/assets/` con nombre exacto
- [ ] Logo aparece en header (arriba a la izquierda)
- [ ] Logo aparece en overlay inicial (durante 3 segundos)
- [ ] Favicon aparece en pestaña del navegador
- [ ] Video se ve como fondo en hero section
- [ ] Página funciona en móvil y desktop
- [ ] Sin errores en consola (F12)

## 🎥 Ejemplo de Video Ideal

**Características:**
- Producto: Naturaleza, frutas, yogurt derramándose
- Clima: Luminoso, colores vibrantes
- Movimiento: Lento, elegante
- Duración: 20 segundos
- Resolución: 1920x1080
- Peso: 5-10MB
- Codec: H.264 MP4

## 📞 Si Necesitas Ayuda

1. Revisa consola del navegador (F12)
2. Lee los mensajes de error
3. Verifica que archivos estén en la ruta correcta
4. Prueba con archivos de prueba primero
5. Consulta la documentación: README.md

## 🚀 Siguiente Paso

Una vez que tengas los assets:
1. Personaliza colores en `css/styles.css`
2. Cambia email en `js/script.js`
3. Actualiza redes sociales en `index.html`
4. Despliega a producción

¡Éxito con tu página web TEFFIT! 🎉
