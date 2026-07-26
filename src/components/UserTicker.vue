<template>
  <div class="glass-card ticker-card">
    <div class="ticker-wrapper">
      <div v-for="(item, index) in tickerItems" :key="index" class="ticker-item">
        <span>{{ item.text }}</span>
        <span style="color: var(--success-color); font-weight: bold;">[生成完成]</span>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const tickerItems = ref([
  { text: '用户 138****9281 完成了本科毕业生登记表自我鉴定生成' },
  { text: '用户 177****4019 完成了硕士毕业论文深情致谢词' },
  { text: '用户 189****3320 完成了毕业典礼优秀毕业生代表发言稿' },
  { text: '用户 131****8829 完成了高职大专毕业生表自我鉴定' },
  { text: '用户 153****1290 完成了毕业季同学纪念册真挚祝福寄语' },
]);
</script>
