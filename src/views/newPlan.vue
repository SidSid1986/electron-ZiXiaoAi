<!--
 * @Author: Sid Li
 * @Date: 2025-12-12 14:38:40
 * @LastEditors: Sid Li
 * @LastEditTime: 2026-01-30 16:28:20
 * @FilePath: \ZiXiaoAi-build-new-1-26\src\views\newPlan.vue
 * @Description: 新增灸方页面  
-->
<template>
  <div class="container">
    <div class="point-nav">
      <span class="plan-name">{{ name }}</span>
    </div>
    <div class="point-content">
      <div class="point-content-left">
        <div class="left-img">
          <component :is="currentComponent" ref="bodyRef" :newPlanPoint="newPlanPoint" />
        </div>
      </div>
      <div class="point-content-right">
        <div class="right-content">
          <div class="table-nav">
            <el-button @click="handleAdd" class="add-btn" type="primary">新增</el-button>
          </div>
          <div class="table-content">
            <div class="table-header">
              <div class="header-item header-item-name">灸法</div>
              <div class="header-item header-item-time">时长</div>
              <div class="header-item header-item-point">穴位</div>
              <div class="header-item header-item-option">操作</div>
            </div>

            <!-- 外层容器：限制高度 + 隐藏滚动条 -->
            <div
              class="table-data"
              @mousedown="handleRightDragStart"
              @mouseup="handleRightDragEnd"
              @mouseleave="handleRightDragEnd"
              @mousemove="handleRightDragMove"
              @wheel="handleRightWheel"
            >
              <!-- 内层容器：实际滚动内容（添加transform实现拖拽滚动） -->
              <div
                class="table-data-content"
                :style="{
                  transform: `translateY(${rightDragOffset}px)`,
                  transition: rightIsDragging
                    ? 'none'
                    : 'transform 0.2s cubic-bezier(0.25, 0.1, 0.25, 1)',
                }"
              >
                <div
                  class="table-line"
                  v-for="(item, index) in tableData"
                  :key="index"
                  @click="selectLine(item)"
                >
                  <div class="table-item table-item-name">{{ item.chooseName }}</div>
                  <div class="table-item table-item-time">{{ item.time }}</div>
                  <div class="table-item table-item-point">
                    <span class="point-item" v-for="area in item.points" :key="area">
                      {{ area.name }}
                    </span>
                  </div>

                  <div class="table-item table-item-option">
                    <el-button
                      @click.stop="handleEdit(item, index)"
                      class="edit-btn"
                      type="primary"
                      >编辑</el-button
                    >
                    <el-button
                      @click.stop="handleDelete(item, index)"
                      class="delete-btn"
                      type="danger"
                      >删除</el-button
                    >
                  </div>
                </div>
              </div>
            </div>
          </div>

          <div class="table-foot">
            <el-button @click="handleCancel" class="cancel-btn" type="primary"
              >取消</el-button
            >
            <el-button class="save-btn" type="primary" @click="handleSave"
              >保存</el-button
            >
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, nextTick, onUnmounted } from "vue";
import caseData from "@/data/caseData.json";
// import pointData from "@/data/pointData.json";
import { useRoute, useRouter } from "vue-router";
import BodyFrontChoose from "@/components/body/BodyFrontChoose.vue";
import BodyBackChoose from "@/components/body/BodyBackChoose.vue";
import LegFrontChoose from "@/components/body/LegFrontChoose.vue";
import LegBackChoose from "@/components/body/LegBackChoose.vue";
import { addPlan, updatePlan, addPlanNew, updatePlanNew } from "@/api/common.js";
import { ElMessageBox } from "element-plus";

const router = useRouter();

const bodyRef = ref(null);
const currentComponent = shallowRef(markRaw(BodyBackChoose));

// 拖拽滚动状态
const rightIsDragging = ref(false);
const rightStartY = ref(0);
const rightDragOffset = ref(0);
const rightLastY = ref(0);
const rightVelocity = ref(0);
const rightInertiaTimer = ref(null);
const rightContentHeight = ref(0); // 内容总高度
const rightContainerHeight = ref(0); // 容器可视高度
const rightMaxOffset = ref(0); // 最大滚动偏移（底部边界）

// 页面数据
const name = ref("");
const tableData = ref([]);
const newPlanPoint = ref([]);
const newPointType = ref(0);

const selectLine = (item) => {
  console.log(item);

  item.points.forEach((point) => {
    point.status = 1;
  });
  newPlanPoint.value = item.points;

  chooseBody(item);
};

const chooseBody = (item, index) => {
  switch (item.bodyType) {
    case 0:
      currentComponent.value = markRaw(BodyFrontChoose);
      break;
    case 1:
      currentComponent.value = markRaw(LegFrontChoose);
      break;
    case 2:
      currentComponent.value = markRaw(BodyBackChoose);
      break;
    case 3:
      currentComponent.value = markRaw(LegBackChoose);
      break;
    default:
      break;
  }
};

// 清空选中状态的方法
const clearSelectedPoints = () => {
  localStorage.removeItem("newPlan");
};

const handleCancel = () => {
  // 清空选中状态
  clearSelectedPoints();
  newPlanPoint.value = [];

  //重置pointData
  // console.log(pointData);
  // localStorage.setItem("pointData", JSON.stringify(pointData));

  router.push("/plan");
};

const handleAdd = () => {
  newPointType.value = 1;
  localStorage.setItem("newPointType", JSON.stringify(newPointType.value));
  router.push("/chooseType");
};

const handleSave = () => {
  // 保存选中的穴位
  const plan = JSON.parse(localStorage.getItem("newPlanArr")) || [];
  const planName = JSON.parse(localStorage.getItem("newPlanName")) || {};

  //所有穴位status设置为0
  plan.forEach((item) => {
    item.points.forEach((point) => {
      point.status = 0;
    });
  });
  console.log(plan);

  if (localStorage.getItem("newPlanType") == 2) {
    let data = {
      name: planName.name,
      isReady: planName.isReady,
      plan: plan,
    };

    console.log(data);

    // updatePlan(planName.uuid_id, data).then((res) => {
    //   ElMessage.success("方案保存成功！");
    //   router.push("/plan");
    // });

    // 更新灸方新版测试
    updatePlanNew(planName.id, data).then((res) => {
      ElMessage.success("方案保存成功！");
      router.push("/plan");
    });
  } else {
    let data = {
      name: planName.name,
      isReady: planName.isReady,
      plan: plan,
    };

    console.log(data);

    // addPlan(data).then((res) => {
    //   ElMessage.success("方案保存成功！");
    //   router.push("/plan");
    // });

    // 新增灸方新版测试
    addPlanNew(data).then((res) => {
      ElMessage.success("方案保存成功！");
      router.push("/plan");
    });
  }
};

// 删除方案
const handleDelete = (item, index) => {
  ElMessageBox.confirm("确认删除该方案吗？", "删除确认", {
    confirmButtonText: "确定",
    cancelButtonText: "取消",
    type: "warning",
  }).then(() => {
    // 删除逻辑
    tableData.value.splice(index, 1);
    ElMessage.success("删除成功");
    //刷新localStorage
    localStorage.setItem("newPlanArr", JSON.stringify(tableData.value));

    //删除以后刷新点位显示
    // const newPlanArr = JSON.parse(localStorage.getItem("newPlanArr")) || [];
    // newPlanArr[0].points.forEach((point) => {
    //   point.status = 1;
    // });
    // newPlanPoint.value = newPlanArr[0].points;
    // chooseBody(newPlanArr[0]);
    treateShowPoint();
  });
};

// 编辑方案
const handleEdit = (item, index) => {
  // 编辑逻辑
  console.log(item, index);
  newPointType.value = 2;
  localStorage.setItem("newPointType", JSON.stringify(newPointType.value));
  localStorage.setItem("newPlan", JSON.stringify(item));
  router.push("/chooseType");
};
// 更新最大滚动偏移
const updateRightMaxOffset = () => {
  if (rightContentHeight.value <= rightContainerHeight.value) {
    rightMaxOffset.value = 0;
    rightDragOffset.value = 0; // 内容不足时重置偏移
  } else {
    rightMaxOffset.value = rightContainerHeight.value - rightContentHeight.value;
  }
};

// 初始化高度
const initRightHeight = () => {
  nextTick(() => {
    const rightContainer = document.querySelector(".table-data");
    const rightContent = document.querySelector(".table-data-content");
    if (rightContainer && rightContent) {
      // 获取容器可视高度
      rightContainerHeight.value = rightContainer.clientHeight;
      // 获取内容总高度
      rightContentHeight.value = rightContent.offsetHeight;
      // 计算滚动边界
      updateRightMaxOffset();
    }
  });
};

// 拖拽开始
const handleRightDragStart = (e) => {
  // 内容不足时不触发拖拽
  if (rightContentHeight.value <= rightContainerHeight.value) return;

  rightIsDragging.value = true;
  rightStartY.value = e.clientY;
  rightLastY.value = e.clientY;
  rightVelocity.value = 0;

  // 样式优化
  document.body.style.cursor = "grabbing";
  document.body.style.userSelect = "none";

  // 清除原有惯性定时器
  if (rightInertiaTimer.value) clearInterval(rightInertiaTimer.value);
};

// 拖拽中
const handleRightDragMove = (e) => {
  if (!rightIsDragging.value) return;
  if (rightContentHeight.value <= rightContainerHeight.value) return;

  const currentY = e.clientY;
  const moveY = currentY - rightLastY.value;
  rightLastY.value = currentY;

  // 计算速度（用于惯性滚动）
  rightVelocity.value = moveY * 0.5;

  // 计算新偏移 + 边界限制（0：顶部，maxOffset：底部）
  let newOffset = rightDragOffset.value + moveY;
  newOffset = Math.max(rightMaxOffset.value, Math.min(0, newOffset));
  rightDragOffset.value = newOffset;
};

// 拖拽结束
const handleRightDragEnd = () => {
  rightIsDragging.value = false;

  // 恢复样式
  document.body.style.cursor = "grab";
  document.body.style.userSelect = "auto";

  // 内容不足时不触发惯性
  if (rightContentHeight.value <= rightContainerHeight.value) return;

  // 速度足够时触发惯性滚动
  if (Math.abs(rightVelocity.value) > 1) {
    startRightInertiaScroll();
  }
};

// 惯性滚动
const startRightInertiaScroll = () => {
  // 清除原有定时器
  if (rightInertiaTimer.value) clearInterval(rightInertiaTimer.value);

  rightInertiaTimer.value = setInterval(() => {
    // 速度衰减（模拟惯性）
    rightVelocity.value *= 0.92;

    // 计算新偏移 + 边界限制
    let newOffset = rightDragOffset.value + rightVelocity.value;
    newOffset = Math.max(rightMaxOffset.value, Math.min(0, newOffset));
    rightDragOffset.value = newOffset;

    // 速度过小时停止惯性
    if (Math.abs(rightVelocity.value) < 0.5) {
      clearInterval(rightInertiaTimer.value);
    }
  }, 16); // 60fps
};

// 滚轮事件（兼容鼠标滚轮）
const handleRightWheel = (e) => {
  if (rightContentHeight.value <= rightContainerHeight.value) {
    e.preventDefault();
    return;
  }

  e.preventDefault(); // 阻止默认滚动
  const scrollStep = Math.abs(e.deltaY) > 100 ? 50 : 30; // 滚轮步长

  // 计算新偏移 + 边界限制
  let newOffset = rightDragOffset.value + (e.deltaY > 0 ? -scrollStep : scrollStep);
  newOffset = Math.max(rightMaxOffset.value, Math.min(0, newOffset));
  rightDragOffset.value = newOffset;
};

//默认处理显示点位
const treateShowPoint = () => {
  const newPlanArr = JSON.parse(localStorage.getItem("newPlanArr")) || [];

  if (newPlanArr.length > 0) {
    console.log("进入newPlan");
    newPlanArr[0].points.forEach((point) => {
      point.status = 1;
    });
    newPlanPoint.value = newPlanArr[0].points;
    console.log(newPlanArr[0]);
    chooseBody(newPlanArr[0]);
  }
  if (newPlanArr.length == 0) {
    console.log("newPlanArr长度为0");
    // 初始化默认显示点位
    const newPlanArr = [
      {
        bodyType: 2,
      },
    ];
    chooseBody(newPlanArr[0]);
  }

  tableData.value = newPlanArr;
};

// 页面初始化
onMounted(() => {
  // 获取灸方名称
  // const newPlan = JSON.parse(localStorage.getItem("newPlan"));
  const newPlanName = JSON.parse(localStorage.getItem("newPlanName"));
  name.value = newPlanName.name;

  //初始表格数据
  // const newPlanArr = JSON.parse(localStorage.getItem("newPlanArr")) || [];

  // if (newPlanArr.length > 0) {
  //   console.log("进入newPlan");
  //   newPlanArr[0].points.forEach((point) => {
  //     point.status = 1;
  //   });
  //   newPlanPoint.value = newPlanArr[0].points;
  //   chooseBody(newPlanArr[0]);
  // }

  // tableData.value = newPlanArr;
  treateShowPoint();

  // 初始化高度（延迟确保DOM渲染完成）
  setTimeout(() => {
    initRightHeight();
  }, 100);

  // 监听窗口大小变化，重新计算高度
  window.addEventListener("resize", initRightHeight);
});

// 组件卸载：清理定时器和事件监听
onUnmounted(() => {
  if (rightInertiaTimer.value) clearInterval(rightInertiaTimer.value);
  window.removeEventListener("resize", initRightHeight);
});
</script>

<style scoped lang="scss">
.container {
  box-sizing: border-box;
  background: #e3daec;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  width: 100vw;
  height: 100vh;
  margin: 0;
  padding: 0;
  padding-top: 4vh;

  .point-nav {
    box-sizing: border-box;
    width: 100%;
    height: 6vh;
    display: flex;
    align-items: center;
    justify-content: center;
    background-color: #e3daec;

    .plan-name {
      font-size: 28px;
      font-weight: bold;
      color: #693098;
    }
  }

  .point-content {
    box-sizing: border-box;
    width: 100%;
    height: 90vh;
    display: flex;
    align-items: center;
    justify-content: center;

    .point-content-left {
      box-sizing: border-box;
      width: 35%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;

      padding: 5vh 0;

      .left-img {
        box-sizing: border-box;
        width: 100%;
        height: 100%;
        display: flex;
        align-items: center;
        justify-content: center;

        background-color: #fff;
        border-radius: 12px;

        img {
          width: 480px;
          height: 800px;
        }
      }
    }

    .point-content-right {
      box-sizing: border-box;
      width: 65%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;

      padding: 5vh;

      .right-content {
        box-sizing: border-box;
        width: 100%;
        height: 100%;
        display: flex;
        align-items: center;
        flex-direction: column;
        justify-content: flex-start;

        background-color: #fff;
        border-radius: 12px;

        .table-nav {
          box-sizing: border-box;
          width: 100%;
          height: 10vh;
          display: flex;
          align-items: center;
          flex-direction: row;
          justify-content: flex-end;

          padding-right: 20px;
        }

        .table-content {
          box-sizing: border-box;
          width: 100%;
          height: 60vh;

          display: flex;
          align-items: center;
          flex-direction: column;
          justify-content: flex-start;

          .table-header {
            box-sizing: border-box;
            width: 100%;
            height: 6vh;
            display: flex;
            align-items: center;
            flex-direction: row;
            justify-content: space-between;

            background-color: #b487c6;
            border-radius: 12px 12px 0 0;

            .header-item {
              font-size: 24px;
              font-weight: bold;
              color: #fff;
              height: 6vh;
              line-height: 6vh;
              width: 100%;
              text-align: center;
            }

            .header-item-name {
              width: 20%;
            }
            .header-item-time {
              width: 10%;
            }
            .header-item-point {
              width: 45%;
            }
            .header-item-option {
              width: 25%;
            }
          }

          .table-data {
            box-sizing: border-box;
            width: 100%;
            height: 54vh;
            display: flex;
            flex-direction: column;
            justify-content: flex-start;

            overflow: hidden;
            position: relative;
            cursor: grab;
            -webkit-tap-highlight-color: transparent;

            &:active {
              cursor: grabbing;
            }

            // 滚动内容容器
            .table-data-content {
              will-change: transform; // 性能优化
              width: 100%;
            }

            .table-line {
              box-sizing: border-box;
              width: 100%;
              height: 6vh;
              display: flex;
              align-items: center;
              flex-direction: row;
              justify-content: space-between;

              .table-item {
                box-sizing: border-box;
                font-size: 24px;
                font-weight: bold;
                color: #693098;
                height: 6vh;
                line-height: 6vh;
                width: 100%;
                text-align: center;
                display: flex;
                flex-direction: row;
                justify-content: center;
                align-items: center;
              }

              .table-item-name {
                width: 20%;
              }
              .table-item-time {
                width: 10%;
              }
              .table-item-point {
                width: 45%;
                .point-item {
                  margin: 0 12px;
                }
              }
              .table-item-option {
                width: 25%;
              }
            }
          }
        }

        .table-foot {
          box-sizing: border-box;
          width: 100%;
          height: 10vh;
          display: flex;
          align-items: center;
          flex-direction: row;
          justify-content: center;
          background-color: #f9fbf8;
          border-top: 1px solid #d9d9d9;
          border-radius: 0 0 12px 12px;
        }
      }
    }
  }
}

// 隐藏所有浏览器的滚动条
::-webkit-scrollbar {
  display: none;
}

* {
  scrollbar-width: none;
  /* Firefox */
  -ms-overflow-style: none;
  /* IE/Edge */
  touch-action: pan-y;
  margin: 0;
  padding: 0;
  font-family: "Microsoft YaHei", sans-serif;
}

// 按钮样式优化
:deep(.add-btn) {
  width: 80px;
  height: 50px;
  font-size: 24px;
  border-radius: 12px;
  --el-button-text-color: #fff;
  --el-button-bg-color: #af7dc4;
  --el-button-border-color: #af7dc4;
  --el-button-hover-text-color: #fff;
  --el-button-hover-bg-color: #9a6cb8;
  --el-button-hover-border-color: #9a6cb8;
  --el-button-active-text-color: #fff;
  --el-button-active-bg-color: #8a5ca0;
  --el-button-active-border-color: #8a5ca0;
}

:deep(.cancel-btn) {
  margin: 0 120px;
  width: 120px;
  height: 50px;
  font-size: 24px;
  border-radius: 12px;
  --el-button-text-color: #511d6a;
  --el-button-bg-color: #e5dfed;
  --el-button-border-color: #f3f0f5;
  --el-button-hover-text-color: #511d6a;
  --el-button-hover-bg-color: #e5dfed;
  --el-button-hover-border-color: #e5dfed;
  --el-button-active-text-color: #511d6a;
  --el-button-active-bg-color: #d8cfe5;
  --el-button-active-border-color: #d8cfe5;
}

:deep(.save-btn) {
  margin: 0 120px;
  width: 120px;
  height: 50px;
  font-size: 24px;
  border-radius: 12px;
  --el-button-text-color: #fff;
  --el-button-bg-color: #af7dc4;
  --el-button-border-color: #af7dc4;
  --el-button-hover-text-color: #fff;
  --el-button-hover-bg-color: #9a6cb8;
  --el-button-hover-border-color: #9a6cb8;
  --el-button-active-text-color: #fff;
  --el-button-active-bg-color: #8a5ca0;
  --el-button-active-border-color: #8a5ca0;
}

:deep(.edit-btn) {
  width: 70px;
  height: 40px;
  font-size: 16px;
  margin-right: 10px;
  border-radius: 12px;
  --el-button-text-color: #6a3a8a;
  --el-button-bg-color: #eee8f0;
  --el-button-border-color: #eee8f0;
  --el-button-hover-text-color: #6a3a8a;
  --el-button-hover-bg-color: #e0d7e3;
  --el-button-hover-border-color: #e0d7e3;
  --el-button-active-text-color: #6a3a8a;
  --el-button-active-bg-color: #d2c6d6;
  --el-button-active-border-color: #d2c6d6;
}

:deep(.delete-btn) {
  width: 70px;
  height: 40px;
  font-size: 16px;
  border-radius: 12px;
  --el-button-text-color: #9b5b5b;
  --el-button-bg-color: #fdf0ec;
  --el-button-border-color: #fdf0ec;
  --el-button-hover-text-color: #9b5b5b;
  --el-button-hover-bg-color: #f4e0d8;
  --el-button-hover-border-color: #f4e0d8;
  --el-button-active-text-color: #9b5b5b;
  --el-button-active-bg-color: #ebd0c4;
  --el-button-active-border-color: #ebd0c4;
}
</style>
