<template>
  <div>
    <h1>배열 조작 예제</h1>
    <p>현재 배열 : {{ items }}</p>
    <div class="btn-wrap">
      <button @click="addItem">push() - 추가</button>
      <button @click="removeLastItem">pop() - 마지막 제거</button>
      <button @click="removeFirstItem">shift() - 첫번째 제거</button>
      <button @click="addAndItem">unshift()-첫번째 추가</button>
      <button @click="removeAndAddItem">splice() - 요소 변경</button>
      <button @click="sortItems">sort() - 정렬</button>
      <button @click="reverseItems">reverse()- 역순 정렬</button>
      <button @click="filterItems">filter()-"a"포함된 요소만 필터링</button>
      <button @click="concatItems">concat() - 새로운 배열과 결합</button>
      <button @click="sliceItems">slice() - 인덱스 1~2 요소 추출</button>
    </div>
  </div>
</template>
<script setup>
import { ref } from "vue";

const items = ref(["Apple", "Banana", "Cherry", "Orange", "Grapes"]);
// push() = 배열안에 마지막에 추가하기
const addItem = () => {
  items.value.push("Pineapple");
};
// pop() =배열의 마지막을 제거
const removeLastItem = () => {
  items.value.pop();
};
// shift()  = 배열의 첫번째 제거
const removeFirstItem = () => {
  items.value.shift();
};
// unshift() =배열에 첫번째 추가
const addAndItem = () => {
  items.value.unshift("melon");
};
// splice(몇번째, 수량 ,추가 아이템)
const removeAndAddItem = () => {
  items.value.splice(1, 2, "kiwi"); //(index, delete갯수 , 추가 아이템)
};
// sort() = 알파벳 순서로 변경 정렬됨
const sortItems = () => {
  items.value.sort();
};
// reverse() = 알파벳 역순으로 정렬
const reverseItems = () => {
  items.value.reverse();
};
// filter() -"a"포함된 배열만 필터링(대문자A는 제외됨)
const filterItems = () => {
  items.value = items.value.filter((item) => {
    // console.log(item);
    return item.includes("a");
  });
};
// concat() - 새로운 배열 추가
const concatItems = () => {
  items.value = items.value.concat(["Strowberry", "Blueberry"]);
};
// slice() = 인덱스 1~2 요소 추출 = 범위의 시작(start)과 끝(end)(인덱스번호로)
// start부터 end 전까지 잘라서 출력
const sliceItems = () => {
  items.value = items.value.slice(1, 3);
};
</script>
<style scoped></style>
