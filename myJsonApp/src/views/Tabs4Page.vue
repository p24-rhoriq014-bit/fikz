<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Tambah data post</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tambah data post</ion-title>
        </ion-toolbar>
      </ion-header>
<ion-list>
      <ion-item>
      <ion-input label="Post ID"v-model="postId"></ion-input>
    </ion-item>

    <ion-item>
      <ion-input label="Judul"v-model="judul"></ion-input>
    </ion-item>

    <ion-item>
      <ion-input label="deskripsi"v-model="deskripsi"></ion-input>
    </ion-item>

    <ion-item>
      <ion-input label="User ID"v-model="userId"></ion-input>
    </ion-item>

    <ion-button @click="submitForm()">simpan data</ion-button>
</ion-list> 
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue';
import { useRouter, useRoute } from 'vue-router';
import axios from 'axios';
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonItem, IonInput, IonButton } from '@ionic/vue';


const router = useRouter(); 
const route = useRoute(); 

const userId = ref(''); 
const postId = ref(''); 
const judul = ref(''); 
const deskripsi = ref(''); 



axios.get(`https://jsonplaceholder.typicode.com/posts/${route.params.id}`)
  .then(response => {
    const post : any = response.data; 
    userId.value = post.userId; 
    judul.value = post.title; 
    deskripsi.value = post.body; 
    postId.value = post.id; 

  });


const submitForm = () => {
  const postData = {
    userId: userId.value,
    title: judul.value,
    body: deskripsi.value,
    id: postId.value,
  };

  console.log("Tambah data:", postData);

  axios.put(`https://jsonplaceholder.typicode.com/posts/${postId.value}, postData`)
    .then(response => {
      console.log("Data berhasil diupdate:", response.data);
      router.push('/tabs/tab1'); 
    })
    
    .catch(err => {
      console.error("Gagal update:", err);
});
};
</script>