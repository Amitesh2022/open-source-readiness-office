<script setup lang="ts">
import { onMounted } from 'vue'
import { storeToRefs } from 'pinia'
import { RouterLink, RouterView } from 'vue-router'
import { useDeliveryStore } from './store'
const store = useDeliveryStore()
const { approvedShare, offers, urgent } = storeToRefs(store)
onMounted(store.load)
</script>

<template><div class="shell"><aside><div class="brand">Forge<span>open-source readiness</span></div><nav><RouterLink to="/">Assessment board</RouterLink><RouterLink to="/insights">Adoption guide</RouterLink></nav><div class="health"><i /> Java readiness service connected</div></aside><main><header><div><span class="eyebrow">European technology choice</span><h1>Open Source Readiness Office</h1></div><button @click="store.addOffer">Add assessment</button></header><section class="summary"><article><small>Approved adoptions</small><strong>{{ approvedShare }}%</strong><div class="bar"><span :style="{ width: `${approvedShare}%` }" /></div></article><article><small>Products reviewed</small><strong>{{ offers.length }}</strong><p>Shared decision view</p></article><article><small>High priorities</small><strong>{{ urgent }}</strong><p>Needs expert review</p></article></section><RouterView /></main></div></template>
