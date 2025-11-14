/* ============================================
   EJEMPLOS DE USO - ANIMACIONES Y FUNCIONALIDADES
   ============================================ */

/* 
   Este archivo contiene ejemplos de cómo usar y extender
   las animaciones y funcionalidades de TEFFIT
*/

/* ============================================
   AGREGAR NUEVAS ANIMACIONES
   ============================================ */

/* Ejemplo 1: Crear una nueva animación de slide desde la izquierda */
@keyframes slideInLeft {
    from {
        opacity: 0;
        transform: translateX(-100px);
    }
    to {
        opacity: 1;
        transform: translateX(0);
    }
}

/* Usarla en CSS */
.elemento-nuevo {
    animation: slideInLeft 0.8s ease-out forwards;
}

/* ============================================
   EXTENDER GSAP PARA MÁS ANIMACIONES
   ============================================ */

/* Ejemplo 2: Agregar animación con GSAP en JavaScript */
/*
// En js/script.js, dentro de initializeAnimations()

// Animar múltiples elementos en secuencia
gsap.to('.elemento-1', {
    duration: 1,
    y: -20,
    opacity: 1,
    stagger: 0.2  // 0.2s entre cada elemento
});

// Crear una timeline para secuencias complejas
const tl = gsap.timeline();

tl.to('.elemento-1', { duration: 0.5, x: 100 })
  .to('.elemento-2', { duration: 0.5, y: 50 }, 0.2)
  .to('.elemento-3', { duration: 0.5, rotation: 360 });
*/

/* ============================================
   AGREGAR MÁS TARJETAS DE PRODUCTOS
   ============================================ */

/* Ejemplo HTML para nuevo producto */
/*
<div class="product-card animate-slideInUp" style="animation-delay: 0.7s;">
    <div class="product-image" style="background: linear-gradient(135deg, #ec4899 0%, #f43f5e 100%);">
        <span class="product-emoji">🍒</span>
    </div>
    <div class="product-info">
        <h3>Cereza</h3>
        <p>Yogurt con cereza fresca de importación</p>
        <div class="accent-line"></div>
    </div>
</div>
*/

/* ============================================
   AGREGAR MÁS BENEFICIOS
   ============================================ */

/* Ejemplo HTML para nuevo beneficio */
/*
<div class="benefit-card animate-slideInUp" style="animation-delay: 0.6s;">
    <div class="benefit-number counter" data-target="360">0</div>
    <h3>Días de Frío</h3>
    <p>Se mantiene fresco en tu refrigerador día tras día</p>
</div>
*/

/* ============================================
   AGREGAR MÁS PREGUNTAS FAQ
   ============================================ */

/* Ejemplo HTML para nueva pregunta */
/*
<div class="faq-item">
    <div class="faq-header" data-faq="5">
        <h3>¿Cómo preparo postres con TEFFIT?</h3>
        <span class="faq-icon">▼</span>
    </div>
    <div class="faq-body">
        <p>TEFFIT es perfecto para postres. Prueba: Parfaits, 
        smoothies, cheesecake sin horno, panna cotta, o 
        simplemente con granola y frutas. ¡Infinitas 
        combinaciones deliciosas!</p>
    </div>
</div>
*/

/* ============================================
   PERSONALIZAR COLORES POR SECCIÓN
   ============================================ */

/* Ejemplo: Cambiar color de la sección de beneficios */
/*
.beneficios-section {
    background: linear-gradient(180deg, #e0f2fe 0%, #f0f9ff 50%, #eff6ff 100%);
}

.benefit-card {
    border-left: 4px solid #0284c7;  /* Azul */
    background: linear-gradient(135deg, #f0f9ff 0%, #e0f2fe 100%);
}

.benefit-card:hover {
    box-shadow: 0 10px 30px rgba(2, 132, 199, 0.2);
}
*/

/* ============================================
   AGREGAR EFECTO PARALLAX PERSONALIZADO
   ============================================ */

/* Ejemplo JavaScript para parallax en elemento específico */
/*
// En js/script.js

function addParallaxEffect(selector, speed = 0.5) {
    const element = document.querySelector(selector);
    
    window.addEventListener('scroll', () => {
        const scrollPosition = window.scrollY;
        element.style.transform = `translateY(${scrollPosition * speed}px)`;
    });
}

// Usar:
addParallaxEffect('.hero-overlay', 0.5);
*/

/* ============================================
   AGREGAR ANIMACIÓN AL HACER SCROLL
   ============================================ */

/* Ejemplo: Contar números durante scroll */
/*
function countFromTo(element, fromNum, toNum, duration = 2000) {
    const updateCount = () => {
        const increment = toNum / (duration / 16);
        let currentNum = fromNum;
        
        const timer = setInterval(() => {
            currentNum += increment;
            if (currentNum >= toNum) {
                element.textContent = toNum;
                clearInterval(timer);
            } else {
                element.textContent = Math.floor(currentNum);
            }
        }, 16);
    };
    
    const observer = new IntersectionObserver((entries) => {
        if (entries[0].isIntersecting) {
            updateCount();
            observer.unobserve(element);
        }
    });
    
    observer.observe(element);
}

// Usar:
countFromTo(document.querySelector('.counter'), 0, 1000);
*/

/* ============================================
   AGREGAR VALIDACIÓN PERSONALIZADA EN FORMULARIO
   ============================================ */

/* Ejemplo: Validar teléfono */
/*
function validatePhone(phone) {
    const phoneRegex = /^[0-9\s\-\+\(\)]{7,}$/;
    return phoneRegex.test(phone);
}

// Usar en el formulario
if (!validatePhone(phoneNumber)) {
    showFormMessage('Teléfono inválido', 'error');
    return;
}
*/

/* ============================================
   AGREGAR CAMPO PERSONALIZADO AL FORMULARIO
   ============================================ */

/* Ejemplo HTML: Agregar campo teléfono */
/*
<div class="form-group">
    <label for="telefono">Teléfono</label>
    <input type="tel" id="telefono" name="telefono" 
           required placeholder="+51 999 999 999">
</div>
*/

/* Ejemplo JavaScript: Enviar con nuevo campo */
/*
const telefono = document.getElementById('telefono').value.trim();
formData.append('telefono', telefono);
*/

/* ============================================
   AGREGAR EFECTO RIPPLE PERSONALIZADO
   ============================================ */

/* Ejemplo: Crear función ripple reutilizable */
/*
function addRippleEffect(selector) {
    const elements = document.querySelectorAll(selector);
    
    elements.forEach(element => {
        element.addEventListener('click', function(e) {
            const ripple = document.createElement('span');
            const rect = this.getBoundingClientRect();
            const size = Math.max(rect.width, rect.height);
            const x = e.clientX - rect.left - size / 2;
            const y = e.clientY - rect.top - size / 2;
            
            ripple.style.width = ripple.style.height = size + 'px';
            ripple.style.left = x + 'px';
            ripple.style.top = y + 'px';
            ripple.classList.add('ripple');
            
            this.appendChild(ripple);
            
            setTimeout(() => ripple.remove(), 600);
        });
    });
}

// Usar:
addRippleEffect('.cta-button');
addRippleEffect('.btn-submit');
*/

/* ============================================
   AGREGAR NOTIFICACIÓN TOAST
   ============================================ */

/* Ejemplo: Sistema de notificaciones */
/*
function showToast(message, type = 'info', duration = 3000) {
    const toast = document.createElement('div');
    toast.className = `toast toast-${type}`;
    toast.textContent = message;
    
    document.body.appendChild(toast);
    
    setTimeout(() => {
        toast.classList.add('show');
    }, 10);
    
    setTimeout(() => {
        toast.classList.remove('show');
        setTimeout(() => toast.remove(), 300);
    }, duration);
}

// CSS para toast
/*.toast {
    position: fixed;
    bottom: 20px;
    right: 20px;
    padding: 1rem;
    background: #1f2937;
    color: white;
    border-radius: 8px;
    opacity: 0;
    transition: opacity 0.3s;
    z-index: 3000;
}

.toast.show {
    opacity: 1;
}

.toast-success {
    background: #10b981;
}

.toast-error {
    background: #ef4444;
}

.toast-info {
    background: #3b82f6;
}
*/

// Usar:
// showToast('¡Éxito!', 'success');
// showToast('Error', 'error');
// showToast('Información', 'info');

/* ============================================
   AGREGAR MODAL PERSONALIZADO
   ============================================ */

/* Ejemplo: Sistema de modales */
/*
function createModal(title, content, buttons = []) {
    const modal = document.createElement('div');
    modal.className = 'modal-overlay';
    
    const modalContent = document.createElement('div');
    modalContent.className = 'modal-content';
    
    const header = document.createElement('div');
    header.className = 'modal-header';
    header.innerHTML = `
        <h2>${title}</h2>
        <button class="modal-close">&times;</button>
    `;
    
    const body = document.createElement('div');
    body.className = 'modal-body';
    body.innerHTML = content;
    
    const footer = document.createElement('div');
    footer.className = 'modal-footer';
    buttons.forEach(btn => {
        const button = document.createElement('button');
        button.className = 'modal-button';
        button.textContent = btn.label;
        button.onclick = btn.onclick;
        footer.appendChild(button);
    });
    
    modalContent.appendChild(header);
    modalContent.appendChild(body);
    modalContent.appendChild(footer);
    modal.appendChild(modalContent);
    
    document.body.appendChild(modal);
    
    const closeButton = header.querySelector('.modal-close');
    closeButton.onclick = () => modal.remove();
    
    modal.onclick = (e) => {
        if (e.target === modal) modal.remove();
    };
}

// Usar:
createModal('Título', '<p>Contenido del modal</p>', [
    { label: 'Cancelar', onclick: function() { this.parentElement.parentElement.parentElement.remove(); } },
    { label: 'Aceptar', onclick: () => { console.log('Aceptado'); } }
]);
*/

/* ============================================
   AGREGAR BÚSQUEDA DINÁMICA
   ============================================ */

/* Ejemplo: Filtrar productos en tiempo real */
/*
function addSearchFilter(searchSelector, itemSelector) {
    const searchInput = document.querySelector(searchSelector);
    const items = document.querySelectorAll(itemSelector);
    
    searchInput.addEventListener('input', (e) => {
        const query = e.target.value.toLowerCase();
        
        items.forEach(item => {
            const text = item.textContent.toLowerCase();
            if (text.includes(query)) {
                item.style.display = '';
                item.style.animation = 'fadeIn 0.3s ease-out';
            } else {
                item.style.display = 'none';
            }
        });
    });
}

// HTML:
<input type="search" id="productSearch" placeholder="Buscar producto...">

// Usar:
addSearchFilter('#productSearch', '.product-card');
*/

/* ============================================
   AGREGAR MODO OSCURO
   ============================================ */

/* Ejemplo: Toggle dark mode */
/*
function toggleDarkMode() {
    document.body.classList.toggle('dark-mode');
    localStorage.setItem('darkMode', document.body.classList.contains('dark-mode'));
}

// Cargar preferencia al iniciar
if (localStorage.getItem('darkMode') === 'true') {
    document.body.classList.add('dark-mode');
}

// CSS para dark mode
body.dark-mode {
    background: #1f2937;
    color: #f0fdf4;
}

body.dark-mode .product-card {
    background: #374151;
}

// HTML para botón
<button onclick="toggleDarkMode()">🌙 Modo Oscuro</button>
*/

/* ============================================
   REFERENCIAS ÚTILES
   ============================================ */

/*
GSAP Documentación:
https://gsap.com/docs/v3/

ScrollTrigger Documentación:
https://gsap.com/docs/v3/Plugins/ScrollTrigger/

Lenis Smooth Scroll:
https://lenis.darkroom.engineering/

Intersection Observer:
https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API

CSS Grid:
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Grid_Layout

Flexbox:
https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout

Transform 3D:
https://developer.mozilla.org/en-US/docs/Web/CSS/transform-function/perspective()

Animation Timing Functions:
https://developer.mozilla.org/en-US/docs/Web/CSS/animation-timing-function
*/
