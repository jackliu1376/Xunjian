<script setup>
import { ref, onMounted, reactive, computed } from 'vue';

// --- 基础配置与 Props ---
const props = defineProps({
  msg: String
});

// --- FR2: 巡检任务管理数据 ---
const filterStatus = ref('进行中'); // 默认查看进行中的任务
const selectedTaskId = ref(null); // 当前选中的任务ID

// 模拟从管理员后台创建的任务数据 [cite: 13, 25]
const tasks = ref([
  { id: 101, name: '东侧林区巡护', planRoute: '一号林道-老林口', scheduledTime: '2025-12-22', status: '进行中' },
  { id: 102, name: '病虫害专项排查', planRoute: '二号小班', scheduledTime: '2025-12-23', status: '待执行' },
  { id: 103, name: '火情风险监测', planRoute: '山脊线', scheduledTime: '2025-12-21', status: '已完成' },
  { id: 104, name: '南部林班核查', planRoute: '南坡小径', scheduledTime: '2025-12-24', status: '待执行' }
]);

// 过滤任务列表
const filteredTasks = computed(() => {
  return tasks.value.filter(t => t.status === filterStatus.value);
});

// 选中的任务详情
const currentTask = computed(() => {
  return tasks.value.find(t => t.id === selectedTaskId.value);
});

// --- FR3: 巡检数据上报逻辑 ---
const isSubmitting = ref(false);
const imagePreview = ref(null);

const formData = reactive({
  treeSpecies: '',
  healthStatus: '健康', //
  image: null,
  remark: '',
  latitude: null, //
  longitude: null, //
  isEmergency: false //
});

// 自动获取GPS坐标 (FR3.2)
const getLocation = () => {
  if (navigator.geolocation) {
    navigator.geolocation.getCurrentPosition(pos => {
      formData.latitude = pos.coords.latitude.toFixed(6);
      formData.longitude = pos.coords.longitude.toFixed(6);
    });
  }
};

const handleFileUpload = (e) => {
  const file = e.target.files[0];
  if (file) {
    formData.image = file;
    imagePreview.value = URL.createObjectURL(file);
  }
};

// 提交上报 (对应接口 ID2) [cite: 57, 68, 73]
const handleSubmit = async () => {
  if (!selectedTaskId.value) {
    alert("请先从左侧选择一个正在进行的任务");
    return;
  }

  isSubmitting.value = true;

  // 模拟 MD6 逻辑：如果是紧急事件，模拟警示流转 [cite: 30, 86]
  console.log("提交数据到 /api/report/submit", { taskId: selectedTaskId.value, ...formData });

  setTimeout(() => {
    alert(formData.isEmergency ? '【紧急上报】已发送，管理后台已高亮显示！' : '巡检数据上报成功！');
    // 重置表单
    resetForm();
    isSubmitting.value = false;
  }, 800);
};

const resetForm = () => {
  formData.treeSpecies = '';
  formData.healthStatus = '健康';
  formData.image = null;
  formData.remark = '';
  formData.isEmergency = false;
  imagePreview.value = null;
};

onMounted(getLocation);
</script>

<template>
  <div class="system-layout">
    <header class="system-header">
      <div class="logo">🌲 智慧林业巡检系统 V1.0</div>
      <div class="user-info">巡检员：坤神（Date: 2025.12.23）</div>
    </header>

    <div class="main-container">
      <aside class="task-sidebar">
        <div class="module-header">
          <h3>巡检任务</h3>
          <div class="status-tabs">
            <span v-for="s in ['待执行', '进行中', '已完成']"
                  :key="s"
                  :class="{ active: filterStatus === s }"
                  @click="filterStatus = s">{{ s }}</span>
          </div>
        </div>

        <div class="task-scroll-area">
          <div v-for="task in filteredTasks"
               :key="task.id"
               class="task-card"
               :class="{ selected: selectedTaskId === task.id }"
               @click="selectedTaskId = task.id">
            <div class="card-title">{{ task.name }}</div>
            <div class="card-meta">📍 {{ task.planRoute }}</div>
            <div class="card-meta">📅 截止: {{ task.scheduledTime }}</div>
            <div class="card-id">ID: {{ task.id }}</div>
          </div>
          <div v-if="filteredTasks.length === 0" class="empty-state">无{{ filterStatus }}的任务</div>
        </div>
      </aside>

      <section class="report-content">
        <div v-if="currentTask" class="report-form-wrapper">
          <div class="form-header">
            <h3>巡检点信息上报</h3>
            <span class="current-task-tag">当前任务：{{ currentTask.name }}</span>
          </div>

          <form @submit.prevent="handleSubmit" class="grid-form">
            <div class="form-section">
              <div class="field">
                <label>树种名称 [FR3.1]</label>
                <input v-model="formData.treeSpecies" type="text" placeholder="输入采集到的树种" required />
              </div>
              <div class="field">
                <label>健康状况 [FR3.1]</label>
                <select v-model="formData.healthStatus">
                  <option value="健康">健康</option>
                  <option value="病害">病害</option>
                  <option value="虫害">虫害</option>
                </select>
              </div>
            </div>

            <div class="field">
              <label>现场照片记录</label>
              <div class="upload-box" @click="$refs.fileInput.click()">
                <input type="file" ref="fileInput" @change="handleFileUpload" hidden accept="image/*" />
                <img v-if="imagePreview" :src="imagePreview" class="full-preview" />
                <div v-else class="upload-hint">
                  <span class="upload-icon">📷</span>
                  <p>点击上传现场照片</p>
                </div>
              </div>
            </div>

            <div class="field">
              <label>备注说明</label>
              <textarea v-model="formData.remark" placeholder="记录其他异常情况..."></textarea>
            </div>

            <div class="emergency-alert" :class="{ triggered: formData.isEmergency }">
              <div class="alert-info">
                <strong>紧急事件（火情、盗伐）</strong>
                <p>开启后将直接触发管理端红色警示</p>
              </div>
              <label class="toggle">
                <input type="checkbox" v-model="formData.isEmergency" />
                <span class="slider"></span>
              </label>
            </div>

            <div class="auto-data">
              <span>系统自动记录：</span>
              <code>GPS: {{ formData.longitude || '获取中...' }}, {{ formData.latitude || '获取中...' }}</code>
              <code>时间: 2025-12-22</code>
            </div>

            <button type="submit" class="submit-btn" :disabled="isSubmitting">
              {{ isSubmitting ? '正在同步数据...' : '提交巡检记录' }}
            </button>
          </form>
        </div>

        <div v-else class="no-selection">
          <div class="guide">
            <span class="guide-icon">👈</span>
            <p>请在左侧选择一个<strong>正在进行</strong>的任务开始巡检</p>
          </div>
        </div>
      </section>
    </div>
  </div>
</template>

<style scoped>
/* 整体布局 */
.system-layout {
  display: flex;
  flex-direction: column;
  height: 100vh;
  background-color: #f0f2f5;
  color: #333;
}

.system-header {
  height: 60px;
  background: #1b3921;
  color: white;
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0 25px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.2);
}

.main-container {
  display: flex;
  flex: 1;
  overflow: hidden;
}

/* 左侧任务栏样式 */
.task-sidebar {
  width: 350px;
  background: white;
  border-right: 1px solid #ddd;
  display: flex;
  flex-direction: column;
}

.module-header {
  padding: 20px;
  border-bottom: 1px solid #eee;
}

.status-tabs {
  display: flex;
  gap: 10px;
  margin-top: 15px;
  background: #f5f5f5;
  padding: 4px;
  border-radius: 6px;
}

.status-tabs span {
  flex: 1;
  text-align: center;
  padding: 6px;
  font-size: 0.85rem;
  cursor: pointer;
  border-radius: 4px;
}

.status-tabs span.active {
  background: white;
  color: #1b3921;
  font-weight: bold;
  box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

.task-scroll-area {
  flex: 1;
  overflow-y: auto;
  padding: 15px;
}

.task-card {
  padding: 15px;
  border: 1px solid #eee;
  border-radius: 8px;
  margin-bottom: 12px;
  cursor: pointer;
  transition: all 0.2s;
  position: relative;
}

.task-card:hover { border-color: #1b3921; background: #fafafa; }
.task-card.selected { border-color: #1b3921; background: #e8f5e9; border-left: 5px solid #1b3921; }

.card-title { font-weight: bold; margin-bottom: 5px; color: #1b3921; }
.card-meta { font-size: 0.8rem; color: #666; margin-top: 3px; }
.card-id { position: absolute; top: 15px; right: 15px; font-size: 0.7rem; color: #999; }

/* 右侧表单样式 */
.report-content {
  flex: 1;
  padding: 30px;
  overflow-y: auto;
}

.report-form-wrapper {
  max-width: 800px;
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 16px rgba(0,0,0,0.05);
}

.form-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 30px;
  border-bottom: 2px solid #f0f0f0;
  padding-bottom: 15px;
}

.current-task-tag { background: #e8f5e9; color: #1b3921; padding: 4px 12px; border-radius: 20px; font-size: 0.9rem; font-weight: bold; }

.grid-form { display: flex; flex-direction: column; gap: 20px; }
.form-section { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }

.field label { display: block; font-weight: bold; margin-bottom: 8px; font-size: 0.9rem; color: #555; }
input, select, textarea { width: 100%; padding: 12px; border: 1px solid #ddd; border-radius: 6px; box-sizing: border-box; }

.upload-box {
  height: 200px;
  border: 2px dashed #ccc;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  background: #fafafa;
}

.full-preview { height: 100%; width: 100%; object-fit: contain; }
.upload-icon { font-size: 2rem; display: block; margin-bottom: 10px; }

/* 紧急开关 */
.emergency-alert {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 20px;
  background: #fff5f5;
  border-radius: 8px;
  border: 1px solid #ffcccc;
}

.emergency-alert.triggered { background: #ff4d4f; color: white; border-color: #ff4d4f; }
.emergency-alert.triggered p { color: #fdfdfd; }

/* 开关 UI */
.toggle { position: relative; width: 50px; height: 26px; }
.toggle input { opacity: 0; width: 0; height: 0; }
.slider { position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background: #ccc; transition: .4s; border-radius: 34px; }
.slider:before { position: absolute; content: ""; height: 18px; width: 18px; left: 4px; bottom: 4px; background: white; transition: .4s; border-radius: 50%; }
input:checked + .slider { background: white; }
input:checked + .slider:before { transform: translateX(24px); background: #ff4d4f; }

.auto-data { font-size: 0.8rem; color: #888; background: #f9f9f9; padding: 10px; border-radius: 4px; }
.auto-data code { margin-right: 15px; color: #1b3921; }

.submit-btn {
  background: #1b3921;
  color: white;
  padding: 16px;
  border: none;
  border-radius: 8px;
  font-size: 1.1rem;
  font-weight: bold;
  cursor: pointer;
  transition: opacity 0.2s;
}

.submit-btn:hover { opacity: 0.9; }
.no-selection { height: 100%; display: flex; align-items: center; justify-content: center; color: #999; }
.guide { text-align: center; }
.guide-icon { font-size: 3rem; display: block; margin-bottom: 15px; }
</style>