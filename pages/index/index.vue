<template>
  <view class="container">
    <!-- 顶部工具栏 -->
    <view class="toolbar">
      <button class="btn" @click="showHistory">历史</button>
      <text class="title">📢 广告助手</text>
      <button class="btn btn-primary" @click="generateAndCopy">生成并复制</button>
    </view>

    <scroll-view scroll-y class="content">
      <!-- 头部设置 -->
      <view class="card">
        <view class="card-title">🏪 商家设置</view>
        <view class="form-row">
          <text class="label">店名</text>
          <input class="input" v-model="draft.store.name" @blur="saveData" placeholder="请输入店名" />
        </view>
        <view class="form-row">
          <text class="label">电话</text>
          <input class="input" v-model="draft.store.phone" @blur="saveData" placeholder="选填" />
        </view>
        <view class="form-row">
          <text class="label">地址</text>
          <input class="input" v-model="draft.store.address" @blur="saveData" placeholder="选填" />
        </view>
        <view class="form-row">
          <text class="label">活动时间</text>
          <input class="input" v-model="draft.store.timeRange" @blur="saveData" />
        </view>
        <view class="form-row">
          <text class="label">宣传口号(每行一条)</text>
          <textarea class="textarea" v-model="slogansText" @blur="updateSlogans" />
        </view>
      </view>

      <!-- 广告模板选择 -->
      <view class="card">
        <view class="card-title">🎨 广告模板</view>
        <view class="template-row">
          <view v-for="t in adTemplates" :key="t.key" class="template-item" :class="{ active: draft.adTemplate === t.key }" @click="setAdTemplate(t.key)">
            <text class="template-name">{{ t.name }}</text>
            <text class="template-desc">{{ t.desc }}</text>
          </view>
        </view>
      </view>

      <!-- 商品分区 -->
      <view class="card">
        <view class="card-title">📦 商品分区</view>

        <view v-for="(section, sIndex) in draft.sections" :key="section.id" class="section-box">
          <view class="section-header">
            <view class="section-name-wrap">
              <text class="section-emoji">{{ section.emoji }}</text>
              <input class="section-name" v-model="section.name" @blur="updateSectionEmoji(sIndex)" placeholder="分区名称" />
            </view>
            <button class="btn-small" @click="deleteSection(sIndex)">删除</button>
          </view>

          <view class="section-actions">
            <button class="btn-ocr" @click="addItemManual(sIndex)">+ 添加商品</button>
            <button class="btn-ocr" @click="showOcrInput(sIndex)">📷 识别</button>
          </view>

          <!-- 动态商品行：根据版块字段显示 -->
          <view v-for="(item, iIndex) in section.items" :key="item.id" class="item-row">
            <input class="item-input" v-model="item.name" placeholder="品名" @blur="saveData" />
            <input v-if="section.fields.includes('spec')" class="item-input spec" v-model="item.spec" placeholder="规格" @blur="saveData" />
            <input v-if="section.fields.includes('origPrice')" class="item-input orig-price" v-model="item.origPrice" placeholder="原价" @blur="saveData" />
            <input v-if="section.fields.includes('price')" class="item-input price" v-model="item.price" placeholder="价格" @blur="saveData" />
            <picker v-if="section.fields.includes('unit')" class="item-picker" mode="selector" :range="section.units" :value="section.units.indexOf(item.unit)" @change="e => changeUnit(e, sIndex, iIndex)">
              <view class="picker-text">{{ item.unit }}</view>
            </picker>
            <button class="btn-del" @click="deleteItem(sIndex, iIndex)">✕</button>
          </view>
        </view>

        <button class="btn-add" @click="showSectionTemplatePicker">+ 添加版块</button>
      </view>

      <!-- 底部设置 -->
      <view class="card">
        <view class="card-title">📝 底部文案</view>
        <textarea class="textarea" v-model="draft.store.footer" @blur="saveData" />
      </view>

      <view style="height: 40rpx;"></view>
    </scroll-view>

    <!-- ==================== 版块模板选择器 ==================== -->
    <view v-if="showSectionPicker === -2" class="modal">
      <view class="modal-content">
        <view class="modal-header">
          <text class="modal-title">选择版块类型</text>
          <button class="btn-close" @click="closeSectionPicker">✕</button>
        </view>
        <scroll-view scroll-y style="max-height: 600rpx; padding: 16rpx;">
          <view v-for="t in sectionTemplateList" :key="t.key" class="template-option" @click="createSectionFromTemplate(t.key)">
            <text class="template-option-emoji">{{ t.emoji }}</text>
            <text class="template-option-name">{{ t.name }}</text>
          </view>
        </scroll-view>
      </view>
    </view>

    <!-- ==================== OCR弹窗 ==================== -->
    <view v-if="showOcr" class="modal">
      <view class="modal-content">
        <view class="modal-header">
          <text class="modal-title">📷 识别 / 手动输入</text>
          <button class="btn-close" @click="closeOcr">✕</button>
        </view>
        <view v-if="parsedItems.length > 0" style="padding: 20rpx; max-height: 600rpx;">
          <text style="font-size: 26rpx; color: #666; margin-bottom: 10rpx; display: block;">识别结果（勾选确认）：</text>
          <scroll-view scroll-y style="max-height: 440rpx;">
            <view v-for="(item, index) in parsedItems" :key="index" style="display: flex; align-items: center; padding: 10rpx 0; border-bottom: 1rpx solid #f0f0f0;">
              <checkbox :checked="item.selected" @click="toggleItemSelected(index)" style="margin-right: 12rpx; transform: scale(0.8);" />
              <view style="flex: 1; display: flex; flex-wrap: wrap; gap: 8rpx;">
                <input v-model="item.name" style="width: 120rpx; font-size: 26rpx; padding: 6rpx; border: 1rpx solid #e0e0e0; border-radius: 4rpx;" placeholder="品名" />
                <input v-model="item.spec" style="width: 140rpx; font-size: 26rpx; padding: 6rpx; border: 1rpx solid #e0e0e0; border-radius: 4rpx;" placeholder="规格" />
                <input v-model="item.origPrice" style="width: 100rpx; font-size: 26rpx; padding: 6rpx; border: 1rpx solid #e0e0e0; border-radius: 4rpx;" placeholder="原价" />
                <input v-model="item.price" style="width: 100rpx; font-size: 26rpx; padding: 6rpx; border: 1rpx solid #e0e0e0; border-radius: 4rpx;" placeholder="价格" />
                <input v-model="item.unit" style="width: 120rpx; font-size: 26rpx; padding: 6rpx; border: 1rpx solid #e0e0e0; border-radius: 4rpx;" placeholder="单位" />
              </view>
              <button @click="removeParsedItem(index)" style="margin-left: 8rpx; padding: 4rpx 12rpx; background: #ff4d4f; color: #fff; font-size: 22rpx; border-radius: 4rpx; border: none;">删除</button>
            </view>
          </scroll-view>
          <view style="margin-top: 10rpx; padding: 10rpx; background: #f9f9f9; border-radius: 8rpx;">
            <text style="font-size: 24rpx; color: #666;">已选择 {{ selectedCount }} / {{ parsedItems.length }} 个</text>
          </view>
        </view>
        <view v-else style="padding: 20rpx;">
          <text style="font-size: 26rpx; color: #666; margin-bottom: 10rpx; display: block;">未识别到商品，请手动输入：</text>
          <textarea class="modal-textarea" v-model="ocrText" placeholder="每行一个商品，格式：&#10;前胛肉 4.99&#10;大白菜 2.99 元/斤&#10;飘柔洗发水 38 29.9" @blur="reparseText" />
          <button class="btn" style="margin-top: 16rpx; width: 100%;" @click="reparseText">重新解析</button>
        </view>
        <view class="modal-footer">
          <button v-if="parsedItems.length > 0" class="btn" style="background:#07c160;color:#fff;" @click="confirmAddSelected">确认添加</button>
          <button v-if="parsedItems.length > 0" class="btn" @click="addManualItem">+ 手动添加</button>
          <button v-if="parsedItems.length === 0 && ocrText.trim()" class="btn" style="background:#ff9800;color:#fff;" @click="quickAdd">⏭ 快速添加</button>
          <button class="btn btn-cancel" @click="closeOcr">取消</button>
        </view>
      </view>
    </view>

    <!-- ==================== 历史弹窗 ==================== -->
    <view v-if="showHistoryModal" class="modal">
      <view class="modal-content">
        <view class="modal-header">
          <text class="modal-title">📂 历史记录</text>
          <button class="btn-close" @click="showHistoryModal = false">✕</button>
        </view>
        <scroll-view scroll-y style="max-height: 600rpx;">
          <view v-for="(h, i) in history" :key="i" class="history-item" @click="loadHistory(i)">
            <text>{{ formatTime(h.savedAt) }} - {{ h.store?.name }}</text>
          </view>
          <view v-if="history.length === 0" style="padding: 40rpx; text-align: center; color: #999;">暂无历史</view>
        </scroll-view>
        <view class="modal-footer">
          <button class="btn" @click="saveHistory">保存当前</button>
          <button class="btn btn-cancel" @click="showHistoryModal = false">关闭</button>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup>
import { ref, reactive, onMounted, computed } from 'vue';

const STORAGE_KEY = 'supermarket_ad_draft';
const HISTORY_KEY = 'supermarket_ad_history';

// ===================== 版块模板定义 =====================
const sectionTemplates = {
  groceries: { name: '🍖 生鲜肉品', emoji: '🥩', fields: ['name', 'price', 'unit'], units: ['元/斤', '元/个', '元/盒', '元/袋', '元/条', '元/只'] },
  vegetable: { name: '🥬 蔬菜',     emoji: '🥬', fields: ['name', 'price', 'unit'], units: ['元/斤', '元/个', '元/份', '元/袋', '元/扎'] },
  fruit:     { name: '🍎 水果',     emoji: '🍎', fields: ['name', 'price', 'unit'], units: ['元/斤', '元/个', '元/盒', '元/份', '元/袋'] },
  seafood:  { name: '🦐 海鲜水产',  emoji: '🦐', fields: ['name', 'price', 'unit'], units: ['元/斤', '元/条', '元/只'] },
  snack:    { name: '🍪 零食小吃',  emoji: '🍪', fields: ['name', 'spec', 'price', 'unit'], units: ['元/袋', '元/盒', '元/包', '元/瓶', '元/罐'] },
  drink:    { name: '🥤 饮料饮品',  emoji: '🥤', fields: ['name', 'spec', 'price', 'unit'], units: ['元/瓶', '元/箱', '元/罐', '元/杯'] },
  grain:    { name: '🧂 粮油调味',  emoji: '🧂', fields: ['name', 'spec', 'price', 'unit'], units: ['元/瓶', '元/袋', '元/桶', '元/包', '元/斤'] },
  cosmetic: { name: '🧴 洗化用品',  emoji: '🧴', fields: ['name', 'spec', 'origPrice', 'price', 'unit'], units: ['元/瓶', '元/支', '元/套', '元/盒'] },
  household:{ name: '🧹 家居百货',  emoji: '🧹', fields: ['name', 'spec', 'price', 'unit'], units: ['元/个', '元/套', '元/组', '元/对'] },
  daily:    { name: '🧼 日化清洁',  emoji: '🧼', fields: ['name', 'spec', 'price', 'unit'], units: ['元/瓶', '元/袋', '元/桶', '元/支'] },
  breakfast:{ name: '🥐 早点面点',  emoji: '🥐', fields: ['name', 'price', 'unit'], units: ['元/个', '元/份', '元/袋', '元/斤'] },
  egg:      { name: '🥚 蛋品',     emoji: '🥚', fields: ['name', 'price', 'unit'], units: ['元/斤', '元/板', '元/个', '元/盒'] },
  dairy:    { name: '🥛 奶品',     emoji: '🥛', fields: ['name', 'spec', 'price', 'unit'], units: ['元/瓶', '元/盒', '元/箱', '元/袋'] },
  promotion:{ name: '🛍️ 促销专区',  emoji: '🛍️', fields: ['name', 'origPrice', 'price'], units: [] },
};

const sectionTemplateList = Object.entries(sectionTemplates).map(([key, val]) => ({
  key, name: val.name, emoji: val.emoji
}));

// 字段标签映射
const fieldLabels = {
  name: '品名', spec: '规格', price: '当前价', origPrice: '原价', unit: '单位'
};

// 广告模板
const adTemplates = [
  { key: 'wechat', name: '微信群图文', desc: '带Emoji的丰富排版，适合微信群' },
  { key: 'simple', name: '简洁列表',   desc: '简洁清晰，适合打印/张贴' },
  { key: 'notice', name: '促销通知',   desc: '突出促销信息，适合朋友圈' }
];

// 默认版块列表
const defaultSections = [
  { id: '1', name: '精肉区', emoji: '🥩', template: 'groceries', fields: ['name', 'price', 'unit'], units: ['元/斤', '元/个'], items: [] },
  { id: '2', name: '蔬菜区', emoji: '🥬', template: 'vegetable', fields: ['name', 'price', 'unit'], units: ['元/斤', '元/个'], items: [] },
  { id: '3', name: '水果区', emoji: '🍎', template: 'fruit',     fields: ['name', 'price', 'unit'], units: ['元/斤', '元/个'], items: [] },
];

// ===================== 数据模型 =====================
const draft = reactive({
  store: {
    name: '嘉福隆超市公园里店',
    timeRange: '7:00—11:00',
    slogans: ['一日三餐有鲜气', '周末才有好力气'],
    phone: '',
    address: '',
    footer: '嘉福隆超市公园里店承接家庭各种红白喜事酒席和承接各企事业单位、学校、幼儿园等所需肉品、蔬菜、调味料和各种食材供应业务。'
  },
  adTemplate: 'wechat', // 广告模板
  sections: JSON.parse(JSON.stringify(defaultSections))
});

const slogansText = ref('');
const showOcr = ref(false);
const ocrText = ref('');
const parsedItems = ref([]);
const currentSectionIdx = ref(0);
const showHistoryModal = ref(false);
const showSectionPicker = ref(-1); // 版块模板选择器
const history = ref([]);

const selectedCount = computed(() => parsedItems.value.filter(item => item.selected).length);

onMounted(() => {
  loadData();
  slogansText.value = draft.store.slogans.join('\n');
});

// 判断商品属于哪个分类，返回分区类型
function getProductCategory(productName) {
  const n = productName || '';
  if (/肉|排|骨|腿|爪|心|肝|肚|肠|猪|牛|羊|鸡|鸭|鱼|肉糜/.test(n)) return 'meat';
  if (/菜|蔬|青椒|白菜|萝卜|芹|茄|豆角|土|蒜|姜|葱|辣|番|黄|苦|木|金|银|豆芽/.test(n)) return 'vegetable';
  if (/果|苹|梨|蕉|葡|桃|瓜|橘|橙|芒|荔|柚|枣|核|杏|李|柿|猕|火|龙|草|莓|荔/.test(n)) return 'fruit';
  if (/虾|蟹|贝|螺|蚬|螃|鱿|章|海|鱼|鲜/.test(n)) return 'seafood';
  if (/鸡|鸭|鹅|卤|烧|腊|熟|烤/.test(n)) return 'cooked';
  if (/蛋/.test(n)) return 'egg';
  if (/奶|酸奶|牛|饮/.test(n)) return 'dairy';
  if (/米|面|粮|油|盐|酱|醋|调|料|糖|味/.test(n)) return 'grain';
  return 'other';
}

// 根据分类找到对应的分区索引
function findSectionByCategory(category) {
  const categoryMap = {
    meat: ['肉', '排', '骨', '腿', '爪', '心', '肝', '肚', '肠', '猪', '牛', '羊', '肉区', '鲜肉', '生鲜'],
    vegetable: ['菜', '蔬', '青椒', '白菜', '萝卜', '芹', '茄', '豆角', '土', '蔬菜', '菜区', '青菜'],
    fruit: ['果', '苹', '梨', '蕉', '葡', '桃', '瓜', '橘', '橙', '芒', '荔', '柚', '水果', '果区'],
    seafood: ['虾', '蟹', '贝', '螺', '蚬', '螃', '鱿', '章', '海', '鱼', '海鲜', '水产'],
    cooked: ['鸡', '鸭', '鹅', '卤', '烧', '腊', '熟', '烤', '熟食'],
    egg: ['蛋'],
    dairy: ['奶', '酸奶', '牛', '饮', '奶品'],
    grain: ['米', '面', '粮', '油', '盐', '酱', '醋', '调', '料', '糖', '味', '粮油', '调味'],
    snack: ['零食', '小吃', '饼干', '薯片', '糖果'],
    drink: ['饮料', '饮品', '水', '茶', '酒', '可', '乐'],
    cosmetic: ['洗', '沐', '护', '肤', '洗化', '日化'],
    household: ['百货', '家居', '日用', '清洁', '厨']
  };

  const keywords = categoryMap[category] || [];

  for (let i = 0; i < draft.sections.length; i++) {
    const sectionName = draft.sections[i].name;
    for (const kw of keywords) {
      if (sectionName.includes(kw)) {
        return i;
      }
    }
  }

  return -1;
}

function loadData() {
  const saved = uni.getStorageSync(STORAGE_KEY);
  if (saved) Object.assign(draft, saved);
  // 兼容旧数据
  if (saved) {
    if (saved.footer && !saved.store?.footer) {
      draft.store.footer = saved.footer.customText || '';
    }
    if (saved.header && !saved.store?.name) {
      draft.store.name = saved.header.storeName || '';
      draft.store.timeRange = saved.header.timeRange || '';
      draft.store.slogans = saved.header.slogans || [];
    }
  }
  // 兼容旧分区数据
  draft.sections.forEach(section => {
    if (!section.fields) section.fields = ['name', 'price', 'unit'];
    if (!section.units) section.units = ['元/斤', '元/个', '元/盒', '元/袋'];
    if (!section.template) {
      section.template = 'groceries';
      section.emoji = getSectionEmoji(section.name);
    }
    section.items.forEach(item => {
      if (item.spec === undefined) item.spec = '';
      if (item.origPrice === undefined) item.origPrice = '';
    });
  });
}

function saveData() {
  uni.setStorageSync(STORAGE_KEY, JSON.parse(JSON.stringify(draft)));
}

function updateSlogans() {
  draft.store.slogans = slogansText.value.split('\n').filter(s => s.trim());
  saveData();
}

function getSectionEmoji(name) {
  const n = name || '';
  if (/肉|排|骨|腿|爪|心|肝|肚|肠/.test(n)) return '🥩';
  if (/菜|蔬|青椒|白菜|萝卜|芹|茄|豆角|土/.test(n)) return '🥬';
  if (/水|果|苹|梨|蕉|葡|桃|瓜|橘|橙|芒|荔|柚/.test(n)) return '🍎';
  if (/鱼|虾|蟹|贝|螺|蚬|螃|鱿|章|海/.test(n)) return '🦐';
  if (/鸡|鸭|鹅|卤|烧|腊|熟/.test(n)) return '🍗';
  if (/蛋/.test(n)) return '🥚';
  if (/奶|酸奶|牛/.test(n)) return '🥛';
  if (/米|面|粮|油|盐|酱|醋|调|料/.test(n)) return '🧂';
  if (/饮|可|乐|水|酒/.test(n)) return '🥤';
  if (/冰|雪|糕|冰/.test(n)) return '🍦';
  if (/饼|糕|面|包|点|心|糖/.test(n)) return '🍞';
  if (/洗|沐|护|肤|化/.test(n)) return '🧴';
  if (/百|家|居|日/.test(n)) return '🧹';
  return '📦';
}

// 添加版块（弹出模板选择器）
function addSection() {
  showSectionPicker.value = -2;
}
function showSectionTemplatePicker() {
  showSectionPicker.value = -2;
}

function createSectionFromTemplate(templateKey) {
  const tmpl = sectionTemplates[templateKey];
  if (!tmpl) return;
  draft.sections.push({
    id: Date.now().toString(),
    name: tmpl.name.replace(/[^\u4e00-\u9fa5]/g, ''),
    emoji: tmpl.emoji,
    template: templateKey,
    fields: [...tmpl.fields],
    units: [...tmpl.units],
    items: []
  });
  showSectionPicker.value = -1;
  saveData();
}

function closeSectionPicker() {
  showSectionPicker.value = -1;
}

// 自动更新分区emoji
function updateSectionEmoji(index) {
  const section = draft.sections[index];
  if (section) {
    section.emoji = getSectionEmoji(section.name);
    saveData();
  }
}

function deleteSection(idx) {
  uni.showModal({
    title: '确认删除',
    content: '确定删除这个分区吗？',
    success: (res) => {
      if (res.confirm) {
        draft.sections.splice(idx, 1);
        saveData();
      }
    }
  });
}

function createEmptyItem(section) {
  const item = { id: Date.now().toString() + Math.random(), name: '' };
  if (section.fields.includes('spec')) item.spec = '';
  if (section.fields.includes('price')) item.price = '';
  if (section.fields.includes('origPrice')) item.origPrice = '';
  if (section.fields.includes('unit')) item.unit = section.units[0] || '元/斤';
  return item;
}

function addItemManual(sIdx) {
  const section = draft.sections[sIdx];
  section.items.push(createEmptyItem(section));
  saveData();
}

function deleteItem(sIdx, iIdx) {
  draft.sections[sIdx].items.splice(iIdx, 1);
  saveData();
}

function changeUnit(e, sIdx, iIdx) {
  const section = draft.sections[sIdx];
  draft.sections[sIdx].items[iIdx].unit = section.units[e.detail.value];
  saveData();
}

// ===================== OCR识别（前端直调百度OCR，无云函数）=====================
// 百度OCR配置
const BAIDU_API_KEY = 'j6oA2HyDAfSkHBKFC14h3spG';
const BAIDU_SECRET_KEY = 'wDApVs8xX3MA2ouwAmIuSwC0XZTUXNuK';

let cachedToken = '';
let tokenExpireTime = 0;

async function getBaiduToken() {
  const now = Date.now();
  if (cachedToken && tokenExpireTime > now) return cachedToken;
  try {
    const res = await uni.request({
      url: `https://aip.baidubce.com/oauth/2.0/token?grant_type=client_credentials&client_id=${BAIDU_API_KEY}&client_secret=${BAIDU_SECRET_KEY}`,
      method: 'POST'
    });
    if (res.data && res.data.access_token) {
      cachedToken = res.data.access_token;
      tokenExpireTime = now + (29 * 24 * 60 * 60 * 1000);
      return cachedToken;
    }
  } catch (e) {
    console.error('获取百度token失败', e);
  }
  return '';
}

async function callBaiduOcr(base64) {
  const token = await getBaiduToken();
  if (!token) return null;
  try {
    const res = await uni.request({
      url: `https://aip.baidubce.com/rest/2.0/ocr/v1/accurate?access_token=${token}`,
      method: 'POST',
      header: { 'Content-Type': 'application/x-www-form-urlencoded' },
      data: { image: base64, language_type: 'CHN_ENG', detect_direction: 'true' }
    });
    if (res.data && res.data.words_result) {
      const text = res.data.words_result.map(item => smartMergeLines(item.words.trim(), res.data.words_result)).join('\n');
      // 去重合并
      const lines = text.split('\n').filter(l => l.trim());
      const merged = [];
      for (let i = 0; i < lines.length; i++) {
        const line = lines[i];
        const next = lines[i + 1];
        const isChinese = /[\u4e00-\u9fa5]/.test(line);
        const nextIsNum = next ? /^\d+(?:\.\d+)?$/.test(next) : false;
        if (isChinese && nextIsNum) {
          merged.push(`${line} ${next}`);
          i++;
        } else if (/^\d+(?:\.\d+)?$/.test(line) && merged.length > 0 && !/\d/.test(merged[merged.length - 1])) {
          merged[merged.length - 1] += ` ${line}`;
        } else {
          merged.push(line);
        }
      }
      return merged.join('\n');
    }
  } catch (e) {
    console.error('百度OCR调用失败', e);
  }
  return null;
}

function smartMergeLines(line, allLines) {
  return line;
}

function showOcrInput(sIdx) {
  currentSectionIdx.value = sIdx;
  uni.showActionSheet({
    itemList: ['拍照识别', '从相册选择', '手动输入'],
    success: (res) => {
      if (res.tapIndex === 0) { takePhoto(sIdx, 'camera'); }
      else if (res.tapIndex === 1) { takePhoto(sIdx, 'album'); }
      else {
        ocrText.value = '';
        parsedItems.value = [];
        showOcr.value = true;
      }
    }
  });
}

function takePhoto(sIdx, source) {
  currentSectionIdx.value = sIdx;
  uni.chooseImage({
    count: 1,
    sourceType: [source],
    sizeType: ['compressed'],
    success: (res) => {
      const path = res.tempFilePaths[0];
      console.log('选择图片:', path);
      processImage(path);
    },
    fail: () => { console.log('取消选择'); }
  });
}

function processImage(filePath) {
  showOcr.value = true;
  ocrText.value = '正在识别，请稍候...';

  plus.io.resolveLocalFileSystemURL(filePath, (entry) => {
    entry.file((file) => {
      const reader = new plus.io.FileReader();
      reader.onloadend = async (e) => {
        const base64 = e.target.result.split(',')[1];
        console.log('读取成功, base64长度:', base64?.length);
        ocrText.value = '正在识别...';
        const text = await callBaiduOcr(base64);
        if (text) {
          ocrText.value = text;
          const candidates = parseOcrText(text);
          parsedItems.value = candidates.map(c => ({
            name: c.name, price: c.price, spec: c.spec || '', origPrice: c.origPrice || '', unit: c.unit, category: c.category || 'other', selected: true
          }));
          uni.showToast({ title: candidates.length > 0 ? `识别到${candidates.length}个商品` : '请手动修正', icon: candidates.length > 0 ? 'success' : 'none' });
        } else {
          ocrText.value = '识别失败，请手动输入';
          uni.showToast({ title: '识别失败，请手动输入', icon: 'none' });
        }
      };
      reader.readAsDataURL(file);
    });
  }, () => { ocrText.value = '读取图片失败'; });
}

// 快速添加模式：逐行确认
function quickAdd() {
  const text = ocrText.value?.trim();
  if (!text) {
    uni.showToast({ title: '请输入内容', icon: 'none' });
    return;
  }
  
  const lines = text.split('\n').filter(l => l.trim());
  if (lines.length === 0) {
    uni.showToast({ title: '内容为空', icon: 'none' });
    return;
  }
  
  // 处理第一行
  const firstLine = lines[0].trim();
  
  // 宽松解析：提取中文和数字
  const nameMatch = firstLine.match(/[\u4e00-\u9fa5]+/);
  const priceMatch = firstLine.match(/(\d+(?:\.\d+)?)/);
  
  if (!nameMatch || !priceMatch) {
    uni.showToast({ title: '第一行格式不对', icon: 'none' });
    return;
  }
  
  const name = nameMatch[0];
  const price = priceMatch[1];
  
  // 尝试提取单位
  let unit = '元/斤';
  if (firstLine.includes('元')) {
    const afterPrice = firstLine.substring(firstLine.indexOf(price) + price.length);
    if (afterPrice.includes('元')) {
      unit = afterPrice.trim();
      if (unit.match(/^元\d/)) unit = unit.replace(/^元/, '元/');
    }
  }
  
  // 弹出确认框
  uni.showModal({
    title: '确认添加',
    content: `商品：${name}\n价格：${price}\n单位：${unit}\n\n是否正确？`,
    confirmText: '添加',
    cancelText: '跳过',
    success: (res) => {
      if (res.confirm) {
        // 添加到商品列表
        draft.sections[currentSectionIdx.value].items.push({
          id: Date.now().toString(),
          name,
          price,
          unit
        });
        saveData();
        uni.showToast({ title: '已添加', icon: 'success' });
      }
      
      // 移除第一行，继续处理下一行
      lines.shift();
      ocrText.value = lines.join('\n');
      
      // 如果还有剩余行，继续快速添加
      if (lines.length > 0) {
        setTimeout(() => quickAdd(), 300);
      } else {
        uni.showToast({ title: '全部处理完成', icon: 'success' });
        setTimeout(() => closeOcr(), 500);
      }
    }
  });
}

function closeOcr() {
  showOcr.value = false;
  ocrText.value = '';
  parsedItems.value = [];
}

function toggleItemSelected(index) {
  parsedItems.value[index].selected = !parsedItems.value[index].selected;
}

function removeParsedItem(index) {
  parsedItems.value.splice(index, 1);
}

// 手动添加一行（适配新数据模型）
function addManualItem() {
  parsedItems.value.push({
    name: '', spec: '', price: '', origPrice: '', unit: '元/斤',
    category: 'other', selected: true
  });
}

// 重新解析文本
function reparseText() {
  const text = ocrText.value;
  if (!text.trim()) {
    uni.showToast({ title: '请输入内容', icon: 'none' });
    return;
  }
  const candidates = parseOcrText(text);
  parsedItems.value = candidates.map(c => ({
    name: c.name, spec: c.spec || '', price: c.price, origPrice: c.origPrice || '',
    unit: c.unit, category: c.category || 'other', selected: true
  }));
  uni.showToast({
    title: candidates.length > 0 ? `识别到${candidates.length}个商品` : '未识别到商品',
    icon: candidates.length > 0 ? 'success' : 'none'
  });
}

// 确认添加选中的商品 - 自动分区版（适配新数据模型）
function confirmAddSelected() {
  const selected = parsedItems.value.filter(item => item.selected);
  if (selected.length === 0) {
    uni.showToast({ title: '请至少选择一个商品', icon: 'none' });
    return;
  }

  const categoryNames = {
    meat: '肉区', vegetable: '蔬菜区', fruit: '水果区',
    seafood: '海鲜区', cooked: '熟食区', egg: '蛋区',
    dairy: '奶品区', grain: '粮油区', snack: '零食区',
    drink: '饮品区', cosmetic: '洗化区', household: '百货区',
    other: '默认分区'
  };

  for (const item of selected) {
    if (!item.name.trim()) {
      uni.showToast({ title: '商品名不能为空', icon: 'none' });
      return;
    }

    let targetSectionIdx = currentSectionIdx.value;
    const category = item.category || 'other';
    if (category !== 'other') {
      const sectionIdx = findSectionByCategory(category);
      if (sectionIdx !== -1) targetSectionIdx = sectionIdx;
    }

    // 根据目标版块的字段定义创建商品
    const targetSection = draft.sections[targetSectionIdx];
    const newItem = createEmptyItem(targetSection);
    newItem.name = item.name.trim();
    if (targetSection.fields.includes('spec')) newItem.spec = item.spec || '';
    if (targetSection.fields.includes('price')) newItem.price = item.price || '';
    if (targetSection.fields.includes('origPrice')) newItem.origPrice = item.origPrice || '';
    if (targetSection.fields.includes('unit')) newItem.unit = item.unit || targetSection.units[0] || '元/斤';

    targetSection.items.push(newItem);
  }

  saveData();
  uni.showToast({ title: `成功添加${selected.length}个商品`, icon: 'success' });
  closeOcr();
}


// ===================== OCR文本解析 =====================
// 解析OCR文本，支持提取品名/规格/价格/原价/单位
function parseOcrText(text) {
  const candidates = [];
  const lines = text.split('\n').filter(l => l.trim());

  for (const line of lines) {
    let trimmed = line.trim().replace(/[￥¥\s]/g, '').replace(/_/g, '');
    const hasChinese = /[\u4e00-\u9fa5]/.test(trimmed);
    const hasNumber = /\d/.test(trimmed);
    if (!hasChinese || !hasNumber) continue;

    let name = '', spec = '', price = '', origPrice = '', unit = '元/斤';
    let matched = false;

    // 模式1: "品名 规格 数字(价格)" 或 "品名 规格 数字(原价) 数字(特价)"
    const matchOrigPrice = trimmed.match(/([\u4e00-\u9fa5a-zA-Z0-9]+)\s+(.+?)\s+(\d+(?:\.\d{1,2})?)\s+(\d+(?:\.\d{1,2})?)/);
    if (matchOrigPrice) {
      name = matchOrigPrice[1].replace(/\d+/g, '').trim();
      spec = matchOrigPrice[2].replace(/\d+(?:\.\d+)?/g, '').trim();
      origPrice = matchOrigPrice[3];
      price = matchOrigPrice[4];
      matched = true;
    }

    // 模式2: "品名 规格 数字" (如 "康师傅方便面 5元/袋")
    if (!matched) {
      const matchSpec = trimmed.match(/([\u4e00-\u9fa5]+)\s+(.+?)\s+(\d+(?:\.\d{1,2})?)/);
      if (matchSpec && matchSpec[2].length > 2) {
        name = matchSpec[1].replace(/\d+/g, '').trim();
        // 尝试拆分规格和价格剩余部分
        const remain = matchSpec[2];
        if (/[\u4e00-\u9fa5]/.test(remain) && /[a-zA-Z0-9]/.test(remain)) {
          spec = remain.replace(/\d+(?:\.\d+)?/g, '').trim();
          price = matchSpec[3];
          matched = true;
        }
      }
    }

    // 模式3: "品名 数字" (标准格式)  
    if (!matched) {
      const m = trimmed.match(/([\u4e00-\u9fa5]+)\s+(\d+(?:\.\d{1,2})?)/);
      if (m) { name = m[1].trim(); price = m[2]; matched = true; }
    }

    // 模式4: 数字在前
    if (!matched) {
      const m = trimmed.match(/(\d+(?:\.\d{1,2})?)\s*[元¥]?\s*(?:[/\\])?\s*(?:[\u4e00-\u9fa5]+)?\s*([\u4e00-\u9fa5]+)/);
      if (m) { price = m[1]; name = m[2]; matched = true; }
    }

    // 模式5: 宽松
    if (!matched) {
      const cn = trimmed.match(/[\u4e00-\u9fa5]+/g);
      const num = trimmed.match(/\d+(?:\.\d{1,2})?/g);
      if (cn && num && cn.length > 0 && num.length > 0) {
        name = cn.join('');
        price = num[num.length - 1];
        matched = true;
      }
    }

    if (matched && name && price) {
      // 提取单位
      const afterPrice = trimmed.substring(trimmed.indexOf(price) + price.length);
      const uMatch = afterPrice.match(/元?\s*[/\\]?\s*(\d*[个盒袋篮份只条瓶包扎把根])/);
      if (uMatch) unit = `元/${uMatch[1]}`;
      else if (afterPrice.includes('元')) unit = afterPrice.replace(/^元/, '元/').trim();

      name = name.replace(/\d+/g, '').trim();

      if (name.length >= 1 && name.length <= 20) {
        candidates.push({
          name, spec, price, origPrice, unit,
          category: getProductCategory(name)
        });
      }
    }
  }
  return candidates;
}



// ===================== 广告生成（多模板） =====================
// 格式化商品行
function formatItemLine(emoji, item, sectionFields) {
  let parts = [];
  if (item.name) parts.push(item.name);
  if (sectionFields.includes('spec') && item.spec) parts.push(`(${item.spec})`);
  if (sectionFields.includes('origPrice') && item.origPrice) parts.push(`原价${item.origPrice}`);
  if (sectionFields.includes('price') && item.price) parts.push(item.price);
  if (sectionFields.includes('unit') && item.unit) parts.push(item.unit);
  return `${emoji}${parts.join(' ')}`;
}

// 格式化商品行（简洁版，无emoji前缀）
function formatItemLineSimple(item, sectionFields) {
  let parts = [];
  if (item.name) parts.push(item.name);
  if (sectionFields.includes('spec') && item.spec) parts.push(`（${item.spec}）`);
  if (sectionFields.includes('origPrice') && item.origPrice) parts.push(`原价${item.origPrice}`);
  if (sectionFields.includes('price') && item.price) parts.push(item.price);
  if (sectionFields.includes('unit') && item.unit) parts.push(item.unit);
  return parts.join('  ');
}

function generateAndCopy() {
  const { store, sections, adTemplate } = draft;
  let text = '';

  if (adTemplate === 'wechat' || !adTemplate) {
    // 模板1：微信群图文
    text = `@所有人\n  🛒${store.name}🛒\n`;
    store.slogans.forEach(s => { if (s.trim()) text += `  [庆祝]${s}[庆祝]\n`; });
    text += `\n    ⏰${store.timeRange}⏰\n\n`;

    sections.forEach(sec => {
      if (sec.items.length === 0) return;
      text += `\n${sec.emoji}${sec.name}\n`;
      sec.items.forEach(item => {
        if (item.name.trim()) text += formatItemLine(sec.emoji, item, sec.fields) + '\n';
      });
    });

    text += `\n${store.footer}\n💓${store.name}.开启美好新生活💓`;
    if (store.phone) text += `\n📞${store.phone}`;

  } else if (adTemplate === 'simple') {
    // 模板2：简洁列表
    text = `═══ ${store.name} ═══\n`;
    if (store.slogans.length > 0) text += store.slogans.filter(s => s.trim()).join(' | ') + '\n';
    text += `⏰${store.timeRange}\n`;
    text += '━'.repeat(15) + '\n';

    sections.forEach(sec => {
      if (sec.items.length === 0) return;
      text += `\n◆ ${sec.name}\n`;
      sec.items.forEach(item => {
        if (item.name.trim()) text += `  ${formatItemLineSimple(item, sec.fields)}\n`;
      });
    });

    text += '\n' + '━'.repeat(15) + '\n';
    text += store.footer;
    if (store.phone) text += `\n📞${store.phone}`;

  } else if (adTemplate === 'notice') {
    // 模板3：促销通知
    text = `🔥🔥 促销通知 🔥🔥\n\n`;
    text += `🏪 ${store.name}\n`;
    text += `⏰ ${store.timeRange}\n`;

    if (store.slogans.length > 0) {
      text += '\n' + store.slogans.filter(s => s.trim()).map(s => `「${s}」`).join('\n') + '\n';
    }

    sections.forEach(sec => {
      if (sec.items.length === 0) return;
      text += `\n📌 ${sec.emoji} ${sec.name}\n`;
      sec.items.forEach(item => {
        if (item.name.trim()) {
          const line = formatItemLineSimple(item, sec.fields);
          text += `  ✅ ${line}\n`;
        }
      });
    });

    text += `\n${store.footer}\n`;
    if (store.phone) text += `📞${store.phone}\n`;
    text += '\n💓欢迎惠顾💓';
  }

  uni.setClipboardData({ data: text, success: () => uni.showToast({ title: '已复制到剪贴板', icon: 'success' }) });
}

// ===================== 广告模板切换 =====================
function setAdTemplate(t) {
  draft.adTemplate = t;
  saveData();
}

// ===================== 历史记录 =====================
function showHistory() {
  history.value = uni.getStorageSync(HISTORY_KEY) || [];
  showHistoryModal.value = true;
}

function saveHistory() {
  const item = { ...JSON.parse(JSON.stringify(draft)), savedAt: Date.now() };
  history.value.unshift(item);
  if (history.value.length > 10) history.value.pop();
  uni.setStorageSync(HISTORY_KEY, history.value);
  uni.showToast({ title: '已保存', icon: 'success' });
}

function loadHistory(idx) {
  uni.showModal({
    title: '恢复历史',
    content: '确定恢复这条历史记录吗？',
    success: (res) => {
      if (res.confirm) {
        Object.assign(draft, JSON.parse(JSON.stringify(history.value[idx])));
        delete draft.savedAt;
        slogansText.value = draft.store.slogans.join('\n');
        saveData();
        showHistoryModal.value = false;
      }
    }
  });
}

function formatTime(ts) {
  if (!ts) return '';
  const d = new Date(ts);
  return `${(d.getMonth() + 1).toString().padStart(2, '0')}-${d.getDate().toString().padStart(2, '0')} ${d.getHours().toString().padStart(2, '0')}:${d.getMinutes().toString().padStart(2, '0')}`;
}
</script>

<style>
.container { display: flex; flex-direction: column; height: 100vh; background: #f5f5f5; }
.toolbar { display: flex; justify-content: space-between; align-items: center; padding: 20rpx; background: #fff; }
.title { font-size: 32rpx; font-weight: bold; }
.btn { font-size: 26rpx; padding: 16rpx 24rpx; background: #f0f0f0; border-radius: 8rpx; border: none; }
.btn-primary { background: #07c160; color: #fff; }
.btn-small { font-size: 24rpx; padding: 8rpx 16rpx; background: #ff4d4f; color: #fff; border-radius: 8rpx; border: none; }
.btn-cancel { background: #999; color: #fff; }
.content { flex: 1; padding: 20rpx; }
.card { background: #fff; border-radius: 16rpx; padding: 24rpx; margin-bottom: 20rpx; }
.card-title { font-size: 30rpx; font-weight: bold; margin-bottom: 20rpx; }
.form-row { margin-bottom: 16rpx; }
.label { font-size: 28rpx; color: #666; margin-bottom: 8rpx; display: block; }
.input, .textarea { width: 100%; padding: 16rpx; border: 2rpx solid #e0e0e0; border-radius: 8rpx; font-size: 28rpx; line-height: 1.5; min-height: 80rpx; box-sizing: border-box; }
.textarea { height: 120rpx; }
.section-box { background: #fafafa; border-radius: 12rpx; padding: 20rpx; margin-bottom: 20rpx; }
.section-header { display: flex; justify-content: space-between; margin-bottom: 16rpx; }
.section-name { flex: 1; font-size: 28rpx; padding: 12rpx; border: 2rpx solid #e0e0e0; border-radius: 8rpx; line-height: 1.5; min-height: 72rpx; }
.section-name-wrap { flex: 1; display: flex; align-items: center; margin-right: 16rpx; }
.section-emoji { font-size: 36rpx; margin-right: 10rpx; }
.section-actions { display: flex; gap: 16rpx; margin-bottom: 16rpx; }
.btn-ocr { flex: 1; font-size: 26rpx; padding: 16rpx 0; background: #1989fa; color: #fff; border-radius: 8rpx; border: none; }
.btn-add { width: 100%; font-size: 28rpx; padding: 24rpx 0; background: #f0f0f0; color: #666; border: 2rpx dashed #ccc; border-radius: 12rpx; }

/* 动态商品行 */
.item-row { display: flex; align-items: center; gap: 8rpx; margin-bottom: 10rpx; flex-wrap: wrap; }
.item-input { flex: 1; min-width: 100rpx; font-size: 26rpx; padding: 10rpx; border: 2rpx solid #e0e0e0; border-radius: 8rpx; line-height: 1.5; min-height: 64rpx; }
.item-input.spec { flex: 1.2; }
.item-input.price { flex: 0.7; min-width: 80rpx; }
.item-input.orig-price { flex: 0.7; min-width: 80rpx; }
.item-picker { flex: 0.6; min-width: 100rpx; }
.picker-text { font-size: 24rpx; padding: 10rpx; border: 2rpx solid #e0e0e0; border-radius: 8rpx; text-align: center; background: #f5f5f5; overflow: hidden; white-space: nowrap; text-overflow: ellipsis; }
.btn-del { width: 50rpx; font-size: 24rpx; color: #ff4d4f; background: transparent; border: none; flex-shrink: 0; }

/* 广告模板选择 */
.template-row { display: flex; gap: 12rpx; flex-wrap: wrap; }
.template-item { flex: 1; min-width: 160rpx; padding: 16rpx; border: 2rpx solid #e0e0e0; border-radius: 12rpx; text-align: center; cursor: pointer; }
.template-item.active { border-color: #07c160; background: #f0fff5; }
.template-name { font-size: 26rpx; font-weight: bold; display: block; }
.template-desc { font-size: 22rpx; color: #999; margin-top: 6rpx; display: block; }

/* 版块模板选择器 */
.template-option { display: flex; align-items: center; padding: 20rpx; border-bottom: 1rpx solid #f0f0f0; }
.template-option:active { background: #f5f5f5; }
.template-option-emoji { font-size: 40rpx; margin-right: 20rpx; width: 60rpx; text-align: center; }
.template-option-name { font-size: 28rpx; font-weight: bold; }

/* 弹窗 */
.modal { position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.5); display: flex; align-items: center; justify-content: center; z-index: 1000; }
.modal-content { width: 88%; max-height: 80vh; background: #fff; border-radius: 20rpx; overflow: hidden; }
.modal-header { display: flex; justify-content: space-between; align-items: center; padding: 24rpx; border-bottom: 2rpx solid #f0f0f0; }
.modal-title { font-size: 32rpx; font-weight: bold; }
.btn-close { font-size: 36rpx; color: #999; background: transparent; border: none; }
.modal-textarea { width: 90%; height: 350rpx; margin: 20rpx auto; padding: 16rpx; border: 2rpx solid #e0e0e0; border-radius: 8rpx; font-size: 28rpx; display: block; }
.modal-footer { display: flex; gap: 16rpx; padding: 20rpx 24rpx; border-top: 2rpx solid #f0f0f0; }
.modal-footer .btn { flex: 1; }
.history-item { padding: 20rpx; border-bottom: 2rpx solid #f0f0f0; font-size: 28rpx; }
button::after { border: none; }
</style>
