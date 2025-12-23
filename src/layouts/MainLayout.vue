<template>
  <q-layout view="lHh Lpr lFf">
    <q-header class="header">
      <q-toolbar>
        <q-btn
          flat
          dense
          color="blue-10"
          size="25px"
          round
          icon="reorder"
          aria-label="Menu"
          @click="toggleLeftDrawer"
        />

        <q-toolbar-title class="title"> SIMPENMAS </q-toolbar-title>

        <div style="color: blue">Quasar v{{ $q.version }}</div>
      </q-toolbar>
    </q-header>

    <q-drawer v-model="leftDrawerOpen" show-if-above bordered class="gradient-drawer text-white">
      <div class="q-pa-md flex flex-center">
        <q-img src="~assets/logoLPPM.png" style="width: 120px; height: auto" contain />
      </div>
      <q-list>
        <!--<q-item-label header> Menu </q-item-label> -->
        <EssentialLink v-for="link in linksList" :key="link.title" v-bind="link" />
      </q-list>
    </q-drawer>

    <q-page-container>
      <router-view />
    </q-page-container>
  </q-layout>
</template>

<script setup>
import { ref } from 'vue'
import EssentialLink from 'components/EssentialLink.vue'

const linksList = [
  {
    title: 'Dashboard',
    //caption: 'Menu dashboard',
    icon: 'dashboard',
    link: '',
  },
  {
    title: 'Laporan',
    //caption: 'Menu Laporan',
    icon: 'article',
    link: '',
  },
  {
    title: 'HKI',
    //caption: 'Menu HKI',
    icon: 'copyright',
    link: '',
  },
  {
    title: 'BNBB',
    //caption: 'Menu BNBB',
    icon: 'layers',
    link: '',
  },
  {
    title: 'Website',
    //caption: 'lppm.ut.ac.id',
    icon: 'language',
    link: '',
  },
  {
    title: 'Profil Dosen',
    //caption: '@QuasarFramework',
    icon: 'switch_account',
    link: '',
  },
  {
    title: 'Penelitian',
    //caption: 'Community Quasar projects',
    icon: 'analytics',
    link: '',
  },
  {
    title: 'Pengabdian',
    //caption: 'Community Quasar projects',
    icon: 'diversity_3',
    link: '',
  },
  {
    title: 'Publikasi dan Reward',
    //caption: 'Community Quasar projects',
    icon: 'request_quote',
    link: '',
  },
  {
    title: 'Surat Tugas',
    //caption: 'Community Quasar projects',
    icon: 'mail',
    link: '',
  },
  {
    title: 'Hilirisasi',
    //caption: 'Community Quasar projects',
    icon: 'local_shipping',
    link: '',
  },
  {
    title: 'Seminar',
    //caption: 'Community Quasar projects',
    icon: 'event',
    link: '',
  },
  {
    title: 'Helpdesk',
    //caption: 'Community Quasar projects',
    icon: 'support_agent',
    link: '',
  },
  {
    title: 'Parameter',
    //caption: 'Community Quasar projects',
    icon: 'settings',
    link: '',
  },
]

const leftDrawerOpen = ref(false)

function toggleLeftDrawer() {
  leftDrawerOpen.value = !leftDrawerOpen.value
}
</script>
<style>
.gradient-drawer {
  background: linear-gradient(#0b5eca);
}
.header {
  background: white;
}
.title {
  color: #094594;
  font-weight: 600;
}
</style>
