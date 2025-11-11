<script setup lang="ts">
// Pastikan untuk mengganti file aset ini dengan gambar yang relevan:
// HeroBg: Foto latar belakang pelabuhan atau area tambang yang gelap/dramatis
// HeroIllustration: Gambar gabungan (komposit) kapal kargo dan excavator/dump truck
import HeroBg from "@/assets/background.png";
import HeroIllustration from "@/assets/camping.svg";

// Jika menggunakan data dari store, bisa disesuaikan.
// Untuk contoh ini, saya akan hardcode teksnya agar langsung terlihat hasilnya sesuai request.
// import { useAppData } from '@/stores/mockup'
// const appData = useAppData()
</script>

<template>
  <Section id="hero" space="0">
    <v-img
      :min-height="695"
      :src="HeroBg"
      cover
      gradient="to right, rgba(0,0,0,.7), rgba(0,0,0,.4)"
    >
      <v-theme-provider theme="dark">
        <v-container class="fill-height px-5 py-12">
          <v-responsive
            class="d-flex align-center justify-center"
            height="100%"
            width="99%"
          >
            <v-row align="center">
              <v-col class="text-white" cols="12" md="6">
                <!-- Headline Utama: Kuat dan langsung pada intinya -->
                <Heading
                  title="Mitra Andal Suku Cadang Maritim & Tambang"
                  class="text-uppercase font-weight-bold text-h3"
                  color="white"
                />

                <!-- Subheading: Menekankan value utama (kualitas & kecepatan) -->
                <Subheading
                  color="white"
                  title="Keaslian Terjamin, Pengiriman Tepat Waktu"
                  class="mt-4 text-h5 font-weight-regular"
                />

                <!-- Body Text: Elevator pitch singkat -->
                <Body
                  class="mt-6 text-body-1"
                  text="Minimalkan downtime operasional Anda. Kami menyediakan rantai pasok suku cadang mesin kapal dan alat berat yang kritis dengan dukungan jaringan logistik global yang responsif."
                />

                <div class="mt-8">
                  <!-- Primary CTA: Mengarahkan ke katalog produk -->
                  <Btn
                    class="text-primary font-weight-bold text-none mr-4 mb-3"
                    color="white"
                    height="50px"
                    to="/products"
                    rounded
                    elevation="2"
                  >
                    <!-- Menggunakan 'to' jika pakai vue-router, atau 'href' untuk link eksternal -->
                    <span>Jelajahi Produk</span>
                  </Btn>

                  <!-- Secondary CTA: Untuk kontak cepat/RFQ -->
                  <Btn
                    class="font-weight-bold text-none mb-3"
                    color="white"
                    height="50px"
                    to="/contact"
                    variant="outlined"
                    rounded
                  >
                    <span>Minta Penawaran (RFQ)</span>
                  </Btn>
                </div>
              </v-col>

              <v-col cols="12" md="6" class="d-flex justify-center">
                <!-- Ilustrasi visual yang menggabungkan dua dunia industri -->
                <v-img
                  :src="HeroIllustration"
                  max-width="650px"
                  min-height="365px"
                  alt="Ilustrasi Kapal dan Alat Berat"
                  class="d-none d-md-block"
                />
              </v-col>
            </v-row>
          </v-responsive>
        </v-container>
      </v-theme-provider>
    </v-img>
  </Section>
</template>

<style lang="scss" scoped>
// Opsional: Tambahkan sedikit shadow pada teks agar lebih terbaca di atas background
:deep(.v-heading),
:deep(.v-subheading),
:deep(.v-body) {
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.5);
}
</style>
