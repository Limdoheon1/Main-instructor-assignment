<!--  컴포넌트의 논리를 유연하게 구성하는 최신 방식으로, 
  setup() 함수 내에서 변수를 선언하고 return 객체에 담아 템플릿으로 전달하며, 
  data()보다 먼저 실행되는 특징이 있습니다.
  data, methods 등 정해진 옵션 구조에 따라 코드를 작성하는 전통적인 방식으로, 
  data() 함수가 반환하는 객체 내의 속성들은 Vue가 자동으로 관찰하여 값이 변할 때 화면을 갱신하는 반응성을 가집니다.-->


<template>
  <div id="date">
    {{ date }}
  </div>
  <div id="date2">
    {{ date2 }}
  </div>
</template>

<script>
export default {
  // Composition API
  setup() {
    const date = Date().toString();
    return {
      date,
    };
  },

  // Option API
  data() {
    return {
      date2: Date().toString(),
    };
  },
};
</script>
