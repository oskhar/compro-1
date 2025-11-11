<script setup lang="ts">
import { ref } from "vue";
// import { useAppData } from '@/stores/mockup' // Bisa digunakan jika ingin mengambil nama PT dari store
// const appData = useAppData()

// Data dummy fitur yang disesuaikan untuk industri Maritim & Tambang
const features = ref<{
  icon: string;
  title: string;
  text: string;
}>([
  {
    icon: "mdi-shield-check", // Menggambarkan keaslian dan jaminan kualitas
    title: "100% Genuine Parts",
    text: "Kami menjamin keaslian seluruh suku cadang. Produk berasal langsung dari prinsipal dan pabrikan OEM terpercaya untuk memastikan performa maksimal aset Anda.",
  },
  {
    icon: "mdi-warehouse", // Menggambarkan ketersediaan stok fisik
    title: "Ready Stock Inventory",
    text: "Gudang kami menyimpan ribuan SKU komponen fast-moving dan kritikal, siap untuk segera dikirim kapan pun Anda mengalami kebutuhan mendesak.",
  },
  {
    icon: "mdi-truck-fast", // Menggambarkan kecepatan logistik/pengiriman
    title: "Pengiriman Cepat",
    text: "Didukung jaringan logistik darat dan laut yang luas, kami memastikan pesanan tiba tepat waktu di pelabuhan sandar maupun lokasi tambang terpencil.",
  },
  {
    icon: "mdi-account-wrench", // Menggambarkan dukungan teknis ahli, bukan sekadar CS biasa
    title: "Dukungan Ahli Teknik",
    text: "Tim engineer kami siap memberikan konsultasi teknis untuk membantu identifikasi part yang akurat dan memberikan solusi efisiensi terbaik.",
  },
]);
</script>

<template>
  <Section id="welcome-feature" class="py-12">
    <!-- Menambahkan padding vertical (py-12) agar section tidak terlalu mepet -->
    <v-container>
      <div class="text-center mb-12">
        <!-- Heading disesuaikan agar lebih profesional daripada sekadar "Welcome" -->
        <Heading
          title="Solusi Terpercaya untuk Operasional Anda"
          align="center"
          class="font-weight-bold text-h4"
        />
        <Divider
          align="center"
          color="primary"
          class="my-4"
          width="80px"
          thickness="3"
        />
        <!-- Body text menjelaskan komitmen perusahaan secara singkat -->
        <v-responsive max-width="800" class="mx-auto">
          <Body
            align="center"
            class="text-body-1 text-medium-emphasis"
            text="Di PT. Samudera Garda Nusantara, kami memahami bahwa setiap detik downtime sangat berharga. Komitmen kami adalah menyediakan rantai pasok suku cadang yang andal, cepat, dan akurat untuk menjaga armada dan alat berat Anda tetap beroperasi pada performa puncaknya."
          />
        </v-responsive>
      </div>

      <v-row align="stretch" class="px-2 px-md-10" justify="center">
        <!-- align="stretch" agar tinggi kartu fitur seragam -->
        <template v-for="(feature, _i) in features" :key="_i">
          <v-col cols="12" sm="6" md="3">
            <!-- Menambahkan sedikit styling pada Feature component jika memungkinkan di komponen aslinya,
                 atau bisa dibungkus v-card untuk tampilan lebih tegas -->
            <Feature class="pa-4 h-100 text-center" v-bind="feature" />
            <!-- class="h-100" penting agar semua kolom punya tinggi sama jika background diberi warna -->
          </v-col>
        </template>
      </v-row>
    </v-container>
  </Section>
</template>

<style lang="scss" scoped>
// Opsional: Memberikan sedikit jarak antar fitur di layar kecil
@media (max-width: 600px) {
  .v-col {
    margin-bottom: 24px;
  }
}
</style>
