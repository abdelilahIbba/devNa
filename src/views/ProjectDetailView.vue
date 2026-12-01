<template>
  <div class="min-h-screen bg-transparent pt-16 pb-16 page-view relative">
    <div class="page-container">
      <!-- Breadcrumb -->
      <nav class="flex items-center space-x-2 text-sm mb-8">
        <router-link to="/projects" class="text-slate-400 hover:text-blue-400 transition-colors">Projects</router-link>
        <svg class="w-4 h-4 text-slate-600" fill="none" stroke="currentColor" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/>
        </svg>
        <span class="text-white font-medium">{{ project.title }}</span>
      </nav>

      <div class="grid grid-cols-1 lg:grid-cols-3 gap-12">
        <!-- Main Content -->
        <div class="lg:col-span-2 space-y-8">
          <!-- Project Image -->
          <div class="relative rounded-lg overflow-hidden shadow-2xl group border border-[#1a2740]">
            <div class="absolute inset-0 bg-linear-to-t from-slate-900/80 to-transparent z-10"></div>
            <img 
              :src="project.image" 
              :alt="project.title"
              class="w-full h-96 object-cover transform group-hover:scale-105 transition-transform duration-700"
            />
            <div class="absolute top-6 left-6 flex flex-wrap gap-2 z-20">
              <span 
                v-for="tag in project.tags" 
                :key="tag"
                class="vision-glass-inner px-4 py-2 backdrop-blur-sm text-sm font-semibold text-blue-400 rounded-full shadow-lg border border-slate-700"
              >
                {{ tag }}
              </span>
            </div>
          </div>

          <!-- Project Title & Description -->
          <div>
            <h1 class="text-4xl sm:text-5xl font-bold text-white mb-4">{{ project.title }}</h1>
            <p class="text-lg text-slate-400 leading-relaxed">{{ project.fullDescription }}</p>
          </div>

          <!-- Features -->
          <div class="vision-glass-card p-8 shadow-lg">
            <h2 class="text-2xl font-bold text-white mb-6 flex items-center">
              <svg class="w-6 h-6 mr-2 text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4M7.835 4.697a3.42 3.42 0 001.946-.806 3.42 3.42 0 014.438 0 3.42 3.42 0 001.946.806 3.42 3.42 0 013.138 3.138 3.42 3.42 0 00.806 1.946 3.42 3.42 0 010 4.438 3.42 3.42 0 00-.806 1.946 3.42 3.42 0 01-3.138 3.138 3.42 3.42 0 00-1.946.806 3.42 3.42 0 01-4.438 0 3.42 3.42 0 00-1.946-.806 3.42 3.42 0 01-3.138-3.138 3.42 3.42 0 00-.806-1.946 3.42 3.42 0 010-4.438 3.42 3.42 0 00.806-1.946 3.42 3.42 0 013.138-3.138z"/>
              </svg>
              Key Features
            </h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
              <div 
                v-for="feature in project.features" 
                :key="feature"
                class="flex items-start space-x-3"
              >
                <svg class="w-5 h-5 text-[#00c2ff] mt-0.5 shrink-0" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                </svg>
                <span class="text-slate-300">{{ feature }}</span>
              </div>
            </div>
          </div>

          <!-- Technologies -->
          <div class="vision-glass-card p-8 shadow-lg">
            <h2 class="text-2xl font-bold text-white mb-6 flex items-center">
              <svg class="w-6 h-6 mr-2 text-blue-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 20l4-16m4 4l4 4-4 4M6 16l-4-4 4-4"/>
              </svg>
              Technologies Used
            </h2>
            <div class="flex flex-wrap gap-3">
              <span 
                v-for="tech in project.technologies" 
                :key="tech"
                class="vision-glass-inner px-4 py-2 text-[#00c2ff] font-medium rounded-lg border border-white/20 transition-colors"
              >
                {{ tech }}
              </span>
            </div>
          </div>

          <!-- Screenshots / Gallery -->
          <div class="vision-glass-card p-8 shadow-lg">
            <h2 class="text-2xl font-bold text-white mb-6">Screenshots</h2>
            <div class="grid grid-cols-2 gap-4">
              <div 
                v-for="(screenshot, index) in project.screenshots" 
                :key="index"
                class="aspect-video vision-glass-inner rounded-lg overflow-hidden group cursor-pointer border border-white/20 hover:border-[#00c2ff]/50 transition-colors"
              >
                <img 
                  :src="screenshot"
                  :alt="`${project.title} Screenshot ${index + 1}`"
                  class="w-full h-full object-cover group-hover:scale-110 transition-transform duration-500 opacity-90 group-hover:opacity-100"
                />
              </div>
            </div>
          </div>
        </div>

        <!-- Sidebar -->
        <div class="space-y-6">
          <!-- Pricing Card -->
          <div class="vision-glass-card p-8 shadow-2xl sticky top-24">
            <div class="text-center mb-6">
              <div class="text-sm text-slate-500 mb-2">Starting at</div>
              <div class="text-5xl font-bold text-white mb-1">
                ${{ project.price }}
              </div>
              <div class="text-sm text-slate-500">one-time payment</div>
            </div>

            <div class="space-y-4 mb-6">
              <div class="flex items-center space-x-3 text-sm text-slate-300">
                <svg class="w-5 h-5 text-green-500" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                </svg>
                <span>Full source code included</span>
              </div>
              <div class="flex items-center space-x-3 text-sm text-slate-300">
                <svg class="w-5 h-5 text-green-500" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                </svg>
                <span>Lifetime updates</span>
              </div>
              <div class="flex items-center space-x-3 text-sm text-slate-300">
                <svg class="w-5 h-5 text-green-500" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                </svg>
                <span>6 months support</span>
              </div>
              <div class="flex items-center space-x-3 text-sm text-slate-300">
                <svg class="w-5 h-5 text-green-500" fill="currentColor" viewBox="0 0 20 20">
                  <path fill-rule="evenodd" d="M10 18a8 8 0 100-16 8 8 0 000 16zm3.707-9.293a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd"/>
                </svg>
                <span>Documentation</span>
              </div>
            </div>

            <div class="space-y-3">
              <button class="w-full px-6 py-4 bg-[#00c2ff] hover:brightness-105 text-[#010217] rounded-lg font-semibold transition-all duration-300">
                Purchase Now
              </button>
              <a
                v-if="project.id === 1"
                :href="teckMizanneDemoUrl"
                target="_blank"
                rel="noopener"
                class="w-full px-6 py-4 bg-gradient-to-r from-[#0096e0] to-[#00c2ff] text-[#010217] rounded-full font-bold shadow-[0_0_20px_rgba(0,194,255,0.35)] transition-all duration-300 flex items-center justify-center gap-2 hover:brightness-110 hover:scale-[1.02]"
              >
                <span>▶ Voir la Démo Live (TechMizane)</span>
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
              </a>
              <a
                v-else-if="project.id === 3"
                :href="tickDroguerieDemoUrl"
                target="_blank"
                rel="noopener"
                class="w-full px-6 py-4 bg-gradient-to-r from-[#0096e0] to-[#00c2ff] text-[#010217] rounded-full font-bold shadow-[0_0_20px_rgba(0,194,255,0.35)] transition-all duration-300 flex items-center justify-center gap-2 hover:brightness-110 hover:scale-[1.02]"
              >
                <span>▶ Voir la Démo Live (TickDroguerie)</span>
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
              </a>
              <a
                v-else-if="project.id === 4"
                :href="adnMedicalDemoUrl"
                target="_blank"
                rel="noopener"
                class="w-full px-6 py-4 bg-gradient-to-r from-[#0096e0] to-[#00c2ff] text-[#010217] rounded-full font-bold shadow-[0_0_20px_rgba(0,194,255,0.35)] transition-all duration-300 flex items-center justify-center gap-2 hover:brightness-110 hover:scale-[1.02]"
              >
                <span>▶ Voir la Démo Live (ADN Médical)</span>
                <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2.5" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/></svg>
              </a>
              <button v-else class="w-full px-6 py-4 vision-glass-inner hover:bg-white/10 text-blue-400 border border-blue-500/30 rounded-full font-semibold transition-all duration-300">
                Live Demo
              </button>
            </div>

            <div class="mt-6 pt-6 border-t border-slate-700">
              <div class="text-sm text-slate-500 mb-3">Need customization?</div>
              <router-link 
                to="/contact"
                class="flex items-center justify-center space-x-2 text-blue-400 font-medium hover:text-blue-300 transition-colors"
              >
                <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M8 12h.01M12 12h.01M16 12h.01M21 12c0 4.418-4.03 8-9 8a9.863 9.863 0 01-4.255-.949L3 20l1.395-3.72C3.512 15.042 3 13.574 3 12c0-4.418 4.03-8 9-8s9 3.582 9 8z"/>
                </svg>
                <span>Contact Us</span>
              </router-link>
            </div>
          </div>

          <!-- Stats -->
          <div class="vision-glass-inner rounded-lg p-6 shadow-lg">
            <h3 class="font-bold text-white mb-4">Project Stats</h3>
            <div class="space-y-3">
              <div class="flex justify-between items-center">
                <span class="text-sm text-slate-500">Category</span>
                <span class="text-sm font-semibold text-white">{{ project.category }}</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-sm text-slate-500">Downloads</span>
                <span class="text-sm font-semibold text-white">150+</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-sm text-slate-500">Rating</span>
                <span class="text-sm font-semibold text-white">4.9/5.0</span>
              </div>
              <div class="flex justify-between items-center">
                <span class="text-sm text-slate-500">Last Updated</span>
                <span class="text-sm font-semibold text-white">Dec 2025</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
const teckMizanneDemoUrl = 'https://twamof.github.io/teckmizanne-pos-demo/'
const tickDroguerieDemoUrl = 'https://twamof.github.io/TickDroguerie-domo/pos.html'
const adnMedicalDemoUrl = 'https://twamof.github.io/DN-M-dical-D-mo/'

// In a real app, fetch this based on route.params.id
const project = ref({
  id: 1,
  title: 'E-Commerce Dashboard',
  description: 'Complete admin dashboard for managing online stores',
  fullDescription: 'A comprehensive e-commerce admin dashboard that provides everything you need to manage your online store. Features include inventory management, order processing, customer analytics, sales reports, and much more. Built with modern technologies and designed for scalability.',
  image: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=1200&q=80',
  category: 'Business Tools',
  tags: ['Featured', 'Popular', 'Best Seller'],
  price: 499,
  technologies: ['Vue.js 3', 'Laravel 10', 'Tailwind CSS', 'MySQL', 'Redis', 'Chart.js'],
  screenshots: [
    'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=800&q=80',
    'https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=800&q=80',
    'https://images.unsplash.com/photo-1563986768494-4dee2763ff3f?w=800&q=80',
    'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=800&q=80'
  ],
  features: [
    'Advanced inventory management',
    'Real-time order tracking',
    'Customer analytics dashboard',
    'Sales and revenue reports',
    'Multi-currency support',
    'Email notifications',
    'Product import/export',
    'Role-based access control',
    'Mobile responsive design',
    'Dark mode support',
    'RESTful API included',
    'Automated backups'
  ]
})
</script>
