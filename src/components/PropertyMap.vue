  <template>
  <div class="relative h-full w-full">
    <div id="map" class="h-full w-full"></div>
    
    <button 
      @click="$emit('toggle-map')"
      class="absolute top-4 right-4 z-[1000] bg-white px-4 py-2 rounded-md shadow-md font-bold text-xs uppercase hover:bg-gray-50 border border-gray-200 transition-colors"
    >
      {{ currentType === 'light' ? 'Satellite View' : 'Street View' }}
    </button>
  </div>
</template>

<script setup>
import { onMounted, watch } from 'vue';
import L from 'leaflet';
import 'leaflet/dist/leaflet.css';

const props = defineProps(['properties', 'currentType']);
const emit = defineEmits(['toggle-map']);

let map;
let tileLayer;
let markersLayer = L.layerGroup(); // Group to manage markers easily

const updateTiles = (type) => {
  if (tileLayer) map.removeLayer(tileLayer);
  
  const url = type === 'satellite' 
    ? 'https://server.arcgisonline.com/ArcGIS/rest/services/World_Imagery/MapServer/tile/{z}/{y}/{x}'
    : 'https://{s}.basemaps.cartocdn.com/rastertiles/voyager/{z}/{x}/{y}{r}.png';

  tileLayer = L.tileLayer(url, {
    attribution: '&copy; OpenStreetMap contributors'
  }).addTo(map);
};

const renderMarkers = () => {
  // Clear existing markers if any
  markersLayer.clearLayers();
  const bounds = L.latLngBounds();

  props.properties.forEach(prop => {
    // Note: Generating random lat/lng around Austin for the 50 properties
    const lat = 30.2672 + (Math.random() - 0.5) * 0.15;
    const lng = -97.7431 + (Math.random() - 0.5) * 0.15;
    const position = [lat, lng];

    const houseIcon = L.divIcon({
      className: 'custom-house-pin',
      html: `
        <div class="relative flex flex-col items-center">
          <div class="bg-[#002C77] p-1.5 rounded shadow-xl border border-white text-white">
            <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 20 20">
              <path d="M10.707 2.293a1 1 0 00-1.414 0l-7 7a1 1 0 001.414 1.414L4 10.414V17a1 1 0 001 1h2a1 1 0 001-1v-2a1 1 0 011-1h2a1 1 0 011 1v2a1 1 0 001 1h2a1 1 0 001-1v-6.586l.293.293a1 1 0 001.414-1.414l-7-7z"/>
            </svg>
          </div>
          <div class="w-0 h-0 border-l-[6px] border-l-transparent border-r-[6px] border-r-transparent border-t-[6px] border-t-[#002C77] -mt-[1px]"></div>
        </div>`,
      iconSize: [32, 32],
      iconAnchor: [16, 32]
    });

    // Create marker with Popup
    const marker = L.marker(position, { icon: houseIcon })
      .bindPopup(`
        <div class="map-popup-content" style="width: 180px; font-family: sans-serif;">
          <img src="${prop.image}" style="width: 100%; height: 100px; object-fit: cover; border-radius: 4px; margin-bottom: 8px;" />
          <div style="font-weight: 900; font-size: 16px; color: #0052cc; margin-bottom: 2px;">$${prop.price.toLocaleString()}</div>
          <div style="font-size: 11px; font-weight: 700; color: #333; margin-bottom: 4px;">${prop.address}</div>
          <div style="font-size: 10px; color: #666; font-weight: 600;">
            ${prop.beds} Beds | ${prop.baths} Baths | ${prop.sqft} sqft
          </div>
        </div>
      `, {
        offset: L.point(0, -20),
        closeButton: false
      });

    markersLayer.addLayer(marker);
    bounds.extend(position);
  });

  markersLayer.addTo(map);
  
  // Auto-zoom to fit all 50 markers
  if (props.properties.length > 0) {
    map.fitBounds(bounds, { padding: [50, 50] });
  }
};

onMounted(() => {
  // Initialize map with United States view
  map = L.map('map', { zoomControl: false }).setView([39.8283, -98.5795], 4);
  
  // Add zoom control to bottom right
  L.control.zoom({ position: 'bottomright' }).addTo(map);

  updateTiles('satellite'); // Default to green satellite view
  renderMarkers();
});

watch(() => props.currentType, (newType) => {
  updateTiles(newType);
});

// Re-render markers if properties list changes
watch(() => props.properties, () => {
  renderMarkers();
}, { deep: true });

</script>

<style>
/* Leaflet standard container */
.leaflet-container {
  height: 100%;
  width: 100%;
  z-index: 1;
}

/* Custom Pin Styling */
.custom-house-pin {
  background: transparent !important;
  border: none !important;
}

/* Custom Popup Styling to match Houzeo */
.leaflet-popup-content-wrapper {
  border-radius: 8px !important;
  padding: 0 !important;
  overflow: hidden;
  box-shadow: 0 4px 15px rgba(0,0,0,0.15) !important;
}

.leaflet-popup-content {
  margin: 0 !important;
  padding: 8px !important;
  width: auto !important;
}

.leaflet-popup-tip-container {
  display: none; /* Cleaner look without the triangle tip on the popup */
}
</style>