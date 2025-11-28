<script setup>
import { ref, onMounted } from 'vue'

// IMPORTACIONES CON NOMBRES Y EXTENSIONES REALES
import vela1Img from './assets/Vela1.png.jpeg'
import vela2Img from './assets/Velaentregada1.png.jpeg'
import vela3Img from './assets/Vela3.png.jpeg'
import vela4Img from './assets/Vela4.png.jpeg'
import vela5Img from './assets/Vela5.png.jpeg'
import vela6Img from './assets/Vela6.png.jpeg'
import vela7Img from './assets/Vela7.png.jpeg'
import vela8Img from './assets/Vela8.png.jpeg'
import logoImg from './assets/Logo.png.jpeg'

const carouselImages = [vela1Img, vela2Img, vela3Img]
const currentIndex = ref(0)
const isFullscreen = ref(false)
const activeTab = ref('Inicio')
const categories = ['Inicio', 'Quiénes Somos', 'Ubicación', 'Productos']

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

const products = ref([
  { name: 'Vela Aromática Corazones', price: 20000, img: vela1Img, category: 'Velas' },
  { name: 'Vela Decorativa Estrellas', price: 25000, img: vela2Img, category: 'Velas' },
  { name: 'Vela Natural Flores', price: 30000, img: vela3Img, category: 'Velas' },
  { name: 'Vela Aromática Lavanda', price: 22000, img: vela4Img, category: 'Velas' },
  { name: 'Vela Decorativa Luna', price: 27000, img: vela5Img, category: 'Velas' },
  { name: 'Vela Natural Bosque', price: 32000, img: vela6Img, category: 'Velas' },
  { name: 'Vela Aromática Vainilla', price: 24000, img: vela7Img, category: 'Velas' },
  { name: 'Vela Decorativa Sol', price: 28000, img: vela8Img, category: 'Velas' },
])
</script>

<template>
  <div id="app">
    <!-- NAVBAR -->
    <nav class="navbar">
      <div class="nav-container">
        <div class="logo-container">
          <img :src="logoImg" alt="Brilla Bonito" class="logo">
          <p class="company-name">Brilla Bonito</p>
        </div>
        <ul class="nav-links">
          <li><a href="#inicio">Inicio</a></li>
          <li><a href="#quienes-somos">Quiénes Somos</a></li>
          <li><a href="#ubicacion">Ubicación</a></li>
          <li><a href="#productos">Productos</a></li>
        </ul>
      </div>
    </nav>

    <!-- TABS -->
    <div class="tabs">
      <button v-for="cat in categories" :key="cat" :class="{ active: activeTab === cat }" @click="activeTab = cat">{{ cat }}</button>
    </div>

    <!-- INICIO -->
    <section v-if="activeTab === 'Inicio'" id="inicio" class="section hero">
      <div class="container">
        <h2>Bienvenidos a Brilla Bonito</h2>
        <p class="golden-text">Descubre la magia de nuestras velas artesanales y aromáticas. También en color dorado.</p>
        <button class="cta-button">Explorar Colección</button>
      </div>
    </section>

    <!-- QUIÉNES SOMOS -->
    <section v-if="activeTab === 'Quiénes Somos'" id="quienes-somos" class="section">
      <div class="container">
        <h2>¿Quiénes Somos?</h2>
        <p>
          En <strong>Brilla Bonito</strong> creamos experiencias sensoriales a través de velas artesanales hechas con amor.
          Fusionamos diseño, fragancia y calidad para transformar cualquier espacio en un refugio cálido y armonioso.
        </p>
        <p>
          Nuestro compromiso es brindar productos únicos, sostenibles y con un toque de elegancia que encienden momentos inolvidables en la vida de nuestros clientes.
        </p>

        <!-- CARRUSEL DE IMÁGENES -->
        <div class="carousel" style="text-align: center; margin: 30px 0;">
          <img :src="carouselImages[currentIndex]" alt="Vela destacada" class="carousel-img" />
        </div>


        <!-- VALORES -->
        <div class="valores" style="margin-top: 40px;">
          <h3>Valores</h3>
          <ul style="list-style: none; padding-left: 0; display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 10px;">
            <li style="background: #d19000; color: white; border-left: 4px solid #fff; padding: 10px 15px; border-radius: 8px;">Artesanía</li>
            <li style="background: #d19000; color: white; border-left: 4px solid #fff; padding: 10px 15px; border-radius: 8px;">Pasión</li>
            <li style="background: #d19000; color: white; border-left: 4px solid #fff; padding: 10px 15px; border-radius: 8px;">Sostenibilidad</li>
            <li style="background: #d19000; color: white; border-left: 4px solid #fff; padding: 10px 15px; border-radius: 8px;">Innovación</li>
            <li style="background: #d19000; color: white; border-left: 4px solid #fff; padding: 10px 15px; border-radius: 8px;">Bienestar</li>
          </ul>
        </div>
      </div>
    </section>

    <!-- UBICACIÓN -->
    <section v-if="activeTab === 'Ubicación'" id="ubicacion" class="section">
      <div class="container">
        <h2>Ubicación</h2>
        <p>Visítanos en: Cra 15 #22-02, Girón</p>
        <iframe
          src="https://maps.google.com/maps?q=Cra%2015%20%2322-02%2C%20Gir%C3%B3n%2C%20Santander%2C%20Colombia&output=embed"
          width="600"
          height="450"
          style="border:0;"
          allowfullscreen=""
          loading="lazy">
        </iframe>
      </div>
    </section>

    <!-- PRODUCTOS -->
    <section v-if="activeTab === 'Productos'" id="productos" class="section">
      <div class="container">
        <h2>Nuestros Productos</h2>
        <div class="products-grid">
          <div class="product-card" v-for="product in products" :key="product.name">
            <img :src="product.img" :alt="product.name">
            <h3>{{ product.name }}</h3>
            <p>${{ product.price.toLocaleString('es-CO') }}</p>
          </div>
        </div>
      </div>
    </section>
  </div>

  <a href="https://wa.me/573001234567?text=Hola,%20me%20gustar%C3%ADa%20m%C3%A1s%20informaci%C3%B3n%20sobre%20sus%20velas" class="whatsapp-float" target="_blank">
    <i class="fab fa-whatsapp"></i>
  </a>
</template>

<style scoped>
.tabs {
  display: flex;
  justify-content: center;
  margin: 20px 0;
  background-color: #fff4e6;
  padding: 10px;
  border-radius: 8px;
}

.tabs button {
  background: none;
  border: none;
  padding: 10px 20px;
  cursor: pointer;
  font-size: 16px;
  margin: 0 5px;
  border-radius: 8px;
  transition: background-color 0.3s;
}

.tabs button.active {
  background-color: #d19000;
  color: white;
}

.tabs button:hover {
  background-color: #f0c674;
}

.golden-text {
  color: #FFD700;
}
.hero h2 {
  color: #5a3b1d;
}
.logo {
  height: 60px;
}
.navbar {
  background-color: #fff4e6;
  padding: 15px;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}
.nav-container {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.logo-container {
  display: flex;
  flex-direction: column;
  align-items: center;
}
.company-name {
  margin: 5px 0 0 0;
  font-size: 12px;
  color: #5a3b1d;
  font-weight: bold;
}
.nav-links {
  list-style: none;
  display: flex;
  gap: 20px;
}
.section {
  padding: 60px 20px;
}
.container {
  max-width: 960px;
  margin: auto;
}
.carousel-img {
  width: 500px;
  height: 400px;
  object-fit: cover;
  border-radius: 12px;
}
.product-card {
  background-color: #fff;
  border-radius: 12px;
  box-shadow: 0 0 10px rgba(0,0,0,0.05);
  padding: 20px;
  text-align: center;
}

.product-card img {
  width: 180px;
  height: 180px;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 10px;
}
.products-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
  gap: 20px;
}
.cta-button {
  margin-top: 15px;
  padding: 10px 20px;
  background-color: #d19000;
  color: white;
  border: none;
  border-radius: 8px;
  cursor: pointer;
}
.whatsapp-button {
  background-color: #25D366;
  color: white;
  padding: 12px 18px;
  border-radius: 8px;
  display: inline-block;
  text-decoration: none;
}

.whatsapp-float {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background-color: #25D366;
  color: white;
  width: 60px;
  height: 60px;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  text-decoration: none;
  box-shadow: 0 4px 8px rgba(0,0,0,0.3);
  z-index: 1000;
  transition: transform 0.3s;
}

.whatsapp-float:hover {
  transform: scale(1.1);
}

/* Media Queries for Responsiveness */
@media (max-width: 768px) {
  .nav-links {
    flex-direction: column;
    gap: 1rem;
    padding: 1rem 0;
  }

  .logo {
    height: 50px;
  }

  .company-name {
    font-size: 10px;
  }

  .section {
    padding: 40px 20px;
  }

  .container {
    max-width: 100%;
    padding: 0 10px;
  }

  .carousel-img {
    width: 100%;
    max-width: 400px;
    height: auto;
  }

  .products-grid {
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 15px;
  }

  .product-card img {
    width: 150px;
    height: 150px;
  }

  iframe {
    height: 300px;
  }

  .valores ul {
    grid-template-columns: repeat(auto-fit, minmax(120px, 1fr));
  }
}

@media (max-width: 480px) {
  .hero h2 {
    font-size: 2rem;
  }

  .products-grid {
    grid-template-columns: 1fr;
  }

  .product-card img {
    width: 100%;
    height: 180px;
  }

  .carousel-img {
    max-width: 300px;
  }

  iframe {
    height: 250px;
  }
}
</style>
