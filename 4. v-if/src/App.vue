<!--  {{ counter }} : 데이터 바인딩 문법으로 script 영역에서 정의한 counter 변수의 현재 값을 실시간으로 화면에 출력합니다.
   @click="counter++": 버튼 클릭 이벤트입니다. 버튼을 누를 때마다 counter 값을 1씩 증가시킵니다. 
   Vue 3에서 가장 중요한 함수 중 하나인 ref를 가져옵니다.
   return { counter };: setup 함수에서 정의한 변수를 template에서 사용할 수 있도록 밖으로 내보내 주는 역할을 합니다.-->

<template>
  <p>{{ counter }}</p>
  <p v-if="counter < 5">5보다 작습니다.</p>
  <p v-else>5와 같거나 큽니다.</p>
  <button @click="counter++">클릭하면 숫자가 올라갑니다.</button>
</template>

<script>
import { ref } from 'vue';

export default {
  // Composition API
  setup() {
    let counter = ref(0);
    return {
      counter,
    };
  },
};
</script>
