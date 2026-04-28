<script setup></script>

<template>
  <div class="min-h-screen bg-[#f8f9fa] text-[#1a1a1a] font-['Inter'] overflow-x-hidden selection:bg-black selection:text-white">

    <!-- Navbar Melayang yang Unik -->
    <div
      ref="navContainer"
      :class="['nav-container fixed left-1/2 -translate-x-1/2 z-[1000] transition-all duration-500 ease-in-out w-[90%] max-w-[1000px]',
               isScrolled ? 'top-2 md:top-4 w-[95%]' : 'top-6']"
    >
      <nav class="navbar bg-white/70 backdrop-blur-xl border border-white/40 rounded-[100px] px-6 md:px-10 py-3 md:py-4 flex justify-between items-center shadow-[0_10px_30px_rgba(0,0,0,0.05)]">
        <!-- Logo -->
        <div class="flex items-center gap-2 group cursor-pointer">
          <div class="w-8 h-8 bg-black rounded-full flex items-center justify-center transition-transform group-hover:rotate-12">
            <span class="text-white font-bold text-xs">L</span>
          </div>
          <span class="text-xl font-bold tracking-tighter">Twinnies Market</span>
        </div>

        <!-- Tautan Desktop -->
        <ul class="hidden md:flex gap-10 text-sm font-medium text-gray-500">
          <li v-for="link in navLinks" :key="link">
            <a href="#" class="hover:text-black transition-colors relative after:content-[''] after:absolute after:bottom-[-4px] after:left-0 after:w-0 after:h-[1px] after:bg-black after:transition-all hover:after:w-full">
              {{ link }}
            </a>
          </li>
        </ul>

        <!-- Ikon & Aksi -->
        <div class="flex items-center gap-4 md:gap-6">
          <button class="text-gray-600 hover:text-black transition-transform hover:scale-110">
            <Search class="w-5 h-5" />
          </button>
          <button class="text-gray-600 hover:text-black relative transition-transform hover:scale-110">
            <ShoppingBag class="w-5 h-5" />
            <span class="absolute -top-1.5 -right-1.5 bg-black text-white text-[9px] w-4 h-4 rounded-full flex items-center justify-center font-bold">2</span>
          </button>
          <button @click="mobileMenuOpen = !mobileMenuOpen" class="md:hidden text-gray-600">
            <Menu v-if="!mobileMenuOpen" class="w-6 h-6" />
            <X v-else class="w-6 h-6" />
          </button>
        </div>
      </nav>

      <!-- Overlay Menu Mobile -->
      <Transition name="fade">
        <div v-if="mobileMenuOpen" class="md:hidden mt-4 bg-white/90 backdrop-blur-2xl border border-white/40 rounded-3xl p-8 shadow-2xl">
          <ul class="flex flex-col gap-6 text-center text-lg font-medium">
            <li v-for="link in navLinks" :key="link">
              <a @click="mobileMenuOpen = false" href="#" class="block py-2">{{ link }}</a>
            </li>
          </ul>
        </div>
      </Transition>
    </div>

    <!-- Bagian Hero -->
    <section class="hero-gradient min-h-screen flex items-center pt-20 px-6 relative overflow-hidden">
      <!-- Blob Animasi -->
      <div class="blob absolute top-[-10%] right-[-10%] w-[500px] h-[500px] bg-radial-gradient from-[#e2d1c366] to-transparent blur-[80px] rounded-full pointer-events-none"></div>
      <div class="blob absolute bottom-[10%] left-[-5%] w-[400px] h-[400px] bg-radial-gradient from-[#fdfcfb66] to-transparent blur-[60px] rounded-full pointer-events-none"></div>

      <div class="max-w-7xl mx-auto grid md:grid-cols-2 items-center gap-12 relative z-10 w-full">
        <div class="space-y-8 stagger-reveal">
          <span class="inline-block px-5 py-2 rounded-full bg-white/50 border border-white/20 text-[10px] font-bold tracking-[0.2em] text-gray-400 uppercase">
            New Spring Collection 2024
          </span>
          <h1 class="text-6xl md:text-8xl font-extrabold tracking-tighter leading-[1.05]">
            Elegance in <br> <span class="text-gray-300">Simplicity.</span>
          </h1>
          <p class="text-lg text-gray-500 max-w-md leading-relaxed">
            Didesain untuk individu modern yang menghargai keahlian tangan di atas segalanya. Temukan esensi kurasi kami untuk gaya hidup yang lebih baik.
          </p>
          <div class="flex flex-wrap gap-4 pt-4">
            <a href="#shop" class="group bg-black text-white px-10 py-4 rounded-full font-semibold flex items-center gap-3 transition-all hover:pr-12 hover:shadow-[0_15px_30px_rgba(0,0,0,0.15)] active:scale-95">
              Shop Collection
              <ArrowRight class="w-4 h-4 transition-transform group-hover:translate-x-1" />
            </a>
            <button class="px-10 py-4 rounded-full border border-gray-200 bg-white font-semibold hover:bg-gray-50 transition-all">
              Our Story
            </button>
          </div>
        </div>

        <!-- Gambar Hero dengan Kartu Kaca -->
        <div class="relative mt-12 md:mt-0">
          <div class="aspect-[4/5] rounded-[48px] overflow-hidden bg-gray-200 shadow-2xl group relative">
            <img src="https://images.unsplash.com/photo-1515886657613-9f3515b0c78f?auto=format&fit=crop&q=80&w=1000"
                 alt="Model"
                 class="w-full h-full object-cover transition-transform duration-1000 group-hover:scale-110">
            <div class="absolute inset-0 bg-black/5 opacity-0 group-hover:opacity-100 transition-opacity"></div>
          </div>

          <!-- Kartu Kaca Melayang -->
          <div class="absolute -bottom-8 -left-8 hidden lg:block p-8 bg-white/60 backdrop-blur-2xl border border-white/40 rounded-[32px] shadow-2xl max-w-[260px] transform hover:-rotate-2 transition-transform duration-500">
            <div class="flex items-center gap-3 mb-3">
              <div class="flex -space-x-2">
                <div v-for="i in 3" :key="i" class="w-8 h-8 rounded-full border-2 border-white bg-gray-200"></div>
              </div>
              <div class="flex items-center gap-1">
                <Star class="w-3 h-3 fill-black" />
                <span class="text-xs font-black">4.9/5</span>
              </div>
            </div>
            <p class="text-xs font-medium text-gray-700 leading-relaxed italic">
              "Kualitas kain dan siluet minimalisnya tidak tertandingi."
            </p>
          </div>
        </div>
      </div>
    </section>

    <!-- Bagian Produk -->
    <section id="shop" class="py-32 px-6 max-w-7xl mx-auto">
      <div class="flex flex-col md:flex-row justify-between items-end gap-6 mb-20">
        <div>
          <h2 class="text-4xl font-bold tracking-tight mb-4">New Arrivals</h2>
          <div class="w-20 h-1 bg-black rounded-full"></div>
        </div>
        <a href="#" class="text-xs font-bold border-b-2 border-black pb-2 hover:text-gray-400 hover:border-gray-200 transition-all uppercase tracking-widest">
          View All Products
        </a>
      </div>

      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-12">
        <div v-for="(product, index) in products"
             :key="index"
             class="product-card group cursor-pointer">
          <div class="aspect-[4/5] rounded-[40px] overflow-hidden bg-[#f3f3f3] mb-8 relative">
            <span v-if="product.tag" class="absolute top-6 left-6 bg-white/90 backdrop-blur-md px-4 py-1.5 rounded-full text-[9px] font-black uppercase tracking-widest z-10 shadow-sm">
              {{ product.tag }}
            </span>
            <img :src="product.image" :alt="product.name" class="w-full h-full object-cover transition-transform duration-700 group-hover:scale-110">
            <!-- Overlay Aksi -->
            <div class="absolute inset-0 bg-black/20 opacity-0 group-hover:opacity-100 transition-opacity flex items-center justify-center">
              <button class="bg-white text-black p-4 rounded-full transform translate-y-4 group-hover:translate-y-0 transition-transform duration-500 shadow-xl">
                <Eye class="w-5 h-5" />
              </button>
            </div>
          </div>

          <div class="flex justify-between items-start px-2">
            <div>
              <h3 class="font-bold text-xl mb-1">{{ product.name }}</h3>
              <p class="text-gray-400 text-sm font-medium">{{ product.desc }}</p>
            </div>
            <span class="font-bold text-xl">${{ product.price }}</span>
          </div>

          <button class="w-full mt-8 py-4 border border-gray-200 rounded-[24px] text-sm font-bold tracking-tight hover:bg-black hover:text-white hover:border-black transition-all duration-300">
            Quick Add +
          </button>
        </div>
      </div>
    </section>

    <!-- Footer -->
    <footer class="bg-white border-t border-gray-100 pt-32 pb-12 px-6">
      <div class="max-w-7xl mx-auto grid grid-cols-1 md:grid-cols-4 gap-16 mb-24">
        <div class="col-span-1 md:col-span-1">
          <div class="flex items-center gap-2 mb-8">
            <div class="w-10 h-10 bg-black rounded-full flex items-center justify-center">
              <span class="text-white font-bold">L</span>
            </div>
            <span class="text-2xl font-black tracking-tighter">Twinnies Market</span>
          </div>
          <p class="text-gray-500 text-sm leading-[1.8] max-w-xs font-medium">
            Menciptakan koleksi abadi bagi mereka yang mencari kualitas dan keberlanjutan.
          </p>
        </div>

        <div v-for="(col, i) in footerLinks" :key="i">
          <h4 class="font-black text-sm uppercase tracking-widest mb-8">{{ col.title }}</h4>
          <ul class="space-y-5 text-sm text-gray-500 font-medium">
            <li v-for="link in col.links" :key="link">
              <a href="#" class="hover:text-black transition-colors">{{ link }}</a>
            </li>
          </ul>
        </div>

        <div>
          <h4 class="font-black text-sm uppercase tracking-widest mb-8">Newsletter</h4>
          <p class="text-sm text-gray-500 mb-6 leading-relaxed">Bergabunglah untuk mendapatkan akses awal eksklusif.</p>
          <div class="relative group">
            <input type="email" placeholder="Alamat email Anda" class="w-full bg-transparent border-b-2 border-gray-100 pb-4 text-sm font-medium outline-none focus:border-black transition-all">
            <button class="absolute right-0 top-0 p-1 hover:translate-x-1 transition-transform">
              <ArrowRight class="w-5 h-5" />
            </button>
          </div>
        </div>
      </div>

      <div class="max-w-7xl mx-auto flex flex-col md:flex-row justify-between items-center pt-12 border-t border-gray-100 gap-8">
        <p class="text-[10px] font-bold text-gray-400 uppercase tracking-[0.2em]">© 2024 Twinnies Market International Group. All Rights Reserved.</p>
        <div class="flex gap-10">
          <a v-for="legal in ['Privacy', 'Terms', 'Cookies']" :key="legal" href="#" class="text-[10px] font-bold text-gray-400 uppercase tracking-[0.2em] hover:text-black transition-colors">
            {{ legal }}
          </a>
        </div>
      </div>
    </footer>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue';
import {
  Search,
  ShoppingBag,
  Menu,
  X,
  ArrowRight,
  Star,
  Eye
} from 'lucide-vue-next';

// State
const isScrolled = ref(false);
const mobileMenuOpen = ref(false);

const navLinks = ['Collections', 'Men', 'Women', 'Sustainability'];

const products = [
  {
    name: 'Minimalist Wool Coat',
    desc: 'Beige / Merino Wool',
    price: 280,
    image: 'https://images.unsplash.com/photo-1539106609512-7179667bc92f?auto=format&fit=crop&q=80&w=600',
    tag: 'Best Seller'
  },
  {
    name: 'Silk Evening Dress',
    desc: 'Ivory / Pure Silk',
    price: 420,
    image: 'https://images.unsplash.com/photo-1434389677669-e08b4cac3105?auto=format&fit=crop&q=80&w=600',
    tag: 'Limited'
  },
  {
    name: 'Structured Blazer',
    desc: 'Onyx / Tailored Fit',
    price: 350,
    image: 'https://images.unsplash.com/photo-1591047139829-d91aecb6caea?auto=format&fit=crop&q=80&w=600',
    tag: null
  }
];

const footerLinks = [
  {
    title: 'Shop',
    links: ['New Arrivals', 'Best Sellers', "Men's Edit", "Women's Edit"]
  },
  {
    title: 'Help',
    links: ['Shipping Policy', 'Returns & Exchanges', 'Track Order', 'Contact Us']
  }
];

// Logika Scroll
const handleScroll = () => {
  isScrolled.value = window.scrollY > 50;
};

onMounted(() => {
  window.addEventListener('scroll', handleScroll);
});

onUnmounted(() => {
  window.removeEventListener('scroll', handleScroll);
});
</script>

<style scoped>
/* Latar Belakang Gradasi */
.hero-gradient {
  background: linear-gradient(120deg, #fdfbfb 0%, #ebedee 100%);
}

/* Animasi Vue Transition */
.fade-enter-active,
.fade-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}

.fade-enter-from,
.fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}

/* Animasi Muncul Berjenjang */
.stagger-reveal > * {
  animation: reveal 1s cubic-bezier(0.23, 1, 0.32, 1) forwards;
  opacity: 0;
  transform: translateY(30px);
}

.stagger-reveal > *:nth-child(1) { animation-delay: 0.1s; }
.stagger-reveal > *:nth-child(2) { animation-delay: 0.2s; }
.stagger-reveal > *:nth-child(3) { animation-delay: 0.3s; }
.stagger-reveal > *:nth-child(4) { animation-delay: 0.4s; }

@keyframes reveal {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Utility Kustom */
.bg-radial-gradient {
  background: radial-gradient(circle, var(--tw-gradient-from) 0%, var(--tw-gradient-to) 70%);
}

/* Scroll Halus */
html {
  scroll-behavior: smooth;
}
</style>

<style scoped></style>
