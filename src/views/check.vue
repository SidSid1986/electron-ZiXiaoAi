<template>
  <div class="container">
    <div class="home-content">
      <div class="rotate-bg" :class="{ rotating: isRotating }"></div>
      <div class="text-content">
        <div class="check-title">等待自检</div>
        <div class="check-progress">{{ progress }}%</div>
        <!--进度整数-->
        <div class="check-status">{{ statusText }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, onMounted, onUnmounted, inject } from "vue";
import { useRouter } from "vue-router";
import { initRobot, testDB } from "@/api/common.js";
import { ElMessageBox } from "element-plus";

const router = useRouter();
const $ws = inject("$ws");

// 基础状态 - 进度定义为整数，初始0
const isRotating = ref(false);
const progress = ref(0); //  整数进度
const statusText = ref("准备开始...");
const progressInterval = 100; // 进度刷新间隔(ms)
let progressTimer = null;

// 接口调用/结果标记
const apiCallFlags = ref({ ws: false, db: false, init: false });
const apiCheckResult = ref({ ws: false, db: false, init: false });

// 自检常量 - 每步增长的整数
const PROGRESS_WS = 35; // WS检验节点
const PROGRESS_DB = 60; // DB检验节点
const PROGRESS_INIT = 85; // 初始化检验节点
const PROGRESS_FINISH = 100;
const CHECK_SUCCESS_DELAY = 1000; // 检验通过停留1秒
const WS_SUCCESS_CODE = 81985529216486900;
const PROGRESS_STEP = 1; //每次进度只涨1

// init机械全面自检
const initRobotFunc = async () => {
  try {
    statusText.value = "验证机器人状态...";
    const res = await initRobot();
    if (res.code === 0) {
      console.log("机器人初始化成功");
      return true;
    } else {
      console.error("机器人初始化失败，code:", res.code);
      return false;
    }
  } catch (error) {
    console.error("机器人初始化接口调用异常:", error);
    return false;
  }
};

// db验证
const testDBFunc = async () => {
  try {
    statusText.value = "验证数据库状态...";
    const res = await testDB();
    if (res.data === "81985529216486895") {
      console.log("数据库状态正常");
      return true;
    } else {
      console.error("数据库状态异常，返回值:", res.data);
      return false;
    }
  } catch (error) {
    console.error("数据库检验接口调用异常:", error);
    return false;
  }
};

// ws验证
const testWsFunc = () => {
  return new Promise((resolve) => {
    statusText.value = "验证WebSocket连接...";
    let isHandled = false;
    $ws.SendMessage("getTestDate", "", (data) => {
      if (isHandled) return;
      isHandled = true;
      console.log("WebSocket返回原始数据:", data.result.message);
      if (!data.result.message) {
        console.error("WebSocket返回空数据");
        resolve(false);
        return;
      }
      const returnData = data.result.message;
      if (returnData === WS_SUCCESS_CODE) {
        console.log("WebSocket连接验证通过");
        resolve(true);
      } else {
        console.error(
          "WebSocket返回值不匹配，预期:",
          WS_SUCCESS_CODE,
          "实际:",
          returnData
        );
        resolve(false);
      }
    });
    setTimeout(() => {
      if (!isHandled) {
        isHandled = true;
        console.error("WebSocket连接验证超时（3秒）");
        resolve(false);
      }
    }, 3000);
  });
};

// 失败处理
const handleCheckFail = (stage, message) => {
  isRotating.value = false;
  clearInterval(progressTimer);
  statusText.value = message;
  ElMessageBox.alert(
    `<i style='color: #ff4949;'>${message}</i>，无法进入系统，请<i style='color: #ff4949;'>人工检查</i>后重新连接设备`,
    {
      confirmButtonText: "确认",
      type: "warning",
      showClose: false,
      customClass: "check-message-box",
      callback: () => router.push("/home"),
      dangerouslyUseHTMLString: true,
    }
  );
};

// checkProcess 函数
const checkProcess = () => {
  // 1. 0 → 35%：WS检验节点 - 整数步进，到35直接锁定
  if (progress.value < PROGRESS_WS && !apiCallFlags.value.ws) {
    progress.value += PROGRESS_STEP; // 每次涨1
    statusText.value = "初始化系统...";
    // 到35立即触发检验
    if (progress.value === PROGRESS_WS) {
      apiCallFlags.value.ws = true;
      clearInterval(progressTimer);
      // 执行WS检验
      testWsFunc().then((wsSuccess) => {
        if (wsSuccess) {
          apiCheckResult.value.ws = true;
          statusText.value = "WebSocket连接正常";
          // 停留1秒后继续推进
          setTimeout(() => {
            statusText.value = "WebSocket正常，继续自检";
            progressTimer = setInterval(checkProcess, progressInterval);
          }, CHECK_SUCCESS_DELAY);
        } else {
          handleCheckFail("ws", "WebSocket连接异常");
        }
      });
    }
  }

  // 2. 35% → 60%：DB检验节点 - WS通过后才执行，整数步进
  if (apiCheckResult.value.ws && progress.value < PROGRESS_DB && !apiCallFlags.value.db) {
    progress.value += PROGRESS_STEP;
    // statusText.value = "检测硬件设备...";
    // 到60立即触发检验
    if (progress.value === PROGRESS_DB) {
      apiCallFlags.value.db = true;
      clearInterval(progressTimer);
      // 执行DB检验
      testDBFunc().then((dbSuccess) => {
        if (dbSuccess) {
          apiCheckResult.value.db = true;
          statusText.value = "数据库状态正常";
          // 停留1秒后继续推进
          setTimeout(() => {
            statusText.value = "数据库状态正常，继续自检...";
            progressTimer = setInterval(checkProcess, progressInterval);
          }, CHECK_SUCCESS_DELAY);
        } else {
          handleCheckFail("db", "数据库状态异常");
        }
      });
    }
  }

  // 3. 60% → 85%：初始化检验节点 - DB通过后才执行
  if (
    apiCheckResult.value.db &&
    progress.value < PROGRESS_INIT &&
    !apiCallFlags.value.init
  ) {
    progress.value += PROGRESS_STEP;
    statusText.value = "验证网络连接...";
    // 到85立即触发检验
    if (progress.value === PROGRESS_INIT) {
      apiCallFlags.value.init = true;
      clearInterval(progressTimer);
      // 执行机器人初始化
      initRobotFunc().then((initSuccess) => {
        if (initSuccess) {
          apiCheckResult.value.init = true;
          statusText.value = "机器人状态正常，完成自检...";
          progressTimer = setInterval(checkProcess, progressInterval);
        } else {
          handleCheckFail("init", "机器人初始化异常");
        }
      });
    }
  }

  // 4. 85% → 100%：完成节点 - 初始化通过后才执行
  if (apiCheckResult.value.init && progress.value < PROGRESS_FINISH) {
    progress.value += PROGRESS_STEP;
    statusText.value = "自检完成，准备跳转...";
    // 到100结束流程
    if (progress.value === PROGRESS_FINISH) {
      clearInterval(progressTimer);
      finishCheck();
    }
  }
};

// 自检流程函数
const startSelfCheck = () => {
  isRotating.value = true;
  progressTimer = setInterval(checkProcess, progressInterval);
};

// 自检完成
const finishCheck = () => {
  setTimeout(() => {
    isRotating.value = false;
    router.push("/main");
  }, 1000);
};

// 组件挂载
onMounted(() => {
  console.log("组件挂载了");
  startSelfCheck();
});

onUnmounted(() => {
  clearInterval(progressTimer);
});
</script>

<style scoped lang="scss">
.container {
  height: 100vh;
  box-sizing: border-box;
  background: url("@/assets/pic/bg01.jpg") no-repeat;
  background-position: center center;
  background-size: 100% 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding-top: 4vh;

  .home-content {
    width: 30vw;
    height: 30vw;
    position: relative;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;

    .rotate-bg {
      position: absolute;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      background: url("@/assets/pic/round.png") no-repeat;
      background-position: center center;
      background-size: 100% 100%;
      z-index: 0;
    }

    .text-content {
      position: relative;
      z-index: 1;
      text-align: center;
    }

    .check-title {
      font-size: 50px;
      font-weight: bold;
      color: #56236d;
      margin-bottom: 30px;
    }

    .check-progress {
      font-size: 40px;
      font-weight: 600;
      color: #7b3fb4;
      margin-bottom: 15px;
    }

    .check-status {
      font-size: 18px;
      color: #9a67c8;
      opacity: 0.9;
    }

    .rotating {
      animation: rotate 3s linear infinite;
    }
  }
}

@keyframes rotate {
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
}

@media (max-width: 768px) {
  .container {
    .home-content {
      width: 30vw;
      height: 30vw;
      .check-title {
        font-size: 36px;
      }
      .check-progress {
        font-size: 30px;
      }
    }
  }
}
</style>

<style lang="scss">
.check-message-box {
  max-width: 500px !important;
  .el-message-box__message {
    font-size: 20px !important;
  }
}
</style>
