<script setup>
import { ref, onMounted, computed } from 'vue'

// CONFIGURARE ADRESĂ DINAMICĂ PENTRU PRODUCȚIE / CLOUD
const API_BASE_URL = import.meta.env.VITE_API_URL || 'http://localhost:3000'

// Stări Autentificare
const token = ref(localStorage.getItem('styleflow_token') || '')
const currentUser = ref(JSON.parse(localStorage.getItem('styleflow_user') || 'null'))

const isRegistering = ref(false)
const authForm = ref({ name: '', email: '', password: '' })

// Navigare
const activeTab = ref('dashboard')

// Date
const wardrobe = ref([])
const plannedOutfits = ref([])
const stats = ref({})

// Vreme
const currentTemp = ref(20)
const weatherRecommendation = ref(null)

// Filtre
const searchFilter = ref('')
const selectedColorFilter = ref('')
const selectedCategoryFilter = ref('all')

// Formular Haină Nouă
const newItem = ref({ name: '', category: 'top', color: 'Albastru', hex: '#1e3a8a', season: 'tot-anul', style: 'casual', price: 0, image: '' })

// Builder & Date
const selectedOutfit = ref({ top: null, bottom: null, shoes: null })
const selectedDate = ref(new Date().toISOString().substring(0, 10))

// Călătorii, Wishlist, Import
const travelDestination = ref('')
const travelDays = ref(3)
const generatedPackingList = ref(null)

const wishlistItems = ref([])
const newWishlistItem = ref({ name: '', price: 0, storeUrl: '', image: '' })

const importUrlInput = ref('')
const importedPreview = ref(null)

// Helper Apeluri API cu Autentificare
const authFetch = async (endpoint, options = {}) => {
  const headers = {
    'Content-Type': 'application/json',
    ...(token.value ? { 'Authorization': `Bearer ${token.value}` } : {}),
    ...options.headers
  }
  const response = await fetch(`${API_BASE_URL}${endpoint}`, { ...options, headers })
  if (response.status === 401 || response.status === 403) {
    logout()
  }
  return response
}

// LOGICĂ AUTENTIFICARE
const handleAuth = async () => {
  const endpoint = isRegistering.value ? '/api/auth/register' : '/api/auth/login'
  const res = await fetch(`${API_BASE_URL}${endpoint}`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(authForm.value)
  })
  const data = await res.json()
  if (res.ok) {
    token.value = data.token
    currentUser.value = data.user
    localStorage.setItem('styleflow_token', data.token)
    localStorage.setItem('styleflow_user', JSON.stringify(data.user))
    fetchData()
  } else {
    alert(data.error)
  }
}

const logout = () => {
  token.value = ''
  currentUser.value = null
  localStorage.removeItem('styleflow_token')
  localStorage.removeItem('styleflow_user')
}

// CONVERSIE POZĂ DIN TELEFON / CALCULATOR ÎN BASE64 (UPLOAD REAL)
const handleFileUpload = (event, targetField) => {
  const file = event.target.files[0]
  if (file) {
    const reader = new FileReader()
    reader.onload = (e) => {
      if (targetField === 'newItem') newItem.value.image = e.target.result
      if (targetField === 'wishlist') newWishlistItem.value.image = e.target.result
    }
    reader.readAsDataURL(file)
  }
}

// CITIRE DATE DE LA BACKEND
const fetchData = async () => {
  if (!token.value) return
  try {
    const resW = await authFetch('/api/wardrobe')
    if (resW.ok) wardrobe.value = await resW.json()

    const resO = await authFetch('/api/outfits')
    if (resO.ok) plannedOutfits.value = await resO.json()

    const resS = await authFetch('/api/stats')
    if (resS.ok) stats.value = await resS.json()

    const resWL = await authFetch('/api/wishlist')
    if (resWL.ok) wishlistItems.value = await resWL.json()
  } catch (err) {
    console.error('Eroare conectare backend:', err)
  }
}

onMounted(fetchData)

// OPERAȚIUNI PRINCIPALE
const generateSmartOutfit = async () => {
  const res = await authFetch(`/api/smart-recommendation?temp=${currentTemp.value}`)
  const data = await res.json()
  if (res.ok) {
    weatherRecommendation.value = data
    selectedOutfit.value = data.outfit
  } else {
    alert(data.message)
  }
}

const filteredWardrobe = computed(() => {
  return wardrobe.value.filter(item => {
    const matchesSearch = item.name.toLowerCase().includes(searchFilter.value.toLowerCase())
    const matchesCategory = selectedCategoryFilter.value === 'all' || item.category === selectedCategoryFilter.value
    const matchesColor = !selectedColorFilter.value || item.hex === selectedColorFilter.value
    return matchesSearch && matchesCategory && matchesColor
  })
})

const addCloth = async () => {
  if (!newItem.value.name) return
  await authFetch('/api/wardrobe', {
    method: 'POST',
    body: JSON.stringify(newItem.value)
  })
  newItem.value = { name: '', category: 'top', color: 'Albastru', hex: '#1e3a8a', season: 'tot-anul', style: 'casual', price: 0, image: '' }
  fetchData()
}

const deleteCloth = async (id) => {
  await authFetch(`/api/wardrobe/${id}`, { method: 'DELETE' })
  fetchData()
}

const toggleLaundry = async (id) => {
  await authFetch(`/api/wardrobe/${id}/laundry`, { method: 'PATCH' })
  fetchData()
}

const saveOutfit = async () => {
  if (!selectedOutfit.value.top || !selectedOutfit.value.bottom || !selectedOutfit.value.shoes) {
    alert('Selectează câte o piesă din fiecare categorie!')
    return
  }
  const payload = { date: selectedDate.value, outfit: { ...selectedOutfit.value } }
  await authFetch('/api/outfits', {
    method: 'POST',
    body: JSON.stringify(payload)
  })
  alert('✨ Ținută salvată cu succes!')
  fetchData()
}

const createPackingList = async () => {
  const res = await authFetch('/api/packing-list', {
    method: 'POST',
    body: JSON.stringify({ destination: travelDestination.value, days: travelDays.value })
  })
  generatedPackingList.value = await res.json()
}

const addToWishlist = async () => {
  const res = await authFetch('/api/wishlist', {
    method: 'POST',
    body: JSON.stringify(newWishlistItem.value)
  })
  const added = await res.json()
  wishlistItems.value.push(added)
  newWishlistItem.value = { name: '', price: 0, storeUrl: '', image: '' }
}

const handleImportUrl = async () => {
  const res = await authFetch('/api/import-url', {
    method: 'POST',
    body: JSON.stringify({ url: importUrlInput.value })
  })
  importedPreview.value = await res.json()
}
</script>

<template>
  <!-- ECRAN AUTENTIFICARE DACĂ NU EȘTI CONECTAT -->
  <div v-if="!token" class="auth-container">
    <div class="auth-card glassmorphism">
      <h2>✨ StyleFlow {{ isRegistering ? 'Înregistrare' : 'Autentificare' }}</h2>
      <form @submit.prevent="handleAuth" class="auth-form">
        <input v-if="isRegistering" v-model="authForm.name" placeholder="Numele tău" required />
        <input type="email" v-model="authForm.email" placeholder="Email" required />
        <input type="password" v-model="authForm.password" placeholder="Parolă" required />
        <button type="submit" class="btn-primary margin-top">
          {{ isRegistering ? 'Create Cont' : 'Intră în Cont' }}
        </button>
      </form>
      <p @click="isRegistering = !isRegistering" class="toggle-auth margin-top">
        {{ isRegistering ? 'Ai deja cont? Autentifică-te!' : 'Nu ai cont? Înregistrează-te!' }}
      </p>
    </div>
  </div>

  <!-- APLICAȚIA PRINCIPALĂ -->
  <div v-else class="app-layout">
    <header class="top-nav">
      <div class="brand">
        <span class="logo-icon">✨</span>
        <span class="logo-text">STYLEFLOW</span>
        <span class="badge-pro">PRO</span>
      </div>
      <div class="top-actions">
        <span>👋 {{ currentUser?.name }}</span>
        <button @click="logout" class="btn-sm">Deconectare</button>
        <div class="weather-widget">
          <span>☀️ {{ currentTemp }}°C</span>
          <input type="range" min="-5" max="35" v-model="currentTemp" @change="generateSmartOutfit" />
        </div>
      </div>
    </header>

    <nav class="navigation-bar">
      <button :class="{ active: activeTab === 'dashboard' }" @click="activeTab = 'dashboard'">🏠 Acasă</button>
      <button :class="{ active: activeTab === 'wardrobe' }" @click="activeTab = 'wardrobe'">👗 Garderobă</button>
      <button :class="{ active: activeTab === 'builder' }" @click="activeTab = 'builder'">🎨 Studio Ținute</button>
      <button :class="{ active: activeTab === 'calendar' }" @click="activeTab = 'calendar'">📅 Planner</button>
      <button :class="{ active: activeTab === 'stats' }" @click="activeTab = 'stats'">📊 Analytics</button>
      <button :class="{ active: activeTab === 'travel' }" @click="activeTab = 'travel'">🧳 Valiză</button>
      <button :class="{ active: activeTab === 'wishlist' }" @click="activeTab = 'wishlist'">🛍️ Wishlist</button>
      <button :class="{ active: activeTab === 'import' }" @click="activeTab = 'import'">🔗 Import URL</button>
    </nav>

    <main class="content-area">
      <!-- DASHBOARD -->
      <section v-if="activeTab === 'dashboard'" class="tab-pane">
        <div class="hero-banner">
          <h1>Recomandarea Zilei</h1>
          <p v-if="weatherRecommendation">{{ weatherRecommendation.weatherContext }}</p>
          <p v-else>Folosește slider-ul de temperatură pentru o recomandare adaptată.</p>
          <button @click="generateSmartOutfit" class="btn-hero">⚡ Generează Ținută Automată (AI Shuffle)</button>
        </div>

        <div v-if="selectedOutfit.top" class="outfit-preview-card glassmorphism">
          <h3>Ținuta Generată</h3>
          <div class="preview-grid">
            <div class="preview-item"><img :src="selectedOutfit.top?.image" /><p>{{ selectedOutfit.top?.name }}</p></div>
            <div class="preview-item"><img :src="selectedOutfit.bottom?.image" /><p>{{ selectedOutfit.bottom?.name }}</p></div>
            <div class="preview-item"><img :src="selectedOutfit.shoes?.image" /><p>{{ selectedOutfit.shoes?.name }}</p></div>
          </div>
          <button @click="saveOutfit" class="btn-primary">Salvează în Planner</button>
        </div>
      </section>

      <!-- GARDEROBĂ CU UPLOAD POZĂ DIN TELEFON -->
      <section v-if="activeTab === 'wardrobe'" class="tab-pane">
        <div class="filters-bar">
          <input v-model="searchFilter" placeholder="🔍 Caută haină..." class="search-input" />
          <select v-model="selectedCategoryFilter">
            <option value="all">Toate Categorii</option>
            <option value="top">Topuri</option>
            <option value="bottom">Pantaloni</option>
            <option value="shoes">Încălțăminte</option>
          </select>
        </div>

        <div class="add-card glassmorphism">
          <h3>Adaugă piesa nouă</h3>
          <form @submit.prevent="addCloth" class="form-grid">
            <input v-model="newItem.name" placeholder="Nume piesa" required />
            <select v-model="newItem.category">
              <option value="top">Top / Bluză</option>
              <option value="bottom">Pantaloni</option>
              <option value="shoes">Încălțăminte</option>
            </select>
            <input type="color" v-model="newItem.hex" />
            <input type="number" v-model="newItem.price" placeholder="Preț (RON)" />
            
            <!-- UPLOAD REAL DE PE DISPOSITIV -->
            <div class="file-upload-box">
              <label>📸 Încarcă poză din Telefon/PC:</label>
              <input type="file" accept="image/*" @change="e => handleFileUpload(e, 'newItem')" />
            </div>

            <button type="submit" class="btn-primary">Adaugă</button>
          </form>
        </div>

        <div class="wardrobe-grid margin-top">
          <div v-for="item in filteredWardrobe" :key="item.id" class="item-card glassmorphism" :class="{ 'in-laundry': item.isLaundry }">
            <div class="badge-status" v-if="item.isLaundry">🧺 La Spălat</div>
            <button @click="deleteCloth(item.id)" class="btn-delete">✕</button>
            <img :src="item.image || 'https://via.placeholder.com/150'" />
            <div class="item-details">
              <h4>{{ item.name }}</h4>
              <p>Cost/Purtare: <strong>{{ item.wearCount > 0 ? (item.price / item.wearCount).toFixed(1) : item.price }} RON</strong></p>
              <button @click="toggleLaundry(item.id)" class="btn-sm">
                {{ item.isLaundry ? 'Marchează Curată' : 'Trimite la Spălat' }}
              </button>
            </div>
          </div>
        </div>
      </section>

      <!-- STUDIO BUILDER -->
      <section v-if="activeTab === 'builder'" class="tab-pane">
        <h2>Canvas Studio</h2>
        <div class="builder-layout">
          <div class="builder-column">
            <h3>Topuri</h3>
            <div v-for="i in wardrobe.filter(x => x.category === 'top' && !x.isLaundry)" :key="i.id" 
                 :class="['selectable-box', { active: selectedOutfit.top?.id === i.id }]" @click="selectedOutfit.top = i">
              <img :src="i.image" /> <span>{{ i.name }}</span>
            </div>
          </div>
          <div class="builder-column">
            <h3>Pantaloni</h3>
            <div v-for="i in wardrobe.filter(x => x.category === 'bottom' && !x.isLaundry)" :key="i.id" 
                 :class="['selectable-box', { active: selectedOutfit.bottom?.id === i.id }]" @click="selectedOutfit.bottom = i">
              <img :src="i.image" /> <span>{{ i.name }}</span>
            </div>
          </div>
          <div class="builder-column">
            <h3>Încălțăminte</h3>
            <div v-for="i in wardrobe.filter(x => x.category === 'shoes' && !x.isLaundry)" :key="i.id" 
                 :class="['selectable-box', { active: selectedOutfit.shoes?.id === i.id }]" @click="selectedOutfit.shoes = i">
              <img :src="i.image" /> <span>{{ i.name }}</span>
            </div>
          </div>
        </div>
        <div class="save-bar margin-top">
          <input type="date" v-model="selectedDate" />
          <button @click="saveOutfit" class="btn-primary">Salvează Ținuta în Calendar</button>
        </div>
      </section>

      <!-- PLANNER -->
      <section v-if="activeTab === 'calendar'" class="tab-pane">
        <h2>📅 Ținute Programate</h2>
        <div class="timeline">
          <div v-for="entry in plannedOutfits" :key="entry.id" class="timeline-card glassmorphism margin-top">
            <div class="date-header">🗓️ {{ entry.date }}</div>
            <div class="outfit-items-row">
              <div class="sub-item">👕 {{ entry.outfit.top?.name }}</div>
              <div class="sub-item">👖 {{ entry.outfit.bottom?.name }}</div>
              <div class="sub-item">👟 {{ entry.outfit.shoes?.name }}</div>
            </div>
          </div>
        </div>
      </section>

      <!-- ANALYTICS -->
      <section v-if="activeTab === 'stats'" class="tab-pane">
        <h2>📊 Statisticile Garderobei</h2>
        <div class="stats-grid margin-top">
          <div class="stat-card glassmorphism">
            <h3>Valoare Totală</h3>
            <p class="stat-number">{{ stats.totalValue }}</p>
          </div>
          <div class="stat-card glassmorphism">
            <h3>Cost Mediu / Purtare</h3>
            <p class="stat-number">{{ stats.avgCostPerWear }}</p>
          </div>
          <div class="stat-card glassmorphism">
            <h3>Haine la Spălat</h3>
            <p class="stat-number">{{ stats.laundryCount }} piese</p>
          </div>
        </div>
      </section>

      <!-- VALIZĂ -->
      <section v-if="activeTab === 'travel'" class="tab-pane">
        <h2>🧳 Valiză de Călătorie</h2>
        <div class="add-card glassmorphism">
          <div class="form-grid">
            <input v-model="travelDestination" placeholder="Destinație" />
            <input type="number" v-model="travelDays" placeholder="Număr Zile" />
            <button @click="createPackingList" class="btn-primary">Generează Lista</button>
          </div>
        </div>
        <div v-if="generatedPackingList" class="wardrobe-grid margin-top">
          <div v-for="item in generatedPackingList.items" :key="item.id" class="item-card glassmorphism">
            <img :src="item.image" />
            <h4>{{ item.name }}</h4>
          </div>
        </div>
      </section>

      <!-- WISHLIST -->
      <section v-if="activeTab === 'wishlist'" class="tab-pane">
        <h2>🛍️ Wishlist</h2>
        <div class="add-card glassmorphism">
          <form @submit.prevent="addToWishlist" class="form-grid">
            <input v-model="newWishlistItem.name" placeholder="Nume produs" required />
            <input type="number" v-model="newWishlistItem.price" placeholder="Preț" />
            <input v-model="newWishlistItem.storeUrl" placeholder="Link Magazin" />
            <button type="submit" class="btn-primary">Adaugă</button>
          </form>
        </div>
        <div class="wardrobe-grid margin-top">
          <div v-for="item in wishlistItems" :key="item.id" class="item-card glassmorphism">
            <img :src="item.image" />
            <h4>{{ item.name }}</h4>
            <p>{{ item.price }} RON</p>
          </div>
        </div>
      </section>

      <!-- IMPORT URL -->
      <section v-if="activeTab === 'import'" class="tab-pane">
        <h2>🔗 Import Rapid Link</h2>
        <div class="add-card glassmorphism">
          <div class="form-grid">
            <input v-model="importUrlInput" placeholder="Lipește link produs Zara/H&M..." />
            <button @click="handleImportUrl" class="btn-primary">Preia Datele</button>
          </div>
        </div>
        <div v-if="importedPreview" class="item-card glassmorphism margin-top" style="max-width: 250px;">
          <img :src="importedPreview.image" />
          <h4>{{ importedPreview.name }}</h4>
        </div>
      </section>
    </main>
  </div>
</template>

<style>
:root {
  --bg-color: #0f172a;
  --card-bg: rgba(30, 41, 59, 0.7);
  --text-main: #f8fafc;
  --accent: #6366f1;
}

body { margin: 0; font-family: 'Segoe UI', system-ui, sans-serif; background-color: var(--bg-color); color: var(--text-main); }
.app-layout { max-width: 1200px; margin: 0 auto; padding: 20px; }

/* STILURI AUTENTIFICARE */
.auth-container { display: flex; justify-content: center; align-items: center; min-height: 100vh; }
.auth-card { width: 100%; max-width: 380px; text-align: center; }
.auth-form { display: flex; flex-direction: column; gap: 12px; }
.auth-form input { background: rgba(255,255,255,0.05); border: 1px solid #334155; color: white; padding: 12px; border-radius: 6px; }
.toggle-auth { color: #94a3b8; cursor: pointer; text-decoration: underline; font-size: 13px; }

.top-nav { display: flex; justify-content: space-between; align-items: center; padding: 15px 0; border-bottom: 1px solid rgba(255,255,255,0.1); }
.top-actions { display: flex; gap: 15px; align-items: center; }
.brand { font-size: 20px; font-weight: 800; letter-spacing: 2px; display: flex; align-items: center; gap: 8px; }
.badge-pro { background: var(--accent); font-size: 10px; padding: 2px 6px; border-radius: 4px; }
.weather-widget { display: flex; align-items: center; gap: 10px; background: rgba(255,255,255,0.05); padding: 8px 15px; border-radius: 20px; }

.navigation-bar { display: flex; gap: 10px; margin: 20px 0; overflow-x: auto; padding-bottom: 5px; }
.navigation-bar button { background: none; border: none; color: #94a3b8; padding: 10px 18px; border-radius: 8px; cursor: pointer; font-weight: 600; white-space: nowrap; }
.navigation-bar button.active { background: var(--accent); color: white; }

.glassmorphism { background: var(--card-bg); backdrop-filter: blur(12px); border: 1px solid rgba(255,255,255,0.08); border-radius: 12px; padding: 20px; }

.hero-banner { background: linear-gradient(135deg, #4f46e5, #9333ea); padding: 30px; border-radius: 16px; margin-bottom: 20px; }
.btn-hero { background: white; color: black; border: none; padding: 12px 20px; border-radius: 8px; font-weight: bold; cursor: pointer; margin-top: 10px; }

.preview-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 15px; margin: 15px 0; }
.preview-item img { width: 100%; height: 120px; object-fit: cover; border-radius: 8px; }

.filters-bar { display: flex; gap: 15px; margin-bottom: 20px; align-items: center; }
.search-input { background: rgba(255,255,255,0.05); border: 1px solid #334155; color: white; padding: 10px; border-radius: 6px; flex: 1; }

.form-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(140px, 1fr)); gap: 10px; }
.form-grid input, .form-grid select { background: rgba(255,255,255,0.05); border: 1px solid #334155; color: white; padding: 8px; border-radius: 6px; }

.file-upload-box { grid-column: 1 / -1; display: flex; flex-direction: column; gap: 5px; background: rgba(255,255,255,0.02); padding: 10px; border-radius: 6px; border: 1px dashed #334155; }
.file-upload-box label { font-size: 12px; color: #94a3b8; }

.wardrobe-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(180px, 1fr)); gap: 15px; }
.item-card { position: relative; overflow: hidden; }
.item-card img { width: 100%; height: 150px; object-fit: cover; border-radius: 8px; }
.item-card.in-laundry { opacity: 0.5; }
.badge-status { position: absolute; top: 10px; right: 10px; background: #ef4444; font-size: 10px; padding: 4px 8px; border-radius: 4px; z-index: 2; }
.btn-delete { position: absolute; top: 10px; left: 10px; background: rgba(0,0,0,0.6); color: white; border: none; border-radius: 50%; width: 22px; height: 22px; cursor: pointer; z-index: 2; }

.builder-layout { display: grid; grid-template-columns: 1fr 1fr 1fr; gap: 15px; }
.selectable-box { display: flex; align-items: center; gap: 10px; padding: 8px; border: 1px solid #334155; border-radius: 8px; cursor: pointer; margin-bottom: 8px; }
.selectable-box img { width: 40px; height: 40px; border-radius: 4px; object-fit: cover; }
.selectable-box.active { border-color: var(--accent); background: rgba(99, 102, 241, 0.2); }

.stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; }
.stat-number { font-size: 28px; font-weight: bold; color: var(--accent); }

.btn-primary { background: var(--accent); color: white; border: none; padding: 10px 15px; border-radius: 6px; cursor: pointer; font-weight: bold; }
.btn-sm { background: #334155; color: white; border: none; padding: 6px 10px; font-size: 11px; border-radius: 4px; cursor: pointer; margin-top: 5px; }
.margin-top { margin-top: 20px; }
</style>