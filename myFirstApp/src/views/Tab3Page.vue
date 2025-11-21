<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Pendaftaran</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content :fullscreen="true">
      <ion-header collapse="condense">
        <ion-toolbar>
          <ion-title size="large">Tab 3</ion-title>
        </ion-toolbar>
      </ion-header>
      <ion-list>
        <ion-item>
          <ion-input label="Nama lengkap" placeholder="Nama Lengkap" v-model="fullname"></ion-input>
        </ion-item>
        <ion-item>
          <ion-input label="Nama panggilan" placeholder="Nama panggilan" v-model="shortname"></ion-input>
        </ion-item>
        <ion-item>
          <ion-label>Agama</ion-label>
          <ion-select v-model="agama" placeholder="Pilih Agama">
            <ion-select-option value="Islam">Islam</ion-select-option>
            <ion-select-option value="Kristen">Kristen</ion-select-option>
            <ion-select-option value="Katolik">Katolik</ion-select-option>
            <ion-select-option value="Hindu">Hindu</ion-select-option>
            <ion-select-option value="Buddha">Buddha</ion-select-option>
            <ion-select-option value="Konghucu">Konghucu</ion-select-option>
          </ion-select>
        </ion-item>
        <ion-item>
          <ion-label>Jenis Kelamin</ion-label>
          <ion-select v-model="kelamin" placeholder="Pilih Jenis Kelamin">
            <ion-select-option value="Pria">Pria</ion-select-option>
            <ion-select-option value="Wanita">Wanita</ion-select-option>
          </ion-select>
        </ion-item>
        <ion-item>
          <ion-label>Alamat</ion-label>
          <ion-textarea placeholder=" Masukkan alamat lengkap" v-model="alamat" autogrow="true"></ion-textarea>
        </ion-item>
        <ion-item>
          <ion-label>Hobi</ion-label>
        </ion-item>
        <ion-radio-group v-model="hobi">
          <ion-item>
            <ion-label>Membaca</ion-label>
            <ion-radio slot="start" value="Membaca"></ion-radio>
          </ion-item>
          <ion-item>
            <ion-label>Olahraga</ion-label>
            <ion-radio slot="start" value="Olahraga"></ion-radio>
          </ion-item>
          <ion-item>
            <ion-label>Musik</ion-label>
            <ion-radio slot="start" value="Musik"></ion-radio>
          </ion-item>
          <ion-item>
            <ion-label>Traveling</ion-label>
            <ion-radio slot="start" value="Traveling"></ion-radio>
          </ion-item>
        </ion-radio-group>
        <ion-item>
          <ion-label>Makanan Favorit</ion-label>
        </ion-item>
        <ion-item>
          <ion-checkbox slot="start"
            :checked="makananFavorit.includes('Nasi Goreng')"
            @ionChange="toggleMakanan('Nasi Goreng', $event)"
          ></ion-checkbox>
          <ion-label>Nasi Goreng</ion-label>
        </ion-item>
        <ion-item>
          <ion-checkbox slot="start"
            :checked="makananFavorit.includes('Sate')"
            @ionChange="toggleMakanan('Sate', $event)"
          ></ion-checkbox>
          <ion-label>Sate</ion-label>
        </ion-item>
        <ion-item>
          <ion-checkbox slot="start"
            :checked="makananFavorit.includes('Bakso')"
            @ionChange="toggleMakanan('Bakso', $event)"
          ></ion-checkbox>
          <ion-label>Bakso</ion-label>
        </ion-item>
        <ion-item>
          <ion-checkbox slot="start"
            :checked="makananFavorit.includes('Mie Ayam')"
            @ionChange="toggleMakanan('Mie Ayam', $event)"
          ></ion-checkbox>
          <ion-label>Mie Ayam</ion-label>
        </ion-item>
        <ion-button expand="block" @click="submitform">Simpan</ion-button>
        <div v-if="showOutput" style="margin-top: 16px; padding: 12px; border: 1px solid #ddd; border-radius: 8px;">
          <p><strong>Nama lengkap:</strong> {{ fullname }}</p>
          <p><strong>Nama panggilan:</strong> {{ shortname }}</p>
          <p><strong>Agama:</strong> {{ agama }}</p>
          <p><strong>Jenis kelamin:</strong> {{ kelamin }}</p>
          <p><strong>Alamat:</strong> {{ alamat }}</p>
          <p><strong>Hobi:</strong> {{ hobi }}</p>
          <p><strong>Makanan favorit:</strong> {{ makananFavorit.join(', ') }}</p>
        </div>
      </ion-list>
    </ion-content>
  </ion-page>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent, IonInput, IonLabel, IonSelect, IonSelectOption, IonButton, IonTextarea, IonCheckbox, IonRadioGroup } from '@ionic/vue';
const fullname = ref('');
const shortname = ref('');
const agama = ref('');
const kelamin = ref('');
const alamat = ref('');
const hobi = ref('');
const makananFavorit = ref<string[]>([]);
const showOutput = ref(false);

function toggleMakanan(item: string, event: CustomEvent) {
  if (event.detail.checked) {
    if (!makananFavorit.value.includes(item)) {
      makananFavorit.value.push(item);
    }
  } else {
    makananFavorit.value = makananFavorit.value.filter(i => i !== item);
  }
}

const submitform = () => {
  showOutput.value = true;
  console.log("Nama saya adalah "+ fullname.value);
  console.log("Nama panggilan saya adalah "+ shortname.value);
  console.log("Agama "+ agama.value);
  console.log("Jenis kelamin "+ kelamin.value);
  console.log("Alamat "+ alamat.value);
  console.log("Hobi saya adalah "+ hobi.value);
  console.log("Makanan favorit saya adalah "+ makananFavorit.value.join(','));
};
</script>