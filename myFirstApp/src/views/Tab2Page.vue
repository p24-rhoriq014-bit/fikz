<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Tab 2</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tab 2</ion-title>
        </ion-toolbar>
      </ion-header>
      <ion-list>
        <ion-item button :routear-link="{ name: 'Detail', params: { id: 'iron-man' } }">
          <ion-label>Iron Man</ion-label>
        </ion-item>
        <ion-item button :router-link="{ name: 'Detail', params: { id: 'captain-amerika' } }">
          <ion-label>Captain Amerika</ion-label>
        </ion-item>
        <ion-item button :router-link="{ name: 'Detail', params: { id: 'batman' } }">
          <ion-label>Batman</ion-label>
        </ion-item>
        <ion-item button :router-link="{ name: 'Detail', params: { id: 'spider-man' } }">
          <ion-label>Spider Man</ion-label>
        </ion-item>
        <ion-item button :router-link="{ name: 'Detail', params: { id: 'hulk' } }">
          <ion-label>Hulk</ion-label>
        </ion-item>
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonList, IonItem, IonLabel } from '@ionic/vue';
import ExploreContainer from '@/components/ExploreContainer.vue';
</script>