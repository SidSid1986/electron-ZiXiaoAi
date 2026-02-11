<template>
  <div class="table-outer">
    <div class="table-wrapper">
      <!-- 固定表头 -->
      <div class="table-header">
        <div class="table-cell">灸法</div>
        <div class="table-cell">时长</div>
        <div class="table-cell no-border">穴位</div>
      </div>

      <div
        class="table-body scroll-container"
        :style="{
          minHeight: minBodyHeight,
          maxHeight: maxBodyHeight,
          height: 'fit-content',
        }"
      >
        <!-- 表体数据行 -->
        <div class="table-row" v-for="(item, index) in tableData" :key="index">
          <div class="table-cell line-bg">{{ item.chooseName }}</div>
          <div class="table-cell line-bg">{{ item.time }}分钟</div>
          <div class="table-cell line-bg no-border">
            {{ item.points?.map((point) => point.name).join("、") || "无" }}
          </div>
        </div>
        <!-- 空数据占位 -->
        <div v-if="!tableData || tableData.length === 0" class="empty-row">暂无数据</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from "vue";

//  传入的表体数据
const props = defineProps({
  tableData: {
    type: Array,
    default: () => [],
    required: true,
  },
  //  表体最小高度（默认5vh，适配1行数据）
  minBodyHeight: {
    type: String,
    default: "5vh",
  },
  //  表体最大高度（默认20vh，超出滚动）
  maxBodyHeight: {
    type: String,
    default: "20vh",
  },
  //  表头高度（默认5vh）
  headerHeight: {
    type: String,
    default: "5vh",
  },
  //  表格宽度（默认90vw）
  tableWidth: {
    type: String,
    default: "100%",
  },
});
</script>

<style scoped lang="scss">
.table-outer {
  width: v-bind(tableWidth);
  overflow: hidden;
  box-sizing: border-box;
  border: 1px solid #c293d5;
}

// 表格整体容器
.table-wrapper {
  width: calc(100%);
  box-sizing: border-box;
}

// 表格表头
.table-header {
  display: flex;
  height: v-bind(headerHeight);
  width: 100%;
  background-color: #c293d5;
  border-bottom: 1px solid #c293d5;
  box-sizing: border-box;
  color: #ffffff;

  .table-cell {
    width: 33.3333%;
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    border-right: 1px solid #ffffff;
    box-sizing: border-box;
    font-weight: bold;
    font-size: 20px;
    text-align: center;
    word-break: break-all;

    // 最右侧单元格无边框
    &.no-border {
      border-right: none;
    }
  }
}

// 表格体容器
.table-body {
  overflow-y: auto;
  width: 100%;
  box-sizing: border-box;
  user-select: none;

  // 完全隐藏滚动条
  &::-webkit-scrollbar {
    display: none;
  }
  -ms-overflow-style: none;
  scrollbar-width: none;
}

// 表格行样式
.table-row {
  display: flex;
  height: 5vh;
  width: 100%;
  border-bottom: 1px solid #c293d5;
  box-sizing: border-box;
  background-color: #dad2e6;
  color: #6a3e81;

  &:last-child {
    border-bottom: none;
  }

  .table-cell {
    width: 33.3333%;
    flex-shrink: 0;
    display: flex;
    align-items: center;
    justify-content: center;
    border-right: 1px solid #c293d5;
    box-sizing: border-box;
    font-size: 18px;
    font-weight: bold;
    text-align: center;
    word-break: break-all;

    // 最右侧单元格无边框
    &.no-border {
      border-right: none;
    }
  }
}

// 空数据样式
.empty-row {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 100%;
  color: #999;
  font-size: 14px;
}
</style>
