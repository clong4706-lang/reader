<template>
  <div class="facade-landing-page">
    <div class="bg-glow glow-1"></div>
    <div class="bg-glow glow-2"></div>

    <div class="content-container">
      <div class="header-group">
        <h1 class="main-title gradient-title">数字脉动</h1>
        <p class="sub-title">让数字 · 产生更大价值</p>
      </div>

      <!-- 品牌卡片 -->
      <div class="app-card">
        <div class="app-icon-wrapper">
          <img class="app-logo" src="/logo.png" alt="数字脉动" />
        </div>
        <h2 class="app-name">数字脉动 · 内容服务平台</h2>
        <p class="app-desc">正在为您建立安全通道...</p>
      </div>

      <!-- 数字脉动环形倒计时 -->
      <div class="countdown-section">
        <div class="progress-ring-container">
          <svg class="progress-ring" viewBox="0 0 100 100">
            <circle class="progress-ring-bg" cx="50" cy="50" r="40"></circle>
            <circle class="progress-ring-circle" cx="50" cy="50" r="40" :style="{ strokeDashoffset: strokeDashoffset }">
            </circle>
          </svg>
          <span class="countdown-number">{{ countdown >= 0 ? countdown : 0 }}</span>
        </div>
        <p class="countdown-tip">
          {{ (isRedirecting || shouldRedirect) ? '已开启专属加密通道...' : `${countdown >= 0 ? countdown : 0}秒后自动进入` }}
        </p>
      </div>

      <!-- 手动跳过按钮 -->
      <button class="skip-btn" @click="handleSkip" :disabled="isRedirecting || shouldRedirect">
        {{ (isRedirecting || shouldRedirect) ? '跳转中...' : '立即进入' }}
      </button>
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { useRouter, useRoute } from 'vue-router'
import { isWechat, isRiskEnvironment } from '../utils/env'
import { saveAffiliateRelation, getAffiliateRelation } from '../utils/storage'
import { generateRandomToken, buildQueryString, isIgnoredParam } from '../utils/crypto'

const router = useRouter()
const route = useRoute()

const countdown = ref(5)
const totalTime = 5
const isRedirecting = ref(false)
const shouldRedirect = ref(false)
const resolvedTargetUrl = ref(null)
const isLoadingConfig = ref(true)
let timer = null
let retryTimer = null

const circumference = 2 * Math.PI * 40
const strokeDashoffset = computed(() => {
  return circumference * (1 - countdown.value / totalTime)
})

/**
 * 根据获取到的 active_landing 动态组装完整落地 URL
 */
function buildTargetLandingUrl(host) {
  const cleanHost = String(host).replace(/\/$/, '')
  const searchParams = new URLSearchParams(window.location.search)

  const scanVal = searchParams.get('scan') || searchParams.get('s')
  let routePath = '/h5/pages/home/index'
  if (scanVal == '2') {
    routePath = '/h5/pages/home/detail'
  }

  const savedRelation = getAffiliateRelation()
  const brokerageUserId =
    searchParams.get('brokerageUserId') ||
    searchParams.get('b') ||
    savedRelation.brokerageUserId ||
    ''
  const deptId =
    searchParams.get('deptId') ||
    searchParams.get('d') ||
    savedRelation.deptId ||
    ''


  const randToken = generateRandomToken()
  const timestamp = Date.now()

  const passParams = {
    brokerageUserId,
    deptId,
    scan: scanVal || savedRelation.scan || '',
    t: timestamp,
    token: randToken
  }

  searchParams.forEach((val, key) => {
    if (!isIgnoredParam(key) && !passParams[key]) {
      passParams[key] = val
    }
  })

  return `${cleanHost}${routePath}?${buildQueryString(passParams)}`
}

/**
 * 动态读取域名配置：优先请求业务域名池动态接口，失败回退 domains.json 兜底
 */
async function fetchDomainConfig() {
  if (resolvedTargetUrl.value) return

  isLoadingConfig.value = true

  // 1. 优先从业务域名池接口获取动态配置
  try {
    const apiUrls = [
      '/app-api/system/business-domain/get-active',
      'https://api.fcylai.com/app-api/system/business-domain/get-active'
    ]
    for (const url of apiUrls) {
      try {
        const res = await fetch(`${url}?t=${Date.now()}`)
        if (res.ok) {
          const json = await res.json()
          const config = json && (json.data || json)
          if (config && (config.active_landing || config.activeLanding)) {
            const landing = (config.active_landing || config.activeLanding).replace(/\/$/, '')
            resolvedTargetUrl.value = buildTargetLandingUrl(landing)
            isLoadingConfig.value = false
            if (config.countdown_seconds !== undefined && config.countdown_seconds !== null) {
              countdown.value = Math.max(1, Number(config.countdown_seconds))
            }
            if (shouldRedirect.value || countdown.value <= 0) {
              executeTargetRedirect()
            }
            return
          }
        }
      } catch (innerErr) {
        // 继续尝试下一个或回退
      }
    }
  } catch (err) {
    console.warn('[业务域名池接口请求异常，准备1秒后重试]', err.message)
  }

  // 接口请求失败时，1秒后自动重试接口拉取
  isLoadingConfig.value = true
  retryTimer = setTimeout(() => {
    fetchDomainConfig()
  }, 1000)
}

function executeTargetRedirect() {
  if (isRedirecting.value) return

  // 1. 持久化锁定分销关系参数
  const query = { ...route.query }
  const brokerageUserId = query.brokerageUserId || query.b
  const deptId = query.deptId || query.d
  const scan = query.scan || query.s

  if (brokerageUserId) {
    saveAffiliateRelation(brokerageUserId, deptId, scan)
  }

  // 2. 如果 domains.json 已经成功获取，立即跳转
  if (resolvedTargetUrl.value) {
    isRedirecting.value = true
    window.location.replace(resolvedTargetUrl.value)
    return
  }

  // 3. 如果尚未获取成功，标记等待，获取成功后会自动触发跳转
  shouldRedirect.value = true
}

function handleSkip() {
  executeTargetRedirect()
}

onMounted(() => {
  // 1. 风险环境检测
  if (isRiskEnvironment()) {
    router.replace('/reader/guide')
    return
  }

  // 2. 存入推广分销关系
  const bId = route.query.brokerageUserId || route.query.b
  const dId = route.query.deptId || route.query.d
  const sId = route.query.scan || route.query.s
  if (bId) {
    saveAffiliateRelation(bId, dId, sId)
  }

  // 3. 动态读取远程 JSON 域名配置
  fetchDomainConfig()

  // 4. 启动 5 秒倒计时
  timer = setInterval(() => {
    countdown.value--
    if (countdown.value <= 0) {
      clearInterval(timer)
      executeTargetRedirect()
    }
  }, 1000)
})

onUnmounted(() => {
  if (timer) clearInterval(timer)
  if (retryTimer) clearTimeout(retryTimer)
})
</script>

<style scoped>
.facade-landing-page {
  position: fixed;
  inset: 0;
  z-index: 99;
  width: 100vw;
  height: 100vh;
  height: 100dvh;
  background: var(--bg-gradient);
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.content-container {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 400px;
  padding: 0 24px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
}

.header-group {
  margin-bottom: 32px;
}

.main-title {
  font-size: 30px;
  font-weight: 800;
  margin-bottom: 8px;
  letter-spacing: 1px;
}

.sub-title {
  font-size: 14px;
  color: var(--text-muted);
  letter-spacing: 0.5px;
}

.app-card {
  width: 100%;
  background: var(--card-bg);
  border: 1px solid var(--card-border);
  border-radius: 20px;
  padding: 28px 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  box-shadow: var(--card-shadow);
  margin-bottom: 36px;
}

.app-icon-wrapper {
  width: 64px;
  height: 64px;
  border-radius: 16px;
  margin-bottom: 14px;
  box-shadow: 0 6px 16px rgba(230, 0, 18, 0.12);
  background: #FFFFFF;
  display: flex;
  align-items: center;
  justify-content: center;
  overflow: hidden;
  border: 1px solid rgba(0, 0, 0, 0.04);
}

.app-logo {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

.app-name {
  font-size: 17px;
  font-weight: 600;
  color: var(--text-main);
  margin-bottom: 6px;
}

.app-desc {
  font-size: 13px;
  color: var(--text-muted);
}

.countdown-section {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 28px;
}

.progress-ring-container {
  position: relative;
  width: 90px;
  height: 90px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 12px;
}

.progress-ring {
  transform: rotate(-90deg);
  width: 90px;
  height: 90px;
  overflow: visible;
}

.progress-ring-bg {
  stroke: rgba(230, 0, 18, 0.1);
  stroke-width: 5;
  fill: transparent;
}

.progress-ring-circle {
  stroke: var(--primary-color);
  stroke-width: 5;
  stroke-linecap: round;
  fill: transparent;
  stroke-dasharray: 251.32;
  transition: stroke-dashoffset 1s linear;
}

.countdown-number {
  position: absolute;
  font-size: 28px;
  font-weight: 700;
  color: var(--primary-color);
  line-height: 1;
}

.countdown-tip {
  font-size: 13px;
  color: var(--text-regular);
}

.skip-btn {
  background: var(--btn-gradient);
  border: none;
  border-radius: 24px;
  padding: 11px 44px;
  color: var(--text-light);
  font-size: 15px;
  font-weight: 600;
  cursor: pointer;
  outline: none;
  transition: all 0.2s ease;
  box-shadow: var(--btn-shadow);
  letter-spacing: 0.5px;
}

.skip-btn:active {
  transform: scale(0.96);
  opacity: 0.92;
}

.skip-btn:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
</style>
