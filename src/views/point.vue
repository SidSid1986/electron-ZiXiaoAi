<template>
  <div class="container">
    <div class="point-nav">
      <span>定穴</span>
    </div>
    <div class="point-content">
      <div class="point-content-left">
        <div class="point-content-left-border">
          <div class="content-left-nav">
            <div class="left-nav-title">{{ selectedCase.name || 诊疗方案 }}</div>
            <div class="left-nav-text-box">
              <span class="point-ball"></span>
              <span class="left-nav-text">定穴中</span>
            </div>
          </div>
          <div class="body-content">
            <component
              :is="currentComponent"
              ref="bodyRef"
              :newPlanPoint="newPlanPoint"
              :currentPoint="currentPoint"
            />
          </div>
        </div>
      </div>
      <div class="point-content-right">
        <div class="point-content-right-border">
          <!-- 引入封装的表格组件 -->
          <div class="table-scrooll-content">
            <DragScrollWrapper>
              <PointTable
                :tableData="tableData"
                :selectedIndex="selectedAutoIndex"
                :minBodyHeight="'5vh'"
                :maxBodyHeight="'50vh'"
                :headerHeight="'6vh'"
                :tableWidth="'100%'"
                @row-click="handleTableRowClick"
                @point-status-click="handleTablePointStatusClick"
                @scroll-change="handleTableScrollChange"
              />
            </DragScrollWrapper>
          </div>

          <div class="right-ins">
            <!-- 移动摇杆，将红点制动到指定穴位后，点击下方【使用此穴位】按钮<br /> -->
            将红点制动到指定穴位后，点击下方【使用此穴位】按钮<br />
            当前定穴：{{ currentPoint.name || "请选择穴位" }}
          </div>

          <div class="right-btn">
            <el-button @click="handleCancel" class="use-btn" type="primary"
              >取消订单</el-button
            >
            <el-button
              class="use-btn"
              @click="useCurrentPoint()"
              type="primary"
              :disabled="!currentPoint.id"
              >使用此穴位</el-button
            >
          </div>
        </div>
      </div>
    </div>

    <!-- dialog -->
    <el-dialog v-model="dialogVisible" width="500" :show-close="false">
      <div class="dialog-content">
        <div class="dialog-title">成功</div>
        <div class="dialog-text">定穴完成</div>
      </div>
    </el-dialog>
  </div>
</template>

<script setup>
import {
  ref,
  onMounted,
  computed,
  nextTick,
  onUnmounted,
  inject,
  shallowRef,
  markRaw,
  watch,
} from "vue";
import caseData from "@/data/caseData.json";
import { ElMessage, ElMessageBox, ElLoading } from "element-plus";

import { useRoute, useRouter } from "vue-router";

import PointTable from "@/components/point/PointTable.vue"; // 引入封装的表格组件

import BodyFrontChoose from "@/components/body/BodyFrontChoose.vue";
import BodyBackChoose from "@/components/body/BodyBackChoose.vue";
import LegFrontChoose from "@/components/body/LegFrontChoose.vue";
import LegBackChoose from "@/components/body/LegBackChoose.vue";
import DragScrollWrapper from "@/components/DragScrollWrapper.vue";
import { getCaseList, getCaseListNew, fixedAcupoint, backSafePoint } from "@/api/common";

const $ws = inject("$ws");

const currentComponent = shallowRef(markRaw(BodyBackChoose));

const router = useRouter();
const route = useRoute();

const dialogVisible = ref(false);
const selectedCaseId = ref("");
const selectedCase = ref({});
const tableData = ref([]);
const selectedAutoIndex = ref(0);
const newPlanPoint = ref([]);

// 当前选中的单个穴位
const currentPoint = ref({
  id: "",
  name: "",
  rowIndex: -1,
  pointIndex: -1,
  bodyType: undefined, // 显式初始化bodyType，避免undefined
});

// 1. 全量穴位状态池（存储所有穴位的最新状态）
const allPointsStatus = ref([]);

// 2. 通用过滤方法：根据当前显示的bodyType，过滤全量状态池
const filterNewPlanPointByBodyType = (bodyType) => {
  // 增加空值判断
  if (bodyType === undefined || bodyType === null) return [];
  // 过滤出当前身体部位（bodyType）的所有穴位，保留最新状态
  return allPointsStatus.value.filter((item) => item.bodyType === bodyType);
};

// 3. 初始化/更新全量状态池（每次tableData变化时调用）
const updateAllPointsStatus = () => {
  // 平铺所有组的所有穴位，形成全量列表
  const flatAllPoints = [];
  tableData.value.forEach((row) => {
    row.points.forEach((point) => flatAllPoints.push({ ...point }));
  });
  // 更新全量状态池（覆盖式，保证ID唯一）
  allPointsStatus.value = flatAllPoints;
  console.log("全量穴位状态池更新：", allPointsStatus.value);
};

// 4. 监听tableData变化，自动更新全量状态池和newPlanPoint
// 增加空值判断，避免currentPoint未赋值时访问
watch(
  () => tableData.value,
  () => {
    updateAllPointsStatus();
    // 同步更新newPlanPoint：增加currentPoint空值判断
    if (currentPoint.value && currentPoint.value.bodyType !== undefined) {
      newPlanPoint.value = filterNewPlanPointByBodyType(currentPoint.value.bodyType);
    }
  },
  { deep: true, immediate: true }
);

// 初始化数据：第一个穴位组的第一个穴位设为正在定穴
const initTableData = (plan) => {
  const newPlan = JSON.parse(JSON.stringify(plan));
  // 初始化所有穴位为未定穴
  newPlan.forEach((row) => {
    row.points.forEach((point) => {
      point.status = 0;
    });
  });
  // 第一个穴位组的第一个穴位设为正在定穴
  if (newPlan.length > 0 && newPlan[0].points.length > 0) {
    newPlan[0].points[0].status = 1;
    // 默认选中第一个穴位
    currentPoint.value = {
      ...newPlan[0].points[0],
      rowIndex: 0,
      pointIndex: 0,
    };
    console.log(currentPoint.value);
  }
  return newPlan;
};

const chooseBody = (item) => {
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

const getPoint = (id) => {
  //http请求获取案例列表新版本
  getCaseListNew().then((res) => {
    // console.log(res);
    selectedCase.value = res.data.find((item) => {
      return item.id === id;
    });

    console.log(selectedCase.value);

    //初始化数据
    tableData.value = initTableData(selectedCase.value.plan);
    console.log("初始化后表格数据:", tableData.value);

    //  初始化时根据第一个穴位的bodyType过滤全量状态
    // 增加空值判断
    if (currentPoint.value && currentPoint.value.bodyType !== undefined) {
      newPlanPoint.value = filterNewPlanPointByBodyType(currentPoint.value.bodyType);
    }
    console.log(newPlanPoint.value);
    // 增加空值判断，避免item为undefined
    if (newPlanPoint.value.length > 0) {
      chooseBody(newPlanPoint.value[0]);
    }
  });
};

// 表格行点击事件
const handleTableRowClick = (item, index) => {
  selectedAutoIndex.value = index;
  // 切换选中行的第一个未完成穴位
  const firstUnfinished = item.points.findIndex((p) => p.status === 0);
  if (firstUnfinished > -1) {
    currentPoint.value = {
      ...item.points[firstUnfinished],
      rowIndex: index,
      pointIndex: firstUnfinished,
    };
    // 替换：根据当前穴位的bodyType，过滤全量状态池 → 通用适配所有身体部位
    newPlanPoint.value = filterNewPlanPointByBodyType(currentPoint.value.bodyType);
    chooseBody(item.points[firstUnfinished]);
  }
};

// 表格穴位状态点击事件
const handleTablePointStatusClick = ({ item, rowIndex, point, pointIndex }) => {
  console.log("点击穴位状态:", point.name, point.status);
  //手动切换穴位状态逻辑
  // const newTableData = JSON.parse(JSON.stringify(tableData.value));
  // newTableData[rowIndex].points[pointIndex].status = point.status === 0 ? 1 : 0;
  // tableData.value = newTableData;
};

// 表格滚动变化事件
const handleTableScrollChange = (offset) => {
  console.log("表格滚动位置:", offset);
  // 记录滚动位置或其他逻辑
};

const handleCancel = () => {
  const loading = ElLoading.service({
    lock: true,
    text: "返回中",
    background: "rgba(216, 199, 229, 0.7)",
  });
  stopDrag();
  backSafePoint().then((res) => {
    loading.close();
    localStorage.removeItem("selectedCaseId");
    router.push({
      path: "/main",
    });
  });

  // localStorage.removeItem("selectedCaseId");
  // router.push({
  //   path: "/main",
  // });
};

const startDrag = () => {
  $ws.SendMessage("startDrag", "", (data) => {
    console.log(data);
  });
};
const stopDrag = () => {
  $ws.SendMessage("stopDrag", "", (data) => {
    console.log(data);
  });
};

// 使用当前选中的单个穴位
const useCurrentPoint = () => {
  if (!currentPoint.value.id) {
    ElMessage.warning("请先选择要定穴的穴位");
    return;
  }

  getPointWs();
};

const getPointWs = () => {
  if (!$ws.Status) {
    console.log("WebSocket未连接，请稍候重试");
    return;
  }
  console.log("正在请求连接设备...");

  const sendResult = $ws.SendMessage("getCoord", "", (data) => {
    console.log(data);
    const numArray = data.result.message;
    console.log(numArray);

    if (data.result.status !== 0) {
      ElMessage.error("获取定位数据失败,请检查设备");
      return;
    }

    // 1. 获取当前操作的穴位信息（行/列索引）
    const { rowIndex, pointIndex } = currentPoint.value;
    // 深拷贝数据，避免修改原数据
    const newPlan = JSON.parse(JSON.stringify(tableData.value));

    //  1：点击定穴 → 即时变绿（status=2），状态实时记录，定位数据永久保存
    newPlan[rowIndex].points[pointIndex] = {
      ...newPlan[rowIndex].points[pointIndex],
      status: 2, // 点击后立刻变绿，实时写入数据
      x: numArray.x, // 定位数据独立保存，不被任何操作覆盖
      y: numArray.y,
      z: numArray.z,
      rx: numArray.rx,
      ry: numArray.ry,
      rz: numArray.rz,
    };
    //    newPlan[rowIndex].points[pointIndex] = {
    //   ...newPlan[rowIndex].points[pointIndex],
    //   status: 2, // 点击后立刻变绿，实时写入数据
    //   x: 1, // 定位数据独立保存，不被任何操作覆盖
    //   y: 2,
    //   z: 3,
    //   rx: 4,
    //   ry: 5,
    //   rz: 6,
    // };
    console.log(
      ` 【${newPlan[rowIndex].points[pointIndex].name}】定穴完成，即时变绿（status=2），定位数据已保存`
    );

    // 2. 检查当前行是否还有未完成穴位（仅找status=0，未被激活过的）
    const currentRow = newPlan[rowIndex];
    // 未完成穴位：仅status=0（还没被激活/定穴的）
    const unfinishedPoints = currentRow.points.filter((p) => p.status === 0);
    // 当前行下一个要激活的穴位索引
    const nextInRowIndex = currentRow.points.findIndex((p) => p.status === 0);

    // 存储下一个要激活的穴位信息
    let nextActive = null;

    if (unfinishedPoints.length > 0 && nextInRowIndex > -1) {
      // 情况1：当前行还有未完成穴位 → 即时激活为红（status=1）
      nextActive = {
        rowIndex: rowIndex,
        pointIndex: nextInRowIndex,
        ...newPlan[rowIndex].points[nextInRowIndex],
      };
      //  2：切换即时变红，状态实时记录
      newPlan[rowIndex].points[nextInRowIndex].status = 1;
      console.log(` 当前行还有未完成穴位，【${nextActive.name}】即时变红（status=1）`);
    } else {
      // 情况2：当前行已完成 → 查找下一行第一个未完成穴位（status=0）
      const nextRowIndex = newPlan.findIndex(
        (row, idx) => idx > rowIndex && row.points.some((p) => p.status === 0)
      );

      if (nextRowIndex > -1) {
        // 找到下一行第一个未完成穴位
        const firstUnfinishedInNextRow = newPlan[nextRowIndex].points.findIndex(
          (p) => p.status === 0
        );
        nextActive = {
          rowIndex: nextRowIndex,
          pointIndex: firstUnfinishedInNextRow,
          ...newPlan[nextRowIndex].points[firstUnfinishedInNextRow],
        };
        //  2：切换即时变红，哪怕是同穴位（如风门穴），也实时记录status=1
        newPlan[nextRowIndex].points[firstUnfinishedInNextRow].status = 1;
        selectedAutoIndex.value = nextRowIndex;
        console.log(
          ` 当前行完成，切换下一行【${nextActive.name}】即时变红（status=1），即使是同穴位也强制变红`
        );
      } else {
        // 情况3：所有穴位都已完成 → 无下一个激活穴位，图上保持最后一个穴位的绿色（status=2）
        console.log("  所有穴位定穴完成，图上保持最终绿色状态（status=2）");
        // 收尾逻辑：保存数据、停止拖拽、弹窗跳转

        const loading = ElLoading.service({
          lock: true,
          text: "移动中",
          background: "rgba(216, 199, 229, 0.7)",
        });
        stopDrag();

        fixedAcupoint().then((res) => {
          localStorage.setItem(
            "selectedCase",
            JSON.stringify({
              ...selectedCase.value,
              plan: newPlan,
            })
          );
          loading.close();
          dialogVisible.value = true;
          setTimeout(() => {
            dialogVisible.value = false;
            router.push({ path: "/setting" });
          }, 2000);
        });
      }
    }

    // 3. 更新当前激活穴位，同步到图上渲染（newPlanPoint会跟随currentPoint自动更新）
    if (nextActive) {
      currentPoint.value = nextActive;
      // 同步身体部位显示和图上渲染数据
      chooseBody(nextActive);
      newPlanPoint.value = filterNewPlanPointByBodyType(nextActive.bodyType);
    }

    // 4：所有状态变化（红/绿）实时写入核心数据
    tableData.value = newPlan;
    selectedCase.value.plan = newPlan;
    console.log(" 所有状态/定位数据已实时保存，selectedCase/tableData同步更新");

    // 成功提示
    ElMessage.success(`定穴成功：${newPlan[rowIndex].points[pointIndex].name}`);
  });

  // 指令发送失败处理
  if (!sendResult) {
    console.log("指令发送失败，请检查设备连接");
    return;
  }
};

const fixedAcupointFunc = () => {
  const loading = ElLoading.service({
    lock: true,
    text: "移动中",
    background: "rgba(216, 199, 229, 0.7)",
  });
  fixedAcupoint().then((res) => {
    startDrag();
    loading.close();
  });
};

onMounted(() => {
  console.log("组件挂载了");
  fixedAcupointFunc();

  selectedCaseId.value = route.query.id;
  getPoint(selectedCaseId.value);

  // 初始化全量状态池
  nextTick(() => {
    updateAllPointsStatus();
  });

  window.addEventListener("resize", () => {
    //  表格高度变化时重新计算
    // 表格组件内部已处理resize逻辑
  });
});

onUnmounted(() => {
  stopDrag(); // 组件卸载时停止拖拽
  window.removeEventListener("resize", () => {});
});
</script>

<style scoped lang="scss">
.container {
  box-sizing: border-box;
  background: url("@/assets/pic/backgroundImage.png") no-repeat;
  background-position: center center;
  background-size: 100% 100%;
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
    background-color: #c293d5;

    span {
      font-size: 30px;
      font-weight: bold;
      color: #fff;
    }
  }

  .point-content {
    box-sizing: border-box;
    width: 100%;
    height: 90vh;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 0 4vh;

    .point-content-left {
      box-sizing: border-box;
      width: 30%;
      height: 100%;
      height: 86vh;

      .point-content-left-border {
        box-sizing: border-box;
        width: 100%;
        height: 100%;
        border-radius: 20px;
        overflow: hidden;
        border: 1px solid #ffffff;

        .content-left-nav {
          box-sizing: border-box;
          display: flex;
          align-items: center;
          justify-content: space-between;
          background-color: #c293d5;
          height: 8vh;
          padding: 0 20px;

          .left-nav-title {
            font-size: 24px;
            font-weight: bold;
            color: #fff;
            height: 8vh;
            line-height: 8vh;
          }

          .left-nav-text-box {
            height: 8vh;
            min-width: 25%;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-direction: row;

            .point-ball {
              width: 20px;
              height: 20px;
              border-radius: 50%;
              background-color: #58c08d;
              margin-right: 10px;
            }

            .left-nav-text {
              height: 3vh;
              line-height: 3vh;
              font-size: 20px;
              font-weight: bold;
              color: #fff;
            }
          }
        }

        .body-content {
          box-sizing: border-box;
          width: 100%;
          height: 80vh;
          display: flex;
          align-items: center;
          justify-content: center;
        }
      }
    }

    .point-content-right {
      box-sizing: border-box;
      width: 66%;
      height: 100%;
      height: 86vh;

      .point-content-right-border {
        box-sizing: border-box;
        width: 100%;
        height: 100%;
        border-radius: 20px;
        overflow: hidden;
        background-color: #ffffff;

        .right-ins {
          height: auto;
          min-height: 6vh;
          line-height: 1.5;
          font-size: 18px;
          color: #511d6a;
          background: #f3eef4;
          padding: 10px 20px;
          text-align: center;
        }

        .right-btn {
          margin-top: 20px;
          height: 8vh;
          background: #ffffff;
          padding: 0 18px;
          text-align: center;
          display: flex;
          flex-direction: row;
          justify-content: center;
          align-items: center;
        }

        :deep(.use-btn) {
          width: 140px;
          height: 50px;
          font-size: 18px;
          font-weight: bold;
          border-radius: 40px;
          margin: 0 100px;
          --el-button-text-color: #fff;
          --el-button-bg-color: #af7dc4;
          --el-button-border-color: #af7dc4;
          --el-button-hover-text-color: #fff;
          --el-button-hover-bg-color: #9a6cb8;
          --el-button-hover-border-color: #9a6cb8;
          --el-button-active-text-color: #fff;
          --el-button-active-bg-color: #8a5ca0;
          --el-button-active-border-color: #8a5ca0;

          &:disabled {
            --el-button-bg-color: #ccc;
            --el-button-border-color: #ccc;
            cursor: not-allowed;
          }
        }
      }
    }
  }
}

// Dialog 样式
:deep(.el-dialog__body) {
  text-align: center;
  padding: 30px 20px !important;
  background-color: #d4bfe1;
}

.dialog-content {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: flex-start;
  height: 15vh;

  .dialog-title {
    font-size: 40px;
    font-weight: bold;
    color: #511d6a;
    margin-bottom: 40px;
  }

  .dialog-text {
    font-size: 24px;
    font-weight: 500;
    color: #4c1c64;
    margin-bottom: 20px;
  }
}

:deep(.el-dialog) {
  border-radius: 20px;
  --el-dialog-bg-color: #d4bfe1 !important;
}

:deep(.el-dialog__close) {
  color: #ffffff;
}

:deep(.el-dialog__headerbtn):hover .el-dialog__close {
  color: #ffffff !important;
}

// 隐藏滚动条
::-webkit-scrollbar {
  display: none;
}

* {
  scrollbar-width: none;
  -ms-overflow-style: none;
  touch-action: pan-y;
  margin: 0;
  padding: 0;
  font-family: "Microsoft YaHei", sans-serif;
  box-sizing: border-box !important;
}
</style>
