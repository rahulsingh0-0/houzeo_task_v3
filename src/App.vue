<template>
  <div class="flex flex-col h-screen w-full bg-white font-['Poppins'] overflow-hidden">
    <header class="h-16 lg:h-20 shadow-sm flex items-center justify-between px-4 lg:px-6  bg-white z-40 shrink-0">
      <div class="flex items-center gap-4 lg:gap-10">
        <button @click="toggleMobileMenu" class="hamburger_menu lg:hidden text-gray-700">
          <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
          </svg>
        </button>

        <img src="./assets/houzeo.svg" alt="Houzeo" class="h-8 lg:h-10" />

        <nav class="hidden xl:flex gap-6 text-[14px] font-semibold text-gray-700 xl:ml-[5rem] 2xl:ml-[35rem]">
          <a href="#" class="hover:text-[#0B5AA5] flex items-center gap-3 font-normal whitespace-nowrap">Product <svg
              xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" fill="black" />
            </svg></a>
          <a href="#" class="hover:text-[#0B5AA5]  font-normal whitespace-nowrap">How Houzeo Works</a>
          <a href="#" class="hover:text-[#0B5AA5] font-normal whitespace-nowrap">Reviews</a>
          <a href="#" class="hover:text-[#0B5AA5] font-normal whitespace-nowrap flex items-center gap-3">Buy <svg
              xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" fill="black" />
            </svg></a>
          <a href="#" class="hover:text-[#0B5AA5] font-normal whitespace-nowrap flex items-center gap-3">Sell <svg
              xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" fill="black" />
            </svg></a>
          <a href="#" class="hover:text-[#0B5AA5] font-normal whitespace-nowrap">Pricing</a>
          <a href="#" class="hover:text-[#0B5AA5] font-normal whitespace-nowrap flex items-center gap-3">Resources <svg
              xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" fill="black" />
            </svg></a>
          <a href="#" class="hover:text-[#0B5AA5] font-normal whitespace-nowrap">Sign In</a>
        </nav>
      </div>

      <div class="flex items-center gap-3 lg:gap-6">
        <div class="hidden lg:block text-right pr-6 ">
          <p class="text-[14px]font-normal text-gray-800 text-left">(844) 448-0110</p>
          <p class="text-[12px] font-normal font-normal tracking-tight">
            9am to 6pm CST, Mon-Sat
          </p>
        </div>

        <button class="text-gray-700 hover:text-blue-600 lg:hidden">
          <svg class="w-8 h-8" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5"
              d="M17.982 18.725A7.488 7.488 0 0012 15.75a7.488 7.488 0 00-5.982 2.975m11.963 0a9 9 0 10-11.963 0m11.963 0A8.966 8.966 0 0112 21a8.966 8.966 0 01-5.982-2.275M15 9.75a3 3 0 11-6 0 3 3 0 016 0z" />
          </svg>
        </button>

        <button
          class="hidden lg:block gradient-bg text-white px-6 py-2.5 rounded-lg text-[14px] font-regular transition-colors shadow-sm cursor-pointer">
          Start Free Listing
        </button>
      </div>
    </header>

    <!-- Mobile Menu Overlay -->
    <div v-if="showMobileMenu" @click="closeMobileMenu" class="fixed inset-0 bg-black bg-opacity-50 z-50 lg:hidden"></div>
    
    <!-- Mobile Menu Drawer -->
    <div :class="showMobileMenu ? 'translate-x-0' : '-translate-x-full'" class="fixed top-0 left-0 h-full w-80 bg-white shadow-lg transform transition-transform duration-300 ease-in-out z-50 ">
      <div class="p-6">
        <div class="flex items-center justify-between mb-8">
          <img src="./assets/houzeo.svg" alt="Houzeo" class="h-8" />
          <button @click="closeMobileMenu" class="text-gray-500 hover:text-gray-700">
            <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
        </div>
        
        <nav class="flex flex-col gap-6 text-[16px] font-normal text-gray-700">
          <a href="#" class="hover:text-[#0B5AA5] flex items-center justify-between py-2">
            Product 
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" fill="black" />
            </svg>
          </a>
          <a href="#" class="hover:text-[#0B5AA5] py-2">How Houzeo Works</a>
          <a href="#" class="hover:text-[#0B5AA5] py-2">Reviews</a>
          <a href="#" class="hover:text-[#0B5AA5] flex items-center justify-between py-2">
            Buy 
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" fill="black" />
            </svg>
          </a>
          <a href="#" class="hover:text-[#0B5AA5] flex items-center justify-between py-2">
            Sell 
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" fill="black" />
            </svg>
          </a>
          <a href="#" class="hover:text-[#0B5AA5] py-2">Pricing</a>
          <a href="#" class="hover:text-[#0B5AA5] flex items-center justify-between py-2">
            Resources 
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" fill="black" />
            </svg>
          </a>
          <a href="#" class="hover:text-[#0B5AA5] py-2">Sign In</a>
        </nav>
        
        <div class="mt-8 pt-6 border-t border-gray-200">
          <p class="text-[14px] font-normal text-gray-800 mb-1">(844) 448-0110</p>
          <p class="text-[12px] font-normal text-gray-500">
            9am to 6pm CST, Mon-Sat
          </p>
        </div>
      </div>
    </div>




  <div class="bg-white px-4 py-4 flex flex-col gap-4 mobile-filter md:hidden rounded-b-[16px] shadow-lg relative z-10">

    <div class="relative w-full justify-between ">
      <div class="flex items-center justify-between">
            <input type="text" value="Austin, TX"
            class="w-[80vw] pl-4 pr-16 py-2.5 border-2 bg-[#F3F7FA] border-[#2876C1] hover:border-[#1e5a96] transition-colors duration-300 rounded-full text-[14px] focus:outline-none focus:ring-2 focus:ring-blue-100 cursor-pointer">
          <button class="absolute right-26 max-[400px]:right-22 top-6 -translate-y-1/2 text-gray-400 hover:text-gray-600">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
          <button
            class="absolute right-16 max-[400px]:right-13 top-[23px] max-[400px]:top-5.6 -translate-y-1/2 bg-[#2876C1] p-1.5 rounded-full text-white hover:bg-[#2876C1]">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24"
              stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </button>
          <div class="relative">
            <img  src="./assets/mobile_filter.svg" alt="Separator" class="h-8" />
            <div class="absolute -top-2 -right-2 bg-[#2876C1] rounded-full w-5 h-5 flex items-center justify-center text-xs text-white">2</div>

          </div>
      </div>
          
        </div>

  <div class="flex items-center justify-between gap-3 overflow-x-auto pb-2 no-scrollbar">
    
    <div class="flex gap-2">
       <div class="relative">
          <select v-model="selectedSaleOption" 
            class="appearance-none flex items-center justify-between px-4 py-2.5 border border-[#2876C1] hover:border-[#1e5a96] focus:border-[#2876C1] active:border-[#2876C1] transition-colors duration-300 rounded-lg text-[12px] whitespace-nowrap min-w-[98px] cursor-pointer pr-8 focus:outline-none focus:ring-2 focus:ring-[#2876C1]/20"
            :style="{ 
              backgroundColor: selectedSaleOption !== 'For Sale' ? '#F3F7FA' : 'transparent',
              color: selectedSaleOption !== 'For Sale' ? '#2876C1' : '#000',
              fontWeight: selectedSaleOption !== 'For Sale' ? '600' : '400'
            }">
            <option value="For Sale">For Sale</option>
            <option value="Sold">Sold</option>
          </select>
          <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" :fill="selectedSaleOption !== 'For Sale' ? '#0B5AA5' : 'black'" />
            </svg>
          </div>
        </div>

      <div class="relative">
          <select v-model="selectedPriceOption" 
            class="appearance-none flex items-center justify-between px-4 py-2.5 border border-[#2876C1] hover:border-[#1e5a96] focus:border-[#2876C1] active:border-[#2876C1] transition-colors duration-300 rounded-lg text-[12px] whitespace-nowrap min-w-[78px] cursor-pointer pr-8 focus:outline-none focus:ring-2 focus:ring-[#2876C1]/20"
            :style="{ 
              backgroundColor: selectedPriceOption !== 'Price' ? '#F3F7FA' : 'transparent',
              color: selectedPriceOption !== 'Price' ? '#2876C1' : '#000',
              fontWeight: selectedPriceOption !== 'Price' ? '600' : '400'
            }">
            <option value="Price">Price</option>
            <option value="$5000">$5000</option>
            <option value="$10000">$10000</option>
            <option value="$15000">$15000</option>

          </select>
          <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" :fill="selectedPriceOption !== 'Price' ? '#0B5AA5' : 'black'" />
            </svg>
          </div>
        </div>
    </div>

    <button class="bg-[#0B5AA5] text-white px-6 py-3 rounded-full font-medium text-[12px] whitespace-nowrap shadow-md active:scale-95 transition-transform">
      Save Search
    </button>

  </div>
</div>

    <div
      class="p-3 lg:p-0 lg:h-32 xl:h-20 custom-height flex flex-col lg:flex-row lg:items-center px-4 lg:px-6 gap-3 bg-white z-30 shrink-0 shadow-md desktop-filter hidden md:flex">
      <div
        class="flex flex-nowrap items-center gap-4 overflow-x-auto pb-2 xl:pb-0 xl:flex-wrap xl:justify-between no-scrollbar ">

        <div class="relative flex-grow min-w-[200px] max-w-md">
          <input type="text" value="Austin, TX"
            class="w-full pl-4 pr-16 py-2.5 border-2 bg-[#F3F7FA] border-[#2876C1] hover:border-[#1e5a96] transition-colors duration-300 rounded-full text-[14px] focus:outline-none focus:ring-2 focus:ring-blue-100 cursor-pointer">
          <button class="absolute right-12 top-1/2 -translate-y-1/2 text-gray-400 hover:text-gray-600">
            <svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12" />
            </svg>
          </button>
          <button
            class="absolute right-2 top-1/2 -translate-y-1/2 bg-[#2876C1] p-1.5 rounded-full text-white hover:bg-[#2876C1]">
            <svg xmlns="http://www.w3.org/2000/svg" class="h-4 w-4" fill="none" viewBox="0 0 24 24"
              stroke="currentColor">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
            </svg>
          </button>
        </div>

        

        <div class="relative">
          <select 
            v-model="selectedSaleOption" 
            class="appearance-none flex items-center justify-between px-4 py-2.5 border  hover:border-[#1e5a96] focus:border-[#2876C1] active:border-[#2876C1] transition-colors duration-300 rounded-lg text-[14px] whitespace-nowrap min-w-[152px] cursor-pointer pr-8 focus:outline-none focus:ring-2 focus:ring-[#2876C1]/20"
            :style="{ 
              backgroundColor: selectedSaleOption !== 'For Sale' ? '#F3F7FA' : 'transparent',
              color: selectedSaleOption !== 'For Sale' ? '#2876C1' : '#000',
              fontWeight: selectedSaleOption !== 'For Sale' ? '600' : '400'
            }">
            <option value="For Sale">For Sale</option>
            <option value="Sold">Sold</option>
          </select>
          <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" :fill="selectedSaleOption !== 'For Sale' ? '#0B5AA5' : 'black'" />
            </svg>
          </div>
        </div>

     
        <div class="relative">
          <select v-model="selectedPriceOption" 
            class="appearance-none flex items-center justify-between px-4 py-2.5 border hover:border-[#1e5a96] focus:border-[#2876C1] active:border-[#2876C1] transition-colors duration-300 rounded-lg text-[14px] whitespace-nowrap min-w-[152px] cursor-pointer pr-8 focus:outline-none focus:ring-2 focus:ring-[#2876C1]/20"
            :style="{ 
              backgroundColor: selectedPriceOption !== 'Price' ? '#F3F7FA' : 'transparent',
              color: selectedPriceOption !== 'Price' ? '#2876C1' : '#000',
              fontWeight: selectedPriceOption !== 'Price' ? '600' : '400'
            }">
            <option value="Price">Price</option>
            <option value="$5000">$5000</option>
            <option value="$10000">$10000</option>
            <option value="$15000">$15000</option>

          </select>
          <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" :fill="selectedPriceOption !== 'Price' ? '#0B5AA5' : 'black'" />
            </svg>
          </div>
        </div>

        <div class="relative">
          <select v-model="selectedBedsOption" 
            class="appearance-none flex items-center justify-between px-4 py-2.5 border  hover:border-[#2876C1] focus:border-[#2876C1] active:border-[#2876C1] transition-colors duration-300 rounded-lg text-[14px] whitespace-nowrap min-w-[184px] cursor-pointer pr-8 focus:outline-none focus:ring-2 focus:ring-[#2876C1]/20"
            :style="{ 
              backgroundColor: selectedBedsOption !== 'Beds & Baths' ? '#F3F7FA' : 'transparent',
              color: selectedBedsOption !== 'Beds & Baths' ? '#2876C1' : '#000',
              fontWeight: selectedBedsOption !== 'Beds & Baths' ? '600' : '400'
            }">
            <option value="Beds & Baths">Beds & Baths</option>
            <option value="1+ Beds">1+ Beds</option>
            <option value="2+ Beds">2+ Beds</option>
            <option value="3+ Beds">3+ Beds</option>
            <option value="4+ Beds">4+ Beds</option>
          </select>
          <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" :fill="selectedBedsOption !== 'Beds & Baths' ? '#0B5AA5' : 'black'" />
            </svg>
          </div>
        </div>

        <div class="relative">
          <select v-model="selectedPropertyOption" 
            class="appearance-none flex items-center justify-between px-4 py-2.5 border  hover:border-[#2876C1] focus:border-[#2876C1] active:border-[#2876C1] transition-colors duration-300 rounded-lg text-[14px] whitespace-nowrap min-w-[156px] cursor-pointer pr-8 focus:outline-none focus:ring-2 focus:ring-[#2876C1]/20"
            :style="{ 
              backgroundColor: selectedPropertyOption !== 'Property Type' ? '#F3F7FA' : 'transparent',
              color: selectedPropertyOption !== 'Property Type' ? '#2876C1' : '#000',
              fontWeight: selectedPropertyOption !== 'Property Type' ? '600' : '400'
            }">
            <option value="Property Type">Property Type</option>
            <option value="House">House</option>
            <option value="Condo">Condo</option>
            <option value="Townhouse">Townhouse</option>
            <option value="Multi-family">Multi-family</option>
          </select>
          <div class="absolute right-3 top-1/2 -translate-y-1/2 pointer-events-none">
            <svg xmlns="http://www.w3.org/2000/svg" width="11" height="5" viewBox="0 0 11 5" fill="none">
              <path d="M0 0L5.27086 5L10.5417 0H0Z" :fill="selectedPropertyOption !== 'Property Type' ? '#0B5AA5' : 'black'" />
            </svg>
          </div>
        </div>

        <button
          class="flex items-center px-4 py-2.5 border border-gray-300 hover:border-[#2876C1] transition-colors duration-300 min-w-[130px]  md:min-w-[121px] lg:min-w-[121px] rounded-lg text-[14px]  text-gray-700 hover:bg-gray-50 cursor-pointer">
          <img src="./assets/filter.svg" alt="Filter" class="w-4 h-4 mr-2" />&nbsp;&nbsp;
          Filters
        </button>

        <button
          class="flex items-center px-6 py-2.5 border border-gray-300 hover:border-[#2876C1] transition-colors duration-300 rounded-full text-[14px] min-w-[140px] md:min-w-[136px] lg:min-w-[140px] text-gray-700 hover:bg-gray-50 cursor-pointer">
          <img src="./assets/edit.png" alt="Filter" class="w-4 h-4 mr-2" />&nbsp;&nbsp;
          Saved

        </button>

      </div>

    </div>

    <main class="flex flex-1 overflow-hidden relative">
      <section class="hidden lg:block w-[47%] xl:w-[43%] 2xl:w-[47%] relative bg-blue-50">
        <PropertyMap :properties="properties" :currentType="mapType" @toggle-map="toggleMap" />
      </section>

      <section class="w-full lg:w-[53%] xl:w-[57%] 2xl:w-[53%] overflow-y-auto bg-white lg:bg-white">
        <div class="p-4 lg:p-6">
          <h1 class="text-[18px] lg:text-[18px] font-semibold text-gray-900 tracking-tight mb-[6px]">
            Austin, TX real estate & homes for sale
          </h1>

          <div class="flex justify-between items-center mb-6">
            <p class="text-[14px] text-gray-500 font-medium">
              {{ properties.length.toLocaleString() }} Homes
            </p>
            <div class="text-[14px] font-medium text-gray-600">
              Sort by:
              <span class="text-[#2876C1] text-[14px] font-medium cursor-pointer">New Listing ▾</span>
            </div>
          </div>

          <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-1 xl:grid-cols-2 gap-x-6 gap-y-8">
            <PropertyCard v-for="home in properties" :key="home.id" :property="home" />
          </div>
        </div>




      </section>
      <!--
      <button
        class="lg:hidden fixed bottom-6 left-1/2 -translate-x-1/2 bg-[#0047AB] text-white px-8 py-3 rounded-full shadow-2xl font-bold flex items-center gap-2 z-50"
      >
        Map
        <svg
          class="w-5 h-5"
          fill="none"
          stroke="currentColor"
          viewBox="0 0 24 24"
        >
          <path
            stroke-linecap="round"
            stroke-linejoin="round"
            stroke-width="2"
            d="M9 20l-6-6m0 0l6-6m-6 6h18"
          />
        </svg>
      </button>
      -->
    </main>
  </div>
</template>
<script setup>
  import { ref, computed } from "vue";
  import PropertyCard from "./components/PropertyCard.vue";
  import PropertyMap from "./components/PropertyMap.vue";

  const searchQuery = ref("Austin, TX");
  const mapType = ref("light"); // 'light' or 'satellite'
  const showSaleDropdown = ref(false);
  const selectedSaleOption = ref("For Sale");
  const selectedPriceOption = ref("Price");
  const selectedBedsOption = ref("Beds & Baths");
  const selectedPropertyOption = ref("Property Type");
  const selectArrowColor = ref("black");
  const showMobileMenu = ref(false);

  const toggleMobileMenu = () => {
    showMobileMenu.value = !showMobileMenu.value;
  };

  const closeMobileMenu = () => {
    showMobileMenu.value = false;
  };

  const onSelectFocus = () => {
    selectArrowColor.value = "#1e5a96";
  };

  const onSelectBlur = () => {
    selectArrowColor.value = "black";
  };

  const toggleSaleDropdown = () => {
    showSaleDropdown.value = !showSaleDropdown.value;
  };

  const selectSaleOption = (option) => {
    selectedSaleOption.value = option;
    showSaleDropdown.value = false;
  };

  // Helper function to generate 50 properties
  const generateProperties = (count) => {
    const types = [
      "House For Sale",
      "Condo For Sale",
      "Townhouse For Sale",
      "Multi-family For Sale",
    ];
    const images = [
      "https://images.unsplash.com/photo-1600585154340-be6161a56a0c",
      "https://images.unsplash.com/photo-1512917774080-9991f1c4c750",
      "https://images.unsplash.com/photo-1568605114967-8130f3a36994",
      "https://images.unsplash.com/photo-1600596542815-ffad4c1539a9",
      "https://images.unsplash.com/photo-1600047509807-ba8f99d2cdde",
      "https://images.unsplash.com/photo-1600566753376-12c8ab7fb75b",
    ];

    return Array.from({ length: count }, (_, i) => ({
      id: i + 1,
      price: Math.floor(Math.random() * (5000000 - 450000) + 450000),
      beds: Math.floor(Math.random() * 5) + 1,
      baths: Math.floor(Math.random() * 4) + 1,
      sqft: Math.floor(Math.random() * (4500 - 900) + 900),
      address: `${Math.floor(Math.random() * 9000) + 100
        } Meadow Park Ave, Austin, TX 787${Math.floor(Math.random() * 50) + 10}`,
      images: [
        `${images[i % images.length]}?auto=format&fit=crop&w=800&q=80`,
        `${images[(i + 1) % images.length]}?auto=format&fit=crop&w=800&q=80`,
        `${images[(i + 2) % images.length]}?auto=format&fit=crop&w=800&q=80`,
        `${images[(i + 3) % images.length]}?auto=format&fit=crop&w=800&q=80`
      ],
      type: types[i % types.length],
      daysOnMarket: Math.floor(Math.random() * 30) + 1,
      views: (Math.random() * 5).toFixed(1) + "K",
      mlsSource: i % 2 === 0 ? "Austin Board of Realtors" : "Nashville MLS GRID",
    }));
  };

  const properties = ref(generateProperties(100));

  const toggleMap = () => {
    mapType.value = mapType.value === "light" ? "satellite" : "light";
  };
</script>

<style scoped>
@media (min-width: 1024px) and (max-width: 1279px) {
  .custom-height {
    height: 5rem; /* h-20 equivalent */
  }
}
@media (min-width: 1280px) and (max-width: 1403px) {
  .custom-height {
    height: 8rem; /* h-32 equivalent */
  }
}
@media (min-width: 1404px) {
  .custom-height {
    height: 5rem; /* h-20 equivalent */
  }
}
</style>
<style>
  .no-scrollbar::-webkit-scrollbar {
    display: none;
  }

  .no-scrollbar {
    -ms-overflow-style: none;
    scrollbar-width: none;
  }

  .gradient-bg {
    background: linear-gradient(270deg, #0E5293 0%, #2876C1 97.2%);
  }

  .gradient-bg:hover {
    background: linear-gradient(270deg, #0a4275 0%, #1e5a96 97.2%);
  }
</style>