<template>
  <div
    class="bg-white rounded-xl shadow-sm border border-gray-200 overflow-hidden hover:shadow-xl transition-shadow cursor-pointer group"
  >
    <div class="relative h-52 overflow-hidden">
      <div class="relative w-full h-full overflow-hidden">
        <img
          v-for="(image, index) in property.images"
          :key="index"
          :src="image"
          loading="lazy"
          :class="[
            'absolute inset-0 w-full h-full object-cover group-hover:scale-105 transition-all duration-500',
            index === currentImageIndex ? 'opacity-100' : 'opacity-0'
          ]"
        />
        <button @click.stop="prevImage" class="absolute cursor-pointer left-2 top-1/2 -translate-y-1/2 bg-white/100 text-white p-1 rounded-full transition-colors">
          <svg class="w-4 h-4" fill="none" stroke="black" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 19l-7-7 7-7" />
          </svg>
        </button>
        <button @click.stop="nextImage" class=" absolute cursor-pointer right-2 top-1/2 -translate-y-1/2 bg-white/100 text-white p-1 rounded-full transition-colors">
          <svg class="w-4 h-4" fill="none" stroke="black" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7" />
          </svg>
        </button>
      </div>
      <div
        class="absolute top-3 left-3 bg-white backdrop-blur-sm px-4 py-2 rounded-full text-[10px] font-bold shadow-sm"
      >
       <p class="text-[12px] font-medium text-black ">
         {{ property.daysOnMarket }} DAYS ON HOUZEO
       </p>
      </div>
      <button
        class="absolute top-3 right-3 text-white drop-shadow-md hover:scale-110 hover:animate-pulse transition-transform cursor-pointer"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          class="h-6 w-6 hover:fill-red-400 transition-all"
          fill="none"
          viewBox="0 0 24 24"
          stroke="currentColor"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"
          />
        </svg>
      </button>
      <div class="absolute bottom-3 left-1/2 -translate-x-1/2 flex gap-1">
        <div
          v-for="(image, index) in property.images"
          :key="index"
          :class="index === currentImageIndex ? 'bg-white' : 'bg-white/50'"
          class="w-1.5 h-1.5 rounded-full cursor-pointer"
          @click.stop="currentImageIndex = index"
        ></div>
      </div>
    </div>

    <div class="p-[12px]">
  <div class="flex justify-between items-center mb-1">
    <div class="flex items-center gap-2 rounded-full text-[10px] font-bold shadow-sm px-2 py-1 border border-gray-300">
      <span class="w-3 h-3 rounded-full bg-green-500"></span>
      <span class="text-[12px] font-medium text-gray-500  tracking-tight">
        {{ property.type }}
      </span>
    </div>
    <div class="flex items-center text-gray-400 text-[12px] font-medium">
     <svg xmlns="http://www.w3.org/2000/svg" width="16" height="12" viewBox="0 0 16 12" fill="none">
<path d="M8.00035 1.59913C9.33755 1.59432 10.6489 2.00466 11.7835 2.78299C12.9182 3.56131 13.8302 4.67604 14.4147 5.99904C13.8267 7.31915 12.9139 8.43136 11.7799 9.20925C10.646 9.98714 9.33639 10.3995 8 10.3995C6.66361 10.3995 5.35402 9.98714 4.22006 9.20925C3.0861 8.43136 2.17325 7.31915 1.58525 5.99904C2.16982 4.67592 3.08193 3.56112 4.21675 2.78278C5.35157 2.00445 6.66302 1.59418 8.00035 1.59913ZM8.00035 0C6.27331 0.00105391 4.58655 0.573988 3.15964 1.64423C1.73272 2.71447 0.631742 4.23244 0 6.00056C0.631079 7.76901 1.73188 9.28729 3.15889 10.3574C4.5859 11.4276 6.27292 12 8 12C9.72708 12 11.4141 11.4276 12.8411 10.3574C14.2681 9.28729 15.3689 7.76901 16 6.00056C15.3683 4.23256 14.2674 2.71467 12.8406 1.64444C11.4139 0.574212 9.72727 0.00120677 8.00035 0ZM8.00035 4.00012C8.36002 4.00012 8.71162 4.11744 9.01067 4.33725C9.30973 4.55706 9.54282 4.86949 9.68046 5.23502C9.8181 5.60056 9.85412 6.00278 9.78395 6.39082C9.71378 6.77887 9.54058 7.13532 9.28625 7.41508C9.03192 7.69485 8.70789 7.88537 8.35513 7.96256C8.00236 8.03975 7.63671 8.00013 7.30442 7.84872C6.97212 7.69732 6.68811 7.44091 6.48828 7.11194C6.28846 6.78297 6.1818 6.39621 6.1818 6.00056C6.1818 5.47001 6.3734 4.96119 6.71444 4.58603C7.05548 4.21088 7.51804 4.00012 8.00035 4.00012ZM8.00035 2.40098C7.35301 2.40098 6.72022 2.61214 6.18198 3.00775C5.64375 3.40336 5.22424 3.96566 4.97652 4.62353C4.7288 5.28141 4.66398 6.00531 4.79027 6.70371C4.91656 7.40211 5.22828 8.04363 5.68601 8.54714C6.14374 9.05066 6.72693 9.39356 7.36182 9.53248C7.99672 9.6714 8.6548 9.6001 9.25285 9.3276C9.85091 9.05509 10.3621 8.59363 10.7217 8.00156C11.0814 7.40949 11.2733 6.7134 11.2733 6.00132C11.2722 5.04675 10.9271 4.13162 10.3135 3.45656C9.69997 2.78151 8.86812 2.4024 8.00035 2.40098Z" fill="black"/>
</svg> &nbsp;
      {{ property.views }}
    </div>
  </div>

  <div class="flex flex-wrap items-baseline justify-between gap-4 mt-3">
    <h4 class="text-[18px] xl:text-[16px] 2xl:text-[18px] font-semibold text-[#2b6cb0] leading-none tracking-tight">
      ${{ property.price.toLocaleString() }}
    </h4>

    <div class="flex gap-3 text-[14px] font-bold">
      <span>
        <span class="text-[#2b6cb0] text-[14px] min-[1280px]:max-[1368px]:text-[13px] font-semibold">{{ property.beds }}</span>
        <span class="font-medium  text-[14px] min-[1280px]:max-[1368px]:text-[13px]  text-gray-500 ml-2">Beds</span>
      </span>

      <span>
        <span class="text-[#2b6cb0] text-[14px] min-[1280px]:max-[1368px]:text-[13px] font-semibold">{{ property.baths }}</span>
        <span class="font-medium  text-[14px] min-[1280px]:max-[1368px]:text-[13px] text-gray-500 ml-2">Baths</span>
      </span>

      <span>
        <span class="text-[#2b6cb0] text-[14px] font-semibold min-[1280px]:max-[1368px]:text-[13px] ">{{ property.sqft }}</span>
        <span class="font-medium  text-[14px] min-[1280px]:max-[1368px]:text-[13px] text-gray-500 ml-2">sqft.</span>
      </span>
    </div>
  </div>

  <p class="text-[12px] font-regular text-gray-600 mt-[8px] truncate font-medium">
    {{ property.address }}
  </p>

  <p class="text-[12px] font-regular text-gray-400 mt-2 leading-tight uppercase">
    {{ property.mlsSource }}
  </p>
</div>
  </div>
</template>

<script setup>
import { ref } from 'vue';

const props = defineProps(["property"]);
const currentImageIndex = ref(0);

const nextImage = () => {
  if (currentImageIndex.value < props.property.images.length - 1) {
    currentImageIndex.value++;
  } else {
    currentImageIndex.value = 0;
  }
};

const prevImage = () => {
  if (currentImageIndex.value > 0) {
    currentImageIndex.value--;
  } else {
    currentImageIndex.value = props.property.images.length - 1;
  }
};
</script>
