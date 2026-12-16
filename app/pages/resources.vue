<template>
  <div>
    <!-- Hero -->
    <section class="relative overflow-hidden gradient-hero text-white py-20 md:py-28 px-6">
      <div
        class="pointer-events-none absolute inset-0 opacity-[0.06]"
        style="background-image: radial-gradient(circle at 1px 1px, white 1px, transparent 0); background-size: 28px 28px;"
      />
      <div class="pointer-events-none absolute -top-24 -right-24 w-[28rem] h-[28rem] bg-brand-400/20 rounded-full blur-3xl" />
      <div class="pointer-events-none absolute -bottom-32 -left-16 w-[24rem] h-[24rem] bg-blue-400/20 rounded-full blur-3xl" />

      <div class="relative max-w-6xl mx-auto grid lg:grid-cols-[1.1fr_0.9fr] gap-16 items-center">
        <!-- Text column -->
        <div class="text-center lg:text-left">
          <p class="badge bg-white/10 text-blue-100 border border-white/10 px-3 py-1 mb-6 gap-1.5">
            <Icon name="heroicons:sparkles" class="w-3.5 h-3.5" />
            প্রযুক্তি পাতা
          </p>

          <h1 class="text-4xl md:text-5xl font-bold mb-5 leading-tight">
            রিসোর্স খুঁজুন
          </h1>

          <p class="text-lg text-blue-100 mb-8 max-w-xl mx-auto lg:mx-0 leading-relaxed">
            ব্লগ, টিউটোরিয়াল, ইউটিউব চ্যানেল ও কমিউনিটি রিসোর্স বাংলা ও ইংরেজি দুই ভাষাতেই।
          </p>

          <div class="flex flex-wrap justify-center lg:justify-start gap-3">
            <NuxtLink to="/resources" class="btn-secondary px-6 py-3 text-base">
              রিসোর্স দেখুন
              <Icon name="heroicons:arrow-right" class="w-4 h-4" />
            </NuxtLink>
            <button
              type="button"
              class="btn-ghost px-6 py-3 text-base text-white border border-white/20 hover:bg-white/10 hover:text-white"
              @click="checkAuthThenUpload"
            >
              রিসোর্স শেয়ার করুন
            </button>
          </div>
        </div>

        <!-- Card stack: latest real resources (falls back to samples until loaded) -->
        <div class="relative hidden lg:block h-[22rem]" aria-hidden="true">
          <div class="absolute inset-0 flex items-center justify-center">
            <div class="relative w-72">
              <div
                v-for="(card, i) in heroCards"
                :key="card.title"
                class="absolute inset-x-0 bg-white text-slate-900 rounded-2xl p-5 border border-slate-200 shadow-lg"
                :style="{ top: `${i * 34}px`, transform: `rotate(${card.tilt}deg)`, zIndex: heroCards.length - i }"
              >
                <div class="flex items-center justify-between mb-3">
                  <span
                    class="badge"
                    :class="card.lang === 'BN' ? 'bg-emerald-100 text-emerald-700' : 'bg-blue-100 text-blue-700'"
                  >
                    {{ card.lang }}
                  </span>
                  <Icon name="heroicons:document-text" class="w-4 h-4 text-slate-400" />
                </div>
                <p class="font-semibold text-sm mb-1 leading-snug line-clamp-2">{{ card.title }}</p>
                <p class="text-xs text-slate-500">{{ card.type }}</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Latest resources -->
    <section class="container mx-auto px-4 md:px-6 py-12">
      <div class="flex items-end justify-between gap-4 mb-6">
        <div>
          <h2 class="text-2xl font-bold text-slate-800">সর্বশেষ রিসোর্স</h2>
          <p class="text-slate-500 mt-1 text-sm">কমিউনিটির সদ্য শেয়ার করা রিসোর্স</p>
        </div>
        <NuxtLink to="/resources" class="btn-ghost shrink-0">
          সব দেখুন
          <Icon name="heroicons:arrow-right" class="w-4 h-4" />
        </NuxtLink>
      </div>

      <div v-if="pending" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
        <ResourceSkeleton v-for="i in LIMIT" :key="i" />
      </div>

      <div v-else-if="resources.length" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
        <ResourceCard v-for="r in resources" :key="r.id" :resource="r" />
      </div>

      <div v-else class="card p-10 text-center">
        <p class="font-semibold mb-1">এখনো কোনো রিসোর্স নেই</p>
        <p class="text-sm text-slate-500 mb-5">প্রথম রিসোর্সটি আপনিই শেয়ার করুন।</p>
        <button type="button" class="btn-primary" @click="checkAuthThenUpload">রিসোর্স শেয়ার করুন</button>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
import type { Resource } from '~/types'

useSeoMeta({
  title: 'হোম',
  description: 'বাংলাদেশের সেরা টেক রিসোর্স, টিউটোরিয়াল ও কমিউনিটি প্ল্যাটফর্ম — প্রযুক্তি পাতা।',
})

const supabase = useSupabaseClient()
const authModalOpen = useState('authModalOpen', () => false)
const uploadModalOpen = useState('uploadModalOpen', () => false)

async function checkAuthThenUpload() {
  const { data: { session } } = await supabase.auth.getSession()
  if (!session) { authModalOpen.value = true; return }
  uploadModalOpen.value = true
}

// Latest resources — same select as the /resources page so ResourceCard gets the same shape
const LIMIT = 8
const resources = ref<Resource[]>([])
const pending = ref(true)

async function loadLatest() {
  try {
    const { data } = await supabase
      .from('resources')
      .select('*, profiles:user_id(id, username, full_name, avatar_url), saves_count:saves(count)')
      .order('created_at', { ascending: false })
      .range(0, LIMIT - 1)
    resources.value = (data ?? []) as Resource[]
  } finally {
    pending.value = false
  }
}

onMounted(loadLatest)

// Hero stack: first 3 real resources, otherwise the sample cards
const sampleCards = [
  { title: 'Frontend Masters – Advanced React', type: 'ইউটিউব চ্যানেল', lang: 'EN', tilt: -6 },
  { title: 'জাভাস্ক্রিপ্ট শেখার সহজ গাইড', type: 'ব্লগ পোস্ট', lang: 'BN', tilt: 3 },
  { title: 'System Design Interview Prep', type: 'কোর্স', lang: 'EN', tilt: -2 },
]
const tilts = [-6, 3, -2]

const heroCards = computed(() => {
  if (!resources.value.length) return sampleCards
  return resources.value.slice(0, 3).map((r, i) => ({
    title: r.title,
    type: String(r.type),
    // no language column assumed: Bangla script in the title => BN
    lang: /[\u0980-\u09FF]/.test(r.title) ? 'BN' : 'EN',
    tilt: tilts[i],
  }))
})
</script>