<!--
 * @Author: Sid Li
 * @Date: 2025-12-13 14:06:46
 * @LastEditors: Sid Li
 * @LastEditTime: 2026-01-31 09:59:11
 * @FilePath: \ZiXiaoAi-build-new-1-26\src\components\body\LegBackChoose.vue
 * @Description: 身体正面图片组件
-->
<template>
  <div class="body-img">
    <div class="bg-body-norem">
      <div
        class="light-ball-item"
        v-for="item in pointData"
        :key="`${item.id}-${item.status}`"
      >
        <div
          :style="{
            top: `${item.top}px`,
            left: `${item.left}px`,
          }"
          :class="[
            { 'light-ball-red2': item.status === 1 },
            { 'light-ball-green2': item.status === 2 },
            { 'light-ball-blue2': item.status === 0 || !item },
          ]"
        ></div>
        <div
          :style="{
            top: `${item.top + 28}px`,
            left: `${item.left - 28}px`,
          }"
          v-if="item.status != 0"
          :class="{
            'light-ball-text-red2': item.status === 1,
            'light-ball-text-green2': item.status === 2,
          }"
        >
          {{ item.name || "" }}
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, watch, nextTick } from "vue";

const props = defineProps({
  newPlanPoint: {
    type: Array,
    default: () => [],
  },
});

const pointData = ref([]);
const pointDataCopy = ref([]);
const pointTreat = ref([]);

const initPointTreat = () => {
  try {
    const pointDataJson = JSON.parse(localStorage.getItem("pointData")) || [];
    pointDataCopy.value = JSON.parse(JSON.stringify(pointDataJson));
    // 只保留bodyType=3的穴位（腿部背部）
    pointTreat.value = pointDataCopy.value.filter((item) => item.bodyType === 3);
    console.log("初始化原始穴位数据（bodyType=3）：", pointTreat.value);
    // 初始化时直接赋值，后续watch会处理status更新
    pointData.value = pointTreat.value;
  } catch (e) {
    console.error("初始化穴位数据失败（bodyType=3）：", e);
    pointTreat.value = [];
  }
};

//  优先取status=1的穴位，避免重复ID覆盖
const replaceStatusById = (sourceArr, targetArr) => {
  const statusMap = {};
  sourceArr.forEach((item) => {
    // 仅处理有有效ID和status的项
    if (item.id && item.status !== undefined) {
      //  优先保留有效状态（1/2），忽略status=0的覆盖
      //  若当前ID未记录状态，或新状态是1/2（有效），才更新；0状态不覆盖已有有效状态
      if (!statusMap.hasOwnProperty(item.id) || [1, 2].includes(item.status)) {
        statusMap[item.id] = item.status;
      }
    }
  });

  // 遍历targetArr，按ID精准同步status，保留原始所有属性
  return targetArr.map((item) => ({
    ...item,
    status: statusMap[item.id] || 0,
  }));
};

 
watch(
  () => props.newPlanPoint,  
  (newVal) => {
    console.log("接收到newPlanPoint（bodyType=3）：", newVal);
    if (!newVal || newVal.length === 0) {
      initPointTreat();
    }

    // 确保原始数据已初始化
    if (pointTreat.value.length === 0) {
      initPointTreat();
    }

    console.log("更新前pointTreat（bodyType=3）：", pointTreat.value);
    const updatedArr = replaceStatusById(newVal, pointTreat.value);
    console.log("同步status后的数据（bodyType=3）：", updatedArr);

    pointData.value = updatedArr;
  },
  { immediate: true, deep: true }
);

watch(
  () => pointData.value,
  (newVal) => {
    console.log("pointData最终渲染数据（bodyType=3）：", newVal);
    const hasStatus2 = newVal.some((item) => item.status === 2);
    console.log("是否有治疗完成的穴位（status=2）：", hasStatus2);
  },
  { deep: true }
);

 
onMounted(() => {
  console.log("腿部背部组件挂载（bodyType=3）");
  initPointTreat();

  if (props.newPlanPoint.length > 0) {
    pointData.value = replaceStatusById(props.newPlanPoint, pointTreat.value);
  }
});
</script>

<style scoped lang="scss">
.body-img {
  box-sizing: border-box;
  width: 100%;
  height: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #fff;
  border-radius: 12px;
  // border: 1px solid green;

  .bg-body-norem {
    width: 441px;
    height: 636px;
    // border: 1px solid red;
    background: url("@/assets/pic/body/body3.png") no-repeat center center;
    background-size: cover;
    border-radius: 12px;
    position: relative;
  }

  .light-ball-item {
    // border: 2px solid green;
    height: 100%;
    width: 100%;
    position: absolute;
  }
}

.light-ball-red2 {
  position: absolute;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background-color: rgba(241, 68, 55, 0.8);
  border: 1px solid #f14437;
  transform: scale(1.2);
  animation: blink 1.5s infinite ease-in-out;
  transform-origin: center center;
}

.light-ball-blue2 {
  position: absolute;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background-color: rgba(182, 142, 187, 0.8);
  border: 1px solid #b68ebb;
}

.light-ball-green2 {
  position: absolute;
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background-color: rgba(88, 192, 141, 0.8);
  border: 1px solid #58c08d;
}

.light-ball-text-red2 {
  position: absolute;
  width: 100px;
  height: 3vh;
  line-height: 3vh;
  font-size: 16px;
  color: #ffffff;
  background-color: rgba(222, 43, 31, 0.8);
  padding: 0 10px;
  border-radius: 12px;
  text-align: center;
  z-index: 999 !important;
}

.light-ball-text-green2 {
  position: absolute;
  width: 100px;
  height: 3vh;
  line-height: 3vh;
  font-size: 16px;
  color: #ffffff;
  background-color: rgba(88, 192, 141, 0.8);
  padding: 0 10px;
  border-radius: 12px;
  text-align: center;
  z-index: 9999 !important;
}

.blink {
  transform: scale(1.2);
  animation: blink 1.5s infinite ease-in-out;
  transform-origin: center center;
}
@keyframes blink {
  0% {
    opacity: 0.6; /* 初始透明度 */
    transform: scale(1.2); /* 初始放大比例 */
  }
  50% {
    opacity: 1; /* 最亮状态 */
    transform: scale(1.3); /* 轻微放大增强闪烁感 */
  }
  100% {
    opacity: 0.6; /* 回到初始状态 */
    transform: scale(1.2);
  }
}

.light-index {
  z-index: 9999 !important;
}
</style>
