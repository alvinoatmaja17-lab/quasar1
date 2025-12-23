<template>
  <q-page class="bg-white q-pa-md">
    <!-- Header Card -->
    <q-card flat bordered class="q-pa-md row items-center justify-between bg-blue-1">
      <div class="row items-center">
        <q-avatar size="100px" class="q-mr-md">
          <q-icon name="person" size="64px" color="white" />
        </q-avatar>
        <div>
          <div class="text-h6">Selamat Pagi, <strong>Alvino Dwiky Atmaja S.Kom.</strong></div>
          <div>Pengadministrasi Pengabdian Kepada Masyarakat (PKM)</div>
          <div class="q-mt-sm text-body2">
            <div><strong>NIP:</strong> 12345678901234</div>
            <div><strong>Sisa Cuti:</strong> 12</div>
            <div><strong>Sisa Izin:</strong> 0</div>
          </div>
        </div>
      </div>
      <q-img src="~assets/gmb1.png" style="width: 200px; height: auto" contain />
    </q-card>

    <!-- Search Bar -->
    <q-input
      outlined
      dense
      class="q-mt-md"
      placeholder="Cari Modul"
      v-model="search"
      debounce="300"
      :clearable="true"
    >
      <template v-slot:prepend>
        <q-icon name="search" />
      </template>
    </q-input>

    <!-- Menu Grid -->
    <div class="q-mt-lg row q-col-gutter-lg justify-center">
      <div v-for="menu in filteredMenus" :key="menu.label" class="col-xs-12 col-sm-6 col-md-3">
        <q-card
          class="q-pa-lg flex flex-center column text-center hover-shadow menu-edt"
          :style="{ backgroundColor: menu.bgColor, color: menu.textColor }"
        >
          <q-icon :name="menu.icon" size="48px" :color="menu.iconColor" />
          <div class="text-h6 q-mt-md">{{ menu.label }}</div>
          <q-btn
            :color="menu.buttonColor"
            label="Masuk"
            class="q-mt-md menu-btn flex flex-center"
          />
        </q-card>
      </div>
    </div>
  </q-page>
</template>

<script setup>
import { ref, computed } from 'vue'

const search = ref('')

const menus = [
  {
    label: 'Dashboard',
    icon: 'dashboard',
    bgColor: '#E3F2FD',
    iconColor: '#094594',
    textColor: '#0D47A1',
    buttonColor: 'blue-10',
  },
  {
    label: 'Laporan',
    icon: 'article',
    bgColor: '#FCE4EC',
    iconColor: 'pink-7',
    textColor: '#880E4F',
    buttonColor: 'pink-7',
  },
  {
    label: 'HKI',
    icon: 'copyright',
    bgColor: '#FFF3E0',
    iconColor: 'orange-8',
    textColor: '#E65100',
    buttonColor: 'orange-8',
  },
  {
    label: 'BNBB',
    icon: 'layers',
    bgColor: '#E8F5E9',
    iconColor: 'green-7',
    textColor: '#1B5E20',
    buttonColor: 'green-7',
  },
  {
    label: 'Website',
    icon: 'public',
    bgColor: '#E0F7FA',
    iconColor: 'cyan-7',
    textColor: '#006064',
    buttonColor: 'cyan-7',
  },
  {
    label: 'Profil Dosen',
    icon: 'switch_account',
    bgColor: '#F3E5F5',
    iconColor: 'purple-7',
    textColor: '#4A148C',
    buttonColor: 'purple-7',
  },
  {
    label: 'Penelitian',
    icon: 'analytics',
    bgColor: '#FFFDE7',
    iconColor: 'amber-7',
    textColor: '#FF6F00',
    buttonColor: 'amber-7',
  },
  {
    label: 'Pengabdian',
    icon: 'diversity_3',
    bgColor: '#DDF6D2',
    iconColor: 'light-green-9',
    textColor: '#558b2f',
    buttonColor: 'light-green-9',
  },
  {
    label: 'Publikasi dan Reward',
    icon: 'request_quote',
    bgColor: '#E1F5FE',
    iconColor: 'blue-6',
    textColor: '#01579B',
    buttonColor: 'blue-6',
  },
  {
    label: 'Surat Tugas',
    icon: 'mail',
    bgColor: '#F9FBE7',
    iconColor: 'lime-8',
    textColor: '#827717',
    buttonColor: 'lime-8',
  },
  {
    label: 'Hilirisasi',
    icon: 'local_shipping',
    bgColor: '#ECEFF1',
    iconColor: 'blue-grey-7',
    textColor: '#263238',
    buttonColor: 'blue-grey-7',
  },
  {
    label: 'Seminar',
    icon: 'event',
    bgColor: '#F1F8E9',
    iconColor: 'light-green-7',
    textColor: '#33691E',
    buttonColor: 'light-green-7',
  },
  {
    label: 'Helpdesk',
    icon: 'support_agent',
    bgColor: '#FFEBEE',
    iconColor: 'red-7',
    textColor: '#B71C1C',
    buttonColor: 'red-7',
  },
  {
    label: 'Parameter',
    icon: 'settings',
    bgColor: '#F5F5F5',
    iconColor: 'grey-7',
    textColor: '#212121',
    buttonColor: 'grey-7',
  },
]

const filteredMenus = computed(() => {
  return menus.filter((menu) => menu.label.toLowerCase().includes(search.value.toLowerCase()))
})
</script>
<style scoped>
.menu-btn {
  font-size: 16px; /* ukuran teks */
  padding: 7px 30px; /* tinggi & lebar tombol */
  min-width: 200px; /* lebar minimal */
  border-radius: 14px;
  transition: all 0.2s ease;
}
.menu-btn:hover {
  filter: brightness(1); /* efek cerah saat hover */
  transform: translateY(-2px); /* sedikit naik */
  box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);
}
.hover-shadow:hover {
  /*box-shadow: 0 4px 20px rgba(0, 0, 0, 0.2);*/
  /*transform: translateY(-4px);*/
  transition: 0.2s;
  border-radius: 14px;
}
.menu-edt {
  border-radius: 14px;
}
.full-width {
  width: 200px;
}
</style>
