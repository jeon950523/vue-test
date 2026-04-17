<script setup>
import axios from 'axios';
import { ref, watch } from 'vue';
const dataurl = `https://picsum.photos/v2/list`;
const page = ref(1);
const limit = ref(1);
const cardData = ref([]);

async function cardLoad() {
  try{
    const url = `${dataurl}?page=${page.value}&limit=${limit.value}`;
    const response = await axios.get(url)
    cardData.value = [...cardData.value, ...response.data]
    page.value++
  }
  catch(error){
    console.log(error);
  }
};

function resetbtn(){
  cardData.value=[];
  page.value=1;
}

watch(limit, (e)=>{
  if(e<1){
    limit.value=1;
  }
});

</script>

<template>
<h1>카드쇼</h1>
<button type="button" @click="cardLoad">누르면나옴</button>
<button type="button" @click="resetbtn">누르면지움</button>
<input type="number" v-model="page">
<input type="number" v-model="limit" min="1">
<div class="container">
  <div class="card" v-for="item in cardData":key="item.id">
    <div class="card-img" :style="{backgroundImage:`url('${item.download_url}')`}"></div>
    <span>{{ item.id }}{{ item.author }}</span>
  </div>
</div>

</template>

<style >
.container{
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
  gap:10px;
  padding: 20px;

}
.card{
  display: flex;
  justify-content: space-between;
  flex-direction: column;
  gap: 10px;
}
.card-img{
  padding-top: 60%;
  background-position: center;
  background-repeat: no-repeat;
  background-size: cover;
}
</style>

