
<script setup>
import { computed, onMounted } from 'vue'
import { useRoute } from 'vue-router'
import { useItemStore } from '../stores/itemStore'

const route = useRoute()
const itemStore = useItemStore()

const id = computed(() => route.params.id)

onMounted(() => {
  if (itemStore.items.length === 0) {
    itemStore.loadItems()
  }
})


const item = computed(() => itemStore.findById(id.value))


const flowerType = computed(() => {
  if (item.value?.type === 'cut') return 'Vágott virág'
  if (item.value?.type === 'potted') return 'Cserepes növény'
  return 'Ismeretlen típus'
})


const formattedPrice = computed(() => {
  return item.value
    ? item.value.price.toLocaleString('hu-HU') + ' Ft'
    : ''
})


const stockText = computed(() => {
  if (!item.value) return ''

  const stock = item.value.stock

  if (stock === 0) return 'Elfogyott'
  if (stock <= 5) return `Már csak ${stock} db`

  return `Készleten: ${stock} db`
})


const stockClass = computed(() => {
  if (!item.value) return ''

  if (item.value.stock === 0) return 'bg-danger'
  if (item.value.stock <= 5) return 'bg-warning text-dark'

  return 'bg-success'
})


const colors = computed(() => item.value?.colors ?? [])


const isOutOfStock = computed(() => item.value?.stock === 0)


function addToCart() {
  if (isOutOfStock.value) return

  alert(`${item.value.name} hozzáadva a kosárhoz!`)
}
</script>

<template>
  <!-- Betöltés -->
  <div v-if="itemStore.loading" class="text-center p-5">
    <div class="spinner-border text-primary" role="status"></div>
    <p class="mt-2">Virág adatainak betöltése...</p>
  </div>


  <div v-else-if="itemStore.error" class="alert alert-danger mt-4">
    {{ itemStore.error }}
  </div>

  
  <section v-else-if="item" class="card card-body mt-4 shadow border-0">
    <div class="row g-4 p-2">

      
      <div class="col-md-4 text-center">
        <img
          :src="item.photo"
          :alt="item.name"
          class="img-fluid rounded shadow-sm w-100"
          style="max-height: 380px; object-fit: contain;"
        />
      </div>

      
      <div class="col-md-8 d-flex flex-column justify-content-between">
        <div>

          <h1 class="display-6 fw-normal mb-1">
            {{ item.name }}
          </h1>

          <p class="fs-5 text-muted mb-3">
            {{ flowerType }}
          </p>

          
          <h3 class="text-primary mb-3">
            {{ formattedPrice }}
          </h3>

          
          <div class="mb-4">
            <span class="badge fs-6" :class="stockClass">
              {{ stockText }}
            </span>
          </div>

          
          <h5 class="mb-2">Színek</h5>

          <div v-if="colors.length" class="d-flex gap-2 flex-wrap mb-4">
            <span
              v-for="color in colors"
              :key="color"
              class="badge bg-info text-dark fs-6"
            >
              {{ color }}
            </span>
          </div>

          <p v-else class="text-muted mb-4">
            Nincs megadva
          </p>

          <!-- Illatos -->
          <div class="form-check mb-4">
            <input
              id="fragrant"
              class="form-check-input"
              type="checkbox"
              :checked="item.fragrant"
              disabled
            />
            <label class="form-check-label" for="fragrant">
              Illatos
            </label>
          </div>

          
          <h5 class="mb-2">Leírás</h5>

          <p class="text-secondary mb-4">
            {{ item.description || 'Nincs leírás' }}
          </p>

        </div>

        
        <div class="d-flex gap-2 flex-wrap pt-3 border-top">

          <button
            class="btn btn-primary px-4"
            :disabled="isOutOfStock"
            @click="addToCart"
          >
            Kosárba
          </button>

          <RouterLink to="/flowers" class="btn btn-secondary px-4">
            Vissza a virágokhoz
          </RouterLink>

        </div>
      </div>
    </div>
  </section>

 
  <div v-else class="alert alert-warning mt-4 text-center">
    A keresett virág nem található (ID: {{ id }}).
  </div>
</template>
