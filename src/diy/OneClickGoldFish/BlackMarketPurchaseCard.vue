<template>
  <MyCard class="helper" status-class="active">
    <template #icon>
      <n-icon size="24">
        <Settings />
      </n-icon>
    </template>
    <template #title>
      <h3>黑市购买设置</h3>
    </template>
    <template #default>
      <div class="purchase-settings">
        <!-- 输入框区域 - 使用CustomizedCard容器模式 -->
        <CustomizedCard mode="container">
          <!-- 次数设置 -->
          <CustomizedCard 
            mode="name-input"
            name="次数"
            v-model:inputValue="purchaseCount"
            placeholder="0-999"
          />
          
          <!-- 折扣设置 -->
          <CustomizedCard 
            mode="name-input"
            name="青铜"
            v-model:inputValue="bronzeBoxDiscount"
            placeholder="0-10"
          />
          
          <CustomizedCard 
            mode="name-input"
            name="黄金"
            v-model:inputValue="goldenBoxDiscount"
            placeholder="0-10"
          />
          
          <CustomizedCard 
            mode="name-input"
            name="铂金"
            v-model:inputValue="platinumBoxDiscount"
            placeholder="0-10"
          />
          
          <CustomizedCard
            mode="name-input"
            name="金竿"
            v-model:inputValue="goldenRodDiscount"
            placeholder="0-10"
          />

          <CustomizedCard
            mode="name-input"
            name="紫碎"
            v-model:inputValue="purpleFragmentDiscount"
            placeholder="0-10"
          />
        </CustomizedCard>
        
        <!-- 按钮区域 - 使用CustomizedCard容器模式 -->
        <CustomizedCard mode="container">
          <CustomizedCard 
            mode="button"
            name="确认设置"
            @button-click="handleSetBlackMarket"
            :disabled="!selectedTokenId || isSetting"
            :loading="isSetting"
            :help="'1. 要求已选Token且WebSocket已连接\n2. 校验次数0-999、各折扣0-10\n3. 折扣为0的项目不加入清单，仅保留青铜2002、黄金2003、铂金2004、金竿1012、紫碎3005\n4. 发送store_setpurchase(purchaseCnt+purchaseItemList)，成功后保存本地设置'"
          />
          <CustomizedCard 
            mode="button"
            name="批量设置"
            @button-click="handleBatchSetBlackMarket"
            :disabled="isBatchSetting"
            :loading="isBatchSetting"
            :help="'1. 校验次数与折扣范围，构建非0折扣清单\n2. 按昵称排序取执行范围，留空则全部\n3. 逐Token连接(重试5次)后发送store_setpurchase，失败跳过继续\n4. 运行中再次点击可中途停止；结束保存设置并汇总成功失败'"
          />
          
          <!-- 执行范围输入框 -->
          <CustomizedCard 
            mode="execution-range" 
            name="执行范围" 
            v-model:inputValue="blackMarketTokens" 
            placeholder="留空执行全部，或输入 1-20 或 1,2,3" 
            @update:inputValue="handleBlackMarketTokensInput" 
          />
          
          <!-- 导出按钮 -->
          <CustomizedCard 
            mode="button"
            name="导出黑市设置"
            @button-click="exportBlackMarketSettings"
            :disabled="isExportingBlackMarket"
            :loading="isExportingBlackMarket"
            :help="'1. 按昵称排序取执行范围，逐Token连接(重试5次)\n2. 发送store_getpurchase读取purchaseCnt与purchaseItemList\n3. 提取青铜/黄金/铂金/金竿/紫碎折扣，失败记为获取失败\n4. 汇总导出CSV：昵称,购买次数及各折扣'"
          />
          <CustomizedCard 
            mode="button"
            name="导出资源信息"
            @button-click="exportResourceInfo"
            :disabled="isExportingResourceInfo"
            :loading="isExportingResourceInfo"
            :help="'1. 按昵称排序取范围，逐Token连接(重试5次)\n2. role_getroleinfo读金砖、招募令1001、金竿1012\n3. 宝箱总分=木质×1+青铜×10+黄金×20+铂金×50\n4. 失败记获取失败，汇总导出资源信息txt'"
          />
          <CustomizedCard 
            mode="button-with-input"
            name="智能补金竿"
            class="supplement-rod-card"
            v-model:inputValue="supplementTargetDate"
            placeholder="目标日期，如1.1或6.15"
            :help="'1. 输入目标日期（月.日），如 1.1、6.15，早于今天则按下一年计算\n2. 读取每个 Token 的金竿数量 Y\n3. Y ≥ 600：金砖<250000 且原设置购买了金竿，才改为购买1次（青铜5折、黄金4折、铂金6折、金竿7折），否则不做操作\n4. Y < 600：X=距目标天数，5X+Y > 600 时购买1次，否则2次（青铜4折、黄金4折、铂金6折、金竿8折）'"
            @button-click="handleSupplementRod"
            :disabled="isSupplementingRod"
            :loading="isSupplementingRod"
          />
        </CustomizedCard>
      </div>
      
      <!-- 操作日志 -->
      <OperationLogCard 
        page="fish-helper" 
        card-type="黑市购买设置"
      />
    </template>
  </MyCard>
</template>

<script setup>
// @unocss-include
// uno-css-ignore-file
import { ref, onMounted, watch } from 'vue'
import { useTokenStore, selectedTokenId } from '@/stores/tokenStore'
import { useOperationLogStore } from '@/stores/operationLogStore'
import { useMessage } from 'naive-ui'
import MyCard from '@/components/Common/MyCard.vue'
import CustomizedCard from '@/diy/CustomizedCard.vue'
import OperationLogCard from '@/diy/OneClickGoldFish/OperationLogCard.vue'
import { Settings } from '@vicons/ionicons5'
import { savePageTokenCards, loadPageTokenCards } from '@/utils/pageTokenStorage'

const tokenStore = useTokenStore()
const logStore = useOperationLogStore()
const message = useMessage()

const props = defineProps({
  selectedTokenId: {
    type: String,
    default: null
  }
})

// 黑市购买设置状态
const purchaseCount = ref('0')
const bronzeBoxDiscount = ref('0')
const goldenBoxDiscount = ref('0')
const platinumBoxDiscount = ref('0')
const goldenRodDiscount = ref('0')
const purpleFragmentDiscount = ref('0')

// 操作状态
const isSetting = ref(false)
const isBatchSetting = ref(false)
const isExportingBlackMarket = ref(false)
const isExportingResourceInfo = ref(false)
const isSupplementingRod = ref(false)

// 执行范围
const blackMarketTokens = ref(localStorage.getItem('blackMarketPurchase_tokens') || '')

// 金竿目标日期（格式 M.D，如 1.1 表示1月1日，6.15 表示6月15日）
const supplementTargetDate = ref(localStorage.getItem('blackMarketPurchase_targetDate') || '')

// 自动保存目标日期
watch(supplementTargetDate, (newValue) => {
  localStorage.setItem('blackMarketPurchase_targetDate', newValue)
})

// 解析目标日期，返回下一次出现的日期（早于今天则视为下一年）
const parseTargetDate = (value) => {
  const str = String(value || '').trim()
  const match = str.match(/^(\d{1,2})\.(\d{1,2})$/)
  if (!match) return null

  const month = Number(match[1])
  const day = Number(match[2])
  const now = new Date()
  const todayStart = new Date(now.getFullYear(), now.getMonth(), now.getDate())

  let target = new Date(now.getFullYear(), month - 1, day)
  // 校验日期合法性（如 2.30 视为无效）
  if (target.getMonth() !== month - 1 || target.getDate() !== day) return null

  if (target < todayStart) {
    target = new Date(now.getFullYear() + 1, month - 1, day)
  }
  return target
}

// 计算今天到目标日期的天数差
const getDaysUntil = (targetDate) => {
  const now = new Date()
  const todayStart = new Date(now.getFullYear(), now.getMonth(), now.getDate())
  return Math.max(0, Math.round((targetDate - todayStart) / 86400000))
}

// 处理执行范围输入
const handleBlackMarketTokensInput = (value) => {
  blackMarketTokens.value = value
}

// 自动保存执行范围
watch(blackMarketTokens, (newValue) => {
  localStorage.setItem('blackMarketPurchase_tokens', newValue)
})

// 解析执行范围（如果为空则执行全部）
const parseTokenRange = (rangeStr) => {
  if (!rangeStr || !rangeStr.trim()) {
    return null // null表示执行全部
  }
  
  const tokens = []
  const parts = rangeStr.split(',')
  
  for (const part of parts) {
    const trimmed = part.trim()
    if (trimmed.includes('-')) {
      // 处理范围格式：1-3
      const [start, end] = trimmed.split('-').map(Number)
      if (!isNaN(start) && !isNaN(end) && start <= end) {
        for (let i = start; i <= end; i++) {
          tokens.push(i)
        }
      }
    } else {
      // 处理单个数字：1
      const num = Number(trimmed)
      if (!isNaN(num)) {
        tokens.push(num)
      }
    }
  }
  
  return tokens.length > 0 ? tokens : null
}

// 保存设置到服务器
const saveSettings = async () => {
  await savePageTokenCards('fish-helper', {
    blackMarketSettings: {
      purchaseCount: Number(purchaseCount.value) || 0,
      bronzeBoxDiscount: Number(bronzeBoxDiscount.value) || 0,
      goldenBoxDiscount: Number(goldenBoxDiscount.value) || 0,
      platinumBoxDiscount: Number(platinumBoxDiscount.value) || 0,
      goldenRodDiscount: Number(goldenRodDiscount.value) || 0,
      purpleFragmentDiscount: Number(purpleFragmentDiscount.value) || 0
    }
  })
}

// 从服务器加载设置
const loadSettings = async () => {
  const data = await loadPageTokenCards('fish-helper')
  if (data.blackMarketSettings) {
    purchaseCount.value = String(data.blackMarketSettings.purchaseCount ?? 0)
    bronzeBoxDiscount.value = String(data.blackMarketSettings.bronzeBoxDiscount ?? 0)
    goldenBoxDiscount.value = String(data.blackMarketSettings.goldenBoxDiscount ?? 0)
    platinumBoxDiscount.value = String(data.blackMarketSettings.platinumBoxDiscount ?? 0)
    goldenRodDiscount.value = String(data.blackMarketSettings.goldenRodDiscount ?? 0)
    purpleFragmentDiscount.value = String(data.blackMarketSettings.purpleFragmentDiscount ?? 0)
  }
}

// 页面加载时恢复设置
onMounted(() => {
  loadSettings()
})



// 设置黑市购买
const handleSetBlackMarket = async () => {
  if (!props.selectedTokenId) {
    message.warning('请先选择Token')
    return
  }
  
  const token = tokenStore.gameTokens.find(t => t.id === props.selectedTokenId)
  if (!token) {
    message.error('Token不存在')
    return
  }
  
  const status = tokenStore.getWebSocketStatus(token.id)
  if (status !== 'connected') {
    message.error('WebSocket未连接，请先连接Token')
    return
  }
  
  // 验证输入
  const purchaseCountNum = Number(purchaseCount.value)
  const bronzeBoxDiscountNum = Number(bronzeBoxDiscount.value)
  const goldenBoxDiscountNum = Number(goldenBoxDiscount.value)
  const platinumBoxDiscountNum = Number(platinumBoxDiscount.value)
  const goldenRodDiscountNum = Number(goldenRodDiscount.value)
  const purpleFragmentDiscountNum = Number(purpleFragmentDiscount.value)

  if (isNaN(purchaseCountNum) || purchaseCountNum < 0 || purchaseCountNum > 999) {
    message.error('购买次数必须在0-999之间')
    return
  }

  if (isNaN(bronzeBoxDiscountNum) || bronzeBoxDiscountNum < 0 || bronzeBoxDiscountNum > 10 ||
      isNaN(goldenBoxDiscountNum) || goldenBoxDiscountNum < 0 || goldenBoxDiscountNum > 10 ||
      isNaN(platinumBoxDiscountNum) || platinumBoxDiscountNum < 0 || platinumBoxDiscountNum > 10 ||
      isNaN(goldenRodDiscountNum) || goldenRodDiscountNum < 0 || goldenRodDiscountNum > 10 ||
      isNaN(purpleFragmentDiscountNum) || purpleFragmentDiscountNum < 0 || purpleFragmentDiscountNum > 10) {
    message.error('折扣值必须在0-10之间')
    return
  }

  try {
    isSetting.value = true

    // 构建购买清单（折扣为0的不列入购买清单）
    const purchaseItemList = [
      { discount: bronzeBoxDiscountNum, itemId: 2002 }, // 青铜宝箱
      { discount: goldenBoxDiscountNum, itemId: 2003 }, // 黄金宝箱
      { discount: platinumBoxDiscountNum, itemId: 2004 }, // 铂金宝箱
      { discount: goldenRodDiscountNum, itemId: 1012 },  // 金鱼竿
      { discount: purpleFragmentDiscountNum, itemId: 3005 }  // 紫碎
    ].filter(item => item.discount > 0)
    
    // 发送设置黑市购买命令
    const result = await tokenStore.sendStoreSetPurchase(
      token.id,
      {
        purchaseCnt: purchaseCountNum,
        purchaseItemList: purchaseItemList
      }
    )
    
    if (result && (result.code === 0 || result.code === undefined || result.success === true)) {
      message.success('黑市购买设置成功')
      
      // 添加操作日志
      logStore.addLog({
        page: 'fish-helper',
        cardType: '黑市购买设置',
        operation: '确认设置',
        tokenId: token.id,
        tokenName: token.name,
        status: 'success',
        message: '黑市购买设置成功'
      })
      
      await saveSettings()
    } else {
      const errorMsg = result?.hint || result?.message || `未知错误 (Code: ${result?.code || 'N/A'})`
      message.error(`黑市购买设置失败: ${errorMsg}`)
      
      // 添加操作日志
      logStore.addLog({
        page: 'fish-helper',
        cardType: '黑市购买设置',
        operation: '确认设置',
        tokenId: token.id,
        tokenName: token.name,
        status: 'error',
        message: `黑市购买设置失败: ${errorMsg}`
      })
    }
  } catch (error) {
    console.error('设置黑市购买失败:', error)
    message.error(`设置失败: ${error.message || '未知错误'}`)
  } finally {
    isSetting.value = false
  }
}

// 批量设置黑市购买（按照执行范围执行）
const handleBatchSetBlackMarket = async () => {
  // 验证输入
  const purchaseCountNum = Number(purchaseCount.value)
  const bronzeBoxDiscountNum = Number(bronzeBoxDiscount.value)
  const goldenBoxDiscountNum = Number(goldenBoxDiscount.value)
  const platinumBoxDiscountNum = Number(platinumBoxDiscount.value)
  const goldenRodDiscountNum = Number(goldenRodDiscount.value)
  const purpleFragmentDiscountNum = Number(purpleFragmentDiscount.value)

  if (isNaN(purchaseCountNum) || purchaseCountNum < 0 || purchaseCountNum > 999) {
    message.error('购买次数必须在0-999之间')
    return
  }

  if (isNaN(bronzeBoxDiscountNum) || bronzeBoxDiscountNum < 0 || bronzeBoxDiscountNum > 10 ||
      isNaN(goldenBoxDiscountNum) || goldenBoxDiscountNum < 0 || goldenBoxDiscountNum > 10 ||
      isNaN(platinumBoxDiscountNum) || platinumBoxDiscountNum < 0 || platinumBoxDiscountNum > 10 ||
      isNaN(goldenRodDiscountNum) || goldenRodDiscountNum < 0 || goldenRodDiscountNum > 10 ||
      isNaN(purpleFragmentDiscountNum) || purpleFragmentDiscountNum < 0 || purpleFragmentDiscountNum > 10) {
    message.error('折扣值必须在0-10之间')
    return
  }

  // 按token昵称排序的token列表（与页面显示顺序一致）
  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })

  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }

  // 解析执行范围（如果为空则执行全部）
  const tokenIndices = parseTokenRange(blackMarketTokens.value)
  let targetTokens = []

  if (tokenIndices === null || tokenIndices.length === 0) {
    // 留空执行全部
    targetTokens = sortedTokensList
  } else {
    // 根据执行范围获取目标token
    targetTokens = tokenIndices
      .map(index => {
        const arrayIndex = index - 1
        const token = sortedTokensList[arrayIndex]
        return token ? { token, index } : null
      })
      .filter(item => item !== null)
      .sort((a, b) => a.index - b.index)
      .map(item => item.token)
  }

  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }

  if (isBatchSetting.value) {
    isBatchSetting.value = false
    message.info('批量设置已停止')
    return
  }

  try {
    isBatchSetting.value = true

    // 获取每个token在sortedTokens中的序号（用于显示）
    const getTokenIndex = (token) => {
      const index = sortedTokensList.findIndex(t => t.id === token.id)
      return index + 1
    }

    const rangeText = tokenIndices === null || tokenIndices.length === 0 ? '全部' : `范围${tokenIndices.join(',')}`
    message.info(`开始批量设置黑市购买（${rangeText}），共${targetTokens.length}个Token...`)

    let successCount = 0
    let failCount = 0
    const failedTokens = [] // 记录失败的token

    // 构建购买清单（折扣为0的不列入购买清单）
    const purchaseItemList = [
      { discount: bronzeBoxDiscountNum, itemId: 2002 },
      { discount: goldenBoxDiscountNum, itemId: 2003 },
      { discount: platinumBoxDiscountNum, itemId: 2004 },
      { discount: goldenRodDiscountNum, itemId: 1012 },
      { discount: purpleFragmentDiscountNum, itemId: 3005 }
    ].filter(item => item.discount > 0)

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = getTokenIndex(token)

      if (!isBatchSetting.value) break

      try {
        // 连接Token
        message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在连接...`)
        tokenStore.selectToken(token.id, true)
        
        // 等待连接，最多重试5次
        let retryCount = 0
        const maxRetries = 5
        let status = tokenStore.getWebSocketStatus(token.id)
        
        while (status !== 'connected' && retryCount < maxRetries) {
          await new Promise(resolve => setTimeout(resolve, 500))
          status = tokenStore.getWebSocketStatus(token.id)
          retryCount++
          
          if (status !== 'connected' && retryCount < maxRetries) {
            message.info(`[序号${tokenIndex}] 连接尝试 ${retryCount}/${maxRetries}...`)
            tokenStore.selectToken(token.id, true)
          }
        }
        
        if (status !== 'connected') {
          message.warning(`[序号${tokenIndex}] ${token.name || token.id} 连接失败，跳过`)
          failCount++
          continue
        }
        

        
        // 发送设置黑市购买命令
        const result = await tokenStore.sendStoreSetPurchase(
          token.id,
          {
            purchaseCnt: purchaseCountNum,
            purchaseItemList: purchaseItemList
          }
        )
        
        if (result && (result.code === 0 || result.code === undefined || result.success === true)) {
          message.success(`[序号${tokenIndex}] ${token.name || token.id} 设置成功`)
          successCount++

          // 添加操作日志
          logStore.addLog({
            page: 'fish-helper',
            cardType: '黑市购买设置',
            operation: '批量设置',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id}、黑市购买设置成功`
          })
        } else {
          failCount++
          failedTokens.push(token.name || token.id) // 记录失败的token
          const errorMsg = result?.hint || result?.message || `未知错误 (Code: ${result?.code || 'N/A'})`
          message.warning(`[序号${tokenIndex}] ${token.name || token.id} 设置失败: ${errorMsg}`)

          // 添加操作日志
          logStore.addLog({
            page: 'fish-helper',
            cardType: '黑市购买设置',
            operation: '批量设置',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id}、黑市购买设置失败: ${errorMsg}`
          })
        }
        
        if (i < targetTokens.length - 1) {
          await new Promise(resolve => setTimeout(resolve, 500))
        }
      } catch (error) {
        console.error(`[序号${tokenIndex}] 设置Token ${token.name || token.id} 失败:`, error)
        message.error(`[序号${tokenIndex}] ${token.name || token.id}: 设置失败`)
        failCount++
      }
    }
    
    // 批量设置完成，添加汇总日志
    if (failedTokens.length > 0) {
      logStore.addLog({
        page: 'fish-helper',
        cardType: '黑市购买设置',
        operation: '批量设置',
        status: 'error',
        message: `【批量】批量设置完成，失败的Token: ${failedTokens.join(', ')}`
      })
    }
    
    const summaryMsg = `批量设置完成: 成功 ${successCount} 个, 失败 ${failCount} 个${failedTokens.length > 0 ? '，失败Token: ' + failedTokens.join(', ') : ''}`
    message.success(summaryMsg)
    await saveSettings()
  } catch (error) {
    console.error('批量设置失败:', error)
    message.error(`批量设置失败: ${error.message || '未知错误'}`)
  } finally {
    isBatchSetting.value = false
  }
}

// 导出黑市设置
const exportBlackMarketSettings = async () => {
  // 按token昵称排序的token列表（与页面显示顺序一致）
  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })
  
  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  // 解析执行范围（如果为空则执行全部）
  const tokenIndices = parseTokenRange(blackMarketTokens.value)
  let targetTokens = []
  
  if (tokenIndices === null || tokenIndices.length === 0) {
    // 留空执行全部
    targetTokens = sortedTokensList
  } else {
    // 根据执行范围获取目标token
    targetTokens = tokenIndices
      .map(index => {
        const arrayIndex = index - 1
        const token = sortedTokensList[arrayIndex]
        return token ? { token, index } : null
      })
      .filter(item => item !== null)
      .sort((a, b) => a.index - b.index)
      .map(item => item.token)
  }
  
  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }
  
  isExportingBlackMarket.value = true
  const rangeText = tokenIndices === null || tokenIndices.length === 0 ? '全部' : `范围${tokenIndices.join(',')}`
  message.info(`开始导出黑市设置（${rangeText}），共${targetTokens.length}个Token...`)
  
  try {
    const results = []
    
    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      
      try {
        // 连接Token
        message.info(`[${i + 1}/${targetTokens.length}] 正在连接 ${token.name || token.id}...`)
        tokenStore.selectToken(token.id, true)
        
        // 等待连接，最多重试5次
        let retryCount = 0
        const maxRetries = 5
        let status = tokenStore.getWebSocketStatus(token.id)
        
        while (status !== 'connected' && retryCount < maxRetries) {
          await new Promise(resolve => setTimeout(resolve, 500))
          status = tokenStore.getWebSocketStatus(token.id)
          retryCount++
          
          if (status !== 'connected' && retryCount < maxRetries) {
            tokenStore.selectToken(token.id, true)
          }
        }
        
        if (status !== 'connected') {
          results.push({
            nickname: token.name || token.id,
            purchaseCnt: '连接失败',
            bronzeDiscount: '连接失败',
            goldenDiscount: '连接失败',
            platinumDiscount: '连接失败',
            rodDiscount: '连接失败',
            purpleFragmentDiscount: '连接失败'
          })
          continue
        }
        
        // 获取黑市购买设置
        const purchaseInfo = await tokenStore.sendStoreGetPurchase(token.id, {})
        await new Promise(resolve => setTimeout(resolve, 500))
        
        if (!purchaseInfo || !purchaseInfo.purchaseItemList) {
          results.push({
            nickname: token.name || token.id,
            purchaseCnt: '获取失败',
            bronzeDiscount: '获取失败',
            goldenDiscount: '获取失败',
            platinumDiscount: '获取失败',
            rodDiscount: '获取失败',
            purpleFragmentDiscount: '获取失败'
          })
          continue
        }
        
        // 提取数据
        const purchaseCnt = purchaseInfo.purchaseCnt || 0
        const purchaseItemList = purchaseInfo.purchaseItemList || []
        
        // 查找各物品的折扣值
        const findDiscount = (itemId) => {
          const item = purchaseItemList.find(item => item.itemId === itemId)
          return item ? (item.discount || 0) : 0
        }
        
        const bronzeDiscount = findDiscount(2002) // 青铜宝箱
        const goldenDiscount = findDiscount(2003) // 黄金宝箱
        const platinumDiscount = findDiscount(2004) // 铂金宝箱
        const rodDiscount = findDiscount(1012) // 金鱼竿
        const purpleFragmentDiscount = findDiscount(3005) // 紫碎

        results.push({
          nickname: token.name || token.id,
          purchaseCnt: String(purchaseCnt),
          bronzeDiscount: String(bronzeDiscount),
          goldenDiscount: String(goldenDiscount),
          platinumDiscount: String(platinumDiscount),
          rodDiscount: String(rodDiscount),
          purpleFragmentDiscount: String(purpleFragmentDiscount)
        })
        
        await new Promise(resolve => setTimeout(resolve, 500))
      } catch (error) {
        console.error(`导出Token ${token.name || token.id} 黑市设置失败:`, error)
        results.push({
          nickname: token.name || token.id,
          purchaseCnt: '获取失败',
          bronzeDiscount: '获取失败',
          goldenDiscount: '获取失败',
          platinumDiscount: '获取失败',
          rodDiscount: '获取失败',
          purpleFragmentDiscount: '获取失败'
        })
      }
    }
    
    // 生成CSV文件
    const header = '昵称,购买次数,青铜折扣,黄金折扣,铂金折扣,金竿折扣,紫碎折扣\n'
    const content = results.map(r =>
      `${r.nickname},${r.purchaseCnt},${r.bronzeDiscount},${r.goldenDiscount},${r.platinumDiscount},${r.rodDiscount},${r.purpleFragmentDiscount}`
    ).join('\n')
    
    const fullContent = header + content
    const blob = new Blob(['\ufeff' + fullContent], { type: 'text/csv;charset=utf-8' })
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    const date = new Date().toISOString().split('T')[0]
    link.download = `黑市设置_${date}.csv`
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    URL.revokeObjectURL(url)
    
    message.success('黑市设置导出完成')
  } catch (error) {
    console.error('导出黑市设置失败:', error)
    message.error(`导出黑市设置失败: ${error.message || '未知错误'}`)
  } finally {
    isExportingBlackMarket.value = false
  }
}

// 导出资源信息
const exportResourceInfo = async () => {
  // 按token昵称排序的token列表（与页面显示顺序一致）
  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })
  
  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  // 解析执行范围（如果为空则执行全部）
  const tokenIndices = parseTokenRange(blackMarketTokens.value)
  let targetTokens = []
  
  if (tokenIndices === null || tokenIndices.length === 0) {
    // 留空执行全部
    targetTokens = sortedTokensList
  } else {
    // 根据执行范围获取目标token
    targetTokens = tokenIndices
      .map(index => {
        const arrayIndex = index - 1
        const token = sortedTokensList[arrayIndex]
        return token ? { token, index } : null
      })
      .filter(item => item !== null)
      .sort((a, b) => a.index - b.index)
      .map(item => item.token)
  }
  
  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }
  
  isExportingResourceInfo.value = true
  const rangeText = tokenIndices === null || tokenIndices.length === 0 ? '全部' : `范围${tokenIndices.join(',')}`
  message.info(`开始导出资源信息（${rangeText}），共${targetTokens.length}个Token...`)
  
  try {
    const results = []
    
    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      
      try {
        // 连接Token
        message.info(`[${i + 1}/${targetTokens.length}] 正在连接 ${token.name || token.id}...`)
        tokenStore.selectToken(token.id, true)
        
        // 等待连接，最多重试5次
        let retryCount = 0
        const maxRetries = 5
        let status = tokenStore.getWebSocketStatus(token.id)
        
        while (status !== 'connected' && retryCount < maxRetries) {
          await new Promise(resolve => setTimeout(resolve, 500))
          status = tokenStore.getWebSocketStatus(token.id)
          retryCount++
          
          if (status !== 'connected' && retryCount < maxRetries) {
            tokenStore.selectToken(token.id, true)
          }
        }
        
        if (status !== 'connected') {
          results.push({
            nickname: token.name || token.id,
            diamond: '连接失败',
            recruit: '连接失败',
            goldRod: '连接失败',
            boxPoints: '连接失败'
          })
          continue
        }
        
        // 刷新角色信息
        await tokenStore.sendGetRoleInfo(token.id)
        await new Promise(resolve => setTimeout(resolve, 500))
        
        // 优先从全局gameData获取（如果当前选中的是这个token）
        // 否则从token.gameData获取
        let roleInfo = null
        if (tokenStore.selectedTokenId === token.id && tokenStore.gameData?.roleInfo) {
          roleInfo = tokenStore.gameData.roleInfo
        } else {
          // 重新获取token数据（刷新后）
          const refreshedToken = tokenStore.gameTokens.find(t => t.id === token.id)
          if (refreshedToken) {
            roleInfo = refreshedToken.gameData?.roleInfo
          }
        }
        
        if (!roleInfo || !roleInfo.role) {
          results.push({
            nickname: token.name || token.id,
            diamond: '获取失败',
            recruit: '获取失败',
            goldRod: '获取失败',
            boxPoints: '获取失败'
          })
          continue
        }
        
        // 提取资源信息（根据api采集/黑市/role_getroleinfo.txt的结构）
        // diamond: role.diamond
        const diamond = roleInfo.role.diamond || 0
        
        // 招募令：从items[1001].quantity获取
        let recruit = 0
        if (roleInfo.role.items) {
          const items = roleInfo.role.items
          const recruitItem = items[String(1001)] || items[1001]
          if (recruitItem) {
            // 根据API文件，结构是 { itemId: 1001, quantity: number, ext: null }
            if (typeof recruitItem === 'object' && recruitItem !== null) {
              recruit = Number(recruitItem.quantity || 0)
            } else if (typeof recruitItem === 'number') {
              recruit = recruitItem
            }
          }
        }
        
        // 金竿：从items[1012].quantity获取
        let goldRod = 0
        if (roleInfo.role.items) {
          const items = roleInfo.role.items
          const rodItem = items[String(1012)] || items[1012]
          if (rodItem) {
            // 根据API文件，结构是 { itemId: 1012, quantity: number, ext: null }
            if (typeof rodItem === 'object' && rodItem !== null) {
              goldRod = Number(rodItem.quantity || 0)
            } else if (typeof rodItem === 'number') {
              goldRod = rodItem
            }
          }
        }
        
        // 宝箱总分：计算（木质*1 + 青铜*10 + 黄金*20 + 铂金*50）
        // 根据API文件，宝箱结构是 { itemId: 2001, quantity: number, ext: null }
        let boxPoints = 0
        if (roleInfo.role.items) {
          const items = roleInfo.role.items
          const getBoxCount = (itemId) => {
            const item = items[String(itemId)] || items[itemId]
            if (item) {
              if (typeof item === 'object' && item !== null) {
                return Number(item.quantity || 0)
              } else if (typeof item === 'number') {
                return item
              }
            }
            return 0
          }
          const wooden = getBoxCount(2001) // 木质宝箱
          const bronze = getBoxCount(2002) // 青铜宝箱
          const gold = getBoxCount(2003) // 黄金宝箱
          const platinum = getBoxCount(2004) // 铂金宝箱
          boxPoints = wooden * 1 + bronze * 10 + gold * 20 + platinum * 50
        }
        
        results.push({
          nickname: token.name || token.id,
          diamond: String(diamond),
          recruit: String(recruit),
          goldRod: String(goldRod),
          boxPoints: String(boxPoints)
        })
        
        await new Promise(resolve => setTimeout(resolve, 500))
      } catch (error) {
        console.error(`导出Token ${token.name || token.id} 资源信息失败:`, error)
        results.push({
          nickname: token.name || token.id,
          diamond: '获取失败',
          recruit: '获取失败',
          goldRod: '获取失败',
          boxPoints: '获取失败'
        })
      }
    }
    
    // 生成TXT文件
    const header = '昵称\t金砖\t招募令\t金竿\t宝箱总分\n'
    const content = results.map(r => 
      `${r.nickname}\t${r.diamond}\t${r.recruit}\t${r.goldRod}\t${r.boxPoints}`
    ).join('\n')
    
    const fullContent = header + content
    const blob = new Blob(['\ufeff' + fullContent], { type: 'text/plain;charset=utf-8' })
    const url = URL.createObjectURL(blob)
    const link = document.createElement('a')
    link.href = url
    const date = new Date().toISOString().split('T')[0]
    link.download = `资源信息_${date}.txt`
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)
    URL.revokeObjectURL(url)
    
    message.success('资源信息导出完成')
  } catch (error) {
    console.error('导出资源信息失败:', error)
    message.error(`导出资源信息失败: ${error.message || '未知错误'}`)
  } finally {
    isExportingResourceInfo.value = false
  }
}

// 智能补金竿：根据金竿数量与目标日期（输入格式 M.D）设置黑市购买
// - 金竿>=600：金砖<250000 且原设置购买金竿才改为 购买次数1，青铜5折、黄金4折、铂金6折、金竿7折；否则不做操作
// - 金竿<600：X=距目标日期天数，Y=当前金竿；5X+Y>600 时购买次数1，否则2，青铜4折、金竿8折
const handleSupplementRod = async () => {
  // 按token昵称排序的token列表
  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })

  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }

  // 解析执行范围
  const tokenIndices = parseTokenRange(blackMarketTokens.value)
  let targetTokens = []

  if (tokenIndices === null || tokenIndices.length === 0) {
    targetTokens = sortedTokensList
  } else {
    targetTokens = tokenIndices
      .map(index => {
        const arrayIndex = index - 1
        const token = sortedTokensList[arrayIndex]
        return token ? { token, index } : null
      })
      .filter(item => item !== null)
      .sort((a, b) => a.index - b.index)
      .map(item => item.token)
  }

  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }

  // 解析金竿目标日期
  const targetDate = parseTargetDate(supplementTargetDate.value)
  if (!targetDate) {
    message.warning('请输入金竿目标日期，如 1.1 或 6.15（月.日）')
    return
  }
  const daysUntilTarget = getDaysUntil(targetDate)

  if (isSupplementingRod.value) {
    isSupplementingRod.value = false
    message.info('智能补金竿已停止')
    return
  }

  try {
    isSupplementingRod.value = true

    const getTokenIndex = (token) => {
      const index = sortedTokensList.findIndex(t => t.id === token.id)
      return index + 1
    }

    const rangeText = tokenIndices === null || tokenIndices.length === 0 ? '全部' : `范围${tokenIndices.join(',')}`
    message.info(`开始智能补金竿（${rangeText}），共${targetTokens.length}个Token...`)

    let successCount = 0
    let failCount = 0
    const failedTokens = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = getTokenIndex(token)

      if (!isSupplementingRod.value) break

      try {
        // 连接Token
        message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在连接...`)
        tokenStore.selectToken(token.id, true)

        // 等待连接
        let retryCount = 0
        const maxRetries = 5
        let status = tokenStore.getWebSocketStatus(token.id)

        while (status !== 'connected' && retryCount < maxRetries) {
          await new Promise(resolve => setTimeout(resolve, 500))
          status = tokenStore.getWebSocketStatus(token.id)
          retryCount++

          if (status !== 'connected' && retryCount < maxRetries) {
            tokenStore.selectToken(token.id, true)
          }
        }

        if (status !== 'connected') {
          message.warning(`[序号${tokenIndex}] ${token.name || token.id} 连接失败，跳过`)
          failCount++
          failedTokens.push(token.name || token.id)
          continue
        }

        // 获取角色信息
        const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
        await new Promise(resolve => setTimeout(resolve, 500))

        if (!roleInfo || !roleInfo.role) {
          message.warning(`[序号${tokenIndex}] ${token.name || token.id} 获取角色信息失败，跳过`)
          failCount++
          failedTokens.push(token.name || token.id)
          continue
        }

        // 获取金竿数量 (itemId: 1012)
        const items = roleInfo.role.items || {}
        const goldRodItem = items['1012']
        const goldRodCount = goldRodItem ? (typeof goldRodItem === 'object' ? goldRodItem.quantity : goldRodItem) : 0

        // 根据金竿数量与目标日期确定购买设置
        let purchaseCnt
        let purchaseItemList
        let ruleText
        if (goldRodCount >= 600) {
          // 金竿>=600：仅当金砖不足25万且原设置购买了金竿时才修改，否则不做操作
          const diamond = roleInfo.role.diamond || 0
          let currentHasRod = false
          let skipReason = ''

          if (diamond >= 250000) {
            skipReason = `金砖${diamond}不少于250000`
          } else {
            try {
              const purchaseInfo = await tokenStore.sendStoreGetPurchase(token.id, {})
              const currentList = purchaseInfo?.purchaseItemList || []
              currentHasRod = currentList.some(item => Number(item.itemId) === 1012)
            } catch (error) {
              console.warn(`[序号${tokenIndex}] ${token.name || token.id} 获取黑市购买设置失败:`, error)
            }
            if (!currentHasRod) {
              skipReason = '原设置未购买金竿'
            }
          }

          if (skipReason) {
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 金竿${goldRodCount}个，${skipReason}，不做操作`)
            logStore.addLog({
              page: 'fish-helper',
              cardType: '黑市购买设置',
              operation: '智能补金竿',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}] 金竿${goldRodCount}个，${skipReason}，不做操作`
            })
            await new Promise(resolve => setTimeout(resolve, 500))
            continue
          }

          // 购买1次，青铜5折、黄金4折、铂金6折、金竿7折
          purchaseCnt = 1
          purchaseItemList = [
            { discount: 5, itemId: 2002 },  // 青铜宝箱5折
            { discount: 4, itemId: 2003 },  // 黄金宝箱4折
            { discount: 6, itemId: 2004 },  // 铂金宝箱6折
            { discount: 7, itemId: 1012 }   // 金竿7折
          ]
          ruleText = '金竿>=600，金砖<250000且原设置已购买金竿'
        } else {
          // 金竿<600：计算 5X+Y（X为距目标日期天数，Y为当前金竿）
          const projectedRodCount = 5 * daysUntilTarget + goldRodCount
          purchaseCnt = projectedRodCount > 600 ? 1 : 2
          purchaseItemList = [
            { discount: 4, itemId: 2002 },  // 青铜宝箱4折
            { discount: 4, itemId: 2003 },  // 黄金宝箱4折
            { discount: 6, itemId: 2004 },  // 铂金宝箱6折
            { discount: 8, itemId: 1012 }   // 金竿8折
          ]
          ruleText = `金竿<600，距目标${daysUntilTarget}天，5X+Y=${projectedRodCount}`
        }

        const result = await tokenStore.sendStoreSetPurchase(
          token.id,
          {
            purchaseCnt: purchaseCnt,
            purchaseItemList: purchaseItemList
          }
        )

        if (result && (result.code === 0 || result.code === undefined || result.success === true)) {
          message.success(`[序号${tokenIndex}] ${token.name || token.id} 智能补金竿设置成功（金竿${goldRodCount}个，购买次数${purchaseCnt}，${ruleText}）`)
          successCount++

          logStore.addLog({
            page: 'fish-helper',
            cardType: '黑市购买设置',
            operation: '智能补金竿',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}] 智能补金竿设置成功（金竿${goldRodCount}个，购买次数${purchaseCnt}，${ruleText}）`
          })
        } else {
          failCount++
          failedTokens.push(token.name || token.id)
          const errorMsg = result?.hint || result?.message || `未知错误 (Code: ${result?.code || 'N/A'})`
          message.warning(`[序号${tokenIndex}] ${token.name || token.id} 设置失败: ${errorMsg}`)

          logStore.addLog({
            page: 'fish-helper',
            cardType: '黑市购买设置',
            operation: '智能补金竿',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}] 智能补金竿设置失败: ${errorMsg}`
          })
        }

        if (i < targetTokens.length - 1) {
          await new Promise(resolve => setTimeout(resolve, 500))
        }
      } catch (error) {
        console.error(`[序号${tokenIndex}] 补充金竿Token ${token.name || token.id} 失败:`, error)
        message.error(`[序号${tokenIndex}] ${token.name || token.id}: 设置失败`)
        failCount++
        failedTokens.push(token.name || token.id)
      }
    }

    // 汇总日志
    if (failedTokens.length > 0) {
      logStore.addLog({
        page: 'fish-helper',
        cardType: '黑市购买设置',
        operation: '补充金竿',
        status: 'error',
        message: `【批量】补充金竿完成，失败的Token: ${failedTokens.join(', ')}`
      })
    }

    const summaryMsg = `补充金竿完成: 成功 ${successCount} 个, 失败 ${failCount} 个${failedTokens.length > 0 ? '，失败Token: ' + failedTokens.join(', ') : ''}`
    message.success(summaryMsg)
  } catch (error) {
    console.error('补充金竿失败:', error)
    message.error(`补充金竿失败: ${error.message || '未知错误'}`)
  } finally {
    isSupplementingRod.value = false
  }
}
</script>

<style scoped>
.purchase-settings {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

/* 智能补金竿：按钮 + 输入框 + 问号一行显示 */
.supplement-rod-card :deep(.n-button) {
  width: auto;
  flex: 1 1 0;
}

.supplement-rod-card :deep(.button-input-field) {
  width: auto;
  flex: 1 1 0;
}
</style>
