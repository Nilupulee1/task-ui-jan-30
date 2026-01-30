<template>
  <div class="h-full w-full flex flex-col">
    <!-- Loading State -->
    <div v-if="loading" class="text-center p-4">
      Loading pond status...
    </div>

    <!-- Error State -->
    <div v-else-if="error" class="text-center p-4 text-red-500">
      Error loading data: {{ error }}
    </div>

    <!-- Desktop View -->
    <div v-else class="pond-status-container">
      <!-- Desktop Layout -->
      <div class="hidden md:block desktop-view">
        <h2 class="text-2xl font-bold mb-4">Pond Status</h2>
        <div class="grid grid-cols-3 gap-4">
          <div 
            v-for="pond in pondData" 
            :key="pond.id"
            class="pond-card"
          >
            <!-- Display pond information here -->
            <h3>{{ pond.name }}</h3>
            <p>Status: {{ pond.status }}</p>
            <p>Level: {{ pond.level }}</p>
          </div>
        </div>
      </div>

      <!-- Mobile Layout -->
      <div class="block md:hidden mobile-view">
        <h2 class="text-xl font-bold mb-3">Pond Status</h2>
        <div class="flex flex-col gap-3">
          <div 
            v-for="pond in pondData" 
            :key="pond.id"
            class="pond-card-mobile"
          >
            <!-- Display pond information here -->
            <h3>{{ pond.name }}</h3>
            <p>{{ pond.status }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import { ref, onMounted } from "@vue/composition-api";

export default {
  name: "PondStatus",
  
  setup() {
    // State variables
    const pondData = ref(null);
    const loading = ref(false);
    const error = ref(null);

    // Function to fetch pond status from API
    const fetchPondStatus = async () => {
      loading.value = true;
      error.value = null;
      
      try {
        const response = await fetch(
          'https://www.waternet.lk/apps/watawala/api/summary/pond-status'
        );
        
        if (!response.ok) {
          throw new Error('Failed to fetch pond status');
        }
        
        const data = await response.json();
        pondData.value = data;
        
        console.log('Pond data:', data); // See what data you get
        
      } catch (err) {
        error.value = err.message;
        console.error('Error fetching pond status:', err);
      } finally {
        loading.value = false;
      }
    };

    // Fetch data when component is mounted
    onMounted(() => {
      fetchPondStatus();
    });

    // Return data and methods to be used in template
    return {
      pondData,
      loading,
      error,
      fetchPondStatus
    };
  }
};
</script>

<style scoped>
.pond-status-container {
  padding: 1rem;
}

.pond-card {
  background: white;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 1.5rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

.pond-card-mobile {
  background: white;
  border: 1px solid #e5e7eb;
  border-radius: 8px;
  padding: 1rem;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.1);
}

/* Add more styles to match the design images */
</style>