<template>
  <div class="container">
    <div class="point-content">
      <div class="point-content-left">
        <div class="point-content-left-border">
          <div class="content-left-nav">
            <div class="left-nav-title">{{ selectedCase.name || 诊疗方案 }}</div>
            <!-- 治疗中：未结束 + 非暂停状态 -->
            <div v-if="!isTreatmentEnded && !isPsuse" class="left-nav-text-box">
              <span class="point-ball"></span>
              <span class="left-nav-text">治疗中 </span>
            </div>

            <!-- 暂停中：未结束 + 暂停状态 -->
            <div v-if="!isTreatmentEnded && isPsuse" class="left-nav-text-box">
              <span class="point-ball-red"></span>
              <span class="left-nav-text">暂停中 </span>
            </div>

            <!-- 可治疗结束状态 -->
            <div v-if="isTreatmentEnded" class="left-nav-text-box">
              <span class="point-ball-gray"></span>
              <span class="left-nav-text">已结束 </span>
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
          <div class="tool-bar">
            <el-button class="end-btn demo-btn" @click="refreshNormal" type="warning"
              >正常模式</el-button
            >
            <el-button class="end-btn demo-btn" @click="switchDemoMode" type="warning"
              >演示模式（8秒）</el-button
            >
            <!-- 温度图标 -->
            <img
              src="@/assets/pic/temperature.png"
              alt="温度"
              class="control-icon"
              @click="openTempModal"
            />

            <!-- 音量图标 -->
            <img
              src="@/assets/pic/volume.png"
              alt="音量"
              class="control-icon"
              @click="openVolumeModal"
            />

            <!-- 音乐图标 -->
            <img
              src="@/assets/pic/music.png"
              alt="音乐"
              class="control-icon music-icon"
              :class="{ rotating: isMusicPlaying }"
              @click="openMusicPlayer"
            />
            <!-- 引入三个组件 -->
            <TemperatureModal ref="tempModalRef" @update:temperature="handleTempUpdate" />

            <VolumeModal
              ref="volumeModalRef"
              :initial-volume="currentVolume"
              @update:volume="handleVolumeUpdate"
            />

            <MusicPlayer
              ref="musicPlayerRef"
              @update:playing="handlePlayingUpdate"
              @update:currentSong="handleCurrentSongUpdate"
              @update:volume="handleMusicVolumeUpdate"
            />
          </div>
          <div class="swiper-content">
            <TreatSwiper
              ref="treatSwiperRef"
              @swiperChange="handleSwiperChange"
              @updateSwiperData="handleUpdateSwiperData"
              :swiperData="tableData"
              :activeIndex="testIndex"
              :isTreating="isTreating"
              @countdownEnd="countdownEnd"
              @pauseEdit="pauseEdit"
              :isDemoMode="isDemoMode"
            />
          </div>
          <div class="btn-content">
            <!-- 暂停/继续按钮：治疗未结束时显示 -->
            <el-button
              v-if="!isPsuse && hasTreatmentStarted && !isTreatmentEnded"
              class="end-btn"
              @click="pauseTreat"
              type="primary"
              >暂停</el-button
            >
            <el-button
              v-if="isPsuse && hasTreatmentStarted && !isTreatmentEnded"
              class="end-btn"
              @click="continueTreat"
              type="primary"
              >继续</el-button
            >
            <!-- 结束按钮：仅在治疗未结束时显示  -->
            <el-button
              v-if="hasTreatmentStarted && !isTreatmentEnded"
              class="end-btn"
              @click="endTreat"
              type="primary"
              >结束</el-button
            >
            <!-- 返回定穴按钮：仅在治疗结束后显示 -->
            <el-button
              v-if="hasTreatmentStarted && isTreatmentEnded"
              class="end-btn"
              @click="backPoint"
              type="primary"
              >返回定穴</el-button
            >
            <!-- 重新启动按钮：仅在治疗结束后显示 -->
            <el-button
              v-if="hasTreatmentStarted && isTreatmentEnded"
              class="end-btn"
              @click="restartTreat"
              type="primary"
              >重新启动</el-button
            >
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import {
  ref,
  onMounted,
  watch,
  nextTick,
  computed,
  onUnmounted,
  shallowRef,
  markRaw,
  inject,
} from "vue";
import {
  execMox,
  execMoxStop,
  execMoxPause,
  startAspirated,
  stopAspirated,
  execMoxRun,
  fixedAcupoint,
} from "@/api/common.js";
import caseData from "@/data/caseData.json";
import { ElMessage, ElMessageBox, ElLoading } from "element-plus";
import { useRoute, useRouter } from "vue-router";
import TreatSwiper from "@/components/TreatSwiper.vue";
import TemperatureModal from "@/components/TemperatureModal.vue";
import VolumeModal from "@/components/VolumeModal.vue";
import MusicPlayer from "@/components/MusicPlayer.vue";
import BodyPic from "@/assets/pic/body/body0.png";
import LegPic from "@/assets/pic/body/body1.png";

import BodyFront from "@/components/body/BodyFront.vue";
import BodyBack from "@/components/body/BodyBack.vue";
import LegFront from "@/components/body/LegFront.vue";
import LegBack from "@/components/body/LegBack.vue";
const currentComponent = shallowRef(markRaw(BodyBack));

const isReciprocating = ref(false); // 仅标记是否是往复灸，无定时器
const cachedReciprocatePoints = ref([]); // 缓存往复灸数组（供后续发送用）

const $ws = inject("$ws");
const isDemoMode = ref(false);

// 组件引用
const tempModalRef = ref(null);
const volumeModalRef = ref(null);
const musicPlayerRef = ref(null);

// 状态管理
const currentTemp = ref(23);
const currentVolume = ref(5); // 全局音量（同步到音乐播放器）
const isMusicPlaying = ref(false);
const currentPlayingSong = ref({ name: "暂无音乐", url: "" });

// 判断是否为Electron环境（仅在父组件做一次判断）
const isElectronEnv = ref(false);
try {
  isElectronEnv.value = !!window.process?.type === "renderer";
} catch (e) {
  isElectronEnv.value = false;
}

const router = useRouter();

// 状态
const isTreating = ref(false); // 是否正在治疗（控制倒计时启动）
const isPsuse = ref(true); // 默认暂停，确保初始能看到继续按钮
const hasTreatmentStarted = ref(false); // 标记治疗是否已开始（控制按钮显示）
const isTreatmentEnded = ref(false); // 标记治疗是否被手动结束

// 响应式变量
const picType = ref(-1);
const picUrl = ref("");
const selectedCaseId = ref("");
const selectedCase = ref({});
const tableData = ref([]); //单个穴位数组
const selectedObj = ref({});
const testIndex = ref(-1);
const treatSwiperRef = ref(null);
const swiperInstance = ref(null);
const wsCommandArray = ref([]);
const newPlanPoint = ref([]);
const currentPoint = ref({}); // 当前选中的单个穴位

// 判断是否还有未完成的穴位
// 判断是否还有未完成的单元（原穴位判断改为单元判断）
const hasUnfinishedPoints = computed(() => {
  return tableData.value.some((group) => group.status !== 2);
});

// 选择身体组件（适配单个穴位的bodyType）
const chooseBody = (pointItem) => {
  if (!pointItem) return;
  switch (pointItem.bodyType) {
    case 0:
      currentComponent.value = markRaw(BodyFront);
      break;
    case 1:
      currentComponent.value = markRaw(LegFront);
      break;
    case 2:
      currentComponent.value = markRaw(BodyBack);
      break;
    case 3:
      currentComponent.value = markRaw(LegBack);
      break;
    default:
      break;
  }
};

const generateWsCommandArray = (flatPoints) => {
  if (!Array.isArray(flatPoints)) return [];

  const DEFAULT_HEIGHT = 60; // 固定高度，不再动态解析
  const DEFAULT_REP_TIME = 9; // 默认重复次数

  // 坐标转换：如需将输入坐标转换为设备坐标，在此实现变换逻辑
  const coordTransform = (point) => {
    if (!point) return { x: null, y: null, z: null };
    const { x, y, z } = point;
    return {
      x: x == null ? null : x,
      y: y == null ? null : y,
      z: z == null ? null : z,
    };
  };

  // 按 treatType 分组处理点数据
  const groups = new Map();
  for (const p of flatPoints) {
    const tt = p.treatType == null ? 0 : p.treatType;
    if (!groups.has(tt)) groups.set(tt, []);
    groups.get(tt).push(p);
  }

  const result = [];
  // 遍历每组数据生成指令对象
  for (const [treatType, pts] of groups.entries()) {
    if (!Array.isArray(pts) || pts.length === 0) continue;

    // height 固定为默认值50，删除所有动态解析逻辑
    const height = DEFAULT_HEIGHT;
    // 重复次数保持默认值9
    const repTime = DEFAULT_REP_TIME;

    // 优先取isActive为true的点作为point1，否则取第一个点
    let point1Raw = pts.find((p) => p.isActive === true) ?? pts[0];
    // 取除point1外的另一个点作为point2，无则为null
    let point2Raw = pts.find((p) => p !== point1Raw) ?? null;

    const point1 = coordTransform(point1Raw);
    const point2 = point2Raw ? coordTransform(point2Raw) : null;

    result.push({
      treatType,
      height,
      repTime,
      point1,
      point2,
    });
  }

  return result;
};

// 父组件 - flattenPlanData函数（保留分组，不平铺）
const flattenPlanData = (planList) => {
  if (!Array.isArray(planList)) return [];

  // 遍历每个plan分组，保留分组结构，增强字段
  return planList.map((groupItem, groupIndex) => {
    const {
      points = [],
      treatType,
      chooseName,
      time,
      bodyType: groupBodyType,
      planId,
    } = groupItem;

    // 计算分组时长（秒），保留原有时间转换逻辑
    const timeInSeconds = (parseInt(time) || 1) * 60;
    const minutes = Math.floor(timeInSeconds / 60)
      .toString()
      .padStart(2, "0");
    const seconds = (timeInSeconds % 60).toString().padStart(2, "0");
    const time1 = `00:${minutes}:${seconds}`; // 激活项显示格式
    const time2 = `${minutes}:${seconds}`; // 非激活项显示格式

    // 为分组内的每个穴位增强字段（保留原有逻辑）
    const enhancedPoints = points.map((pointItem, pointIndex) => {
      const ensuredId =
        pointItem.id ?? `${planId ?? groupIndex}-${pointIndex}-${pointItem.name}`;
      const uniqueId = `${chooseName}-${groupIndex}-${pointIndex}-${(
        pointItem.name || ""
      ).replace(/\s+/g, "")}`;

      return {
        ...pointItem,
        id: ensuredId,
        treatType,
        chooseName,
        time: timeInSeconds, // 继承分组时长
        bodyType: pointItem.bodyType || groupBodyType,
        point: pointItem.name,
        status: 0, // 0未开始 1运行中 2已完成
        isActive: false,
        uniqueId,
        time1,
        time2,
      };
    });

    // 每个分组作为一个独立项，包含：分组信息 + 增强后的穴位列表 + 分组级状态/时间
    return {
      groupId: `group-${groupIndex}`, // 分组唯一标识
      groupIndex,
      treatType,
      chooseName,
      time: timeInSeconds,
      time1,
      time2,
      bodyType: groupBodyType,
      planId,
      points: enhancedPoints, // 该分组下的所有穴位
      status: 0, // 分组级状态：0未开始 1运行中 2已完成
      isActive: false, // 分组是否激活
      // 新增：标记分组内的穴位数量，方便后续处理
      pointCount: enhancedPoints.length,
    };
  });
};

// 获取穴位数据
const getPoint = () => {
  isReciprocating.value = false;
  cachedReciprocatePoints.value = [];

  selectedCase.value = JSON.parse(localStorage.getItem("selectedCase"));
  if (
    !selectedCase.value ||
    !selectedCase.value.plan ||
    selectedCase.value.plan.length === 0
  ) {
    ElMessage.error("未找到有效穴位方案");
    return;
  }

  // 1. 处理为分组单元数组（核心：保留单元结构）
  const planList = selectedCase.value.plan;
  const groupUnitList = flattenPlanData(planList);
  if (groupUnitList.length === 0) {
    ElMessage.error("未找到有效治疗单元");
    return;
  }

  // 2. 初始化「第一个分组单元」（整组激活）
  const firstGroupUnit = groupUnitList[0];
  firstGroupUnit.status = 1;
  firstGroupUnit.isActive = true;
  const firstShowPoint = firstGroupUnit.points[0];
  firstShowPoint.status = 1;
  firstShowPoint.isActive = true;
  // 其余穴位标为未开始（仅展示第一个）
  firstGroupUnit.points.forEach((p, idx) => {
    if (idx > 0) {
      p.status = 0;
      p.isActive = false;
    }
  });

  // 3. 初始化界面和数据
  selectedObj.value = firstShowPoint;
  currentPoint.value = firstShowPoint;
  chooseBody(firstShowPoint);
  picType.value = firstShowPoint.bodyType ?? firstGroupUnit.bodyType;
  picUrl.value = [0, 2].includes(picType.value) ? BodyPic : LegPic;
  newPlanPoint.value = JSON.parse(JSON.stringify(groupUnitList));
  tableData.value = JSON.parse(JSON.stringify(groupUnitList));

  // 4. 生成「第一个分组单元」的WS指令（整组发送）
  const firstWsCmd = generateWsCommandArray(firstGroupUnit.points)[0];
  wsCommandArray.value = [firstWsCmd]; // 仅存单元指令，不再存平铺穴位指令
  if (firstWsCmd) {
    execMox(firstWsCmd).then((res) => {
      //播放音乐
      musicPlayerRef.value.playMusic();
    });
    cachedReciprocatePoints.value =
      firstGroupUnit.treatType === 3 ? firstGroupUnit.points : [];
    isReciprocating.value = cachedReciprocatePoints.value.length >= 2;
    console.log(
      "初始化第一个治疗单元：",
      firstGroupUnit.chooseName,
      isReciprocating.value ? "【往复灸单元】" : "【普通灸单元】"
    );
  }

  // 5. 初始化状态（testIndex为「单元索引」，初始0）
  hasTreatmentStarted.value = true;
  isTreating.value = true;
  isPsuse.value = false;
  isTreatmentEnded.value = false;
  testIndex.value = 0;

  // 6. 启动倒计时（仅初始化一次，交子组件管理）
  nextTick(() => {
    if (swiperInstance.value) swiperInstance.value.slideTo(0);
    if (treatSwiperRef.value) treatSwiperRef.value.startCountdown(0);
  });
};

// 更新newPlanPoint的状态（适配分组结构）
const updateNewPlanPointStatus = (pointId, status) => {
  if (!newPlanPoint.value || newPlanPoint.value.length === 0) return;

  // 深拷贝+遍历分组更新穴位状态
  const newArr = JSON.parse(JSON.stringify(newPlanPoint.value));
  newArr.forEach((group) => {
    group.points.forEach((point) => {
      if (point.id === pointId) {
        point.status = status;
        point.isActive = status === 1; // 运行中则激活
      }
    });
    // 同步更新分组状态：只要有一个穴位运行中，分组就运行中；全部完成则分组完成
    const hasRunning = group.points.some((p) => p.status === 1);
    const allFinished = group.points.every((p) => p.status === 2);
    group.status = hasRunning ? 1 : allFinished ? 2 : 0;
    group.isActive = hasRunning;
  });

  newPlanPoint.value = newArr;
  console.log(`更新穴位${pointId}状态为${status}`, newPlanPoint.value);
};

// 父组件 - 自动切换穴位（纯顺序执行，无往复灸循环）
const usePoint = () => {
  const groupList = [...tableData.value];
  if (groupList.length === 0) return ElMessage.warning("无治疗单元可执行");

  // 找「当前正在执行的分组单元」
  const currentGroupIdx = groupList.findIndex((group) => group.status === 1);
  if (currentGroupIdx === -1) return ElMessage.warning("未找到当前执行的治疗单元");
  const currentGroup = groupList[currentGroupIdx];

  // 标记当前分组单元「全部完成」
  currentGroup.status = 2;
  currentGroup.isActive = false;
  currentGroup.points.forEach((point) => {
    point.status = 2;
    point.isActive = false;
    updateNewPlanPointStatus(point.id, 2);
  });

  // 找「下一个待执行的分组单元」
  const nextGroupIdx = currentGroupIdx + 1;
  if (nextGroupIdx >= groupList.length) {
    isTreating.value = false;
    isPsuse.value = true;
    isTreatmentEnded.value = true;
    ElMessage.info("所有治疗单元执行完成");
    testIndex.value = -1;
    return;
  }

  // 激活下一个分组单元
  const nextGroup = groupList[nextGroupIdx];
  nextGroup.status = 1;
  nextGroup.isActive = true;
  const nextFirstPoint = nextGroup.points[0];
  nextFirstPoint.status = 1;
  nextFirstPoint.isActive = true;
  updateNewPlanPointStatus(nextFirstPoint.id, 1);
  nextGroup.points.forEach((point, idx) => {
    if (idx > 0) {
      point.status = 0;
      point.isActive = false;
      updateNewPlanPointStatus(point.id, 0);
    }
  });

  // 发送下一个分组单元的WS指令
  const nextGroupWsCmd = generateWsCommandArray(nextGroup.points)[0];
  if (nextGroupWsCmd) {
    execMox(nextGroupWsCmd);
    cachedReciprocatePoints.value = nextGroup.treatType === 3 ? nextGroup.points : [];
    console.log(
      `[切换单元] 第${nextGroupIdx}个单元(${nextGroup.chooseName})，整组发送指令`
    );
  }

  // 更新界面
  selectedObj.value = nextFirstPoint;
  currentPoint.value = nextFirstPoint;
  picType.value = nextFirstPoint.bodyType;
  picUrl.value = [0, 2].includes(picType.value) ? BodyPic : LegPic;
  chooseBody(nextFirstPoint);

  // 重置索引为「分组单元索引」
  testIndex.value = nextGroupIdx;
  nextTick(() => {
    if (swiperInstance.value) {
      swiperInstance.value.slideTo(Math.floor(testIndex.value / 3));
    }
    // 切换单元后，强制重启子组件倒计时
    if (treatSwiperRef.value && isTreating.value && !isPsuse.value) {
      treatSwiperRef.value.stopCountdown(); // 先停止避免重复计时
      treatSwiperRef.value.startCountdown(testIndex.value);
      console.log(`[单元切换] 重启第${testIndex.value}个单元倒计时`);
    }
  });
};

// 父组件 - 处理倒计时结束事件（纯顺序，无往复灸停止）
const countdownEnd = (item) => {
  // 已结束则直接返回，拦截所有后续操作（第一层防护）
  if (isTreatmentEnded.value) return;

  // 标记当前穴位为完成（仅界面展示）
  updateNewPlanPointStatus(item.id, 2);

  const groupList = tableData.value;
  // console.log("最后一个单元判断值：", {
  //   "testIndex": testIndex.value, // 当前单元索引
  //   "最后一个单元索引": groupList.length - 1, // 理论最后一个索引
  //   "判断结果": testIndex.value >= groupList.length - 1, // 是否命中结束逻辑
  //   "总单元数": groupList.length, // 总单元数
  // });
  // 1. 先判断是否是最后一个单元（核心：把判断提到最前面）
  if (testIndex.value >= groupList.length - 1) {
    //   立即标记治疗结束，锁住所有后续切换逻辑
    isTreatmentEnded.value = true;
    // 强制停止子组件倒计时（立即执行，不等待异步）
    if (treatSwiperRef.value) treatSwiperRef.value.stopCountdown();

    // 异步执行：停止治疗+暂停音乐+设备复位+弹窗提示
    console.log("1111要停止了");
    execMoxStop().then((res) => {
      musicPlayerRef.value.pauseMusic();
      fixedAcupoint().then((res) => {
        ElMessageBox.alert(
          "<strong><i style='font-size: 24px; color: #6c359d; text-align: center; display: block;font-weight: bold;font-style: normal;'>治疗结束</i></strong>",
          "提醒",
          { dangerouslyUseHTMLString: true, confirmButtonText: "确定", showClose: false }
        ).then(() => {
          // 弹窗确认后，重置所有状态
          testIndex.value = -1;
          isTreating.value = false;
          isPsuse.value = true;
          // 所有单元+穴位标为完成，同步界面
          groupList.forEach((group) => {
            group.status = 2;
            group.points.forEach((point) => {
              point.status = 2;
              point.isActive = false;
              updateNewPlanPointStatus(point.id, 2);
            });
          });
        });
      });
    });
  } else {
    // 2.  仅非最后一个单元，才执行500ms后的切换逻辑
    setTimeout(() => {
      // 双层防护：未结束+未暂停，才切换下一个单元
      if (!isTreatmentEnded.value && !isPsuse.value) {
        usePoint();
      }
    }, 500);
  }
};

// 分页索引
const handleSwiperChange = (swiperPageIndex) => {
  const groupList = tableData.value; // 改为分组列表，抛弃平铺逻辑
  if (groupList.length === 0) return;

  // 分页索引→该页的第一个单元索引
  const pageStartIndex = swiperPageIndex * 3;
  // 找到该页第一个未完成的单元
  const currentGroup = groupList.find(
    (group, idx) =>
      idx >= pageStartIndex && idx < pageStartIndex + 3 && group.status === 1
  );
  if (currentGroup) {
    testIndex.value = groupList.indexOf(currentGroup); // 赋值单元索引
  }
};

// 处理时长更新事件（适配扁平化数据）
const handleUpdateSwiperData = (newSwiperData) => {
  // 1. 触发子组件watch
  tableData.value = []; // 先清空
  nextTick(() => {
    tableData.value = JSON.parse(JSON.stringify(newSwiperData));
    // 同步更新newPlanPoint
    newPlanPoint.value = JSON.parse(JSON.stringify(newSwiperData));
  });
  // 2. 强制保持暂停状态
  isPsuse.value = true;
};

// 暂停治疗（仅暂停倒计时，无往复灸停止）
const pauseTreat = () => {
  execMoxPauseFunc();
  isPsuse.value = true;
  musicPlayerRef.value.pauseMusic();
  if (treatSwiperRef.value) treatSwiperRef.value.pauseCountdown();
  ElMessage.info("治疗已暂停");
};

// 暂停当前倒计时
const pauseEdit = () => {
  isPsuse.value = true;
  if (treatSwiperRef.value) {
    treatSwiperRef.value.pauseCountdown();
  }
};

// 继续治疗
const continueTreat = () => {
  if (!hasUnfinishedPoints.value) {
    return ElMessage.info("所有穴位已完成");
  }
  if (isTreatmentEnded.value) {
    return ElMessage.info("治疗已结束，无法继续");
  }

  isPsuse.value = false;
  isTreating.value = true;

  //   直接恢复倒计时，抛弃所有平铺逻辑，简洁且无漏洞
  if (treatSwiperRef.value) {
    treatSwiperRef.value.resumeCountdown();
  }

  console.log("[继续治疗] 恢复倒计时，按单元执行");
  execMoxRun().then((res) => {
    musicPlayerRef.value.playMusic();
  });
};

// 结束当前治疗
const endTreat = () => {
  isPsuse.value = true;

  ElMessageBox.confirm("确定要结束当前治疗吗？", "提示", {
    confirmButtonText: "确定",
    cancelButtonText: "取消",
    customClass: "treat-confirm",
    type: "warning",
  })
    .then(() => {
      execMoxStop();
      musicPlayerRef.value.stopMusic();

      isTreating.value = false;
      isTreatmentEnded.value = true;

      // 标记所有激活穴位为已结束
      if (treatSwiperRef.value) {
        treatSwiperRef.value.stopCountdown();
        treatSwiperRef.value.treatData.forEach((page) => {
          page.forEach((item) => {
            if (item.isActive) {
              item.status = 2;
              updateNewPlanPointStatus(item.id, 2);
            } else {
              item.status = 0;
              item.isActive = false;
              updateNewPlanPointStatus(item.id, 0);
            }
          });
        });
      }

      // 重置所有穴位状态
      const flatPoints = tableData.value;
      flatPoints.forEach((item) => {
        if (item.status !== 2) {
          item.status = 0;
          item.isActive = false;
          updateNewPlanPointStatus(item.id, 0);
        }
      });
      // 最终更新newPlanPoint
      newPlanPoint.value = JSON.parse(JSON.stringify(flatPoints));
      testIndex.value = -1;

      ElMessage.success("治疗已结束");
    })
    .catch(() => {
      isPsuse.value = false;
      ElMessage.info("已取消结束操作");
    });
};

// 重新启动治疗（纯顺序重启）
const restartTreat = () => {
  ElMessageBox.confirm("确定要重新启动整个灸疗方案吗？", "提示", {
    confirmButtonText: "确定",
    cancelButtonText: "取消",
    customClass: "treat-confirm",
    type: "warning",
  })
    .then(() => {
      // 1. 重置基础状态
      isTreatmentEnded.value = false;
      isPsuse.value = false;
      isTreating.value = true;

      // 2. 重新获取原始分组数据
      const originalPlan = selectedCase.value.plan || [];
      const resetGroupedData = flattenPlanData(originalPlan);

      // 3. 重置分组和穴位状态
      if (resetGroupedData.length > 0) {
        // 激活第一个分组
        resetGroupedData[0].status = 1;
        resetGroupedData[0].isActive = true;

        // 激活第一个分组的第一个穴位
        if (resetGroupedData[0].points.length > 0) {
          resetGroupedData[0].points.forEach((point, idx) => {
            point.status = idx === 0 ? 1 : 0;
            point.isActive = idx === 0;
          });

          // 更新当前选中穴位
          selectedObj.value = resetGroupedData[0].points[0];
          currentPoint.value = resetGroupedData[0].points[0];
          chooseBody(resetGroupedData[0].points[0]);

          // 更新图片类型
          picType.value = resetGroupedData[0].points[0].bodyType;
          picUrl.value = [0, 2].includes(picType.value) ? BodyPic : LegPic;
        }
      }

      // 4. 重置核心数据
      tableData.value = JSON.parse(JSON.stringify(resetGroupedData));
      newPlanPoint.value = JSON.parse(JSON.stringify(resetGroupedData));

      // 5. 重置索引
      testIndex.value = 0;

      // 6. 重新生成WS指令并发送第一个穴位指令
      const flatPointsForWS = [];
      resetGroupedData.forEach((group) => {
        group.points.forEach((point) => flatPointsForWS.push(point));
      });
      wsCommandArray.value = generateWsCommandArray(flatPointsForWS);

      if (wsCommandArray.value.length > 0) {
        const firstGroup = resetGroupedData[0];
        const firstPoint = firstGroup.points[0];
        // 仅单次发送，往复灸传数组
        cachedReciprocatePoints.value =
          firstGroup.treatType === 3 ? firstGroup.points : [];
        // sendWsMessage(wsCommandArray.value[0], firstPoint, cachedReciprocatePoints.value);

        execMox(wsCommandArray.value[0]).then(() => {
          musicPlayerRef.value.playMusic();
        });
        console.log("重新启动治疗，发送第一个穴位WS指令");
      }

      // 7. 强制刷新子组件
      nextTick(() => {
        // 切回第一页
        if (swiperInstance.value) {
          swiperInstance.value.slideTo(0);
        }
        // 重启倒计时
        if (treatSwiperRef.value) {
          treatSwiperRef.value.stopCountdown();
          treatSwiperRef.value.startCountdown(0);
        }
      });

      ElMessage.success("灸疗方案已重新启动");
    })
    .catch(() => {
      ElMessage.info("已取消重新启动操作");
    });
};

// 返回定穴
const backPoint = () => {
  sendStopMessage();
  // localStorage.removeItem("selectedCase");
  // router.push(`/point?id=${localStorage.getItem("selectedCaseId")}`);
};

// 打开温度弹窗
const openTempModal = () => {
  if (tempModalRef.value) {
    tempModalRef.value.openModal();
  }
};

// 打开音量弹窗
const openVolumeModal = () => {
  const initVol = musicPlayerRef.value?.musicVolume || currentVolume.value;
  if (volumeModalRef.value) {
    volumeModalRef.value.openModal(initVol);
  }
};

// 打开音乐播放器
const openMusicPlayer = () => {
  if (musicPlayerRef.value) {
    musicPlayerRef.value.openPlayer();
  }
};

// 温度更新处理
const handleTempUpdate = (temp) => {
  currentTemp.value = temp;
  console.log("当前温度:", temp + "°C");
};

// 音量更新处理
const handleVolumeUpdate = (volume) => {
  currentVolume.value = volume * 1;

  // 1. Electron环境：控制系统音量
  if (isElectronEnv.value) {
    import("@/utils/volume")
      .then(({ setVol }) => {
        setVol(volume);
      })
      .catch((err) => {
        console.warn("Electron系统音量控制失败:", err);
      });
  }

  // 2. 同步到音乐播放器
  if (musicPlayerRef.value) {
    musicPlayerRef.value.setMusicVolume(volume);
  }
};

// 同步音乐播放器音量到全局
const handleMusicVolumeUpdate = (volume) => {
  currentVolume.value = volume * 1;
  if (volumeModalRef.value?.visible) {
    volumeModalRef.value.volume = volume;
  }
};

// 接收音乐播放状态更新
const handlePlayingUpdate = (playingState) => {
  isMusicPlaying.value = playingState;
};

// 当前歌曲更新
const handleCurrentSongUpdate = (song) => {
  currentPlayingSong.value = song;
};

// 父组件 - switchDemoMode函数
const switchDemoMode = () => {
  isPsuse.value = true;
  if (treatSwiperRef.value) {
    treatSwiperRef.value.pauseCountdown(); // 先暂停倒计时
  }

  ElMessageBox.confirm(
    "演示模式：所有穴位时长临时改为8秒（点击正常模式恢复1分钟）！",
    "演示模式",
    {
      confirmButtonText: "确定",
      cancelButtonText: "取消",
      customClass: "treat-confirm",
      type: "warning",
    }
  )
    .then(() => {
      // 1. 标记演示模式（子组件）
      isDemoMode.value = true;

      // 2. 深度修改tableData：触发子组件watch
      const newTableData = JSON.parse(JSON.stringify(tableData.value)).map((item) => ({
        ...item,
        time: 8, // 演示模式：时长设为8秒
        time1: "00:00:08", // 激活项显示格式：00:分:秒
        time2: "00:08", // 非激活项显示格式：分:秒
        totalSeconds: 8, // 子组件依赖的总秒数
        remainingSeconds: 8, // 剩余秒数重置为8
      }));
      tableData.value = newTableData; // 替换数组，触发子组件watch

      // 3. 同步更新newPlanPoint
      newPlanPoint.value = JSON.parse(JSON.stringify(newTableData));

      // 4. 重启治疗
      nextTick(() => {
        // 重置索引和状态
        testIndex.value = 0;
        isTreating.value = true;
        isPsuse.value = false;
        isTreatmentEnded.value = false;

        // 切回第一页
        if (swiperInstance.value) {
          swiperInstance.value.slideTo(0);
        }

        // 重启子组件倒计时
        if (treatSwiperRef.value) {
          treatSwiperRef.value.stopCountdown();
          treatSwiperRef.value.startCountdown(0);
        }
      });

      ElMessage.success("已切换到演示模式（所有穴位时长改为8秒）");
    })
    .catch(() => {
      isDemoMode.value = false;
      ElMessage.info("已取消演示模式切换");
    });
};

const execMoxPauseFunc = () => {
  execMoxPause().then((res) => {
    console.log("暂停治疗响应：", res);
  });
};

// 停止治疗http请求
const sendStopMessage = () => {
  const loading = ElLoading.service({
    lock: true,
    text: "移动中",
    background: "rgba(216, 199, 229, 0.7)",
  });

  execMoxStop().then((res) => {
    console.log("停止治疗响应：", res);
    loading.close();
    localStorage.removeItem("selectedCase");
    router.push(`/point?id=${localStorage.getItem("selectedCaseId")}`);
  });
};

// 恢复正常模式（刷新页面）
const refreshNormal = () => {
  isDemoMode.value = false;
  window.location.reload();
};

// 监听Swiper实例
watch(
  () => treatSwiperRef.value,
  (swiperComp) => {
    if (swiperComp) {
      swiperInstance.value = swiperComp.swiperInstance;
    }
  },
  { immediate: true }
);

// 确保newPlanPoint变化时触发子组件更新
watch(
  () => newPlanPoint.value,
  (newVal) => {
    console.log("newPlanPoint更新：", newVal);
  },
  { deep: true, immediate: true }
);

// 初始化
onMounted(() => {
  getPoint();
});

onUnmounted(() => {
  // 组件卸载仅重置状态，无定时器清理
  isReciprocating.value = false;
  cachedReciprocatePoints.value = [];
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
      width: 35%;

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
            font-size: 26px;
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

            .point-ball-red {
              width: 20px;
              height: 20px;
              border-radius: 50%;
              background-color: #e53935;
              margin-right: 10px;
            }
            .point-ball-gray {
              width: 20px;
              height: 20px;
              border-radius: 50%;
              background-color: #c0c4cc;
              margin-right: 10px;
            }

            .left-nav-text {
              height: 3vh;
              line-height: 3vh;
              font-size: 18px;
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
          flex-direction: column;
          align-items: center;
          justify-content: flex-start;
        }
      }
    }

    .point-content-right {
      box-sizing: border-box;
      width: 63%;

      height: 86vh;

      .point-content-right-border {
        box-sizing: border-box;
        width: 100%;
        height: 100%;
        border-radius: 20px;
        overflow: hidden;
        background-color: #ffffff;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: flex-start;
        padding: 40px;

        .tool-bar {
          box-sizing: border-box;
          width: 100%;
          height: 10vh;
          display: flex;
          align-items: center;
          justify-content: flex-end;
          flex-direction: row;

          img {
            cursor: pointer;
            margin-left: 20px;
          }
        }

        .swiper-content {
          box-sizing: border-box;
          width: 100%;
          height: 60vh;
          display: flex;
          align-items: center;
          justify-content: center;
        }

        .btn-content {
          box-sizing: border-box;
          width: 100%;
          height: 8vh;
          display: flex;
          align-items: center;
          justify-content: center;
          flex-direction: row;
          gap: 20px;
        }
      }
    }
  }
}

/* 音乐图标样式 + 旋转动画 */
.music-icon {
  cursor: pointer;
  object-fit: contain;
  transition: transform 0.3s ease;
}

.music-icon.rotating {
  animation: rotate 3s linear infinite;
}

@keyframes rotate {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

.status-blue {
  width: 150px;
  height: 50px;
  line-height: 50px;
  background-color: #bdbdba;
  border-radius: 40px;
  color: #111;
}

.status-red {
  color: #ffffff;
  width: 150px;
  height: 50px;
  line-height: 50px;
  border-radius: 40px;
}

.status-green {
  color: #ffffff;
  width: 150px;
  height: 50px;
  line-height: 50px;
  background-color: #6c359d;
  border-radius: 40px;
}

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
    font-size: 36px;
    font-weight: bold;
    color: #511d6a;
    margin-bottom: 40px;
  }

  .dialog-text {
    font-size: 20px;
    font-weight: 500;
    color: #4c1c64;
    margin-bottom: 20px;
  }
}

.dialog-btn-content {
  margin-top: 40px;
  display: flex;
  flex-direction: row;
  justify-content: center;
  align-items: center;
}

:deep(.el-dialog) {
  --el-dialog-bg-color: #d4bfe1 !important;
}

:deep(.el-dialog__close) {
  color: #ffffff;
}

:deep(.el-dialog__headerbtn):hover .el-dialog__close {
  color: #ffffff !important;
}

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

:deep(.end-btn) {
  width: 150px;
  height: 60px;
  font-size: 18px;
  font-weight: bold;
  border-radius: 20px;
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

.demo-btn {
  width: 15vw;
  --el-button-bg-color: #f59e0b !important;
  --el-button-border-color: #f59e0b !important;
  --el-button-hover-bg-color: #d97706 !important;
  --el-button-hover-border-color: #d97706 !important;
  --el-button-active-bg-color: #b45309 !important;
  --el-button-active-border-color: #b45309 !important;
}
</style>

<style>
.treat-confirm {
  font-size: 20px !important;

  .el-message-box__container {
    display: flex;
    flex-direction: row;
    align-items: center;
    justify-content: flex-start;
    height: 10vh;
  }

  .el-message-box__title {
    font-size: 24px !important;
    font-weight: bold;
    margin-bottom: 15px !important;
  }

  .el-message-box__message {
    font-size: 22px !important;
    display: flex;
    flex-direction: row;
    align-items: center;
  }

  .el-message-box__btns {
    margin-top: 10px !important;
  }

  .el-message-box__btns .el-button {
    padding: 18px 36px !important;
    font-size: 20px !important;
    border-radius: 8px !important;
    min-width: 120px !important;
    height: auto !important;
  }

  .el-message-box__btns .el-button--primary {
    background-color: #9a6cb8 !important;
    border-color: #9a6cb8 !important;
    color: #fff !important;
  }

  .el-message-box__btns .el-button--primary:hover {
    background-color: #885ca8 !important;
    border-color: #885ca8 !important;
  }

  .el-message-box__btns .el-button--default {
    font-size: 20px !important;
    border-color: #ddd !important;
  }
}
</style>
