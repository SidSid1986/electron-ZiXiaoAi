<!--
 * @Author: Sid Li
 * @Date: 2025-12-13 14:06:46
 * @LastEditors: Sid Li
 * @LastEditTime: 2026-02-06 13:44:04
 * @FilePath: \ZiXiaoAi-build-new-1-26\src\components\body\LegBack.vue
 * @Description: 腿部背面图片组件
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
  currentPoint: {
    type: Object,
    default: () => ({}),
  },
  isTreatEnd: {
    type: Boolean,
    default: false,
  },
});

const emit = defineEmits(["resetTreatEnd"]);

const pointData = ref([]);
const pointDataCopy = ref([]);
const pointTreat = ref([]);

// 初始化穴位基础数据（腿部背面专属：过滤bodyType=3）
const initPointTreat = () => {
  const pointDataJson = JSON.parse(localStorage.getItem("pointData")) || [];
  pointDataCopy.value = JSON.parse(JSON.stringify(pointDataJson));
  //  腿部背面专属：仅修改此处bodyType=3
  pointTreat.value =
    pointDataCopy.value.filter((item) => item.bodyType === 3) || pointDataCopy.value;
  console.log("初始化pointTreat（bodyType=3）：", pointTreat.value);
};

// 平铺分组数据（统一4种treatType规则：0/1/2同逻辑、3单独规则，保留所有穴位）
const flattenGroupData = (groupList) => {
  if (!Array.isArray(groupList) || groupList.length === 0) return [];

  const activeGroupId =
    props.currentPoint?.groupId || groupList.find((g) => g.isActive)?.groupId || "";

  let flatPoints = [];
  groupList.forEach((group) => {
    //  校验group.points是有效数组
    if (Array.isArray(group?.points)) {
      group.points.forEach((point) => {
        let status = 0;

        //  分组已结束（status=2），直接设为完成态
        if (group.status === 2) {
          status = 2;
        }
        //  激活分组的治疗状态 (0/1/2 一组、3 单独一组)
        else if (group.groupId === activeGroupId) {
          //  激活分组内规则
          // 分支1：悬停灸(0)/雀啄灸(1)/回旋灸(2) → 同一逻辑，分组内所有穴位闪烁
          // 分支2：往复灸(3) → 单独逻辑，分组内所有穴位闪烁
          if (group.treatType === 0 || group.treatType === 1 || group.treatType === 2) {
            status = 1; // 0/1/2 同规则：全穴位闪烁
          } else if (group.treatType === 3) {
            status = 1; // 3 单独规则：全穴位闪烁
          }
        }
        //  非激活分组，单个穴位已完成（status=2）
        else if (point.status === 2) {
          status = 2;
        }

        //   完全保留所有穴位
        flatPoints.push({
          ...point,
          status,
          groupId: group.groupId,
          treatType: group.treatType,
        });
      });
    }
  });

  return flatPoints; // 返回所有穴位（含同ID重复项）
};

// 替换穴位状态（ 有效状态1/2优先，0状态不覆盖已有有效状态）
const replaceStatusById = (sourceArr, targetArr) => {
  const statusMap = {};
  sourceArr.forEach((item) => {
    // 仅处理有有效ID和status的项
    if (item.id && item.status !== undefined) {
      //  未记录ID/新状态为1/2时才更新，避免0覆盖有效状态
      if (!statusMap.hasOwnProperty(item.id) || [1, 2].includes(item.status)) {
        statusMap[item.id] = item.status;
      }
    }
  });

  // 遍历原始穴位，精准映射状态，保留所有原始属性
  return targetArr.map((item) => ({
    ...item,
    status: statusMap[item.id] || 0,
  }));
};

// 状态更新核心函数
const updatePointStatus = () => {
  if (props.newPlanPoint.length === 0 || pointTreat.value.length === 0) return;
  const flatPoints = flattenGroupData(props.newPlanPoint);
  console.log("平铺后的穴位数组：", flatPoints);
  const updatedArr = replaceStatusById(flatPoints, pointTreat.value);
  console.log("同步status后的数据：", updatedArr);
  pointData.value = updatedArr;
  console.log("穴位状态已更新：", pointData.value);
};

// 监听分组数据变化
watch(
  () => props.newPlanPoint,
  (newVal) => {
    console.log("接收到newPlanPoint：", newVal);
    if (!newVal || newVal.length === 0) return;
    updatePointStatus();
  },
  { immediate: true, deep: true }
);

// 监听当前激活点变化
watch(
  () => props.currentPoint,
  () => {
    updatePointStatus();
  },
  { deep: true }
);

// 监听治疗结束标识
watch(
  () => props.isTreatEnd,
  (isEnd) => {
    if (isEnd) {
      updatePointStatus();
      emit("resetTreatEnd");
    }
  },
  { immediate: true }
);

// 调试监听
watch(
  () => pointData.value,
  (newVal) => {
    console.log("pointData最终渲染数据：", newVal);
    const flashingPoints = newVal.filter((item) => item.status === 1);
    const finishedPoints = newVal.filter((item) => item.status === 2);
    console.log(
      "当前闪烁的穴位：",
      flashingPoints.map((p) => p.name)
    );
    console.log(
      "治疗完成的穴位：",
      finishedPoints.map((p) => p.name)
    );
  },
  { deep: true }
);

onMounted(() => {
  console.log("组件挂载了");
  initPointTreat();
  updatePointStatus();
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
  // border-radius: 12px;
}

.bg-body-norem {
  width: 441px;
  height: 636px;
  background: url("@/assets/pic/body/body3.png") no-repeat center center;
  background-size: cover;
  border-radius: 12px;
  position: relative;
}

.light-ball-item {
  height: 100%;
  width: 100%;
  position: absolute;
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
