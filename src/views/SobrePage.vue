<template>
  <ion-page>
    <ion-header>
      <ion-toolbar>
        <ion-title>Sobre</ion-title>
      </ion-toolbar>
    </ion-header>
    <ion-content class="about-content">
      <p>Gabriélly Teodoro da Silva Versão 0.0.1</p>
    </ion-content>
  </ion-page>
</template>
 
<script setup lang="ts">
import { IonPage, IonHeader, IonToolbar, IonTitle, IonContent } from '@ionic/vue';
</script>
 
<style scoped>
.about-content::part(scroll) {
  display: flex;
  align-items: center;
  justify-content: center;
  text-align: center;
}
</style>
 