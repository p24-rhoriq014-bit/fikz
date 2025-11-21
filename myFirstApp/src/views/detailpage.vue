<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-buttons slot="start">
          <ion-back-button default-href="/tabs/tab1"></ion-back-button>
        </ion-buttons>
        <ion-title>detailpage</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content>
      <div v-html="description"></div>
      <img v-if="imageSrc" :src="imageSrc" alt="Gambar" style="width:200px; margin-top:16px;" />
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonButtons, IonBackButton } from '@ionic/vue';
import { useRoute } from 'vue-router';
const route = useRoute();
const id = route.params.id as string;

const descriptions: Record<string, string> = {
  'iron-man': `<p>Iron Man adalah salah satu karakter superhero fiksi dari Marvel Comics. Nama asli Iron Man adalah Tony Stark, seorang miliarder, genius teknologi, dan industrialis yang menciptakan sebuah baju zirah berteknologi tinggi untuk melawan kejahatan dan melindungi dunia. Dengan baju zirahnya yang canggih, Tony Stark bisa terbang, memiliki kekuatan super, senjata canggih, dan berbagai kemampuan lainnya.
                  <br>Iron Man sangat terkenal di film Marvel Cinematic Universe (MCU), di mana dia diperankan oleh aktor Robert Downey Jr. Karakter ini pertama kali muncul di komik pada tahun 1963 dan sejak itu menjadi salah satu superhero paling populer di dunia.</p></br>`,
  'captain-amerika': `<p>Captain America adalah salah satu superhero ikonik dari Marvel Comics. Nama aslinya adalah Steve Rogers, seorang tentara Amerika Serikat yang menjadi simbol patriotisme dan keberanian.
                  <br>Cerita awalnya, Steve Rogers adalah pria yang tubuhnya kecil dan lemah, tapi dia sangat bertekad untuk ikut berperang di Perang Dunia II. Dia kemudian dipilih untuk menjalani eksperimen Super Soldier Serum yang membuatnya memiliki kekuatan, kecepatan, ketahanan, dan refleks di atas manusia biasa.</br
                  <br>Captain America dikenal dengan perisai ikoniknya yang terbuat dari vibranium, bahan fiksi yang sangat kuat dan ringan. Dia menggunakan perisai itu untuk bertarung dan juga melindungi diri serta orang lain.</br>
                  Di Marvel Cinematic Universe (MCU), Captain America diperankan oleh Chris Evans dan menjadi salah satu tokoh utama dalam banyak film superhero.</p>`,
  'batman': `<p>Batman adalah salah satu superhero paling terkenal dari DC Comics, berbeda dengan Iron Man dan Captain America yang dari Marvel. Nama asli Batman adalah Bruce Wayne, seorang miliarder dan playboy dari kota fiksi Gotham City.
                  <br>Cerita asalnya, Bruce Wayne menyaksikan orang tuanya dibunuh saat dia masih kecil, dan kejadian itu membuatnya bertekad memberantas kejahatan. Dia tidak punya kekuatan super seperti superhero lain, tapi dia sangat ahli dalam bela diri, strategi, dan menggunakan teknologi canggih serta alat-alat khusus dalam melawan penjahat.</p></br>`,
  'spider-man': `<p>Spider-Man adalah salah satu superhero paling populer dari Marvel Comics. Nama aslinya adalah Peter Parker, seorang remaja biasa yang mendapat kekuatan luar biasa setelah digigit oleh seekor laba-laba radioaktif.
                  <br>Setelah kejadian itu, Peter memiliki kemampuan seperti laba-laba, seperti memanjat dinding, kecepatan dan kelincahan super, serta "indra laba-laba" yang memberi peringatan tentang bahaya. Dia juga membuat alat penembak jaring (web-shooter) yang membantunya bergerak cepat dan menangkap musuh.</p></br>`,
  'hulk': `<p>Hulk adalah salah satu superhero paling kuat dari Marvel Comics. Nama aslinya adalah Dr. Bruce Banner, seorang ilmuwan jenius yang secara tidak sengaja terpapar radiasi gamma saat sebuah eksperimen gagal.
                  <br>Setiap kali Bruce Banner merasa sangat marah atau stres, dia berubah menjadi Hulk—makhluk raksasa berwarna hijau dengan kekuatan fisik super luar biasa dan daya tahan hampir tak terkalahkan. Hulk dikenal karena kekuatannya yang bisa bertambah seiring kemarahannya meningkat, jadi semakin marah, semakin kuat dia.</p></br>`
};

const images: Record<string, string> = {
  'iron-man': 'https://upload.wikimedia.org/wikipedia/id/e/e0/Iron_Man_bleeding_edge.jpg',
  'captain-amerika': 'https://upload.wikimedia.org/wikipedia/en/b/bf/CaptainAmericaHughes.jpg',
  'batman': 'https://upload.wikimedia.org/wikipedia/en/8/83/Batman_Detective_Comics_1000_Variant.jpg',
  'spider-man': 'https://upload.wikimedia.org/wikipedia/id/7/74/Spider-Man547.jpg',
  'hulk': 'https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSUImILH_2i-jR1cWpo9jkxTMtAQoqQKLYuDw&s'
};

const description = descriptions[id] || '<p>Deskripsi tidak ditemukan.</p>';
const imageSrc = images[id];
</script>