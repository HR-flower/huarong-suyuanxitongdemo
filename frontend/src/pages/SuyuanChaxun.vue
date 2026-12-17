<template>
  <div class="suyuanchaxun sy-yemian">
    <div class="sy-yemiantoubu">
      <h2 class="sy-yemianbiaoti">扫码溯源与验真</h2>
    </div>

    <el-card shadow="never" class="soukuo sy-kapian sy-jianju-shang sy-jianju-xia">
      <div class="sousuohang">
        <el-input
          v-model="suyuanMaShuru"
          placeholder="输入或粘贴溯源码，例如 FTP-2026-0001"
          clearable
          size="large"
          @keyup.enter="zhixingChaxun"
          @clear="qingchuJieguo"
        />
        <el-button
          type="primary"
          size="large"
          :loading="jiazaiZhong"
          @click="zhixingChaxun"
        >
          查询溯源链路
        </el-button>
      </div>
      <div class="sousuo-tishi">
        支持从左侧「流转录入」页生成的溯源码直接查询，也可通过链接参数自动带入。
      </div>
    </el-card>

    <div class="chaxun-zhuti">
      <div class="chaxun-zuoce">
        <SuyuanShijianzhou
          :chaxun-jieguo="chaxunJieguo"
          :chaxun-cuowu="chaxunCuowu"
          :jiazai-zhong="jiazaiZhong"
          :danzheng-liebiao="danzhengLiebiao"
          @daoru-heyan="chuliDaoruHeyan"
        />
      </div>

      <div class="chaxun-youce">
        <DanzhengHeyan :moren-suyuan-ma="heyanSuyuanMa" />
      </div>
    </div>
  </div>
</template>

<script setup>
import { onMounted, ref, watch } from 'vue';
import { useRoute } from 'vue-router';
import { ElMessage } from 'element-plus';
import SuyuanShijianzhou from '../components/chaxun/SuyuanShijianzhou.vue';
import DanzhengHeyan from '../components/chaxun/DanzhengHeyan.vue';
import { chaxunSuyuanShijianzhou } from '../api/suyuanApi.js';
import { huoquDanzhengLiebiao } from '../api/danzhengApi.js';

const route = useRoute();

const suyuanMaShuru = ref('');
const chaxunJieguo = ref(null);
const chaxunCuowu = ref('');
const jiazaiZhong = ref(false);
const danzhengLiebiao = ref([]);
const heyanSuyuanMa = ref('');

// 执行溯源时间轴查询
async function zhixingChaxun() {
  const suyuanMa = suyuanMaShuru.value.trim();
  if (!suyuanMa) {
    ElMessage.warning('请输入要查询的溯源码');
    return;
  }

  jiazaiZhong.value = true;
  chaxunCuowu.value = '';
  try {
    const jieguo = await chaxunSuyuanShijianzhou(suyuanMa);
    chaxunJieguo.value = jieguo;
    heyanSuyuanMa.value = suyuanMa;
  } catch (err) {
    chaxunJieguo.value = null;
    chaxunCuowu.value = err.message || '溯源查询失败，请确认溯源码是否正确';
  } finally {
    jiazaiZhong.value = false;
  }
}

function qingchuJieguo() {
  chaxunJieguo.value = null;
  chaxunCuowu.value = '';
}

// 时间轴中的“带此码去验真”联动右侧单证验真范围
function chuliDaoruHeyan(suyuanMa) {
  heyanSuyuanMa.value = suyuanMa;
}

// 加载链下已存证单证列表，用于时间轴中的原件下载
async function jiazaiDanzhengLiebiao() {
  try {
    const jieguo = await huoquDanzhengLiebiao();
    danzhengLiebiao.value = jieguo.shuju || [];
  } catch (err) {
    console.warn('读取已存证单证列表失败:', err.message);
  }
}

// 从路由参数带入溯源码并自动查询
function chuliLuyouCanshu() {
  const suyuanMa = typeof route.query.suyuanMa === 'string' ? route.query.suyuanMa.trim() : '';
  if (suyuanMa) {
    suyuanMaShuru.value = suyuanMa;
    zhixingChaxun();
  }
}

watch(
  () => route.query.suyuanMa,
  () => {
    chuliLuyouCanshu();
  }
);

onMounted(() => {
  jiazaiDanzhengLiebiao();
  chuliLuyouCanshu();
});
</script>

<style scoped>
.suyuanchaxun {
  gap: 4px;
}

.sousuohang {
  display: flex;
  gap: 12px;
  align-items: center;
}

.sousuo-tishi {
  margin-top: 8px;
  font-size: 12px;
  color: var(--sy-cizi);
}

.chaxun-zhuti {
  flex: 1;
  display: grid;
  grid-template-columns: minmax(440px, 1.35fr) minmax(320px, 1fr);
  gap: 16px;
  align-items: start;
}

.chaxun-zuoce,
.chaxun-youce {
  display: flex;
  flex-direction: column;
  min-width: 0;
}

@media (max-width: 1080px) {
  .chaxun-zhuti {
    grid-template-columns: 1fr;
  }
}
</style>
