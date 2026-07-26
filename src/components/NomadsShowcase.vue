<template>
  <section class="nomads-showcase-section">
    <div class="showcase-header">
      <div class="header-left">
        <h2 class="showcase-title">毕业鉴定与致谢感言实战模板库</h2>
        <p class="showcase-subtitle">精选毕业生登记表、毕业论文致谢与典礼发言，点击“一键套用”快速生成</p>
      </div>
      <span class="showcase-badge">已收录 {{ showcaseItems.length }} 个毕业文案模板</span>
    </div>

    <div class="showcase-grid">
      <div 
        v-for="item in showcaseItems" 
        :key="item.id" 
        class="glass-card showcase-card"
      >
        <div class="card-header">
          <span class="scenario-tag">{{ item.tag }}</span>
          <span class="usage-count">{{ item.usageCount }} 次生成</span>
        </div>

        <div class="card-content">
          <h3 class="item-title">{{ item.title }}</h3>
          <p class="item-prompt">“{{ item.prompt }}”</p>
        </div>

        <div class="card-action">
          <button class="apply-btn" @click="applyTemplate(item)">
            <span>一键套用</span>
            <svg class="arrow-icon" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
              <line x1="5" y1="12" x2="19" y2="12"></line>
              <polyline points="12 5 19 12 12 19"></polyline>
            </svg>
          </button>
        </div>
      </div>
    </div>
  </section>
</template>

<script setup lang="ts">
import { computed } from 'vue';

const emit = defineEmits<{
  (e: 'apply-template', payload: { prompt: string; docType?: string; degreeLevel?: string }): void;
}>();

export interface ShowcaseItem {
  id: string;
  tag: string;
  title: string;
  prompt: string;
  docType?: string;
  degreeLevel?: string;
  usageCount: string;
}

const showcaseItems = computed<ShowcaseItem[]>(() => [
  {
    id: 'biye-1',
    tag: '自我鉴定',
    title: '本科毕业生登记表自我鉴定',
    prompt: '撰写一份 800 字本科毕业生登记表自我鉴定，涵盖思想政治、专业学习、社团学生会经历及不足展望，格式规范严谨。',
    docType: '毕业生登记表自我鉴定',
    degreeLevel: '本科学士',
    usageCount: '65.2k'
  },
  {
    id: 'biye-2',
    tag: '论文致谢',
    title: '工科硕士毕业论文深情致谢词',
    prompt: '写一份 1000 字硕士毕业论文致谢，深情感谢导师在算法指导上的谆谆教诲、实验室师兄师弟的协助及父母无私支持。',
    docType: '毕业论文致谢词',
    degreeLevel: '硕士研究生',
    usageCount: '58.7k'
  },
  {
    id: 'biye-3',
    tag: '典礼发言',
    title: '毕业典礼优秀毕业生代表发言稿',
    prompt: '为大学毕业典礼撰写 5 分钟学生代表发言稿，回顾四年青春时光、表达对母校的恋恋不舍与迈向社会的奋斗抱负。',
    docType: '毕业典礼/晚会学生代表发言',
    degreeLevel: '本科学士',
    usageCount: '49.3k'
  },
  {
    id: 'biye-4',
    tag: '博士致谢',
    title: '博士论文答辩致谢与冷暖求索感悟',
    prompt: '博士毕业论文致谢词，回顾五年科研苦读的孤独与坚守、致敬学术引路人导师，感念深夜实验室的明灯。',
    docType: '毕业论文致谢词',
    degreeLevel: '博士研究生',
    usageCount: '34.1k'
  },
  {
    id: 'biye-5',
    tag: '同窗寄语',
    title: '毕业季宿舍室友与同桌同学纪念寄语',
    prompt: '写给大学四年初段同宿舍室友的真挚毕业纪念册寄语，回忆一起熬夜期末复习、食堂干饭的青春片段，祝愿未来锦绣。',
    docType: '毕业季同学纪念册寄语',
    degreeLevel: '本科学士',
    usageCount: '41.6k'
  },
  {
    id: 'biye-6',
    tag: '高职鉴定',
    title: '高职专科顶岗实习毕业生自我鉴定',
    prompt: '高职院校毕业生登记表鉴定，重点突出专业技能实训、企业顶岗实习表现、职业素养养成与吃苦耐劳精神。',
    docType: '毕业生登记表自我鉴定',
    degreeLevel: '专科高职',
    usageCount: '38.9k'
  }
]);

function applyTemplate(item: ShowcaseItem) {
  emit('apply-template', {
    prompt: item.prompt,
    docType: item.docType,
    degreeLevel: item.degreeLevel
  });
}
</script>

<style scoped>
.nomads-showcase-section {
  margin-top: 2rem;
  width: 100%;
}

.showcase-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  margin-bottom: 1.25rem;
  padding-bottom: 0.75rem;
  border-bottom: 1px solid var(--card-border);
}

.showcase-title {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--text-primary);
  background: var(--primary-gradient);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.showcase-subtitle {
  font-size: 0.825rem;
  color: var(--text-secondary);
  margin-top: 0.25rem;
}

.showcase-badge {
  font-size: 0.75rem;
  color: #a5b4fc;
  background: rgba(99, 102, 241, 0.12);
  border: 1px solid rgba(99, 102, 241, 0.25);
  padding: 4px 10px;
  border-radius: 20px;
}

.showcase-grid {
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  gap: 1.25rem;
}

@media (min-width: 640px) {
  .showcase-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (min-width: 1024px) {
  .showcase-grid {
    grid-template-columns: repeat(3, 1fr);
  }
}

.showcase-card {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  height: 100%;
  padding: 1.25rem;
  background: rgba(255, 255, 255, 0.02);
  border: 1px solid var(--card-border);
  border-radius: 14px;
  transition: all 0.25s ease;
}

.showcase-card:hover {
  background: rgba(255, 255, 255, 0.05);
  border-color: rgba(99, 102, 241, 0.4);
  transform: translateY(-3px);
  box-shadow: 0 10px 25px rgba(0, 0, 0, 0.4);
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 0.75rem;
}

.scenario-tag {
  font-size: 0.75rem;
  font-weight: 600;
  padding: 3px 8px;
  border-radius: 6px;
  background: rgba(168, 85, 247, 0.15);
  color: #c084fc;
  border: 1px solid rgba(168, 85, 247, 0.3);
}

.usage-count {
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.card-content {
  margin-bottom: 1rem;
  flex: 1;
}

.item-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--text-primary);
  margin-bottom: 0.4rem;
}

.item-prompt {
  font-size: 0.825rem;
  color: var(--text-secondary);
  line-height: 1.45;
  display: -webkit-box;
  -webkit-line-clamp: 3;
  -webkit-box-orient: vertical;
  overflow: hidden;
  font-style: italic;
}

.card-action {
  padding-top: 0.75rem;
  border-top: 1px solid rgba(255, 255, 255, 0.04);
}

.apply-btn {
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 6px;
  padding: 0.5rem 1rem;
  background: rgba(99, 102, 241, 0.1);
  border: 1px solid rgba(99, 102, 241, 0.3);
  border-radius: 8px;
  color: #a5b4fc;
  font-size: 0.825rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.2s ease;
}

.showcase-card:hover .apply-btn {
  background: var(--primary-gradient);
  border-color: transparent;
  color: white;
}

.arrow-icon {
  width: 14px;
  height: 14px;
  transition: transform 0.2s ease;
}

.apply-btn:hover .arrow-icon {
  transform: translateX(3px);
}
</style>
