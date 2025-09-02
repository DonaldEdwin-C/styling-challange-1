<script setup>
import { ref } from 'vue'
const bushSub = ['Maasai Mara', 'Nakuru', 'Naivasha', 'Amboseli', 'Nairobi', 'Samburu', 'Tsavo']
const stays = ['2 Days 1 Night', '3 Days 2 Night', '4 Days 3 Night']

const places = ref([
  {
    name: 'Nairobi',
    image:
      'https://images.unsplash.com/photo-1611348524140-53c9a25263d6?q=80&w=2073&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
  {
    name: 'Amboseli',
    image:
      'https://plus.unsplash.com/premium_photo-1664304370557-233bccc0ac85?q=80&w=2079&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '30+ Activities',
  },
  {
    name: 'Mombasa',
    image:
      'https://images.unsplash.com/photo-1680346087980-1dbc57f7ba56?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
  {
    name: 'Naivasha',
    image:
      'https://images.unsplash.com/photo-1620149080851-174041e26f1c?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
  {
    name: 'Tsavo',
    image:
      'https://images.unsplash.com/photo-1517486430290-35657bdcef51?q=80&w=2076&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3Dbeach.jpg',
    destination: '30+ Activities',
  },
  {
    name: 'Wasini',
    image:
      'https://images.unsplash.com/photo-1721385759500-5857e191f7a0?q=80&w=1974&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
  {
    name: 'Maasai Mara',
    image:
      'https://images.unsplash.com/photo-1559494487-a5bbc635ed2b?q=80&w=2058&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
  {
    name: 'Malindi',
    image:
      'https://images.unsplash.com/photo-1633345778967-3760204a4c57?q=80&w=2145&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '30+ Activities',
  },
  {
    name: 'Watamu',
    image:
      'https://images.unsplash.com/photo-1651860282136-b3c78d3286fc?q=80&w=1974&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
  {
    name: 'Samburu',
    image:
      'https://images.unsplash.com/photo-1702496420408-d24ac3a6724b?q=80&w=996&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
  {
    name: 'Nakuru',
    image:
      'https://images.unsplash.com/photo-1739219432788-2f264c235f60?q=80&w=1974&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
  {
    name: 'Sagana',
    image:
      'https://images.unsplash.com/photo-1574542117844-b787d37df0c7?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D',
    destination: '200+ Destinations',
  },
])
const showFilter = ref(false)

const toggleFilter = () => {
  showFilter.value = !showFilter.value
}
</script>

<template>
  <section
    class="lg:min-h-[55vh] min-h-[25vh] w-full bg-[url('https://images.unsplash.com/photo-1709402606682-400133d92ab2?q=80&w=2070&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D')] bg-cover bg-center bg-no-repeat"
  >
    <!-- header -->
    <div class="p-5">
      <!-- top row: logo + hamburger -->
      <div class="flex justify-between items-center">
        <!-- logo -->
        <a href="">
          <div>
            <img
              src="/src/assets/img/CyTravel-Logo.png"
              alt="Logo 1"
              class="w-40 md:w-50 object-contain"
            />
          </div>
        </a>

        <!-- hamburger (visible on sm/md only) -->
        <button
          class="md:hidden text-white"
          onclick="document.getElementById('menu').classList.toggle('hidden')"
        >
          <svg class="w-7 h-7" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path
              stroke-linecap="round"
              stroke-linejoin="round"
              stroke-width="2"
              d="M4 6h16M4 12h16M4 18h16"
            />
          </svg>
        </button>
      </div>

      <!-- rest of header content -->
      <div id="menu" class="grid grid-cols-1 md:grid-cols-2 gap-4 mt-4 hidden md:grid">
        <div class="ml-0 md:ml-7 text-white text-center md:text-left">
          <!-- nav links -->
          <div>
            <ul class="text-sm mt-3 flex flex-wrap justify-center md:justify-start gap-x-4 gap-y-2">
              <li class="inline-flex relative">
                Destinations
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" />
                </svg>
              </li>
              <li class="inline-flex relative">
                Luxury Safaris
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" />
                </svg>
              </li>
              <li class="inline-flex relative">
                Travel Sessions
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" />
                </svg>
              </li>
              <li class="inline-flex relative">
                Our Story
                <svg
                  class="hover:rotate-180 size-3 ml-2 mt-1"
                  xmlns="http://www.w3.org/2000/svg"
                  width="24"
                  height="24"
                  viewBox="0 0 24 24"
                  fill="none"
                  stroke="currentColor"
                  stroke-width="2"
                  stroke-linecap="round"
                  stroke-linejoin="round"
                >
                  <path d="m6 9 6 6 6-6" />
                </svg>
              </li>
            </ul>
          </div>
        </div>

        <div class="lg:-mt-15 ml-0 md:ml-auto text-white text-center md:text-right">
          <div class="mb-4">
            <ul
              class="flex flex-col md:flex-row items-center justify-center md:justify-end text-xs gap-y-2 gap-x-4"
            >
              <div class="flex gap-x-1 items-center">
                <img class="w-2.5 h-2.5" src="/src/assets/img/call.png" alt="" />
                <li class="inline-flex relative">Talk to our experts</li>
              </div>
              <li class="inline-flex relative">+254 7 213 002 325</li>
              <li class="hidden md:inline-flex relative">|</li>
              <div class="flex gap-x-1 items-center">
                <img class="w-3 h-3" src="/src/assets/img/mail.png" alt="" />
                <li class="inline-flex relative">Contact us</li>
              </div>
            </ul>
          </div>
          <div class="flex flex-col sm:flex-row justify-center md:justify-end gap-3">
            <button
              type="button"
              class="py-2 px-4 sm:py-3 sm:px-5 text-sm font-medium border border-white text-white"
            >
              TALK TO AN EXPERT
            </button>
            <button
              type="button"
              class="py-2 px-4 sm:py-3 sm:px-5 text-sm font-medium border border-transparent bg-white text-black"
            >
              REQUEST A QUOTE
            </button>
          </div>
        </div>
      </div>
    </div>
    <!-- end of header -->

    <!-- Title -->
    <div class="p-5 sm:p-9">
      <div class="mt-5 max-w-xl text-center mx-auto">
        <img src="/src/assets/img/explore-dest.png" alt="Logo 1" class="w-60 sm:w-88 mx-auto" />
        <h1
          class="font-miller text-white leading-none text-4xl sm:text-6xl lg:text-8xl -mt-5 sm:-mt-7"
        >
          Destinations
        </h1>
      </div>
      <!-- End Title -->

      <div class="text-center mx-auto mt-3">
        <p class="text-sm sm:text-base font-thin text-white">
          Enjoy authentic, luxurious travel planned by experts
        </p>
      </div>
    </div>
  </section>

  <!-- body -->
  <div
    class="grid grid-cols-1 md:grid-cols-4 lg:grid-cols-6 gap-10 md:gap-16 lg:gap-20 mt-10 px-4 sm:px-8 md:px-12 lg:px-20"
  >
    <!-- filter -->
    <div class="w-full md:col-span-2 lg:col-span-2">
      <!-- Filter toggle button (only visible on small/medium screens) -->

      <!-- Filter section -->
      <div class="hidden lg:block w-full md:col-span-2 lg:col-span-2 border-2 border-gray-200">
        <div class="p-4 text-neutral-600 text-base mt-3 font-bold">Filter by:</div>
        <hr class="border-t-2 border-gray-200 my-1" />
        <!-- destinations -->
        <div class="p-4">
          <div class="text-lg text-neutral-700 font-bold">Destinations</div>
          <div class="flex mt-3">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Kenya (306)</label>
          </div>
          <div class="flex mt-3">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Tanzania (400)</label>
          </div>
          <div class="flex mt-3">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Kenya & Tanzania (306)</label>
          </div>
        </div>

        <!-- safari options -->
        <div class="p-4">
          <div class="text-lg text-neutral-700 font-bold">Safari Options</div>
          <div class="flex items-center mt-3 w-full">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Bush (36)</label>
            <img class="ms-auto rotate-90 p-3 size-9" src="/src/assets/img/arrow.png" alt="" />
          </div>

          <!-- sub categories -->
          <div class="pl-7" v-for="location in bushSub" :key="location">
            <div class="flex mt-3">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-sm text-neutral-500 ms-2">{{ location }}</label>
            </div>
          </div>

          <div class="flex items-center mt-2 w-full">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Beach(106)</label>
            <img class="ms-auto rotate-270 p-3 size-9" src="/src/assets/img/arrow.png" alt="" />
          </div>
          <div class="flex items-center w-full">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Beach & Bush</label>
            <img class="ms-auto rotate-270 p-3 size-9" src="/src/assets/img/arrow.png" alt="" />
          </div>
        </div>

        <!-- packages options -->
        <div class="p-4">
          <div class="text-lg text-neutral-700 font-bold">Packages Options Options</div>
          <div class="flex items-center mt-3">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Day Trip</label>
            <img
              class="ms-auto rotate-270 p-3 size-9 align-middle"
              src="/src/assets/img/arrow.png"
              alt=""
            />
          </div>

          <div class="flex items-center">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Short Stay</label>
            <img
              class="ms-auto rotate-90 p-3 size-9 align-middle"
              src="/src/assets/img/arrow.png"
              alt=""
            />
          </div>

          <!-- sub categories -->
          <div class="pl-7" v-for="stay in stays" :key="stay">
            <div class="flex mt-3">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-sm text-neutral-500 ms-2">{{ stay }}</label>
            </div>
          </div>

          <div class="flex mt-3">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Medium Stay</label>
            <img
              class="ms-auto rotate-270 p-3 size-9 align-middle"
              src="/src/assets/img/arrow.png"
              alt=""
            />
          </div>

          <div class="flex">
            <input
              type="checkbox"
              class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
            />
            <label class="text-base text-neutral-600 ms-2">Long Stay</label>
            <img
              class="ms-auto rotate-90 p-3 size-9 align-middle"
              src="/src/assets/img/arrow.png"
              alt=""
            />
          </div>

          <!-- sub categories -->
          <div class="pl-7">
            <div class="flex">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-sm text-neutral-500 ms-2">Above 7 Nights</label>
            </div>
          </div>
        </div>

        <hr class="border-t-2 border-gray-200 my-4" />
        <p class="p-4 text-neutral-500 text-sm sm:text-base">
          * To see a detaild itinerary, choose a destination under Bush, Beach or Bush & Beach, then
          select the umber of nights you plan to travel
        </p>
      </div>
    </div>

    <!-- main content -->
    <div class="col-span-1 md:col-span-2 lg:col-span-4">
      <p class="font-miller text-2xl sm:text-3xl md:text-4xl">
        Where luxury meets local<br />expertise & personalised service
      </p>
      <div class="my-6 sm:my-9 font-light text-neutral-600 text-sm sm:text-base">
        <p>
          CyTravel specialises in crafting bespoke luxury safaris in Africa . We've spent moths
          followinf the Great Migration, stayed at the most incredible camps, sipped South Africa's
          finest chenin Blanc and summited Mount Kenya (almost more times than we can count).
        </p>
        <p class="mt-5 sm:mt-7">
          Our experience allows us to design an <span class="font-bold">itinerary</span> thats's
          perfect for you, combing the best places to stay with tours led by the most knowledgeable
          and engaging local guidess
        </p>
      </div>

      <hr class="border-t-2 border-gray-200 my-6 sm:my-10" />

      <!-- filter -->
      <div class="lg:hidden mb-3 w-full md:col-span-2 lg:col-span-2">
        <!-- Filter toggle button (only visible on small/medium screens) -->
        <button
          @click="toggleFilter"
          class="mb-3 lg:hidden flex items-center gap-2 p-2 border rounded-md text-neutral-700"
        >
          <img src="/src/assets/img/filter.png" alt="Filter" class="w-5 h-5" />
          <span>Filters</span>
        </button>

        <!-- Filter section -->
        <div
          class="w-full md:col-span-2 lg:col-span-2 border-2 border-gray-200"
          :class="{ hidden: !showFilter, block: showFilter, 'lg:block': true }"
        >
          <div class="p-4 text-neutral-600 text-base mt-3 font-bold">Filter by:</div>
          <hr class="border-t-2 border-gray-200 my-1" />

          <!-- destinations -->
          <div class="p-4">
            <div class="text-lg text-neutral-700 font-bold">Destinations</div>
            <div class="flex mt-3">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Kenya (306)</label>
            </div>
            <div class="flex mt-3">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Tanzania (400)</label>
            </div>
            <div class="flex mt-3">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Kenya & Tanzania (306)</label>
            </div>
          </div>

          <!-- safari options -->
          <div class="p-4">
            <div class="text-lg text-neutral-700 font-bold">Safari Options</div>
            <div class="flex items-center mt-3 w-full">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Bush (36)</label>
              <img class="ms-auto rotate-90 p-3 size-9" src="/src/assets/img/arrow.png" alt="" />
            </div>

            <!-- sub categories -->
            <div class="pl-7" v-for="location in bushSub" :key="location">
              <div class="flex mt-3">
                <input
                  type="checkbox"
                  class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
                />
                <label class="text-sm text-neutral-500 ms-2">{{ location }}</label>
              </div>
            </div>

            <div class="flex items-center mt-2 w-full">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Beach(106)</label>
              <img class="ms-auto rotate-270 p-3 size-9" src="/src/assets/img/arrow.png" alt="" />
            </div>
            <div class="flex items-center w-full">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Beach & Bush</label>
              <img class="ms-auto rotate-270 p-3 size-9" src="/src/assets/img/arrow.png" alt="" />
            </div>
          </div>

          <!-- packages options -->
          <div class="p-4">
            <div class="text-lg text-neutral-700 font-bold">Packages Options Options</div>
            <div class="flex items-center mt-3">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Day Trip</label>
              <img
                class="ms-auto rotate-270 p-3 size-9 align-middle"
                src="/src/assets/img/arrow.png"
                alt=""
              />
            </div>

            <div class="flex items-center">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Short Stay</label>
              <img
                class="ms-auto rotate-90 p-3 size-9 align-middle"
                src="/src/assets/img/arrow.png"
                alt=""
              />
            </div>

            <!-- sub categories -->
            <div class="pl-7" v-for="stay in stays" :key="stay">
              <div class="flex mt-3">
                <input
                  type="checkbox"
                  class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
                />
                <label class="text-sm text-neutral-500 ms-2">{{ stay }}</label>
              </div>
            </div>

            <div class="flex mt-3">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Medium Stay</label>
              <img
                class="ms-auto rotate-270 p-3 size-9 align-middle"
                src="/src/assets/img/arrow.png"
                alt=""
              />
            </div>

            <div class="flex">
              <input
                type="checkbox"
                class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
              />
              <label class="text-base text-neutral-600 ms-2">Long Stay</label>
              <img
                class="ms-auto rotate-90 p-3 size-9 align-middle"
                src="/src/assets/img/arrow.png"
                alt=""
              />
            </div>

            <!-- sub categories -->
            <div class="pl-7">
              <div class="flex">
                <input
                  type="checkbox"
                  class="appearance-none w-5 h-5 border-1 border-neutral-400 rounded-sm checked:bg-blue-600"
                />
                <label class="text-sm text-neutral-500 ms-2">Above 7 Nights</label>
              </div>
            </div>
          </div>

          <hr class="border-t-2 border-gray-200 my-4" />
          <p class="p-4 text-neutral-500 text-sm sm:text-base">
            * To see a detaild itinerary, choose a destination under Bush, Beach or Bush & Beach,
            then select the umber of nights you plan to travel
          </p>
        </div>
      </div>

      <div class="grid grid-cols-2 sm:grid-cols-3 gap-3">
        <div
          v-for="(place, index) in places"
          :key="index"
          class="relative w-full aspect-square bg-cover bg-center flex flex-col justify-end overflow-hidden"
          :style="{ backgroundImage: `url(${place.image})` }"
        >
          <!-- Gradient Overlay -->
          <div class="bg-black/20">
            <div
              class="absolute bottom-0 left-0 right-0 h-3/7 bg-gradient-to-t from-emerald-950 via-emerald-950 to-transparent"
            ></div>
          </div>

          <!-- Text Content -->
          <div class="relative pt-4 mb-6 text-center">
            <img class="mx-auto w-10 sm:w-14 mb-4" src="/src/assets/img/elipsis.png" alt="" />
            <p class="text-white font-light text-sm sm:text-lg leading-none font-miller">
              {{ place.name }}
            </p>
            <p class="text-white font-extralight text-xs">{{ place.destination }}</p>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- end of body -->
  <section class="">
    <div class="mt-10 sm:mt-20 max-w-xl text-center mx-auto px-4">
      <h1 class="font-miller text-neutral-700 font-extralight text-2xl sm:text-3xl lg:text-4xl">
        Client Reviews
      </h1>
    </div>

    <div class="mt-3 max-w-3xl text-center mx-auto px-4">
      <p class="text-base font-light sm:text-sm text-neutral-700 leading-relaxed">
        We go above and beyond to plan the perfect itinerary and keep you well-cared
        <br class="hidden sm:block" />
        for, which is why we're proud of our 98% client satisfaction rating
      </p>
    </div>
  </section>

  <section>
    <!-- Review carousel -->
    <div class="flex flex-col md:flex-row items-center px-3 my-10 gap-6">
      <!-- Left arrow -->
      <img
        class="p-3 border border-neutral-900 rounded-full size-10 cursor-pointer"
        src="/src/assets/img/arrow.png"
        alt="Previous review"
      />

      <!-- Review content -->
      <div class="grid md:grid-cols-2 gap-6 xl:gap-20 items-center bg-white shadow-sm">
        <div>
          <img
            class="w-full object-cover"
            src="https://images.unsplash.com/photo-1577971132997-c10be9372519?q=80&w=2070&auto=format&fit=crop"
            alt="Review image"
          />
        </div>
        <div class="m-auto p-4 text-center md:text-left">
          <p class="text-sm font-light text-neutral-500">
            JONATHAN ALONZO, 28TH JUNE 2024 ON TRUSTPILOT
          </p>
          <p class="text-xl sm:text-2xl mt-1">Honeymoon to Maasai Mara, Kenya</p>
          <!-- Stars -->
          <div class="flex justify-center md:justify-start gap-x-1 my-4">
            <img class="size-6" src="/src/assets/img/star.png" alt="Star" />
            <img class="size-6" src="/src/assets/img/star.png" alt="Star" />
            <img class="size-6" src="/src/assets/img/star.png" alt="Star" />
            <img class="size-6" src="/src/assets/img/star.png" alt="Star" />
            <img class="size-6" src="/src/assets/img/star.png" alt="Star" />
          </div>
          <p class="text-sm font-light text-neutral-600 leading-relaxed">
            CyTravel delivered a fully customized Kenyan vacation for me and my wife, and it was
            astounding in every aspect. The itinerary was developed in close coordination with our
            specific interests and needs.
          </p>
        </div>
      </div>

      <!-- Right arrow -->
      <img
        class="rotate-180 p-3 border border-neutral-900 rounded-full size-10 cursor-pointer"
        src="/src/assets/img/arrow.png"
        alt="Next review"
      />
    </div>

    <!-- Ellipsis -->
    <div class="mb-10">
      <img class="mx-auto w-12" src="/src/assets/img/ellipsis.png" alt="More reviews" />
    </div>

    <!-- Call-to-action -->
    <div
      class="grid md:grid-cols-2 gap-6 xl:gap-20 items-center p-6 lg:p-10 bg-white min-h-[30vh] rounded-lg shadow-sm"
    >
      <div class="m-auto text-center md:text-left px-4">
        <p class="font-miller text-2xl sm:text-3xl lg:text-4xl leading-snug">
          Looking for something<br class="hidden sm:block" />
          Different?
        </p>
        <p class="font-extralight mt-3 text-sm sm:text-base text-neutral-700 leading-relaxed">
          Whatever you want your luxury tour or safari itinerary to include,<br
            class="hidden sm:block"
          />
          we'll create something bespoke for you... and only you.
        </p>
      </div>
      <div class="m-auto">
        <button
          type="button"
          class="py-3 px-8 sm:py-4 sm:px-12 text-sm sm:text-md font-medium border border-transparent bg-orange-300"
        >
          Customize your Safari
        </button>
      </div>
    </div>
  </section>

  <!-- footer  -->

  <footer class="mt-auto bg-emerald-950 w-full">
    <div class="bg-black/20">
      <div class="mt-auto max-w-[78rem] w-full px-4 sm:p-6 lg:px-8 pt-20 mx-auto">
        <!-- Grid -->
        <div class="grid grid-cols-1 mt-9 md:grid-cols-3 lg:grid-cols-3 gap-6">
          <!-- End Col -->

          <div class="col-span-1">
            <h4 class="font-semibold text-gray-100">Popular Destination</h4>

            <div class="mt-3 grid space-y-2 text-neutral-300 font-thin">
              <p>
                <a class="inline-flex text-sm text-white" href="#">South Africa</a>
              </p>
              <p>
                <a class="inline-flex text-sm text-white" href="#">Maasai Mara</a>
              </p>
              <p>
                <a class="inline-flex text-sm text-white" href="#">Nairobi</a>
              </p>
              <p>
                <a class="inline-flex text-sm text-white" href="#">Nakuru</a>
              </p>
              <p>
                <a class="inline-flex text-sm text-white" href="#">Diani Beach</a>
              </p>
              <p>
                <a class="inline-flex text-sm text-white" href="#">Samburu</a>
              </p>
              <p>
                <a class="inline-flex text-sm text-white" href="#">Mt Kenya</a>
              </p>
              <p>
                <a class="inline-flex text-sm text-white" href="#">Naivasha</a>
              </p>
            </div>
          </div>
          <!-- End Col -->

          <div class="col-span-1">
            <h4 class="font-semibold text-gray-100">Get in Touch</h4>

            <div class="mt-3 grid space-y-3">
              <p class="flex gap-x-2">
                <img class="w-3.5 h-3.5 mt-0.5" src="/src/assets/img/call.png" alt="" />
                <a class="text-sm font-extralight inline-flex gap-x-2 text-white" href="#"
                  >+254(0)-712-101-222</a
                >
              </p>
              <p class="flex gap-x-2">
                <img class="w-3.5 h-3.5 mt-0.5" src="/src/assets/img/mail.png" alt="" />
                <a class="inline-flex font-extralight gap-x-2 text-sm text-white" href="#"
                  >cysuitestravel@cysuites.com</a
                >
              </p>
              <p class="flex gap-x-2">
                <img class="mt-0.5 w-3.5 h-3.5" src="/src/assets/img/location.png" alt="" />
                <a class="inline-flex font-extralight gap-x-2 text-sm text-white" href="#"
                  >Church Road, Westlands,<br />Nairobi Kenya</a
                >
              </p>
              <div class="flex gap-x-0.5 mt-7">
                <img class="w-27" src="/src/assets/img/reviews.png" alt="" />
                <p class="text-white ml-2 text-sm">4.5 / 5</p>
              </div>
              <p class="text-xs text-white font-extralight">Based on 730 reviews</p>

              <div>
                <p>
                  <a class="inline-flex gap-x-2 text-lg text-white mt-4" href="#">Find us on</a>
                </p>
                <a
                  class="size-10 inline-flex text-sm font-semibold rounded-lg border border-transparent text-white"
                  href="#"
                >
                  <svg
                    class="shrink-0 size-4"
                    width="16"
                    height="16"
                    fill="#ffffff"
                    viewBox="0 0 512 512"
                    id="icons"
                    xmlns="http://www.w3.org/2000/svg"
                    stroke="#ffffff"
                  >
                    <g id="SVGRepo_bgCarrier" stroke-width="0"></g>
                    <g
                      id="SVGRepo_tracerCarrier"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    ></g>
                    <g id="SVGRepo_iconCarrier">
                      <path
                        d="M412.19,118.66a109.27,109.27,0,0,1-9.45-5.5,132.87,132.87,0,0,1-24.27-20.62c-18.1-20.71-24.86-41.72-27.35-56.43h.1C349.14,23.9,350,16,350.13,16H267.69V334.78c0,4.28,0,8.51-.18,12.69,0,.52-.05,1-.08,1.56,0,.23,0,.47-.05.71,0,.06,0,.12,0,.18a70,70,0,0,1-35.22,55.56,68.8,68.8,0,0,1-34.11,9c-38.41,0-69.54-31.32-69.54-70s31.13-70,69.54-70a68.9,68.9,0,0,1,21.41,3.39l.1-83.94a153.14,153.14,0,0,0-118,34.52,161.79,161.79,0,0,0-35.3,43.53c-3.48,6-16.61,30.11-18.2,69.24-1,22.21,5.67,45.22,8.85,54.73v.2c2,5.6,9.75,24.71,22.38,40.82A167.53,167.53,0,0,0,115,470.66v-.2l.2.2C155.11,497.78,199.36,496,199.36,496c7.66-.31,33.32,0,62.46-13.81,32.32-15.31,50.72-38.12,50.72-38.12a158.46,158.46,0,0,0,27.64-45.93c7.46-19.61,9.95-43.13,9.95-52.53V176.49c1,.6,14.32,9.41,14.32,9.41s19.19,12.3,49.13,20.31c21.48,5.7,50.42,6.9,50.42,6.9V131.27C453.86,132.37,433.27,129.17,412.19,118.66Z"
                      ></path>
                    </g>
                  </svg>
                </a>
                <a
                  class="size-10 inline-flex gap-x-2 text-sm font-semibold rounded-lg border border-transparent text-white hover:bg-white/10 focus:outline-hidden focus:bg-white/10 disabled:opacity-50 disabled:pointer-events-none"
                  href="#"
                >
                  <svg
                    class="shrink-0 size-4"
                    width="16"
                    height="16"
                    viewBox="0 0 24 24"
                    fill="none"
                    xmlns="http://www.w3.org/2000/svg"
                  >
                    <g id="SVGRepo_bgCarrier" stroke-width="0"></g>
                    <g
                      id="SVGRepo_tracerCarrier"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    ></g>
                    <g id="SVGRepo_iconCarrier">
                      <path
                        fill-rule="evenodd"
                        clip-rule="evenodd"
                        d="M12 18C15.3137 18 18 15.3137 18 12C18 8.68629 15.3137 6 12 6C8.68629 6 6 8.68629 6 12C6 15.3137 8.68629 18 12 18ZM12 16C14.2091 16 16 14.2091 16 12C16 9.79086 14.2091 8 12 8C9.79086 8 8 9.79086 8 12C8 14.2091 9.79086 16 12 16Z"
                        fill="#fcfcfc"
                      ></path>
                      <path
                        d="M18 5C17.4477 5 17 5.44772 17 6C17 6.55228 17.4477 7 18 7C18.5523 7 19 6.55228 19 6C19 5.44772 18.5523 5 18 5Z"
                        fill="#fcfcfc"
                      ></path>
                      <path
                        fill-rule="evenodd"
                        clip-rule="evenodd"
                        d="M1.65396 4.27606C1 5.55953 1 7.23969 1 10.6V13.4C1 16.7603 1 18.4405 1.65396 19.7239C2.2292 20.8529 3.14708 21.7708 4.27606 22.346C5.55953 23 7.23969 23 10.6 23H13.4C16.7603 23 18.4405 23 19.7239 22.346C20.8529 21.7708 21.7708 20.8529 22.346 19.7239C23 18.4405 23 16.7603 23 13.4V10.6C23 7.23969 23 5.55953 22.346 4.27606C21.7708 3.14708 20.8529 2.2292 19.7239 1.65396C18.4405 1 16.7603 1 13.4 1H10.6C7.23969 1 5.55953 1 4.27606 1.65396C3.14708 2.2292 2.2292 3.14708 1.65396 4.27606ZM13.4 3H10.6C8.88684 3 7.72225 3.00156 6.82208 3.0751C5.94524 3.14674 5.49684 3.27659 5.18404 3.43597C4.43139 3.81947 3.81947 4.43139 3.43597 5.18404C3.27659 5.49684 3.14674 5.94524 3.0751 6.82208C3.00156 7.72225 3 8.88684 3 10.6V13.4C3 15.1132 3.00156 16.2777 3.0751 17.1779C3.14674 18.0548 3.27659 18.5032 3.43597 18.816C3.81947 19.5686 4.43139 20.1805 5.18404 20.564C5.49684 20.7234 5.94524 20.8533 6.82208 20.9249C7.72225 20.9984 8.88684 21 10.6 21H13.4C15.1132 21 16.2777 20.9984 17.1779 20.9249C18.0548 20.8533 18.5032 20.7234 18.816 20.564C19.5686 20.1805 20.1805 19.5686 20.564 18.816C20.7234 18.5032 20.8533 18.0548 20.9249 17.1779C20.9984 16.2777 21 15.1132 21 13.4V10.6C21 8.88684 20.9984 7.72225 20.9249 6.82208C20.8533 5.94524 20.7234 5.49684 20.564 5.18404C20.1805 4.43139 19.5686 3.81947 18.816 3.43597C18.5032 3.27659 18.0548 3.14674 17.1779 3.0751C16.2777 3.00156 15.1132 3 13.4 3Z"
                        fill="#fcfcfc"
                      ></path>
                    </g>
                  </svg>
                </a>
                <a
                  class="size-10 inline-flex gap-x-2 text-sm font-semibold rounded-lg border border-transparent text-white"
                  href="#"
                >
                  <svg
                    class="shrink-0 size-6"
                    width="16"
                    height="16"
                    viewBox="0 0 24 24"
                    fill="none"
                    xmlns="http://www.w3.org/2000/svg"
                  >
                    <g id="SVGRepo_bgCarrier" stroke-width="0"></g>
                    <g
                      id="SVGRepo_tracerCarrier"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    ></g>
                    <g id="SVGRepo_iconCarrier">
                      <path
                        d="M20 12.05C19.9813 10.5255 19.5273 9.03809 18.6915 7.76295C17.8557 6.48781 16.673 5.47804 15.2826 4.85257C13.8921 4.2271 12.3519 4.01198 10.8433 4.23253C9.33473 4.45309 7.92057 5.10013 6.7674 6.09748C5.61422 7.09482 4.77005 8.40092 4.3343 9.86195C3.89856 11.323 3.88938 12.8781 4.30786 14.3442C4.72634 15.8103 5.55504 17.1262 6.69637 18.1371C7.83769 19.148 9.24412 19.8117 10.75 20.05V14.38H8.75001V12.05H10.75V10.28C10.7037 9.86846 10.7483 9.45175 10.8807 9.05931C11.0131 8.66687 11.23 8.30827 11.5161 8.00882C11.8022 7.70936 12.1505 7.47635 12.5365 7.32624C12.9225 7.17612 13.3368 7.11255 13.75 7.14003C14.3498 7.14824 14.9482 7.20173 15.54 7.30003V9.30003H14.54C14.3676 9.27828 14.1924 9.29556 14.0276 9.35059C13.8627 9.40562 13.7123 9.49699 13.5875 9.61795C13.4627 9.73891 13.3667 9.88637 13.3066 10.0494C13.2464 10.2125 13.2237 10.387 13.24 10.56V12.07H15.46L15.1 14.4H13.25V20C15.1399 19.7011 16.8601 18.7347 18.0985 17.2761C19.3369 15.8175 20.0115 13.9634 20 12.05Z"
                        fill="#ffffff"
                      ></path>
                    </g>
                  </svg>
                </a>
                <a
                  class="size-10 inline-flex gap-x-2 text-sm font-semibold rounded-lg border border-transparent text-white hover:bg-white/10 focus:outline-hidden focus:bg-white/10 disabled:opacity-50 disabled:pointer-events-none"
                  href="#"
                >
                  <img class="w-4 h-4 mt-0.5" src="/src/assets/img/twitter.png" alt="" />
                </a>
                <a
                  class="size-10 inline-flex gap-x-2 text-sm font-semibold rounded-lg border border-transparent text-white hover:bg-white/10 focus:outline-hidden focus:bg-white/10 disabled:opacity-50 disabled:pointer-events-none"
                  href="#"
                >
                  <svg
                    class="shrink-0 size-4"
                    width="16"
                    height="16"
                    viewBox="0 -3 20 20"
                    version="1.1"
                    xmlns="http://www.w3.org/2000/svg"
                    xmlns:xlink="http://www.w3.org/1999/xlink"
                    fill="#000000"
                  >
                    <g id="SVGRepo_bgCarrier" stroke-width="0"></g>
                    <g
                      id="SVGRepo_tracerCarrier"
                      stroke-linecap="round"
                      stroke-linejoin="round"
                    ></g>
                    <g id="SVGRepo_iconCarrier">
                      <title>youtube [#168]</title>
                      <desc>Created with Sketch.</desc>
                      <defs></defs>
                      <g id="Page-1" stroke="none" stroke-width="1" fill="none" fill-rule="evenodd">
                        <g
                          id="Dribbble-Light-Preview"
                          transform="translate(-300.000000, -7442.000000)"
                          fill="#ffffff"
                        >
                          <g id="icons" transform="translate(56.000000, 160.000000)">
                            <path
                              d="M251.988432,7291.58588 L251.988432,7285.97425 C253.980638,7286.91168 255.523602,7287.8172 257.348463,7288.79353 C255.843351,7289.62824 253.980638,7290.56468 251.988432,7291.58588 M263.090998,7283.18289 C262.747343,7282.73013 262.161634,7282.37809 261.538073,7282.26141 C259.705243,7281.91336 248.270974,7281.91237 246.439141,7282.26141 C245.939097,7282.35515 245.493839,7282.58153 245.111335,7282.93357 C243.49964,7284.42947 244.004664,7292.45151 244.393145,7293.75096 C244.556505,7294.31342 244.767679,7294.71931 245.033639,7294.98558 C245.376298,7295.33761 245.845463,7295.57995 246.384355,7295.68865 C247.893451,7296.0008 255.668037,7296.17532 261.506198,7295.73552 C262.044094,7295.64178 262.520231,7295.39147 262.895762,7295.02447 C264.385932,7293.53455 264.28433,7285.06174 263.090998,7283.18289"
                              id="youtube-[#168]"
                            ></path>
                          </g>
                        </g>
                      </g>
                    </g>
                  </svg>
                </a>
              </div>
            </div>
          </div>
          <!-- End Col -->

          <div class="">
            <h4 class="font-semibold text-gray-100">
              Recieve Travel Inspiration <br />in your inbox
            </h4>

            <form>
              <div class="mt-4 block flex-row items-center gap-2 sm:flex-row sm:gap-3 py-2">
                <div class="bg-white w-full">
                  <input
                    type="text"
                    id="hero-input"
                    name="hero-input"
                    class="py-2.5 sm:py-3 px-4 block w-full border-transparent rounded-lg sm:text-sm focus:border-blue-500 focus:ring-blue-500 disabled:opacity-50 disabled:pointer-events-none"
                    placeholder="Your names"
                  />
                </div>
                <div class="bg-white mt-3 w-full">
                  <input
                    type="text"
                    class="py-2.5 sm:py-3 px-4 block w-full border-transparent rounded-lg sm:text-sm focus:border-blue-500 focus:ring-blue-500 disabled:opacity-50 disabled:pointer-events-none"
                    placeholder="Your email address"
                  />
                </div>
              </div>
              <p class="mt-3 text-sm text-white">
                <input
                  type="checkbox"
                  class="appearance-none mr-3 w-4 h-4 border-1 border-neutral-400 checked:bg-blue-600"
                />
                I am happy to recieve emails from Cytravel<br />including travel guides, tips and
                information.*
              </p>
              <button
                type="button"
                class="py-3 w-full mt-4 items-center gap-x-2 text-md font-medium border border-transparent bg-orange-300 text-black"
              >
                Sign up
              </button>
            </form>
          </div>
          <!-- End Col -->
        </div>
        <!-- End Grid -->
      </div>
      <div
        class="px-10 py-7 sm:mt-12 grid gap-y-2 bg-black/10 sm:gap-y-0 sm:flex sm:justify-between sm:items-center"
      >
        <div class="max-w-[70rem] mx-auto flex justify-between items-center w-full">
          <!-- Left side -->
          <div class="text-neutral-400 flex font-thin text-xs gap-x-10">
            <p class="">OUR STORY</p>
            <p class="">FAQS</p>
            <p>TERMS OF SERVICE</p>
            <p class="">PRIVACY POLICY</p>
          </div>

          <!-- Right side -->
          <div>
            <p class="text-xs text-white">© 2024 CyTravel. All rights reserved</p>
          </div>
        </div>
      </div>
    </div>
  </footer>
</template>
