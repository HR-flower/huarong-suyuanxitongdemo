<template>
  <div class="liuzhuanluru sy-yemian">
    <div class="sy-yemiantoubu">
      <h2 class="sy-yemianbiaoti">跨境流转与存证</h2>
    </div>

    <div class="luru-zhuti">
      <div class="luru-zuoce">
        <ShangpinJiandang
          :xuanzhong-suyuan-ma="dangqianShangpin?.suyuanMa || ''"
          @xuanzhong="chuliXuanzhongShangpin"
        />
      </div>

      <div class="luru-youce">
        <DanzhengShangchuan
          :bangding-danzheng="bangdingDanzheng"
          @shangchuan-chenggong="chuliDanzhengShangchuan"
          @qingchu-danzheng="bangdingDanzheng = null"
        />
        <LiuzhuanShanglian
          :dangqian-shangpin="dangqianShangpin"
          :bangding-danzheng="bangdingDanzheng"
          @shanglian-chenggong="chuliShanglianChenggong"
        />
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ShangpinJiandang from '../components/luru/ShangpinJiandang.vue';
import DanzhengShangchuan from '../components/luru/DanzhengShangchuan.vue';
import LiuzhuanShanglian from '../components/luru/LiuzhuanShanglian.vue';
import { syChufaQuanwangShuaxin } from '../gongju/syShuaxinTongzhi.js';

const dangqianShangpin = ref(null);
const bangdingDanzheng = ref(null);

// 左侧选中或新建商品后，同步给右侧单证与流转上链表单
function chuliXuanzhongShangpin(shangpin) {
  dangqianShangpin.value = shangpin;
}

// 单证上传或选用历史单证后绑定到当前流转事件
function chuliDanzhengShangchuan(danzheng) {
  bangdingDanzheng.value = danzheng;
}

// 流转事件成功上链后清空单证绑定，并通知节点监控页刷新
function chuliShanglianChenggong() {
  bangdingDanzheng.value = null;
  syChufaQuanwangShuaxin();
}
</script>

<style scoped>
.liuzhuanluru {
  gap: 16px;
}

.luru-zhuti {
  flex: 1;
  display: grid;
  grid-template-columns: minmax(360px, 1fr) minmax(420px, 1.15fr);
  gap: 16px;
  align-items: start;
}

.luru-zuoce,
.luru-youce {
  display: flex;
  flex-direction: column;
  gap: 16px;
  min-width: 0;
}

@media (max-width: 1080px) {
  .luru-zhuti {
    grid-template-columns: 1fr;
  }
}
</style>
