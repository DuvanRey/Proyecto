<script setup>
import { ref, computed, onMounted } from 'vue'
import sofaImg from '@/assets/Sofa.png'
import mesaImg from '@/assets/Mesa.png'
import sillaImg from '@/assets/Silla.png'
import camaImg from '@/assets/Cama.png'
import armarioImg from '@/assets/Armario.png'
import escritorioImg from '@/assets/Escritorio.png'
import lamparaImg from '@/assets/Lampara.png'
import estanteImg from '@/assets/Estante.png'
import tabureteImg from '@/assets/Taburete.png'
import comodaImg from '@/assets/Comoda.png'
import logoImg from '@/assets/Rey.png'

const carouselImages = [sofaImg, mesaImg, sillaImg, camaImg, armarioImg]
const currentIndex = ref(0)
const isFullscreen = ref(false)

onMounted(() => {
  setInterval(() => {
    currentIndex.value = (currentIndex.value + 1) % carouselImages.length
  }, 5000)
})

const toggleFullscreen = () => {
  if (!document.fullscreenElement) {
    document.documentElement.requestFullscreen()
    isFullscreen.value = true
  } else {
    document.exitFullscreen()
    isFullscreen.value = false
  }
}


const activeTab = ref('Todos')

const products = ref([
  { name: 'Sofa', price: 2000000, img: sofaImg, category: 'Sala' },
  { name: 'Mesa de Comedor', price: 1200000, img: mesaImg, category: 'Sala' },
  { name: 'Silla', price: 400000, img: sillaImg, category: 'Sala' },
  { name: 'Cama', price: 1600000, img: camaImg, category: 'Dormitorio' },
  { name: 'Armario', price: 2400000, img: armarioImg, category: 'Dormitorio' },
  { name: 'Escritorio', price: 800000, img: escritorioImg, category: 'Oficina' },
  { name: 'Lámpara', price: 200000, img: lamparaImg, category: 'Sala' },
  { name: 'Estante', price: 600000, img: estanteImg, category: 'Sala' },
  { name: 'Taburete', price: 320000, img: tabureteImg, category: 'Sala' },
  { name: 'Cómoda', price: 1400000, img: comodaImg, category: 'Dormitorio' }
])

const tabs = [
  { name: 'Todos', category: null },
  { name: 'Sala', category: 'Sala' },
  { name: 'Dormitorio', category: 'Dormitorio' },
  { name: 'Oficina', category: 'Oficina' }
]

const filteredProducts = computed(() => {
  if (activeTab.value === 'Todos') {
    return products.value
  }
  return products.value.filter(product => product.category === activeTab.value)
})

const setActiveTab = (tab) => {
  activeTab.value = tab
}
</script>

<template>
  <div id="app">
    <!-- Navigation -->
    <nav class="navbar">
      <div class="nav-container">
        <img :src="logoImg" alt="mueblesRey" class="logo">
        <ul class="nav-links">
          <li><a href="#inicio">Inicio</a></li>
          <li><a href="#quienes-somos">Quienes Somos</a></li>
          <li><a href="#contacto">Contacto</a></li>
          <li><a href="#direccion">Dirección</a></li>
          <li><a href="#productos">Productos</a></li>
        </ul>
      </div>
    </nav>

    <!-- Sections -->
    <section id="inicio" class="section hero">
      <div class="container">
        <h2>Bienvenidos a mueblesRey</h2>
        <p>Descubre la calidad y el diseño en nuestros muebles para tu hogar.</p>
        <button class="cta-button">Explorar Colección</button>
      </div>
    </section>

   <section id="quienes-somos" class="section">
  <div class="container">
    <h2>¿Quiénes Somos?</h2>
    <p>
      En <strong>mueblesRey</strong> transformamos espacios con diseño, calidad y funcionalidad. Somos una empresa apasionada por crear muebles que no solo embellecen tu hogar, sino que también cuentan historias, brindan confort y reflejan tu estilo de vida.
    </p>
    <p>
      Con más de una década de experiencia, combinamos la artesanía tradicional con las tendencias modernas para ofrecerte productos duraderos, elegantes y 100% funcionales. Nuestro compromiso es contigo, y trabajamos cada día para superar tus expectativas.
    </p>

    <div class="carousel" style="text-align: center; margin: 30px 0;">
      <img :src="carouselImages[currentIndex]" alt="Producto destacado"
           class="carousel-img" />
    </div>

    <!-- Misión y Visión -->
    <div class="mision-vision" style="display: flex; flex-wrap: wrap; gap: 20px; margin-top: 40px;">
      <div style="flex: 1; min-width: 250px;">
        <h3>Misión</h3>
        <p>
          Ofrecer muebles funcionales, estéticos y duraderos que mejoren la calidad de vida de nuestros clientes, combinando diseño, confort y excelencia en el servicio.
        </p>
      </div>
      <div style="flex: 1; min-width: 250px;">
        <h3>Visión</h3>
        <p>
          Ser reconocidos como una de las marcas líderes en mobiliario del hogar en España, por nuestro compromiso con la calidad, la innovación y la cercanía con nuestros clientes.
        </p>
      </div>
    </div>

    <!-- Valores -->
    <div class="valores" style="margin-top: 40px;">
      <h3>Valores</h3>
      <ul style="list-style: none; padding-left: 0; display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px;">
        <li style="background: #fff; border-left: 4px solid #d19000; padding: 10px 15px; border-radius: 8px;">Calidad</li>
        <li style="background: #fff; border-left: 4px solid #d19000; padding: 10px 15px; border-radius: 8px;">Compromiso</li>
        <li style="background: #fff; border-left: 4px solid #d19000; padding: 10px 15px; border-radius: 8px;">Diseño</li>
        <li style="background: #fff; border-left: 4px solid #d19000; padding: 10px 15px; border-radius: 8px;">Innovación</li>
        <li style="background: #fff; border-left: 4px solid #d19000; padding: 10px 15px; border-radius: 8px;">Cercanía</li>
      </ul>
    </div>
  </div>
</section>


    <section id="contacto" class="section">
      <div class="container">
        <h2>Contacto</h2>
        <p>¿Tienes preguntas? Contáctanos para más información.</p>
        <a href="https://wa.me/573001234567?text=Hola,%20me%20gustaría%20más%20información%20sobre%20sus%20muebles" target="_blank" class="whatsapp-button">
          <i class="fab fa-whatsapp"></i> Contactar por WhatsApp
        </a>
      </div>
    </section>

    <section id="direccion" class="section">
      <div class="container">
        <h2>Dirección</h2>
        <p>Visítanos en: Cra 15 #22-02, Girón</p>
        <iframe src="https://maps.google.com/maps?q=Cra%2015%20%2322-02%2C%20Gir%C3%B3n%2C%20Santander%2C%20Colombia&output=embed" width="600" height="450" style="border:0;" allowfullscreen="" loading="lazy"></iframe>
      </div>
    </section>

    <section id="productos" class="section">
      <div class="container">
        <h2>Productos</h2>
        <div class="tabs">
          <button v-for="tab in tabs" :key="tab.name" @click="setActiveTab(tab.name)" :class="{ active: activeTab === tab.name }">{{ tab.name }}</button>
        </div>
        <transition name="fade" mode="out-in">
          <div class="products-grid" :key="activeTab">
            <div class="product-card" v-for="product in filteredProducts" :key="product.name">
              <img :src="product.img" :alt="product.name">
              <h3>{{ product.name }}</h3>
              <p>${{ product.price.toLocaleString('es-CO') }}</p>
            </div>
          </div>
        </transition>
      </div>
    </section>
  </div>
</template>

<style scoped>
.section {
  padding: 60px 20px;
  background-color: #f9f9f9;
}

.fullscreen-btn {
  background-color: var(--color-primario);
  color: white;
  border: none;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  font-size: 0.9rem;
  transition: background 0.3s;
}

.fullscreen-btn:hover {
  background-color: #b67c00;
}

.carousel-img {
  width: 90vw;
  max-width: 1000px;
  height: auto;
  max-height: 70vh;
  object-fit: contain;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

.logo {
  height: 120px;
  width: auto;
}

#quienes-somos .container {
  text-align: center;
}

#quienes-somos .mision-vision h3,
#quienes-somos .mision-vision p {
  text-align: center;
}

#quienes-somos .valores h3 {
  text-align: center;
}

.tabs {
  display: flex;
  justify-content: flex-end;
  gap: 10px;
  margin: 30px 0;
  flex-wrap: wrap;
}

.tabs button {
  background-color: transparent;
  border: 2px solid #007B83;
  color: #007B83;
  padding: 8px 16px;
  border-radius: 6px;
  cursor: pointer;
  transition: all 0.3s ease;
}

.tabs button.active,
.tabs button:hover {
  background-color: #007B83;
  color: white;
}

.products-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
  margin-top: 20px;
}

.product-card {
  background-color: white;
  padding: 20px;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.06);
  text-align: center;
  transition: transform 0.3s;
}

.product-card:hover {
  transform: translateY(-5px);
}

.product-card img {
  width: 100%;
  height: auto;
  max-height: 300px;
  object-fit: contain;
  border-radius: 8px;
  margin-bottom: 12px;
}

/* Animación para el cambio de pestañas */
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.5s;
}
.fade-enter, .fade-leave-to {
  opacity: 0;
}
</style>
