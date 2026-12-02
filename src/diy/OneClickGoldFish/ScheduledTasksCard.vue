<template>
  <MyCard class="helper" status-class="active">
    <template #icon>
      <n-icon size="24">
        <GameController />
      </n-icon>
    </template>
    <template #title>
      <h3>定时任务</h3>
    </template>
    <template #default>
      <div class="scheduled-tasks">
        <!-- 定时任务按钮区域 -->
        <CustomizedCard mode="container">
          <!-- 快捷操作按钮 -->
          <CustomizedCard 
            mode="button"
            name="打开日常"
            @button-click="handleOpenDailyTasks"
            :help="'1. 纯本地操作，不下发游戏命令\n2. 一次性把领取挂机、重置罐子、灯神扫荡、深海扫荡、领取罐子、俱乐部签到、竞技场、黑市采购、俱乐部BOSS、免费礼包、咸王、免费钓鱼共12个开关置为开\n3. 仅改变开关状态，需再点执行才会运行任务'"
          />
          <CustomizedCard 
            mode="button"
            name="打开领取"
            @button-click="handleOpenClaimTasks"
            :help="'1. 纯本地操作，不下发游戏命令\n2. 仅开启领取挂机、重置罐子两个开关\n3. 其余10个任务开关全部关闭\n4. 需再点执行才会运行任务'"
          />
          
          <CustomizedCard 
            mode="name-switch"
            name="领取挂机"
            v-model:switchValue="scheduledTasks.claimHangUp"
          />
          <CustomizedCard 
            mode="name-switch"
            name="重置罐子"
            v-model:switchValue="scheduledTasks.resetBottles"
          />
          <CustomizedCard 
            mode="name-switch"
            name="一键灯神扫荡"
            v-model:switchValue="scheduledTasks.genieSweep"
          />
          <CustomizedCard 
            mode="name-switch"
            name="一键深海扫荡"
            v-model:switchValue="scheduledTasks.deepSeaSweep"
          />
          <CustomizedCard 
            mode="name-switch"
            name="领取罐子"
            v-model:switchValue="scheduledTasks.batchlingguanzi"
          />
          <CustomizedCard 
            mode="name-switch"
            name="一键俱乐部签到"
            v-model:switchValue="scheduledTasks.batchclubsign"
          />
          <CustomizedCard 
            mode="name-switch"
            name="一键竞技场"
            v-model:switchValue="scheduledTasks.batcharenafight"
          />
          <CustomizedCard
            mode="button-number-input"
            name="竞技次数"
            v-model:inputValue="arenaFightCount"
            placeholder="默认3"
            @update:inputValue="handleArenaFightCountInput"
            :help="'1. 设置一键竞技场每个Token的战斗场数，默认3\n2. 仅在一键竞技场开关开启并点执行时生效\n3. 流程：arena_startarea后循环arena_getareatarget取首个对手，再用fight_startareaarena战斗，每场间隔800ms\n4. 6点前或22点后跳过竞技场'"
          />
          <CustomizedCard 
            mode="name-switch"
            name="一键黑市采购"
            v-model:switchValue="scheduledTasks.store_purchase"
          />
          <CustomizedCard 
            mode="name-switch"
            name="一键俱乐部 BOSS"
            v-model:switchValue="scheduledTasks.legion_boss"
          />
          <CustomizedCard
            mode="name-switch"
            name="一键每日免费礼包⭐"
            v-model:switchValue="scheduledTasks.freeGift"
          />
          <CustomizedCard
            mode="name-switch"
            name="一键每日咸王"
            v-model:switchValue="scheduledTasks.dailyBoss"
          />
          <CustomizedCard
            mode="name-switch"
            name="一键免费钓鱼"
            v-model:switchValue="scheduledTasks.freeFishing"
          />

          <CustomizedCard 
            mode="execution-range" 
            name="执行范围" 
            v-model:inputValue="scheduledExecutionTokens" 
            placeholder="留空执行全部，或输入 1-20 或 1,2,3" 
            @update:inputValue="handleScheduledExecutionTokensInput" 
          />
          <CustomizedCard 
            mode="button"
            :name="isExecutingScheduledTasks ? '执行中...' : '执行'"
            @button-click="handleExecuteScheduledTasks"
            :disabled="isExecutingScheduledTasks"
            :loading="isExecutingScheduledTasks"
            :help="'1. 按昵称排序取执行范围，每批5个\n2. 按顺序：领取挂机→重置罐子→灯神扫荡(genie_buysweep×3、genie_sweep)→领取罐子→俱乐部签到→竞技场\n3. 黑市采购按主公等级走store_purchase或store_buy+store_refresh，再执行俱乐部BOSS、免费礼包、咸王×3、免费钓鱼×3\n4. 单项失败继续，竞技场不在6-22点会中断该Token后续任务'"
          />
          <CustomizedCard 
            mode="button"
            :name="isBatchBlackMarketRunning ? '批量黑市周中...' : '批量黑市周'"
            @button-click="handleBatchBlackMarket"
            :disabled="isBatchBlackMarketRunning || !isBlackMarketWeekAvailable"
            :loading="isBatchBlackMarketRunning"
            :help="'1. 按昵称排序取范围，每批5个Token\n2. 先role_getroleinfo读金砖与金竿(1012)数量\n3. 依次activity_buystoregoods：活动5买0、活动9买0、活动9买4宝箱；金竿<900买9-6，金砖>200000买9-8\n4. 每步失败仅提示并继续，最后汇总成功失败'"
          />
          <CustomizedCard 
            mode="button"
            :name="isBatchBuyRecruitRunning ? '批量购买招募中...' : '批量购买招募'"
            @button-click="handleBatchBuyRecruit"
            :disabled="isBatchBuyRecruitRunning"
            :loading="isBatchBuyRecruitRunning"
            :help="'1. 按昵称排序取范围，每批20个Token\n2. role_getroleinfo读金砖(37003)，数量≤300000直接跳过\n3. 依次activity_buystoregoods活动9的goodsIndex 1、2、5各买1个\n4. 单个失败继续下一个，最终汇总成功失败'"
          />
          <CustomizedCard 
            mode="button"
            :name="isBatchBlackMarketRewardRunning ? '批量黑市奖励中...' : '批量黑市奖励'"
            @button-click="handleBatchBlackMarketReward"
            :disabled="isBatchBlackMarketRewardRunning"
            :loading="isBatchBlackMarketRewardRunning"
            :help="'1. 按昵称排序取范围，每批5个Token\n2. 逐Token发送activity_claimweekactreward，参数typ:12、selectRewardsMap:{0:1}\n3. 领取失败仅告警并继续下一个\n4. 全部完成后汇总成功失败数量'"
          />
          <CustomizedCard 
            mode="button"
            :name="isExchangeBoxRunning ? '换购宝箱中...' : '换购宝箱'"
            @button-click="handleExchangeBox"
            :disabled="isExchangeBoxRunning"
            :loading="isExchangeBoxRunning"
            :help="'1. 按昵称排序取范围，每批5个Token\n2. 逐Token发送collection_exchange，参数goodsId:7001、goodsNum:3\n3. 失败仅告警并继续下一个Token\n4. 结束汇总成功失败数量'"
          />
        </CustomizedCard>
      </div>
      
      <!-- 操作日志 -->
      <OperationLogCard 
        page="fish-helper" 
        card-type="定时任务"
      />
    </template>
  </MyCard>
</template>

<script setup>
// @unocss-include
// uno-css-ignore-file
import { ref } from 'vue'
import { useTokenStore } from '@/stores/tokenStore'
import { useOperationLogStore } from '@/stores/operationLogStore'
import { useMessage } from 'naive-ui'
import MyCard from '@/components/Common/MyCard.vue'
import CustomizedCard from '@/diy/CustomizedCard.vue'
import OperationLogCard from '@/diy/OneClickGoldFish/OperationLogCard.vue'
import { GameController } from '@vicons/ionicons5'
import ConnectionPoolManager from '@/utils/connectionPoolManager'

const tokenStore = useTokenStore()
const logStore = useOperationLogStore()
const message = useMessage()

// 初始化连接池管理器
const connectionPool = new ConnectionPoolManager(tokenStore, {
  maxConnections: 5,
  connectionTimeout: 3000,
  reconnectDelay: 1000,
  maxRetries: 3
});

// 获取今日 BOSS ID 的函数（根据星期几返回不同的 BOSS ID）
const getTodayBossId = () => {
  const DAY_BOSS_MAP = [9904, 9905, 9901, 9902, 9903, 9904, 9905] // 周日~周六
  const dayOfWeek = new Date().getDay()
  return DAY_BOSS_MAP[dayOfWeek]
}

// 招募周活动 ID 常量
const RECRUIT_WEEK_ACTIVITY_ID = 2603132

// 定时任务相关
const isExecutingScheduledTasks = ref(false)
const isBatchBlackMarketRunning = ref(false)
const isBatchBuyRecruitRunning = ref(false)
const isBatchBlackMarketRewardRunning = ref(false)
const isExchangeBoxRunning = ref(false)
const scheduledExecutionTokens = ref(localStorage.getItem('scheduledExecutionTokens') || '')

// 计算黑市周是否可用
// 黑市周从2026-07-10 12:00开始（宝箱周后1周），每3周循环一次（宝箱周→黑市周→招募周→宝箱周...）
// 每周从周五12:00到周四24:00
const isBlackMarketWeekAvailable = computed(() => {
  const now = new Date()
  
  // 基准日期：2026-07-03 12:00（第一个宝箱周的周五）
  const baseDate = new Date(2026, 6, 3, 12, 0, 0) // 月份从0开始，6表示7月
  
  // 找到当前周的周五（从当前时间往前找最近的周五）
  const currentDay = now.getDay() // 0=周日, 5=周五
  const daysSinceFriday = (currentDay + 2) % 7 // 计算距离上一个周五的天数
  const currentFriday = new Date(now)
  currentFriday.setDate(now.getDate() - daysSinceFriday)
  currentFriday.setHours(12, 0, 0, 0)
  
  // 如果还没到周五12点，使用上一个周五
  if (now < currentFriday) {
    currentFriday.setDate(currentFriday.getDate() - 7)
  }
  
  // 计算距离基准日期的周数
  const weeksDiff = Math.round((currentFriday - baseDate) / (7 * 24 * 60 * 60 * 1000))
  
  // 处理负数取模：((a % n) + n) % n
  const weekInCycle = ((weeksDiff % 3) + 3) % 3
  
  // 黑市周是循环中的第1周（宝箱周=0，黑市周=1，招募周=2）
  return weekInCycle === 1
})

const scheduledTasks = ref({
  claimHangUp: false,
  resetBottles: false,
  genieSweep: false,
  deepSeaSweep: false,
  batchlingguanzi: false,
  batchclubsign: false,
  batcharenafight: false,
  store_purchase: false,
  legion_boss: false,
  freeGift: false,
  dailyBoss: false,
  freeFishing: false
})

// 竞技场战斗次数输入框，默认3次
const arenaFightCount = ref('3')
const handleArenaFightCountInput = (value) => {
  arenaFightCount.value = value
  localStorage.setItem('arenaFightCount', value)
}

// 初始化时从 localStorage 读取
onMounted(() => {
  const saved = localStorage.getItem('arenaFightCount')
  if (saved) arenaFightCount.value = saved
})

// 处理定时任务执行范围输入
const handleScheduledExecutionTokensInput = (value) => {
  scheduledExecutionTokens.value = value
  localStorage.setItem('scheduledExecutionTokens', value)
}

// 打开日常任务：开启所有功能
const handleOpenDailyTasks = () => {
  scheduledTasks.value.claimHangUp = true       // 开启领取挂机
  scheduledTasks.value.resetBottles = true      // 开启重置罐子
  scheduledTasks.value.genieSweep = true        // 开启一键灯神扫荡
  scheduledTasks.value.deepSeaSweep = true      // 开启一键深海扫荡
  scheduledTasks.value.batchlingguanzi = true   // 开启领取罐子
  scheduledTasks.value.batchclubsign = true     // 开启一键俱乐部签到
  scheduledTasks.value.batcharenafight = true   // 开启一键竞技场
  scheduledTasks.value.store_purchase = true    // 开启一键黑市采购
  scheduledTasks.value.legion_boss = true       // 开启一键俱乐部 BOSS
  scheduledTasks.value.freeGift = true          // 开启一键每日免费礼包
  scheduledTasks.value.dailyBoss = true         // 开启一键每日咸王
  scheduledTasks.value.freeFishing = true       // 开启一键免费钓鱼

  message.success('已打开日常任务开关')
}

// 打开领取任务：只开启领取挂机和重置罐子，关闭其他
const handleOpenClaimTasks = () => {
  scheduledTasks.value.claimHangUp = true       // 开启领取挂机
  scheduledTasks.value.resetBottles = true      // 开启重置罐子
  scheduledTasks.value.genieSweep = false       // 关闭一键灯神扫荡
  scheduledTasks.value.deepSeaSweep = false     // 关闭一键深海扫荡
  scheduledTasks.value.batchlingguanzi = false  // 关闭领取罐子
  scheduledTasks.value.batchclubsign = false    // 关闭一键俱乐部签到
  scheduledTasks.value.batcharenafight = false  // 关闭一键竞技场
  scheduledTasks.value.store_purchase = false   // 关闭一键黑市采购
  scheduledTasks.value.legion_boss = false      // 关闭一键俱乐部 BOSS
  scheduledTasks.value.freeGift = false         // 关闭一键每日免费礼包
  scheduledTasks.value.dailyBoss = false        // 关闭一键每日咸王
  scheduledTasks.value.freeFishing = false      // 关闭一键免费钓鱼
  
  message.success('已打开领取任务开关')
}

// 解析执行范围
const parseExecutionRange = (rangeStr) => {
  if (!rangeStr || rangeStr.trim() === '') {
    return null // 执行全部
  }
  
  const result = new Set()
  const parts = rangeStr.split(',')
  
  for (const part of parts) {
    const trimmed = part.trim()
    if (trimmed === '') continue
    
    if (trimmed.includes('-')) {
      // 处理范围，如 1-5
      const [start, end] = trimmed.split('-').map(Number)
      if (!isNaN(start) && !isNaN(end)) {
        for (let i = start; i <= end; i++) {
          result.add(i)
        }
      }
    } else {
      // 处理单个数字，如 1
      const num = Number(trimmed)
      if (!isNaN(num)) {
        result.add(num)
      }
    }
  }
  
  return Array.from(result).sort((a, b) => a - b)
}

// 执行定时任务
const handleExecuteScheduledTasks = async () => {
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
  const tokenIndices = connectionPool.parseTokenRange(scheduledExecutionTokens.value)
  const targetTokens = connectionPool.getTargetTokens(sortedTokensList, tokenIndices)
  
  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }
  
  // 检查是否有至少一个任务被打开
  const hasActiveTask = Object.values(scheduledTasks.value).some(value => value)
  if (!hasActiveTask) {
    message.warning('请至少打开一个任务开关')
    return
  }
  
  // 获取每个token在sortedTokens中的序号
  const getTokenIndex = (token) => {
    const index = sortedTokensList.findIndex(t => t.id === token.id)
    return index + 1
  }
  
  const rangeText = scheduledExecutionTokens.value ? `范围${scheduledExecutionTokens.value}` : "全部"
  message.info(`开始执行定时任务（${rangeText}），共${targetTokens.length}个Token，按序号顺序执行...`)
  
  logStore.addLog({
    page: 'fish-helper',
    cardType: '定时任务',
    operation: '执行定时任务',
    status: 'info',
    message: `【批量】开始执行定时任务（${rangeText}），共${targetTokens.length}个Token`
  })
  
  isExecutingScheduledTasks.value = true
  
  try {
    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          const tokenIndex = getTokenIndex(token)
          message.info(`[序号${tokenIndex}] ${token.name || token.id} 开始执行定时任务...`)
          
          // 按顺序执行打开的任务
          if (scheduledTasks.value.claimHangUp) {
            try {
              // 领取挂机奖励
              await tokenStore.sendMessageWithPromise(
                token.id,
                'system_claimhangupreward',
                {},
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              
              // 挂机加钟4次
              for (let i = 0; i < 4; i++) {
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'system_mysharecallback',
                  { isSkipShareCard: true, type: 2 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
              }
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '领取挂机',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]领取挂机成功`
              })
            } catch (error) {
              console.error(`领取挂机失败: ${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '领取挂机',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]领取挂机失败`
              })
            }
          }
          
          if (scheduledTasks.value.resetBottles) {
            try {
              // 重置罐子：先停止计时，再开始计时
              await tokenStore.sendMessageWithPromise(
                token.id,
                'bottlehelper_stop',
                {},
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              
              await tokenStore.sendMessageWithPromise(
                token.id,
                'bottlehelper_start',
                {},
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '重置罐子',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]重置罐子成功`
              })
            } catch (error) {
              console.error(`重置罐子失败: ${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '重置罐子',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]重置罐子失败`
              })
            }
          }
          
          if (scheduledTasks.value.genieSweep) {
            try {
              // 执行3次genie_buysweep命令
              for (let i = 0; i < 3; i++) {
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'genie_buysweep',
                  {},
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
              }
              
              // 灯神扫荡 - 循环执行4次，每次使用不同的genieId（1-4）
              for (let genieId = 1; genieId <= 4; genieId++) {
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'genie_sweep',
                  { genieId: genieId, sweepCnt: 1 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
              }

              // 每周一额外执行 genieId 5 扫荡 1 次
              if (new Date().getDay() === 1) {
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'genie_sweep',
                  { genieId: 5, sweepCnt: 1 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
              }
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键灯神扫荡',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键灯神扫荡成功`
              })
            } catch (error) {
              console.error(`一键灯神扫荡失败: ${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键灯神扫荡',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键灯神扫荡失败`
              })
            }
          }
          
          if (scheduledTasks.value.deepSeaSweep) {
            try {
              await tokenStore.sendMessageWithPromise(
                token.id,
                'genie_sweep',
                { genieId: 5, sweepCnt: 1 },
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))

              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键深海扫荡',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键深海扫荡成功`
              })
            } catch (error) {
              console.error(`一键深海扫荡失败: ${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键深海扫荡',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键深海扫荡失败`
              })
            }
          }
          
          if (scheduledTasks.value.batchlingguanzi) {
            try {
              // 领取盐罐
              await tokenStore.sendMessageWithPromise(
                token.id,
                'bottlehelper_claim',
                {},
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '领取罐子',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]领取罐子成功`
              })
            } catch (error) {
              console.error(`领取罐子失败: ${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '领取罐子',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]领取罐子失败`
              })
            }
          }
          
          if (scheduledTasks.value.batchclubsign) {
            try {
              // 俱乐部签到
              await tokenStore.sendMessageWithPromise(
                token.id,
                'legion_signin',
                {},
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              
              // 分享领取火把
              await tokenStore.sendMessageWithPromise(
                token.id,
                'system_mysharecallback',
                { isSkipShareCard: true, type: 1 },
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键俱乐部签到',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键俱乐部签到成功`
              })
            } catch (error) {
              console.error(`一键俱乐部签到失败: ${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键俱乐部签到',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键俱乐部签到失败`
              })
            }
          }
          
          if (scheduledTasks.value.batcharenafight) {
            try {
              // 一键竞技场：复制 dailyTaskRunner.js 中的竞技场逻辑
              const hour = new Date().getHours()
              
              // 时间检查
              if (hour < 6) {
                message.warning(`[序号${tokenIndex}] ${token.name || token.id} - 当前时间未到 6 点，跳过竞技场`)
                return
              }
              if (hour > 22) {
                message.warning(`[序号${tokenIndex}] ${token.name || token.id} - 当前时间已过 22 点，跳过竞技场`)
                return
              }
              
              message.info(`[序号${tokenIndex}] ${token.name || token.id} - 开始竞技场战斗流程`)
              
              // 开始竞技场
              await tokenStore.sendMessageWithPromise(
                token.id,
                'arena_startarea',
                {},
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 800))
              
              // 进行指定次数的战斗
              const fightCount = parseInt(arenaFightCount.value) || 3
              for (let i = 1; i <= fightCount; i++) {
                if (i % 10 === 0) {
                  message.info(`[序号${tokenIndex}] ${token.name || token.id} - 竞技场战斗 ${i}/${fightCount}`)
                }
                
                // 获取对手列表
                let targets
                try {
                  targets = await tokenStore.sendMessageWithPromise(
                    token.id,
                    'arena_getareatarget',
                    {},
                    5000
                  )
                } catch (err) {
                  console.error(`[序号${tokenIndex}] 竞技场战斗${i} - 获取对手失败：${err.message}`)
                  break
                }
                
                // 选择对手 ID - 参考 dailyTaskRunner.js 的 pickArenaTargetId 逻辑
                let targetId = null
                if (targets) {
                  if (Array.isArray(targets)) {
                    // Handle if targets is an array directly
                    const candidate = targets[0]
                    targetId = candidate?.roleId || candidate?.id || candidate?.targetId
                  } else {
                    // Try different possible structures
                    const candidate =
                      targets?.rankList?.[0] ||
                      targets?.roleList?.[0] ||
                      targets?.targets?.[0] ||
                      targets?.targetList?.[0] ||
                      targets?.list?.[0]
                    if (candidate) {
                      targetId = candidate?.roleId || candidate?.id || candidate?.targetId
                    }
                  }
                }
                
                if (targetId) {
                  // 开始战斗
                  await tokenStore.sendMessageWithPromise(
                    token.id,
                    'fight_startareaarena',
                    { targetId },
                    10000
                  )
                  message.info(`[序号${tokenIndex}] ${token.name || token.id} - 竞技场战斗${i}完成`)
                } else {
                  message.warning(`[序号${tokenIndex}] ${token.name || token.id} - 竞技场战斗${i} - 未找到目标`)
                }
                
                await new Promise(resolve => setTimeout(resolve, 800))
              }

              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键竞技场',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键竞技场成功`
              })
            } catch (error) {
              console.error(`一键竞技场失败：${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键竞技场',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键竞技场失败`
              })
            }
          }
          
          if (scheduledTasks.value.store_purchase) {
            try {
              // 获取主公等级
              const roleResult = await tokenStore.sendMessageWithPromise(
                token.id,
                'role_getroleinfo',
                {},
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              
              let lordLevel = 0
              if (roleResult && roleResult.role && roleResult.role.lord) {
                lordLevel = roleResult.role.lord.level || 0
              } else if (roleResult && roleResult._raw && roleResult._raw.body && roleResult._raw.body.role && roleResult._raw.body.role.lord) {
                lordLevel = roleResult._raw.body.role.lord.level || 0
              } else if (roleResult && roleResult.body && roleResult.body.role && roleResult.body.role.lord) {
                lordLevel = roleResult.body.role.lord.level || 0
              }
              
              if (lordLevel === 0) {
                throw new Error('无法获取主公等级')
              }
              
              if (lordLevel > 4000) {
                // 主公等级大于4000，执行原有store_purchase
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'store_purchase',
                  {},
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
              } else {
                // 主公等级小于等于4000，执行新的采购流程
                // 1. 执行store_buy，参数goodsId: 1
                let result = await tokenStore.sendMessageWithPromise(
                  token.id,
                  'store_buy',
                  { goodsId: 1 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
                if (result && result.error) {
                  throw new Error(result.error)
                }
                
                // 2. 执行store_buy，参数goodsId: 3
                result = await tokenStore.sendMessageWithPromise(
                  token.id,
                  'store_buy',
                  { goodsId: 3 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
                if (result && result.error) {
                  throw new Error(result.error)
                }
                
                // 3. 执行store_refresh，参数storeId: 1
                result = await tokenStore.sendMessageWithPromise(
                  token.id,
                  'store_refresh',
                  { storeId: 1 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
                if (result && result.error) {
                  throw new Error(result.error)
                }
                
                // 4. 执行store_buy，参数goodsId: 1
                result = await tokenStore.sendMessageWithPromise(
                  token.id,
                  'store_buy',
                  { goodsId: 1 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
                if (result && result.error) {
                  throw new Error(result.error)
                }
                
                // 5. 执行store_buy，参数goodsId: 3
                result = await tokenStore.sendMessageWithPromise(
                  token.id,
                  'store_buy',
                  { goodsId: 3 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
                if (result && result.error) {
                  throw new Error(result.error)
                }
              }
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键黑市采购',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]黑市采购成功`
              })
            } catch (error) {
              console.error(`黑市采购失败: ${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键黑市采购',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]黑市采购失败`
              })
            }
          }
          
          if (scheduledTasks.value.legion_boss) {
            try {
              // 一键俱乐部 BOSS：先切换到阵容 1，再执行俱乐部 BOSS
              // 切换阵 1
              try {
                await tokenStore.sendPresetteamSaveTeam(
                  token.id,
                  { teamId: 1 },
                  5000
                )
                await new Promise(resolve => setTimeout(resolve, 500))
                console.log(`[${tokenIndex}] ${token.name || token.id} - 切换阵容 1 成功`)
              } catch (switchError) {
                // 检查错误消息是否包含"200020"，如果是，则仍然认为成功
                const switchErrorMessage = switchError.message || switchError.toString()
                if (switchErrorMessage.includes('200020')) {
                  console.warn(`[${tokenIndex}] ${token.name || token.id} - 切换阵容 1 遇到服务器错误 200020，但继续执行`)
                } else {
                  console.error(`[${tokenIndex}] ${token.name || token.id} - 切换阵容 1 失败：${switchError.message}`)
                  throw switchError
                }
              }
              
              // 执行俱乐部 BOSS
              await tokenStore.sendMessageWithPromise(
                token.id,
                'fight_startlegionboss',
                {},
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键俱乐部 BOSS',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键俱乐部 BOSS 成功`
              })
            } catch (error) {
              console.error(`一键俱乐部 BOSS 失败：${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键俱乐部 BOSS',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键俱乐部 BOSS 失败`
              })
            }
          }
          
          if (scheduledTasks.value.freeGift) {
            let signinSuccess = false
            let discountSuccess = false
            let signinMsg = ''
            let discountMsg = ''
            
            try {
              // 一键每日免费礼包：先签到，再领取折扣奖励
              // 签到失败不影响后续领取折扣奖励
              try {
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'system_signinreward',
                  {},
                  5000
                )
                signinSuccess = true
                signinMsg = '签到成功'
                message.info(`[序号${tokenIndex}] ${token.name || token.id} - 每日签到成功`)
              } catch (signinError) {
                // 签到失败（如已签到），记录日志但继续执行
                signinMsg = `签到跳过：${signinError.message}`
                message.warning(`[序号${tokenIndex}] ${token.name || token.id} - 每日签到跳过：${signinError.message}`)
              }
              await new Promise(resolve => setTimeout(resolve, 500))
              
              // 领取折扣奖励
              try {
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'discount_claimreward',
                  { discountId: 1 },
                  5000
                )
                discountSuccess = true
                discountMsg = '领取成功'
                message.info(`[序号${tokenIndex}] ${token.name || token.id} - 免费礼包领取成功`)
              } catch (discountError) {
                // 领取失败，记录日志但继续执行其他操作
                discountMsg = `领取失败：${discountError.message}`
                message.warning(`[序号${tokenIndex}] ${token.name || token.id} - 免费礼包领取失败：${discountError.message}，继续执行其他操作`)
              }
              await new Promise(resolve => setTimeout(resolve, 500))
              
              // 根据执行结果记录日志
              const status = signinSuccess || discountSuccess ? 'success' : 'warning'
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键每日免费礼包',
                tokenId: token.id,
                tokenName: token.name,
                status: status,
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键每日免费礼包完成（${signinMsg}；${discountMsg}）`
              })
            } catch (error) {
              console.error(`一键每日免费礼包执行异常：${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键每日免费礼包',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键每日免费礼包执行异常：${error.message}`
              })
            }
          }
          
          if (scheduledTasks.value.dailyBoss) {
            try {
              // 一键每日咸王：根据星期几获取今日 BOSS ID，挑战 3 次
              const todayBossId = getTodayBossId()
              message.info(`[序号${tokenIndex}] ${token.name || token.id} - 今日咸王 BOSS ID: ${todayBossId}`)
              
              for (let i = 0; i < 3; i++) {
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'fight_startboss',
                  { bossId: todayBossId },
                  12000
                )
                message.info(`[序号${tokenIndex}] ${token.name || token.id} - 咸王挑战 ${i + 1}/3 完成`)
                await new Promise(resolve => setTimeout(resolve, 500))
              }
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键每日咸王',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键每日咸王成功（今日 BOSS: ${todayBossId}，挑战 3 次）`
              })
            } catch (error) {
              console.error(`一键每日咸王失败：${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键每日咸王',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键每日咸王失败`
              })
            }
          }
          
          if (scheduledTasks.value.freeFishing) {
            try {
              // 一键免费钓鱼：执行 3 次 artifact_lottery
              message.info(`[序号${tokenIndex}] ${token.name || token.id} - 开始免费钓鱼`)
              
              for (let i = 0; i < 3; i++) {
                await tokenStore.sendMessageWithPromise(
                  token.id,
                  'artifact_lottery',
                  { type: 1, lotteryNumber: 1, newFree: true },
                  8000
                )
                message.info(`[序号${tokenIndex}] ${token.name || token.id} - 免费钓鱼 ${i + 1}/3 完成`)
                await new Promise(resolve => setTimeout(resolve, 500))
              }
              
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键免费钓鱼',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键免费钓鱼成功`
              })
            } catch (error) {
              console.error(`一键免费钓鱼失败：${error.message}`, error)
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '一键免费钓鱼',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]一键免费钓鱼失败`
              })
            }
          }
          
          message.success(`[序号${tokenIndex}] ${token.name || token.id} 定时任务执行完成`)
          
          // 添加成功日志
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '执行定时任务',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]定时任务执行完成`
          })
          
          return { success: true, tokenId: token.id }
        } catch (error) {
          const tokenIndex = getTokenIndex(token)
          console.error(`执行定时任务失败: ${error.message}`, error)
          message.error(`[序号${tokenIndex}] ${token.name || token.id} 定时任务执行失败: ${error.message}`)
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '执行定时任务',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]定时任务执行失败: ${error.message}`
          })
          return { success: false, tokenId: token.id, error: error.message }
        }
      },
      {
        batchSize: 5,
        delayBetweenBatches: 1000
      }
    )
    
    // 统计结果
    const successCount = results.filter(r => r.success).length
    const failureCount = results.filter(r => !r.success).length
    const failedTokens = results
      .filter(r => !r.success)
      .map(r => r.token?.name || r.token?.id || '未知')

    let summaryMsg = `定时任务执行完成，成功${successCount}个，失败${failureCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    message.success(summaryMsg)
    
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '执行定时任务',
      status: failureCount > 0 ? 'warning' : 'success',
      message: `【批量】${summaryMsg}`
    })
  } catch (error) {
    console.error('批量执行定时任务失败:', error)
    message.error(`批量执行定时任务失败: ${error.message}`)
    
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '执行定时任务',
      status: 'error',
      message: `【批量】批量执行定时任务失败: ${error.message}`
    })
  } finally {
    isExecutingScheduledTasks.value = false
  }
}

// 批量黑市周
const handleBatchBlackMarket = async () => {
  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })
  
  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  const tokenIndices = connectionPool.parseTokenRange(scheduledExecutionTokens.value)
  const targetTokens = connectionPool.getTargetTokens(sortedTokensList, tokenIndices)
  
  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }
  
  const getTokenIndex = (token) => {
    const index = sortedTokensList.findIndex(t => t.id === token.id)
    return index + 1
  }
  
  const rangeText = scheduledExecutionTokens.value ? `范围${scheduledExecutionTokens.value}` : "全部"
  message.info(`开始批量黑市周（${rangeText}），共${targetTokens.length}个Token，按序号顺序执行...`)
  
  isBatchBlackMarketRunning.value = true
  
  try {
    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          const tokenIndex = getTokenIndex(token)
          message.info(`[序号${tokenIndex}] ${token.name || token.id} 开始批量黑市周...`)
          
          let diamondCount = 0
          let goldenRodCount = 0
          
          try {
            const roleInfo = await tokenStore.sendMessageWithPromise(
              token.id,
              'role_getroleinfo',
              {},
              5000
            )
            
            if (roleInfo && roleInfo.role) {
              diamondCount = roleInfo.role.diamond || 0
              const items = roleInfo.role.items || roleInfo.role.itemList || roleInfo.role.bag?.items || roleInfo.role.inventory || []
              
              if (Array.isArray(items)) {
                const goldenRodItem = items.find(i => Number(i.id ?? i.itemId) === 1012)
                if (goldenRodItem) {
                  goldenRodCount = Number(goldenRodItem.num ?? goldenRodItem.count ?? goldenRodItem.quantity ?? 0)
                }
              } else if (typeof items === 'object' && items !== null) {
                const goldenRodItem = items['1012'] || items[1012]
                if (goldenRodItem) {
                  goldenRodCount = typeof goldenRodItem === 'number' ? goldenRodItem : Number(goldenRodItem.quantity ?? goldenRodItem.num ?? goldenRodItem.count ?? 0)
                }
              }
              
              message.info(`[序号${tokenIndex}] ${token.name || token.id} 金砖: ${diamondCount}, 金竿: ${goldenRodCount}`)
              
              // 添加获取角色信息成功日志
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '批量黑市周',
                tokenId: token.id,
                tokenName: token.name,
                status: 'info',
                message: `【序号${tokenIndex}】[${token.name || token.id}]获取角色信息成功（金砖: ${diamondCount}, 金竿: ${goldenRodCount}）`
              })
            }
          } catch (error) {
            console.error(`获取角色信息失败: ${error.message}`, error)
            message.warning(`[序号${tokenIndex}] ${token.name || token.id} 获取角色信息失败，继续执行`)
            
            // 添加获取角色信息失败日志
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市周',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]获取角色信息失败，继续执行`
            })
          }
          
          // 领取金砖
          try {
            await tokenStore.sendMessageWithPromise(
              token.id,
              'activity_buystoregoods',
              { activityId: 5, goodsIndex: 0, buyNum: 1 },
              5000
            )
            await new Promise(resolve => setTimeout(resolve, 500))
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 领取金砖成功`)
            
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市周',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `【序号${tokenIndex}】[${token.name || token.id}]领取金砖成功`
            })
          } catch (error) {
            console.error(`领取金砖失败: ${error.message}`, error)
            message.warning(`[序号${tokenIndex}] ${token.name || token.id} 领取金砖失败，继续执行`)
            
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市周',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]领取金砖失败，继续执行`
            })
          }
          
          // 领取黑市金砖
          try {
            await tokenStore.sendMessageWithPromise(
              token.id,
              'activity_buystoregoods',
              { activityId: 9, goodsIndex: 0, buyNum: 1 },
              5000
            )
            await new Promise(resolve => setTimeout(resolve, 500))
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 领取黑市金砖成功`)
            
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市周',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `【序号${tokenIndex}】[${token.name || token.id}]领取黑市金砖成功`
            })
          } catch (error) {
            console.error(`领取黑市金砖失败: ${error.message}`, error)
            message.warning(`[序号${tokenIndex}] ${token.name || token.id} 领取黑市金砖失败，继续执行`)
            
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市周',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]领取黑市金砖失败，继续执行`
            })
          }
          
          try {
            await tokenStore.sendMessageWithPromise(
              token.id,
              'activity_buystoregoods',
              { activityId: 9, goodsIndex: 4, buyNum: 1 },
              5000
            )
            await new Promise(resolve => setTimeout(resolve, 500))
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 购买宝箱成功`)
            
            // 添加购买宝箱成功日志
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市周',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `【序号${tokenIndex}】[${token.name || token.id}]购买宝箱成功`
            })
          } catch (error) {
            console.error(`购买宝箱失败: ${error.message}`, error)
            message.warning(`[序号${tokenIndex}] ${token.name || token.id} 购买宝箱失败，继续执行`)
            
            // 添加购买宝箱失败日志
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市周',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]购买宝箱失败，继续执行`
            })
          }
          
          if (goldenRodCount < 900) {
            try {
              await tokenStore.sendMessageWithPromise(
                token.id,
                'activity_buystoregoods',
                { activityId: 9, goodsIndex: 6, buyNum: 1 },
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              message.info(`[序号${tokenIndex}] ${token.name || token.id} 购买金竿成功`)
              
              // 添加购买金竿成功日志
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '批量黑市周',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]购买金竿成功`
              })
            } catch (error) {
              console.error(`购买金竿失败: ${error.message}`, error)
              message.warning(`[序号${tokenIndex}] ${token.name || token.id} 购买金竿失败，继续执行`)
              
              // 添加购买金竿失败日志
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '批量黑市周',
                tokenId: token.id,
                tokenName: token.name,
                status: 'warning',
                message: `【序号${tokenIndex}】[${token.name || token.id}]购买金竿失败，继续执行`
              })
            }
          }
          
          if (diamondCount > 200000) {
            try {
              await tokenStore.sendMessageWithPromise(
                token.id,
                'activity_buystoregoods',
                { activityId: 9, goodsIndex: 8, buyNum: 1 },
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              message.info(`[序号${tokenIndex}] ${token.name || token.id} 购买灵贝成功`)
              
              // 添加购买灵贝成功日志
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '批量黑市周',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]购买灵贝成功`
              })
            } catch (error) {
              console.error(`购买灵贝失败: ${error.message}`, error)
              message.warning(`[序号${tokenIndex}] ${token.name || token.id} 购买灵贝失败，继续执行`)
              
              // 添加购买灵贝失败日志
              logStore.addLog({
                page: 'fish-helper',
                cardType: '定时任务',
                operation: '批量黑市周',
                tokenId: token.id,
                tokenName: token.name,
                status: 'warning',
                message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id}、购买灵贝失败，继续执行`
              })
            }
          }
          
          // 添加批量黑市周完成日志
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '批量黑市周',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id}、批量黑市周执行完成（金砖: ${diamondCount}, 金竿: ${goldenRodCount}）`
          })
          
          message.success(`[序号${tokenIndex}] ${token.name || token.id} 批量黑市周执行完成`)
          return { success: true, tokenId: token.id }
        } catch (error) {
          const tokenIndex = getTokenIndex(token)
          console.error(`批量黑市周失败: ${error.message}`, error)
          message.error(`[序号${tokenIndex}] ${token.name || token.id} 批量黑市周执行失败: ${error.message}`)
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '批量黑市周',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id}、批量黑市周执行失败: ${error.message}`
          })
          return { success: false, tokenId: token.id, error: error.message }
        }
      },
      {
        batchSize: 5,
        delayBetweenBatches: 1000
      }
    )
    
    const successCount = results.filter(r => r.success).length
    const failureCount = results.filter(r => !r.success).length
    const failedTokens = results
      .filter(r => !r.success)
      .map(r => r.token?.name || r.token?.id || '未知')

    let summaryMsg = `批量黑市周执行完成，成功${successCount}个，失败${failureCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    message.success(summaryMsg)
    
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '批量黑市周',
      status: failureCount > 0 ? 'warning' : 'success',
      message: `【批量】${summaryMsg}`
    })
  } catch (error) {
    console.error('批量黑市周失败:', error)
    message.error(`批量黑市周失败: ${error.message}`)
    
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '批量黑市周',
      status: 'error',
      message: `【批量】批量黑市周失败: ${error.message}`
    })
  } finally {
    isBatchBlackMarketRunning.value = false
  }
}

// 批量购买招募
const handleBatchBuyRecruit = async () => {
  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })
  
  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  const tokenIndices = connectionPool.parseTokenRange(scheduledExecutionTokens.value)
  const targetTokens = connectionPool.getTargetTokens(sortedTokensList, tokenIndices)
  
  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }
  
  const getTokenIndex = (token) => {
    const index = sortedTokensList.findIndex(t => t.id === token.id)
    return index + 1
  }
  
  const rangeText = scheduledExecutionTokens.value ? `范围${scheduledExecutionTokens.value}` : "全部"
  message.info(`开始批量购买招募（${rangeText}），共${targetTokens.length}个Token，按序号顺序执行...`)
  
  isBatchBuyRecruitRunning.value = true
  
  try {
    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          const tokenIndex = getTokenIndex(token)
          message.info(`[序号${tokenIndex}] ${token.name || token.id} 开始批量购买招募...`)
          
          // 检查金砖数量是否大于300000
          const roleInfo = await tokenStore.sendGetRoleInfo(token.id, {})
          const goldBrick = roleInfo?.role?.items?.[37003]?.quantity || 0
          
          if (goldBrick <= 300000) {
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 金砖数量${goldBrick}<=300000，跳过购买`)
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量购买招募',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]金砖数量${goldBrick}<=300000，跳过购买`
            })
            return { success: false, tokenId: token.id, skipReason: `金砖数量${goldBrick}<=300000` }
          }
          
          message.info(`[序号${tokenIndex}] ${token.name || token.id} 金砖数量${goldBrick}>300000，开始购买`)
          
          const goodsIndices = [1, 2, 5]
          for (const goodsIndex of goodsIndices) {
            try {
              await tokenStore.sendMessageWithPromise(
                token.id,
                'activity_buystoregoods',
                { activityId: 9, goodsIndex, buyNum: 1 },
                5000
              )
              await new Promise(resolve => setTimeout(resolve, 500))
              message.info(`[序号${tokenIndex}] ${token.name || token.id} - 黑市购买 goodsIndex ${goodsIndex} 完成`)
            } catch (error) {
              console.error(`黑市购买 goodsIndex ${goodsIndex} 失败: ${error.message}`, error)
              message.warning(`[序号${tokenIndex}] ${token.name || token.id} - 黑市购买 goodsIndex ${goodsIndex} 失败，继续执行`)
            }
          }
          
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '批量购买招募',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]批量购买招募完成（购买 goodsIndex 1,2,4）`
          })
          
          message.success(`[序号${tokenIndex}] ${token.name || token.id} 批量购买招募执行完成`)
          return { success: true, tokenId: token.id }
        } catch (error) {
          const tokenIndex = getTokenIndex(token)
          console.error(`批量购买招募失败: ${error.message}`, error)
          message.error(`[序号${tokenIndex}] ${token.name || token.id} 批量购买招募执行失败: ${error.message}`)
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '批量购买招募',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]批量购买招募失败：${error.message}`
          })
          return { success: false, tokenId: token.id, error: error.message }
        }
      },
      {
        batchSize: 20,
        delayBetween: 300,
        onProgress: (progress) => {
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          }
        }
      }
    )
    
    const successCount = results.filter(r => r.success).length
    const failCount = results.filter(r => !r.success).length
    const failedTokens = results
      .filter(r => !r.success)
      .map(r => r.token?.name || r.token?.id || '未知')

    let summaryMsg = `批量购买招募完成，成功${successCount}个，失败${failCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    message.success(summaryMsg)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '批量购买招募',
      status: failCount > 0 ? 'warning' : 'success',
      message: `【批量】${summaryMsg}`
    })
  } catch (error) {
    console.error('批量购买招募失败:', error)
    message.error(`批量购买招募失败: ${error.message || '未知错误'}`)
  } finally {
    isBatchBuyRecruitRunning.value = false
  }
}

// 批量黑市奖励
const handleBatchBlackMarketReward = async () => {
  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })
  
  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  const tokenIndices = connectionPool.parseTokenRange(scheduledExecutionTokens.value)
  const targetTokens = connectionPool.getTargetTokens(sortedTokensList, tokenIndices)
  
  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }
  
  const getTokenIndex = (token) => {
    const index = sortedTokensList.findIndex(t => t.id === token.id)
    return index + 1
  }
  
  const rangeText = scheduledExecutionTokens.value ? `范围${scheduledExecutionTokens.value}` : "全部"
  message.info(`开始批量黑市奖励（${rangeText}），共${targetTokens.length}个Token，按序号顺序执行...`)
  
  isBatchBlackMarketRewardRunning.value = true
  
  try {
    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          const tokenIndex = getTokenIndex(token)
          message.info(`[序号${tokenIndex}] ${token.name || token.id} 开始批量黑市奖励...`)
          
          try {
            await tokenStore.sendMessageWithPromise(
              token.id,
              'activity_claimweekactreward',
              {
                selectRewardsMap: {
                  0: 1
                },
                typ: 12
              },
              5000
            )
            await new Promise(resolve => setTimeout(resolve, 500))
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 领取黑市奖励成功`)
            
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市奖励',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `【序号${tokenIndex}】[${token.name || token.id}]领取黑市奖励成功`
            })
          } catch (error) {
            console.error(`领取黑市奖励失败: ${error.message}`, error)
            message.warning(`[序号${tokenIndex}] ${token.name || token.id} 领取黑市奖励失败，继续执行`)
            
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '批量黑市奖励',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]领取黑市奖励失败，继续执行`
            })
          }
          
          // 添加批量黑市奖励完成日志
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '批量黑市奖励',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]批量黑市奖励执行完成`
          })
          
          message.success(`[序号${tokenIndex}] ${token.name || token.id} 批量黑市奖励执行完成`)
          return { success: true, tokenId: token.id }
        } catch (error) {
          const tokenIndex = getTokenIndex(token)
          console.error(`批量黑市奖励失败: ${error.message}`, error)
          message.error(`[序号${tokenIndex}] ${token.name || token.id} 批量黑市奖励执行失败: ${error.message}`)
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '批量黑市奖励',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]批量黑市奖励执行失败: ${error.message}`
          })
          return { success: false, tokenId: token.id, error: error.message }
        }
      },
      {
        batchSize: 5,
        delayBetweenBatches: 1000
      }
    )
    
    const successCount = results.filter(r => r.success).length
    const failureCount = results.filter(r => !r.success).length
    const failedTokens = results
      .filter(r => !r.success)
      .map(r => r.token?.name || r.token?.id || '未知')

    let summaryMsg = `批量黑市奖励执行完成，成功${successCount}个，失败${failureCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    message.success(summaryMsg)
    
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '批量黑市奖励',
      status: failureCount > 0 ? 'warning' : 'success',
      message: `【批量】${summaryMsg}`
    })
  } catch (error) {
    console.error('批量黑市奖励失败:', error)
    message.error(`批量黑市奖励失败: ${error.message}`)
    
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '批量黑市奖励',
      status: 'error',
      message: `【批量】批量黑市奖励失败: ${error.message}`
    })
  } finally {
    isBatchBlackMarketRewardRunning.value = false
  }
}

// 批量领取奖励
const handleBatchClaimReward = async () => {
}

// 换购宝箱
const handleExchangeBox = async () => {
  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })
  
  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  const tokenIndices = connectionPool.parseTokenRange(scheduledExecutionTokens.value)
  const targetTokens = connectionPool.getTargetTokens(sortedTokensList, tokenIndices)
  
  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }
  
  const getTokenIndex = (token) => {
    const index = sortedTokensList.findIndex(t => t.id === token.id)
    return index + 1
  }
  
  const rangeText = scheduledExecutionTokens.value ? `范围${scheduledExecutionTokens.value}` : "全部"
  message.info(`开始换购宝箱（${rangeText}），共${targetTokens.length}个Token...`)
  
  isExchangeBoxRunning.value = true
  
  try {
    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          const tokenIndex = getTokenIndex(token)
          message.info(`[序号${tokenIndex}] ${token.name || token.id} 开始换购宝箱...`)
          
          try {
            await tokenStore.sendMessageWithPromise(
              token.id,
              'collection_exchange',
              { goodsId: 7001, goodsNum: 3 },
              5000
            )
            await new Promise(resolve => setTimeout(resolve, 500))
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 换购宝箱成功`)
            
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '换购宝箱',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `【序号${tokenIndex}】[${token.name || token.id}]换购宝箱成功`
            })
          } catch (error) {
            console.error(`换购宝箱失败: ${error.message}`, error)
            message.warning(`[序号${tokenIndex}] ${token.name || token.id} 换购宝箱失败，继续执行`)
            
            logStore.addLog({
              page: 'fish-helper',
              cardType: '定时任务',
              operation: '换购宝箱',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]换购宝箱失败`
            })
          }
          
          return { success: true, tokenId: token.id }
        } catch (error) {
          const tokenIndex = getTokenIndex(token)
          logStore.addLog({
            page: 'fish-helper',
            cardType: '定时任务',
            operation: '换购宝箱',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]换购宝箱失败: ${error.message}`
          })
          return { success: false, tokenId: token.id, error: error.message }
        }
      },
      {
        batchSize: 5,
        delayBetweenBatches: 1000
      }
    )
    
    const successCount = results.filter(r => r.success).length
    const failureCount = results.filter(r => !r.success).length
    const failedTokens = results
      .filter(r => !r.success)
      .map(r => r.token?.name || r.token?.id || '未知')

    let summaryMsg = `换购宝箱执行完成，成功${successCount}个，失败${failureCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    message.success(summaryMsg)
    
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '换购宝箱',
      status: failureCount > 0 ? 'warning' : 'success',
      message: `【批量】${summaryMsg}`
    })
  } catch (error) {
    console.error('换购宝箱失败:', error)
    message.error(`换购宝箱失败: ${error.message}`)
    
    logStore.addLog({
      page: 'fish-helper',
      cardType: '定时任务',
      operation: '换购宝箱',
      status: 'error',
      message: `【批量】换购宝箱失败: ${error.message}`
    })
  } finally {
    isExchangeBoxRunning.value = false
  }
}

</script>

<style scoped>
.scheduled-tasks {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 12px;
}
</style>
