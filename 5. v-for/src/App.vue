<!-- v-for="item in items" : Vue의 핵심 디렉티브 중 하나
     -items 라는 객체 안에 있는 값들을 하나씩 꺼내어 item이라는 이름으로 사용
     -여기서는 객체의 값인 1번 객체 2번 객체 3번 객체가 순서대로 <li> 태그안에 들어감 
      reactive({ ... }):

  ref가 주로 단일 값(숫자, 문자열 등)에 사용된다면, reactive는 객체(Object)나 배열(Array) 같은 복합 데이터를 반응형으로 만들 때 주로 사용.

  코드에서 { 1: '1번 객체', ... }라는 자바스크립트 객체를 반응형 데이터로 선언.-->

<template>
  <div style="width: 200px">
    <ol>
      <li v-for="item in items">{{ item }}</li>
    </ol>
  </div>
</template>

<script>
import { reactive } from 'vue';

export default {
  // Composition API
  setup() {
    const items = reactive({ 1: '1번 객체', 2: '2번 객체', 3: '3번 객체' });
    return {
      items,
    };
  },
};
</script>
