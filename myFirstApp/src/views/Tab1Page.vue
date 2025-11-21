<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Biodata Diri</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Biodata Diri</ion-title>
        </ion-toolbar>
      </ion-header>
      <div class="wrapper">
        <img src="../Img/WhatsApp Image 2025-07-23 at 11.29.32.jpeg" alt="">
        <ion-list>
    <ion-item>
      <ion-label>Nama :M.Rhofiq Fatroni</ion-label>
    </ion-item>
    <ion-item>
      <ion-label>Nisn :0084239014</ion-label>
    </ion-item>cd myFirstAppcd myFirstAppcd myFirstApp
    <ion-item>
      <ion-label>No HP:082155599548</ion-label>
    </ion-item>
    <ion-item>
      <ion-label>Hobi :Main bola dan main game</ion-label>
    </ion-item>
    </ion-list>
      </div>
    </ion-content>
  </ion-page>
</template>

<style scoped>
.wrapper {
  display: flex;
  flex-direction: column;
  align-self: center
  
}

  img {
    width: 300px;
    height: 300px;
   border-radius: 50%;
   align-self: center;
  }
</style>
<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent } from '@ionic/vue';
import ExploreContainer from '@/components/ExploreContainer.vue';
</script>
