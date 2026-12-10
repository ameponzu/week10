<script setup>
import { ref, computed, watch, useTemplateRef } from 'vue'

// 飲料菜單
const DRINKS = [
  { name: '珍珠奶茶', price: 60, icon: '🧋', desc: '招牌醇厚' },
  { name: '熟成紅茶', price: 35, icon: '🫖', desc: '回甘果香' },
  { name: '四季春青茶', price: 35, icon: '🍃', desc: '清爽解膩' },
  { name: '焙火烏龍拿鐵', price: 65, icon: '🥛', desc: '濃郁炭焙' },
  { name: '黑糖波霸鮮奶', price: 70, icon: '🍯', desc: '手炒黑糖' },
  { name: '楊枝甘露', price: 85, icon: '🥭', desc: '季節限定' }
]

const SWEETNESS_OPTIONS = ['正常糖', '少糖', '半糖', '微糖', '無糖']
const ICE_OPTIONS = ['正常冰', '少冰', '微冰', '去冰', '溫', '熱']
const TOPPING_OPTIONS = [
  { name: '珍珠', price: 10 },
  { name: '椰果', price: 10 },
  { name: '奶蓋', price: 20 }
]

const FREE_SHIPPING_THRESHOLD = 200
const STORAGE_KEY = 'smart_drink_orders_week10'

// Bonus: Vue 3.5 useTemplateRef() 控制游標自動聚焦
const ordererInputRef = useTemplateRef('ordererInput')

// 表單雙向綁定資料
const form = ref({
  orderer: '',
  drinkName: DRINKS[0].name,
  sweetness: '微糖',
  ice: '微冰',
  toppings: [],
  quantity: 1
})

// Bonus: 搜尋與甜度篩選狀態
const searchKeyword = ref('')
const filterSweetness = ref('全部')

// 讀取 localStorage
const loadOrders = () => {
  try {
    const raw = localStorage.getItem(STORAGE_KEY)
    return raw ? JSON.parse(raw) : []
  } catch {
    return []
  }
}

const orders = ref(loadOrders())

// 必備功能：watch(..., { deep: true }) 自動同步至 localStorage
watch(
  orders,
  (newOrders) => {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(newOrders))
  },
  { deep: true }
)

const selectedDrink = computed(() => {
  return DRINKS.find((d) => d.name === form.value.drinkName) || DRINKS[0]
})

const currentUnitPrice = computed(() => {
  const basePrice = selectedDrink.value.price
  const toppingsPrice = form.value.toppings.reduce((sum, toppingName) => {
    const found = TOPPING_OPTIONS.find((t) => t.name === toppingName)
    return sum + (found ? found.price : 0)
  }, 0)
  return basePrice + toppingsPrice
})

const currentSubtotal = computed(() => {
  return currentUnitPrice.value * Math.max(1, Number(form.value.quantity) || 1)
})

// 必備功能：computed() 即時計算總杯數與總金額
const totalCups = computed(() => {
  return orders.value.reduce((sum, item) => sum + item.quantity, 0)
})

const totalAmount = computed(() => {
  return orders.value.reduce((sum, item) => sum + item.subtotal, 0)
})

const isFreeShipping = computed(() => totalAmount.value >= FREE_SHIPPING_THRESHOLD)

const remainingForFreeShipping = computed(() => {
  return Math.max(0, FREE_SHIPPING_THRESHOLD - totalAmount.value)
})

const freeShippingProgress = computed(() => {
  return Math.min(100, Math.round((totalAmount.value / FREE_SHIPPING_THRESHOLD) * 100))
})

// Bonus: 搜尋與甜度篩選後的清單
const filteredOrders = computed(() => {
  const keyword = searchKeyword.value.trim().toLowerCase()
  return orders.value.filter((item) => {
    const matchKeyword =
      !keyword ||
      item.orderer.toLowerCase().includes(keyword) ||
      item.drinkName.toLowerCase().includes(keyword)
    const matchSweetness =
      filterSweetness.value === '全部' || item.sweetness === filterSweetness.value
    return matchKeyword && matchSweetness
  })
})

const adjustQuantity = (delta) => {
  const current = Number(form.value.quantity) || 1
  form.value.quantity = Math.min(99, Math.max(1, current + delta))
}

const addOrder = () => {
  if (!form.value.orderer) {
    ordererInputRef.value?.focus()
    return
  }

  const validQuantity = Math.max(1, Number(form.value.quantity) || 1)
  const unitPrice = currentUnitPrice.value

  orders.value.unshift({
    id: `${Date.now()}-${Math.random().toString(36).slice(2, 7)}`,
    orderer: form.value.orderer,
    drinkName: selectedDrink.value.name,
    drinkIcon: selectedDrink.value.icon,
    sweetness: form.value.sweetness,
    ice: form.value.ice,
    toppings: [...form.value.toppings],
    quantity: validQuantity,
    unitPrice,
    subtotal: unitPrice * validQuantity
  })

  form.value.orderer = ''
  form.value.toppings = []
  form.value.quantity = 1

  // Bonus: 送出後游標自動回到訂購人輸入框
  ordererInputRef.value?.focus()
}

const removeOrder = (id) => {
  orders.value = orders.value.filter((item) => item.id !== id)
}

const clearAllOrders = () => {
  if (orders.value.length === 0) return
  if (confirm('確定要清空所有飲料訂單嗎？')) {
    orders.value = []
    searchKeyword.value = ''
    filterSweetness.value = '全部'
  }
}
</script>

<template>
  <div class="app-shell">
    <!-- 豐富層次背景裝飾層（網格紋理 + 奶茶拉花波浪 + 漂浮珍珠與茶葉剪影） -->
    <div class="bg-decor" aria-hidden="true">
      <div class="bg-pattern"></div>
      <div class="bg-glow glow-left"></div>
      <div class="bg-glow glow-right"></div>

      <!-- 底部奶茶波浪曲線 -->
      <svg class="bg-wave" viewBox="0 0 1440 320" preserveAspectRatio="none">
        <path
          fill="rgba(180, 108, 52, 0.08)"
          d="M0,192L60,181.3C120,171,240,149,360,165.3C480,181,600,235,720,240C840,245,960,203,1080,176C1200,149,1320,139,1380,133.3L1440,128L1440,320L0,320Z"
        />
        <path
          fill="rgba(142, 74, 30, 0.06)"
          d="M0,256L80,245.3C160,235,320,213,480,218.7C640,224,800,256,960,261.3C1120,267,1280,245,1360,234.7L1440,224L1440,320L0,320Z"
        />
      </svg>

      <!-- 右上角幾何同心圓茶杯水印 -->
      <svg class="bg-ring ring-tr" viewBox="0 0 320 320" fill="none">
        <circle cx="160" cy="160" r="145" stroke="rgba(154,74,28,0.11)" stroke-width="1.5" stroke-dasharray="8 8" />
        <circle cx="160" cy="160" r="110" stroke="rgba(154,74,28,0.09)" stroke-width="1.5" />
        <circle cx="160" cy="160" r="72" fill="rgba(217,119,6,0.06)" />
      </svg>

      <!-- 左下角幾何波紋與茶葉線條 -->
      <svg class="bg-ring ring-bl" viewBox="0 0 300 300" fill="none">
        <circle cx="150" cy="150" r="130" stroke="rgba(154,74,28,0.1)" stroke-width="1.5" />
        <path
          d="M85 215C105 145 160 100 225 85C210 155 165 205 85 215Z"
          fill="rgba(154,74,28,0.07)"
          stroke="rgba(154,74,28,0.14)"
          stroke-width="1.5"
        />
        <path d="M85 215L195 112" stroke="rgba(154,74,28,0.14)" stroke-width="1.5" />
      </svg>

      <!-- 散落漂浮珍珠泡泡 -->
      <span class="boba-dot dot-1"></span>
      <span class="boba-dot dot-2"></span>
      <span class="boba-dot dot-3"></span>
      <span class="boba-dot dot-4"></span>
      <span class="boba-dot dot-5"></span>
      <span class="boba-dot dot-6"></span>
    </div>

    <!-- 主內容滿版框架 -->
    <div class="dashboard-frame">
      <!-- 俐落頂部導覽列（釋放垂直空間） -->
      <header class="top-bar">
        <div class="brand-area">
          <div class="brand-logo">🧋</div>
          <div class="brand-text">
            <div class="brand-title-row">
              <h1>智慧手搖飲點單系統</h1>
              <span class="brand-tag">TEA STUDIO POS</span>
            </div>
            <p>現點現泡的溫柔茶香・即時算帳、自動存檔與滿額免運追蹤</p>
          </div>
        </div>

        <div class="top-status">
          <div class="status-pill">
            <span class="live-dot"></span>
            <span>自動存檔已開啟</span>
          </div>
          <div class="status-pill accent-pill">
            <span>免運門檻 ${{ FREE_SHIPPING_THRESHOLD }}</span>
          </div>
        </div>
      </header>

      <!-- 雙欄等高滿版主區 -->
      <main class="workspace-grid">
        <!-- 左欄：點單客製面板 -->
        <section class="panel form-panel">
          <div class="panel-header">
            <div class="panel-title-wrap">
              <h2>填寫飲料客製單</h2>
              <span class="sub-badge">單杯客製</span>
            </div>
            <span class="hint-text">送出後自動回到姓名欄</span>
          </div>

          <form @submit.prevent="addOrder" class="order-form">
            <div class="form-fields">
              <!-- 訂購人 (.trim) -->
              <div class="form-group">
                <label for="orderer-name" class="field-label">
                  <span>👤 訂購人姓名</span>
                  <span class="required-tag">必填</span>
                </label>
                <input
                  id="orderer-name"
                  ref="ordererInput"
                  v-model.trim="form.orderer"
                  type="text"
                  class="styled-input"
                  placeholder="輸入名字（例如：阿明、小美）"
                  required
                />
              </div>

              <!-- 飲料品項：3x2 卡片網格，省高度又填滿寬度 -->
              <div class="form-group">
                <span class="field-label">🍵 選擇飲品</span>
                <div class="drink-grid">
                  <label
                    v-for="drink in DRINKS"
                    :key="drink.name"
                    class="drink-card"
                    :class="{ active: form.drinkName === drink.name }"
                  >
                    <input
                      v-model="form.drinkName"
                      type="radio"
                      name="drinkName"
                      :value="drink.name"
                      class="sr-only"
                    />
                    <div class="drink-card-top">
                      <span class="drink-emoji">{{ drink.icon }}</span>
                      <span class="drink-price">${{ drink.price }}</span>
                    </div>
                    <div class="drink-name">{{ drink.name }}</div>
                    <div class="drink-desc">{{ drink.desc }}</div>
                  </label>
                </div>
              </div>

              <!-- 甜度 (Radio) -->
              <div class="form-group">
                <span class="field-label">🍯 甜度調整</span>
                <div class="chip-row">
                  <label
                    v-for="level in SWEETNESS_OPTIONS"
                    :key="level"
                    class="chip-btn"
                    :class="{ active: form.sweetness === level }"
                  >
                    <input
                      v-model="form.sweetness"
                      type="radio"
                      name="sweetness"
                      :value="level"
                      class="sr-only"
                    />
                    {{ level }}
                  </label>
                </div>
              </div>

              <!-- 冰塊 (Radio) -->
              <div class="form-group">
                <span class="field-label">🧊 溫度與冰塊</span>
                <div class="chip-row">
                  <label
                    v-for="ice in ICE_OPTIONS"
                    :key="ice"
                    class="chip-btn"
                    :class="{ active: form.ice === ice }"
                  >
                    <input
                      v-model="form.ice"
                      type="radio"
                      name="ice"
                      :value="ice"
                      class="sr-only"
                    />
                    {{ ice }}
                  </label>
                </div>
              </div>

              <!-- 加料多選 (Checkbox) -->
              <div class="form-group">
                <span class="field-label">✨ 口感加料（可複選）</span>
                <div class="chip-row">
                  <label
                    v-for="topping in TOPPING_OPTIONS"
                    :key="topping.name"
                    class="chip-btn topping-chip"
                    :class="{ active: form.toppings.includes(topping.name) }"
                  >
                    <input
                      v-model="form.toppings"
                      type="checkbox"
                      :value="topping.name"
                      class="sr-only"
                    />
                    <span>{{ topping.name }}</span>
                    <span class="topping-price">+${{ topping.price }}</span>
                  </label>
                </div>
              </div>
            </div>

            <!-- 底部整合結帳操作列（杯數 + 小計 + 加入按鈕一氣呵成） -->
            <div class="action-dock">
              <div class="qty-block">
                <label for="drink-qty" class="dock-label">杯數</label>
                <div class="qty-stepper">
                  <button
                    type="button"
                    class="step-btn"
                    aria-label="減少一杯"
                    @click="adjustQuantity(-1)"
                  >
                    −
                  </button>
                  <input
                    id="drink-qty"
                    v-model.number="form.quantity"
                    type="number"
                    min="1"
                    max="99"
                    class="qty-input"
                  />
                  <button
                    type="button"
                    class="step-btn"
                    aria-label="增加一杯"
                    @click="adjustQuantity(1)"
                  >
                    ＋
                  </button>
                </div>
              </div>

              <div class="subtotal-block">
                <span class="dock-label">本筆小計</span>
                <strong class="subtotal-amount">${{ currentSubtotal }}</strong>
              </div>

              <button type="submit" class="btn-submit">
                <span>加入清單</span>
                <span class="btn-arrow">→</span>
              </button>
            </div>
          </form>
        </section>

        <!-- 右欄：點單明細看板（清單內部捲動，外框滿版對齊） -->
        <section class="panel list-panel">
          <div class="panel-header">
            <div class="panel-title-wrap">
              <h2>點單明細看板</h2>
              <span class="count-pill">{{ orders.length }} 筆訂單</span>
            </div>
            <button
              v-if="orders.length > 0"
              type="button"
              class="btn-clear"
              @click="clearAllOrders"
            >
              🗑️ 一鍵清空
            </button>
          </div>

          <!-- 總杯數 + 總金額 -->
          <div class="metrics-row">
            <div class="metric-card">
              <span class="metric-label">目前總杯數</span>
              <div class="metric-num">
                <strong>{{ totalCups }}</strong>
                <span>杯</span>
              </div>
            </div>
            <div class="metric-card accent-metric">
              <span class="metric-label">訂單總金額</span>
              <div class="metric-num price">
                <span>$</span>
                <strong>{{ totalAmount }}</strong>
              </div>
            </div>
          </div>

          <!-- 免運進度條 (:class 高亮顯示免運達標) -->
          <div class="shipping-bar" :class="{ 'free-shipping-reached': isFreeShipping }">
            <div class="shipping-info">
              <span v-if="isFreeShipping">🎉 已達 ${{ FREE_SHIPPING_THRESHOLD }} 元「免運達標」！</span>
              <span v-else>🛵 滿 ${{ FREE_SHIPPING_THRESHOLD }} 元免運，再湊 ${{ remainingForFreeShipping }} 元就達標</span>
              <span class="shipping-pct">{{ freeShippingProgress }}%</span>
            </div>
            <div class="progress-track">
              <div class="progress-fill" :style="{ width: `${freeShippingProgress}%` }"></div>
            </div>
          </div>

          <!-- Bonus: 搜尋與甜度篩選列 -->
          <div v-if="orders.length > 0" class="filter-bar">
            <div class="search-wrap">
              <span class="search-icon">🔍</span>
              <input
                v-model.trim="searchKeyword"
                type="search"
                class="styled-input search-input"
                placeholder="搜尋訂購人或飲料名稱..."
              />
            </div>
            <select v-model="filterSweetness" class="styled-select">
              <option value="全部">全部甜度</option>
              <option v-for="level in SWEETNESS_OPTIONS" :key="level" :value="level">
                {{ level }}
              </option>
            </select>
          </div>

          <!-- 訂單內容區（填滿剩餘高度，過多時僅在此區內部捲動） -->
          <div class="orders-viewport">
            <!-- 空狀態提示 (v-if) -->
            <div v-if="orders.length === 0" class="empty-state">
              <div class="empty-circle">🧋</div>
              <p class="empty-title">點單目前還空空的喔！</p>
              <p class="empty-desc">
                從左側挑選喜歡的飲品、甜度冰塊與加料按下「加入清單」，<br />
                訂單會即時計算金額並自動存檔，重整頁面也不會消失。
              </p>
            </div>

            <!-- 篩選無結果提示 -->
            <div v-else-if="filteredOrders.length === 0" class="empty-state">
              <div class="empty-circle">🔎</div>
              <p class="empty-title">找不到符合條件的訂單</p>
              <p class="empty-desc">試著清空搜尋關鍵字，或將甜度篩選切回「全部甜度」。</p>
            </div>

            <!-- 動態清單 (v-for + 唯一 :key) -->
            <TransitionGroup v-else name="ticket-anim" tag="ul" class="order-list">
              <li v-for="item in filteredOrders" :key="item.id" class="order-ticket">
                <div class="ticket-stripe"></div>

                <div class="ticket-body">
                  <div class="ticket-head">
                    <span class="orderer-badge">{{ item.orderer }}</span>
                    <strong class="ticket-drink">{{ item.drinkIcon || '🧋' }} {{ item.drinkName }}</strong>
                    <span class="ticket-qty">× {{ item.quantity }}</span>
                  </div>
                  <div class="ticket-tags">
                    <span class="tag">{{ item.sweetness }}</span>
                    <span class="tag">{{ item.ice }}</span>
                    <span v-if="item.toppings.length > 0" class="tag tag-topping">
                      ＋{{ item.toppings.join('、') }}
                    </span>
                    <span v-else class="tag tag-plain">原味無加料</span>
                  </div>
                </div>

                <div class="ticket-end">
                  <div class="ticket-price-col">
                    <strong class="ticket-subtotal">${{ item.subtotal }}</strong>
                    <span v-if="item.quantity > 1" class="ticket-unit">單杯 ${{ item.unitPrice }}</span>
                  </div>
                  <button
                    type="button"
                    class="btn-delete"
                    title="刪除此筆訂單"
                    @click="removeOrder(item.id)"
                  >
                    ✕
                  </button>
                </div>
              </li>
            </TransitionGroup>
          </div>
        </section>
      </main>
    </div>
  </div>
</template>

<style scoped>
:global(html),
:global(body) {
  margin: 0;
  padding: 0;
  height: 100%;
  font-family: 'Noto Sans TC', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  background-color: #f3eadf;
  color: #2f221b;
  -webkit-font-smoothing: antialiased;
}

:global(*) {
  box-sizing: border-box;
}

/* 桌機版鎖定 100dvh 滿版免滾動 */
.app-shell {
  position: relative;
  height: 100dvh;
  width: 100%;
  overflow: hidden;
  display: flex;
  flex-direction: column;
  padding: 18px 26px 20px;
  background: linear-gradient(135deg, #f6ede2 0%, #efe2d1 52%, #f5ebdf 100%);
}

/* ===== 豐富背景裝飾層 ===== */
.bg-decor {
  position: fixed;
  inset: 0;
  z-index: 0;
  pointer-events: none;
  overflow: hidden;
}

/* 細緻咖啡館點點紋理 */
.bg-pattern {
  position: absolute;
  inset: 0;
  background-image:
    radial-gradient(rgba(148, 86, 40, 0.14) 1.15px, transparent 1.15px),
    radial-gradient(rgba(180, 114, 58, 0.08) 1.15px, transparent 1.15px);
  background-size: 28px 28px;
  background-position: 0 0, 14px 14px;
}

.bg-glow {
  position: absolute;
  border-radius: 50%;
  filter: blur(75px);
}

.glow-left {
  width: 520px;
  height: 520px;
  top: -150px;
  left: -120px;
  background: radial-gradient(circle, rgba(217, 130, 54, 0.24), transparent 70%);
}

.glow-right {
  width: 500px;
  height: 500px;
  bottom: -160px;
  right: -100px;
  background: radial-gradient(circle, rgba(168, 88, 36, 0.2), transparent 70%);
}

.bg-wave {
  position: absolute;
  left: 0;
  right: 0;
  bottom: 0;
  width: 100%;
  height: 36vh;
}

.bg-ring {
  position: absolute;
  width: 340px;
  height: 340px;
}

.ring-tr {
  top: -70px;
  right: -55px;
}

.ring-bl {
  bottom: -65px;
  left: -55px;
}

/* 漂浮珍珠點綴 */
.boba-dot {
  position: absolute;
  border-radius: 50%;
  background: radial-gradient(circle at 32% 30%, rgba(196, 126, 72, 0.34), rgba(114, 58, 24, 0.2));
  box-shadow: inset -2px -2px 6px rgba(92, 46, 18, 0.15);
}

.dot-1 { width: 22px; height: 22px; top: 14%; left: 4%; }
.dot-2 { width: 14px; height: 14px; top: 26%; left: 7%; opacity: 0.7; }
.dot-3 { width: 28px; height: 28px; bottom: 18%; right: 3.5%; }
.dot-4 { width: 16px; height: 16px; bottom: 30%; right: 6.5%; opacity: 0.75; }
.dot-5 { width: 18px; height: 18px; top: 60%; left: 2.2%; opacity: 0.65; }
.dot-6 { width: 12px; height: 12px; top: 16%; right: 11%; opacity: 0.6; }

/* ===== 主內容框架（寬螢幕滿版撐開） ===== */
.dashboard-frame {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 1520px;
  margin: 0 auto;
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  gap: 16px;
}

/* 頂部導覽列 */
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  padding: 12px 22px;
  border-radius: 18px;
  background: rgba(255, 252, 247, 0.84);
  backdrop-filter: blur(14px);
  border: 1px solid rgba(219, 198, 175, 0.8);
  box-shadow: 0 8px 24px rgba(102, 58, 26, 0.06);
  flex-shrink: 0;
}

.brand-area {
  display: flex;
  align-items: center;
  gap: 14px;
}

.brand-logo {
  width: 46px;
  height: 46px;
  border-radius: 14px;
  background: linear-gradient(135deg, #f9e6cf, #edd0b0);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1.6rem;
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.8);
}

.brand-title-row {
  display: flex;
  align-items: center;
  gap: 10px;
}

.brand-text h1 {
  margin: 0;
  font-size: 1.38rem;
  font-weight: 800;
  color: #2c1d15;
  letter-spacing: -0.01em;
}

.brand-tag {
  font-size: 0.7rem;
  font-weight: 800;
  letter-spacing: 0.1em;
  padding: 3px 9px;
  border-radius: 999px;
  background: rgba(154, 74, 28, 0.12);
  color: #9a4a1c;
}

.brand-text p {
  margin: 2px 0 0;
  font-size: 0.82rem;
  color: #7c6656;
}

.top-status {
  display: flex;
  align-items: center;
  gap: 10px;
}

.status-pill {
  display: inline-flex;
  align-items: center;
  gap: 7px;
  padding: 7px 13px;
  border-radius: 999px;
  background: #faf4ec;
  border: 1px solid #e6d6c3;
  font-size: 0.8rem;
  font-weight: 700;
  color: #5f4b3d;
}

.accent-pill {
  background: #fdf0e3;
  border-color: #ecc9a5;
  color: #9a4a1c;
}

.live-dot {
  width: 8px;
  height: 8px;
  border-radius: 50%;
  background: #22c55e;
  box-shadow: 0 0 0 3px rgba(34, 197, 94, 0.22);
}

/* 雙欄等高工作區 */
.workspace-grid {
  flex: 1;
  min-height: 0;
  display: grid;
  grid-template-columns: 1.15fr 1fr;
  gap: 20px;
}

.panel {
  background: rgba(255, 253, 249, 0.88);
  backdrop-filter: blur(16px);
  border-radius: 22px;
  padding: 20px 24px;
  border: 1px solid rgba(220, 200, 178, 0.85);
  box-shadow: 0 14px 36px rgba(96, 56, 26, 0.08);
  display: flex;
  flex-direction: column;
  min-height: 0;
  height: 100%;
}

.panel-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 14px;
  padding-bottom: 12px;
  border-bottom: 1px dashed #e7d9c8;
  flex-shrink: 0;
}

.panel-title-wrap {
  display: flex;
  align-items: center;
  gap: 10px;
}

.panel-header h2 {
  margin: 0;
  font-size: 1.15rem;
  font-weight: 800;
  color: #2f221b;
}

.sub-badge,
.count-pill {
  font-size: 0.76rem;
  font-weight: 700;
  padding: 3px 10px;
  border-radius: 999px;
  background: #f3e6d6;
  color: #8a441d;
}

.hint-text {
  font-size: 0.76rem;
  color: #937d6d;
}

/* ===== 左側表單 ===== */
.order-form {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 14px;
}

.form-fields {
  flex: 1;
  min-height: 0;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  gap: 12px;
  overflow-y: auto;
  padding-right: 2px;
}

.form-group {
  display: flex;
  flex-direction: column;
  gap: 7px;
}

.field-label {
  display: flex;
  align-items: center;
  justify-content: space-between;
  font-size: 0.86rem;
  font-weight: 700;
  color: #4c382c;
}

.required-tag {
  font-size: 0.72rem;
  font-weight: 700;
  color: #c25e28;
  background: #fdf0e6;
  padding: 2px 8px;
  border-radius: 999px;
}

.styled-input,
.styled-select {
  width: 100%;
  padding: 9px 13px;
  border-radius: 11px;
  border: 1.5px solid #e1d2c1;
  background: #ffffff;
  color: #2f221b;
  font-size: 0.92rem;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.styled-input:focus,
.styled-select:focus {
  outline: none;
  border-color: #b45d28;
  box-shadow: 0 0 0 3px rgba(180, 93, 40, 0.14);
}

/* 飲料 3×2 卡片網格 */
.drink-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 10px;
}

.drink-card {
  display: flex;
  flex-direction: column;
  gap: 3px;
  padding: 10px 12px;
  border-radius: 14px;
  border: 1.5px solid #e8dbcd;
  background: #ffffff;
  cursor: pointer;
  user-select: none;
  transition: all 0.18s ease;
}

.drink-card:hover {
  border-color: #d19d6b;
  transform: translateY(-1px);
  box-shadow: 0 4px 12px rgba(138, 75, 36, 0.08);
}

.drink-card.active {
  border-color: #a65221;
  background: linear-gradient(145deg, #fffaf4, #fcefd9);
  box-shadow: 0 6px 14px rgba(166, 82, 33, 0.15);
}

.drink-card-top {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 2px;
}

.drink-emoji {
  font-size: 1.35rem;
  line-height: 1;
}

.drink-price {
  font-size: 0.88rem;
  font-weight: 800;
  color: #a65221;
  background: rgba(166, 82, 33, 0.09);
  padding: 2px 7px;
  border-radius: 999px;
}

.drink-name {
  font-size: 0.9rem;
  font-weight: 800;
  color: #2f221b;
}

.drink-desc {
  font-size: 0.74rem;
  color: #8b7565;
}

/* 選項膠囊按鈕 */
.chip-row {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
}

.chip-btn {
  display: inline-flex;
  align-items: center;
  gap: 5px;
  padding: 6px 13px;
  border-radius: 999px;
  border: 1.5px solid #e3d4c3;
  background: #ffffff;
  color: #5e4b3e;
  font-size: 0.84rem;
  font-weight: 600;
  cursor: pointer;
  user-select: none;
  transition: all 0.15s ease;
}

.chip-btn:hover {
  border-color: #c88652;
  color: #9a4a1c;
}

.chip-btn.active {
  background: #9a4a1c;
  border-color: #9a4a1c;
  color: #ffffff;
  box-shadow: 0 3px 10px rgba(154, 74, 28, 0.25);
}

.topping-price {
  font-size: 0.76rem;
  opacity: 0.88;
}

.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  border: 0;
}

/* 底部整合結帳操作列 */
.action-dock {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding: 12px 16px;
  border-radius: 16px;
  background: linear-gradient(135deg, #fbf4eb, #f5e8d7);
  border: 1px solid #e7d5c0;
  flex-shrink: 0;
}

.dock-label {
  display: block;
  font-size: 0.72rem;
  font-weight: 700;
  color: #856f5f;
  margin-bottom: 4px;
}

.qty-stepper {
  display: inline-flex;
  align-items: center;
  background: #ffffff;
  border: 1.5px solid #dfc9b2;
  border-radius: 10px;
  overflow: hidden;
}

.step-btn {
  width: 32px;
  height: 34px;
  border: none;
  background: #faf3ea;
  color: #7c401d;
  font-size: 1rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.15s;
}

.step-btn:hover {
  background: #eedcc8;
}

.qty-input {
  width: 44px;
  height: 34px;
  border: none;
  text-align: center;
  font-size: 0.95rem;
  font-weight: 800;
  color: #2f221b;
  background: #ffffff;
  -moz-appearance: textfield;
}

.qty-input::-webkit-outer-spin-button,
.qty-input::-webkit-inner-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

.qty-input:focus {
  outline: none;
}

.subtotal-block {
  text-align: right;
  margin-left: auto;
}

.subtotal-amount {
  font-size: 1.65rem;
  font-weight: 800;
  color: #9a4a1c;
  line-height: 1;
}

.btn-submit {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 13px 26px;
  border: none;
  border-radius: 13px;
  background: linear-gradient(135deg, #9a4a1c, #c86c2d);
  color: #ffffff;
  font-size: 0.98rem;
  font-weight: 700;
  cursor: pointer;
  white-space: nowrap;
  box-shadow: 0 8px 18px rgba(154, 74, 28, 0.28);
  transition: transform 0.15s ease, box-shadow 0.2s ease;
}

.btn-submit:hover {
  transform: translateY(-1px);
  box-shadow: 0 10px 22px rgba(154, 74, 28, 0.36);
}

.btn-submit:active {
  transform: translateY(0);
}

.btn-arrow {
  transition: transform 0.2s ease;
}

.btn-submit:hover .btn-arrow {
  transform: translateX(4px);
}

/* ===== 右側看板 ===== */
.btn-clear {
  padding: 6px 12px;
  border-radius: 9px;
  border: 1px solid #f4c4c4;
  background: #fff5f5;
  color: #c53030;
  font-size: 0.8rem;
  font-weight: 700;
  cursor: pointer;
  transition: background 0.18s;
}

.btn-clear:hover {
  background: #fed7d7;
}

.metrics-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 12px;
  margin-bottom: 12px;
  flex-shrink: 0;
}

.metric-card {
  padding: 12px 16px;
  border-radius: 15px;
  background: #faf5ef;
  border: 1px solid #ebe0d2;
  display: flex;
  justify-content: space-between;
  align-items: baseline;
}

.metric-card.accent-metric {
  background: linear-gradient(135deg, #fff8ef, #fcecd9);
  border-color: #e9cca9;
}

.metric-label {
  font-size: 0.82rem;
  font-weight: 700;
  color: #846d5c;
}

.metric-num {
  display: flex;
  align-items: baseline;
  gap: 3px;
  color: #2f221b;
}

.metric-num strong {
  font-size: 1.65rem;
  font-weight: 800;
}

.metric-num span {
  font-size: 0.9rem;
  font-weight: 700;
  color: #7c6758;
}

.metric-num.price strong,
.metric-num.price span {
  color: #9a4a1c;
}

/* 免運進度條 (:class 高亮) */
.shipping-bar {
  padding: 11px 15px;
  border-radius: 13px;
  background: #fff8ed;
  border: 1.5px solid #f4d0a0;
  color: #9c4a15;
  margin-bottom: 12px;
  transition: all 0.3s ease;
  flex-shrink: 0;
}

.shipping-bar.free-shipping-reached {
  background: linear-gradient(135deg, #ecfdf5, #dcfce7);
  border-color: #86efac;
  color: #166534;
  box-shadow: 0 5px 14px rgba(22, 163, 74, 0.14);
}

.shipping-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-size: 0.85rem;
  font-weight: 700;
  margin-bottom: 7px;
}

.shipping-pct {
  font-size: 0.78rem;
  opacity: 0.85;
}

.progress-track {
  width: 100%;
  height: 7px;
  border-radius: 999px;
  background: rgba(154, 74, 28, 0.12);
  overflow: hidden;
}

.free-shipping-reached .progress-track {
  background: rgba(22, 101, 52, 0.14);
}

.progress-fill {
  height: 100%;
  border-radius: 999px;
  background: linear-gradient(90deg, #d97706, #b45309);
  transition: width 0.35s cubic-bezier(0.22, 1, 0.36, 1);
}

.free-shipping-reached .progress-fill {
  background: linear-gradient(90deg, #22c55e, #15803d);
}

/* 搜尋與篩選列 */
.filter-bar {
  display: flex;
  gap: 10px;
  margin-bottom: 12px;
  flex-shrink: 0;
}

.search-wrap {
  position: relative;
  flex: 1.6;
}

.search-icon {
  position: absolute;
  left: 11px;
  top: 50%;
  transform: translateY(-50%);
  font-size: 0.86rem;
  pointer-events: none;
}

.search-input {
  padding-left: 34px;
}

.filter-bar .styled-select {
  flex: 1;
}

/* 訂單內部捲動視窗（撐滿右側卡片剩餘高度） */
.orders-viewport {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding-right: 4px;
  display: flex;
  flex-direction: column;
}

/* 美化內部捲軸 */
.orders-viewport::-webkit-scrollbar,
.form-fields::-webkit-scrollbar {
  width: 6px;
}

.orders-viewport::-webkit-scrollbar-thumb,
.form-fields::-webkit-scrollbar-thumb {
  background: rgba(154, 74, 28, 0.22);
  border-radius: 999px;
}

.orders-viewport::-webkit-scrollbar-track,
.form-fields::-webkit-scrollbar-track {
  background: transparent;
}

/* 空狀態（垂直水平完美置中填滿） */
.empty-state {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 24px;
  border-radius: 16px;
  background: rgba(251, 246, 240, 0.78);
  border: 1.5px dashed #dcc8b2;
}

.empty-circle {
  width: 66px;
  height: 66px;
  border-radius: 50%;
  background: linear-gradient(135deg, #f6e7d6, #edd4b8);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 2rem;
  margin-bottom: 12px;
  box-shadow: 0 6px 16px rgba(154, 74, 28, 0.1);
}

.empty-title {
  margin: 0 0 6px;
  font-size: 1rem;
  font-weight: 800;
  color: #4b382c;
}

.empty-desc {
  margin: 0;
  font-size: 0.85rem;
  color: #8c7666;
  line-height: 1.6;
}

/* 訂單票券清單 */
.order-list {
  list-style: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.order-ticket {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 12px 14px 12px 18px;
  border-radius: 14px;
  background: #ffffff;
  border: 1px solid #eadfd2;
  overflow: hidden;
  transition: transform 0.16s ease, box-shadow 0.16s ease;
}

.order-ticket:hover {
  transform: translateY(-1px);
  box-shadow: 0 6px 14px rgba(92, 54, 28, 0.08);
}

.ticket-stripe {
  position: absolute;
  left: 0;
  top: 0;
  bottom: 0;
  width: 5px;
  background: linear-gradient(180deg, #c86c2d, #9a4a1c);
}

.ticket-body {
  display: flex;
  flex-direction: column;
  gap: 6px;
  min-width: 0;
  flex: 1;
}

.ticket-head {
  display: flex;
  align-items: center;
  flex-wrap: wrap;
  gap: 7px;
}

.orderer-badge {
  background: #f5e6d5;
  color: #8a4218;
  font-size: 0.76rem;
  font-weight: 800;
  padding: 2px 8px;
  border-radius: 6px;
}

.ticket-drink {
  font-size: 0.95rem;
  color: #2f221b;
}

.ticket-qty {
  font-size: 0.85rem;
  font-weight: 800;
  color: #b45d28;
}

.ticket-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
}

.tag {
  font-size: 0.74rem;
  font-weight: 600;
  padding: 2px 8px;
  border-radius: 6px;
  background: #f6f1eb;
  color: #635144;
}

.tag-topping {
  background: #fef3c7;
  color: #92400e;
}

.tag-plain {
  color: #a38f80;
}

.ticket-end {
  display: flex;
  align-items: center;
  gap: 10px;
  flex-shrink: 0;
}

.ticket-price-col {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
}

.ticket-subtotal {
  font-size: 1.08rem;
  font-weight: 800;
  color: #2f221b;
}

.ticket-unit {
  font-size: 0.7rem;
  color: #9c8676;
}

.btn-delete {
  width: 30px;
  height: 30px;
  border-radius: 9px;
  border: 1px solid #efe4d8;
  background: #faf6f1;
  color: #a89384;
  font-size: 0.82rem;
  font-weight: 700;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.15s ease;
}

.btn-delete:hover {
  background: #fee2e2;
  border-color: #fca5a5;
  color: #dc2626;
}

/* 進出動畫 */
.ticket-anim-enter-active,
.ticket-anim-leave-active {
  transition: all 0.26s cubic-bezier(0.22, 1, 0.36, 1);
}

.ticket-anim-enter-from {
  opacity: 0;
  transform: translateY(-8px) scale(0.98);
}

.ticket-anim-leave-to {
  opacity: 0;
  transform: translateX(18px);
}

/* RWD：平板與手機版自動恢復順暢直向瀏覽 */
@media (max-width: 1024px) {
  .app-shell {
    height: auto;
    min-height: 100dvh;
    overflow: visible;
    padding: 16px;
  }

  .workspace-grid {
    grid-template-columns: 1fr;
  }

  .panel {
    height: auto;
  }

  .top-bar {
    flex-direction: column;
    align-items: flex-start;
  }

  .orders-viewport {
    min-height: 260px;
  }
}

@media (max-width: 600px) {
  .drink-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .action-dock {
    flex-wrap: wrap;
  }

  .btn-submit {
    width: 100%;
  }

  .filter-bar {
    flex-direction: column;
  }
}
</style>