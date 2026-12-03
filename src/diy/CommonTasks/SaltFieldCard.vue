<template>
  <MyCard class="helper" status-class="active">
    <template #icon>
      <n-icon size="24">
        <Shield />
      </n-icon>
    </template>
    <template #title>
      <h3>盐场</h3>
    </template>
    <template #badge>
      <span>{{ isRunning ? '执行中' : '就绪' }}</span>
    </template>
    <template #default>
      <div class="salt-field-content">
        <!-- 盐场操作按钮 -->
        <div class="salt-field-actions-section" style="margin-bottom: 1rem;">
          <CustomizedCard mode="container">
            <CustomizedCard 
              mode="execution-range"
              name="团长"
              v-model:inputValue="legionLeader"
              placeholder="留空执行全部，或输入 1-20 或 1,2,3"
            />
            <CustomizedCard 
              mode="button"
              name="盐场报名"
              :help="'1. 按团长范围遍历Token并连接\n2. 逐个发送 legion_signup\n3. 连接失败或WebSocket未连接则跳过该Token\n4. 单个失败记录后继续下一个'"
              :disabled="isRunning || !tokenStore.hasTokens"
              @button-click="handleSaltFieldSignup"
            />
            <CustomizedCard 
              mode="execution-range"
              name="执行范围"
              v-model:inputValue="executionRange"
              placeholder="留空执行全部，或输入 1-20 或 1,2,3"
            />
            <CustomizedCard 
              mode="button"
              name="盐场布阵"
              :help="'1. fight_startlevel 取当前阵容、玩具与宠物\n2. legion_getbattlefield 取 battlefieldId 和 sid\n3. 盐场WS依次 war_enterbattlefield→war_setbattleteam→war_teamsetbattleteam\n4. 单Token失败记录后继续下一个'"
              :disabled="isRunning || !tokenStore.hasTokens"
              @button-click="handleSaltFieldFormation"
            />
            <CustomizedCard 
              mode="button"
              name="批量切换阵1"
              :help="'1. 按执行范围遍历Token\n2. 发送 presetteam_saveteam，teamId=1\n3. 连接失败或报错记录后继续下一个Token'"
              :disabled="isRunning || !tokenStore.hasTokens"
              @button-click="batchSwitchTeam1"
            />
            <CustomizedCard 
              mode="button"
              name="批量切换阵2"
              :help="'1. 按执行范围遍历Token\n2. 发送 presetteam_saveteam，teamId=2\n3. 连接失败或报错记录后继续下一个Token'"
              :disabled="isRunning || !tokenStore.hasTokens"
              @button-click="batchSwitchTeam2"
            />
            <CustomizedCard 
              mode="button"
              name="切换红多洗练"
              :help="'1. role_getroleinfo 读取全部武将装备\n2. 仅处理 quenchTimes 与 quenchTimes2 均大于10000的装备\n3. 比较两套红洗练数量取红多一套，已选中则跳过\n4. equipment_changequench 切换，单件失败继续下一件'"
              :disabled="isRunning || !tokenStore.hasTokens"
              @button-click="handleSwitchToMoreRed"
            />
            <CustomizedCard 
              mode="button"
              name="切换红少洗练"
              :help="'1. role_getroleinfo 读取武将装备\n2. 仅处理两套洗练次数均大于10000的装备\n3. 取红洗练较少的一套，已选中跳过\n4. equipment_changequench 切换，单件失败继续'"
              :disabled="isRunning || !tokenStore.hasTokens"
              @button-click="handleSwitchToLessRed"
            />
            <CustomizedCard 
              mode="button"
              name="导出阵容"
              :help="'1. fight_startlevel 取当前阵容与玩具\n2. role_getroleinfo 取鱼灵、鱼珠及灵贝鱼珠数量\n3. legion_getinfo 取成员红数\n4. 逐Token汇总生成CSV下载，单个失败继续'"
              :disabled="isRunning || !tokenStore.hasTokens"
              @button-click="exportTeamFormation"
            />
          </CustomizedCard>
        </div>
      </div>
      
      <!-- 操作日志 -->
      <OperationLogCard 
        page="fish-helper" 
        card-type="盐场"
        :filter-operations="['盐场报名', '盐场布阵', '批量切换阵1', '批量切换阵2', '切换红多洗练', '切换红少洗练', '导出阵容']"
      />
    </template>
  </MyCard>
</template>

<script setup>
import { ref, watch, onMounted } from 'vue'
import { useTokenStore } from '@/stores/tokenStore'
import { useOperationLogStore } from '@/stores/operationLogStore'
import { useMessage } from 'naive-ui'
import MyCard from '@/components/Common/MyCard.vue'
import CustomizedCard from '@/diy/CustomizedCard.vue'
import OperationLogCard from '@/diy/OneClickGoldFish/OperationLogCard.vue'
import { Shield } from '@vicons/ionicons5'
import ConnectionPoolManager from '@/utils/connectionPoolManager'
import { HERO_DICT, FishMap, PearlMap, weapon } from '@/utils/HeroList.js'
import { XyzwLegionWarWebSocketClient } from '@/utils/xyzwLegionWarWebSocket.js'

const tokenStore = useTokenStore()
const logStore = useOperationLogStore()
const message = useMessage()

// 本地存储键名
const STORAGE_KEYS = {
  legionLeader: 'saltfield_legion_leader',
  executionRange: 'saltfield_execution_range'
}

// 初始化连接池管理器
const connectionPool = new ConnectionPoolManager(tokenStore, {
  maxConnections: 20,
  connectionTimeout: 3000,
  maxRetries: 2
})

// 操作状态
const isRunning = ref(false)
const legionLeader = ref('')
const executionRange = ref(localStorage.getItem(STORAGE_KEYS.executionRange) || '')

// 组件挂载时从本地存储读取
onMounted(() => {
  try {
    const savedLegionLeader = localStorage.getItem(STORAGE_KEYS.legionLeader)
    if (savedLegionLeader) {
      legionLeader.value = savedLegionLeader
    }
    
    const savedExecutionRange = localStorage.getItem(STORAGE_KEYS.executionRange)
    if (savedExecutionRange) {
      executionRange.value = savedExecutionRange
    }
  } catch (error) {
    console.error('读取本地存储失败:', error)
  }
})

// 监听变化并保存到本地存储
watch(legionLeader, (newValue) => {
  try {
    localStorage.setItem(STORAGE_KEYS.legionLeader, newValue)
  } catch (error) {
    console.error('保存团长到本地存储失败:', error)
  }
})

watch(executionRange, (newValue) => {
  try {
    localStorage.setItem(STORAGE_KEYS.executionRange, newValue)
  } catch (error) {
    console.error('保存执行范围到本地存储失败:', error)
  }
})

// 辅助函数：获取token的序号（基于名称排序后的顺序）
const getTokenIndex = (token) => {
  const gameTokens = [...tokenStore.gameTokens]
  const sortedTokens = gameTokens.sort((a, b) => {
    const nameA = (a.name || a.id || '').toLowerCase()
    const nameB = (b.name || b.id || '').toLowerCase()
    return nameA.localeCompare(nameB)
  })
  const index = sortedTokens.findIndex(t => t.id === token.id)
  return index + 1
}

// 辅助函数：等待执行间隔
const waitCommandDelay = () => new Promise(resolve => setTimeout(resolve, 800))

// 辅助函数：解析执行范围（如果为空则执行全部）
const parseTokenRange = (rangeStr) => {
  if (!rangeStr || !rangeStr.trim()) {
    return null
  }
  
  const tokens = []
  const parts = rangeStr.split(',')
  
  for (const part of parts) {
    const trimmed = part.trim()
    if (trimmed.includes('-')) {
      const [start, end] = trimmed.split('-').map(Number)
      if (!isNaN(start) && !isNaN(end) && start <= end) {
        for (let i = start; i <= end; i++) {
          tokens.push(i)
        }
      }
    } else {
      const num = Number(trimmed)
      if (!isNaN(num)) {
        tokens.push(num)
      }
    }
  }
  
  return tokens.length > 0 ? tokens : null
}

// 辅助函数：获取目标Token列表（根据执行范围或全部）
const getTargetTokens = (tokenIndices) => {
  const gameTokens = [...tokenStore.gameTokens]
  const sortedTokens = gameTokens.sort((a, b) => {
    const nameA = (a.name || a.id || '').toLowerCase()
    const nameB = (b.name || b.id || '').toLowerCase()
    return nameA.localeCompare(nameB)
  })
  
  if (tokenIndices === null || tokenIndices.length === 0) {
    return sortedTokens
  }
  
  return tokenIndices
    .map(index => {
      const arrayIndex = index - 1
      return sortedTokens[arrayIndex]
    })
    .filter(token => token !== undefined)
}

const props = defineProps({
  selectedTokenId: {
    type: String,
    default: null
  }
})

// 盐场报名
const handleSaltFieldSignup = async () => {
  if (!tokenStore.hasTokens) {
    message.warning('没有可用的Token')
    return
  }

  isRunning.value = true
  
  try {
    const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
      const nameA = (a.name || '未命名').toLowerCase()
      const nameB = (b.name || '未命名').toLowerCase()
      return nameA.localeCompare(nameB)
    })
    
    if (sortedTokensList.length === 0) {
      message.warning('没有可用的Token')
      return
    }
    
    // 解析团长的执行范围
    const leaderTokenIndices = parseTokenRange(legionLeader.value)
    const leaderTokens = getTargetTokens(leaderTokenIndices)
    
    if (leaderTokens.length === 0) {
      message.warning('团长执行范围内没有有效的Token')
      return
    }
    
    const rangeText = legionLeader.value ? `范围${legionLeader.value}` : '全部'
    message.info(`开始盐场报名，团长：${rangeText}，共${leaderTokens.length}个Token...`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '盐场报名',
      status: 'info',
      message: `开始盐场报名，团长：${rangeText}，共${leaderTokens.length}个Token`
    })
    
    let successCount = 0
    let failCount = 0
    const successTokenIndices = []
    const failedTokens = []
    
    // 使用连接池逐个执行
    for (let i = 0; i < leaderTokens.length; i++) {
      const token = leaderTokens[i]
      if (!token || !token.id) continue
      
      try {
        const connectionAcquired = await connectionPool.acquire(token.id)
        
        if (!connectionAcquired) {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} 连接失败`)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '盐场报名',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 连接失败`
          })
          continue
        }
        
        await waitCommandDelay()
        
        if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} WebSocket未连接`)
          await connectionPool.release(token.id, false)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '盐场报名',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} WebSocket未连接`
          })
          continue
        }
        
        const tokenIndex = getTokenIndex(token)
        message.info(`正在处理 ${tokenIndex}、${token.name} 盐场报名...`)
        
        await tokenStore.sendLegionSignup(token.id, {})
        await waitCommandDelay()
        
        message.success(`${tokenIndex}、${token.name} 盐场报名成功`)
        successCount++
        successTokenIndices.push(tokenIndex)
        
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '盐场报名',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 盐场报名成功`
        })
        
        await connectionPool.release(token.id, false)
      } catch (error) {
        console.error(`${token.name} 盐场报名失败:`, error)
        const tokenIndex = getTokenIndex(token)
        message.error(`${tokenIndex}、${token.name} 盐场报名失败：${error.message}`)
        failCount++
        failedTokens.push(token.name || token.id || '未知')
        
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '盐场报名',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 盐场报名失败：${error.message}`
        })
        
        try {
          await connectionPool.release(token.id, false)
        } catch (releaseError) {
          console.error('释放连接失败:', releaseError)
        }
      }
      
      if (i < leaderTokens.length - 1) {
        await waitCommandDelay()
      }
    }
    
    let summaryMsg = `盐场报名完成，成功${successCount}个，失败${failCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    const successIndicesText = successTokenIndices.length > 0 ? `，成功Token序号: ${successTokenIndices.join(',')}` : ''
    message.success(summaryMsg)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '盐场报名',
      status: 'success',
      message: `盐场报名完成（团长：${rangeText}），${summaryMsg}${successIndicesText}`
    })
  } catch (error) {
    console.error('盐场报名失败:', error)
    message.error(`盐场报名失败：${error.message || '未知错误'}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '盐场报名',
      status: 'error',
      message: `盐场报名失败：${error.message}`
    })
  } finally {
    isRunning.value = false
  }
}

// 盐场布阵
const handleSaltFieldFormation = async () => {
  if (!tokenStore.hasTokens) {
    message.warning('没有可用的Token')
    return
  }

  isRunning.value = true
  
  try {
    const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
      const nameA = (a.name || '未命名').toLowerCase()
      const nameB = (b.name || '未命名').toLowerCase()
      return nameA.localeCompare(nameB)
    })
    
    if (sortedTokensList.length === 0) {
      message.warning('没有可用的Token')
      return
    }
    
    const tokenIndices = parseTokenRange(executionRange.value)
    const targetTokens = getTargetTokens(tokenIndices)
    
    if (targetTokens.length === 0) {
      message.warning('执行范围内没有有效的Token')
      return
    }
    
    const rangeText = executionRange.value ? `范围${executionRange.value}` : '全部'
    message.info(`开始盐场布阵（${rangeText}），共${targetTokens.length}个Token...`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '盐场布阵',
      status: 'info',
      message: `开始盐场布阵，${rangeText}，共${targetTokens.length}个Token`
    })
    
    let successCount = 0
    let failCount = 0
    const failedTokens = []
    
    // 使用连接池逐个执行
    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      if (!token || !token.id) continue
      
      try {
        const connectionAcquired = await connectionPool.acquire(token.id)
        
        if (!connectionAcquired) {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} 连接失败`)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '盐场布阵',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 连接失败`
          })
          continue
        }
        
        await waitCommandDelay()
        
        if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} WebSocket未连接`)
          await connectionPool.release(token.id, false)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '盐场布阵',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} WebSocket未连接`
          })
          continue
        }
        
        const tokenIndex = getTokenIndex(token)
        message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在盐场布阵...`)
        
        // 步骤0: 使用fight_startlevel获取 battleTeam、lordWeaponId、petUId
        const fightResult = await tokenStore.sendMessageWithPromise(token.id, 'fight_startlevel', {})
        let battleTeam = {}
        let lordWeaponId = 0
        let petUId = ''
        
        // 从响应中提取数据
        let leftTeam = null
        if (fightResult && fightResult.battleData && fightResult.battleData.leftTeam) {
          leftTeam = fightResult.battleData.leftTeam
        } else if (fightResult && fightResult.leftTeam) {
          leftTeam = fightResult.leftTeam
        }
        
        if (leftTeam) {
          // 提取 lordWeaponId（使用 weaponId）
          lordWeaponId = leftTeam.weaponId || 0
          
          // 提取 petUId
          petUId = leftTeam.petUId || ''
          
          // 提取 battleTeam：从 team 中提取 slot 位置 (index) 和 hero id
          // team 可能是对象 {0: {id, index}, 1: {id, index}, ...} 或数组
          if (leftTeam.team) {
            const teamEntries = Array.isArray(leftTeam.team)
              ? leftTeam.team
              : Object.values(leftTeam.team)
            teamEntries.forEach(hero => {
              if (hero && hero.index !== undefined && hero.id !== undefined) {
                battleTeam[hero.index] = hero.id
              }
            })
          }
        }
        
        await waitCommandDelay()
        
        // 步骤1: 获取盐场信息，获取 battlefieldId
        const battlefieldInfo = await tokenStore.sendLegionGetBattlefield(token.id, {})
        const battlefieldId = battlefieldInfo?.info?.battlefieldId
        
        if (!battlefieldId) {
          throw new Error('未获取到盐场ID')
        }
        
        // 步骤2-4: 使用盐场专用WebSocket执行
        const sid = battlefieldInfo?.info?.sid
        if (!sid) {
          throw new Error('未获取到盐场sid')
        }
        
        const baseWsUrl = 'wss://xxz-xyzw-new.hortorgames.com/agent' + `?p=${encodeURIComponent(token.token)}&e=x&sid2=${sid}&lang=chinese`
        
        const legionWarWs = new XyzwLegionWarWebSocketClient({
          url: baseWsUrl,
          utils: null,
          hint: battlefieldId,
          heartbeatMs: 5000
        })
        
        // 等待连接建立
        await new Promise((resolve, reject) => {
          const timeout = setTimeout(() => {
            reject(new Error('盐场WebSocket连接超时'))
          }, 10000)
          
          legionWarWs.onConnect = () => {
            clearTimeout(timeout)
            resolve()
          }
          legionWarWs.onError = (error) => {
            clearTimeout(timeout)
            reject(error)
          }
          legionWarWs.init()
        })
        
        try {
          // 步骤2: 进入盐场
          await legionWarWs.send("war_enterbattlefield", { battlefieldId, useGzip: true })
          await waitCommandDelay()
          
          // 步骤3: 设置布阵
          await legionWarWs.send("war_setbattleteam", { battlefieldId, battleTeam, lordWeaponId, petUId })
          await waitCommandDelay()
          
          // 步骤4: 队伍入场
          await legionWarWs.send("war_teamsetbattleteam", { battlefieldId, battleTeam, lordWeaponId, petUId })
          await waitCommandDelay()
        } finally {
          // 关闭盐场WebSocket
          if (legionWarWs.socket && legionWarWs.socket.readyState === WebSocket.OPEN) {
            legionWarWs.socket.close()
          }
        }
        
        await connectionPool.release(token.id, false)
        
        message.success(`${tokenIndex}、${token.name || token.id} 盐场布阵成功`)
        successCount++
        
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '盐场布阵',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 盐场布阵成功`
        })
      } catch (error) {
        console.error(`${token.name} 盐场布阵失败:`, error)
        const tokenIndex = getTokenIndex(token)
        message.error(`${tokenIndex}、${token.name || token.id} 盐场布阵失败：${error.message}`)
        failCount++
        failedTokens.push(token.name || token.id || '未知')

        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '盐场布阵',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 盐场布阵失败：${error.message}`
        })
        try {
          await connectionPool.release(token.id, false)
        } catch (releaseError) {
          console.error('释放连接失败:', releaseError)
        }
      }

      if (i < targetTokens.length - 1) {
        await waitCommandDelay()
      }
    }

    let summaryMsg = `盐场布阵完成，成功${successCount}个，失败${failCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    message.success(summaryMsg)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '盐场布阵',
      status: 'success',
      message: `盐场布阵完成（${rangeText}），${summaryMsg}`
    })
  } catch (error) {
    console.error('盐场布阵失败:', error)
    message.error(`盐场布阵失败：${error.message || '未知错误'}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '盐场布阵',
      status: 'error',
      message: `盐场布阵失败：${error.message}`
    })
  } finally {
    isRunning.value = false
  }
}
// 批量切换阵1
const batchSwitchTeam1 = async () => {
  if (!tokenStore.hasTokens) {
    message.warning('没有可用的Token')
    return
  }

  isRunning.value = true
  
  try {
    const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
      const nameA = (a.name || '未命名').toLowerCase()
      const nameB = (b.name || '未命名').toLowerCase()
      return nameA.localeCompare(nameB)
    })
    
    if (sortedTokensList.length === 0) {
      message.warning('没有可用的Token')
      return
    }
    
    const tokenIndices = parseTokenRange(executionRange.value)
    const targetTokens = getTargetTokens(tokenIndices)
    
    if (targetTokens.length === 0) {
      message.warning('执行范围内没有有效的Token')
      return
    }
    
    const rangeText = executionRange.value ? `范围${executionRange.value}` : '全部'
    message.info(`开始批量切换阵1（${rangeText}），共${targetTokens.length}个Token...`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '批量切换阵1',
      status: 'info',
      message: `开始批量切换阵1，${rangeText}，共${targetTokens.length}个Token`
    })
    
    let successCount = 0
    let failCount = 0
    const failedTokens = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      if (!token || !token.id) continue

      try {
        const connectionAcquired = await connectionPool.acquire(token.id)

        if (!connectionAcquired) {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} 连接失败`)
          failCount++
          failedTokens.push(token.name || token.id || '未知')
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '批量切换阵1',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 连接失败`
          })
          continue
        }

        await waitCommandDelay()

        if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} WebSocket未连接`)
          await connectionPool.release(token.id, false)
          failCount++
          failedTokens.push(token.name || token.id || '未知')
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '批量切换阵1',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} WebSocket未连接`
          })
          continue
        }

        const tokenIndex = getTokenIndex(token)
        message.info(`正在切换 ${tokenIndex}、${token.name} 到阵1...`)

        await tokenStore.sendMessageWithPromise(token.id, 'presetteam_saveteam', {
          teamId: 1
        })

        message.success(`${tokenIndex}、${token.name} 已切换到阵1`)
        successCount++
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '批量切换阵1',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 已切换到阵1`
        })

        await connectionPool.release(token.id, false)

      } catch (error) {
        console.error(`${token.name} 切换阵1失败:`, error)
        const tokenIndex = getTokenIndex(token)
        message.error(`${tokenIndex}、${token.name} 切换阵1失败：${error.message}`)
        failCount++
        failedTokens.push(token.name || token.id || '未知')
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '批量切换阵1',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 切换阵1失败：${error.message}`
        })
        try {
          await connectionPool.release(token.id, false)
        } catch (releaseError) {
          console.error('释放连接失败:', releaseError)
        }
      }
      
      if (i < targetTokens.length - 1) {
        await waitCommandDelay()
      }
    }
    
    let summaryMsg = `批量切换阵1完成，成功${successCount}个，失败${failCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    message.success(summaryMsg)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '批量切换阵1',
      status: 'success',
      message: `【批量】${summaryMsg}（${rangeText}）`
    })
  } catch (error) {
    console.error('批量切换阵1失败:', error)
    message.error(`批量切换阵1失败：${error.message || '未知错误'}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '批量切换阵1',
      status: 'error',
      message: `【批量】批量切换阵1失败：${error.message}`
    })
  } finally {
    isRunning.value = false
  }
}

// 批量切换阵2
const batchSwitchTeam2 = async () => {
  if (!tokenStore.hasTokens) {
    message.warning('没有可用的Token')
    return
  }

  isRunning.value = true
  
  try {
    const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
      const nameA = (a.name || '未命名').toLowerCase()
      const nameB = (b.name || '未命名').toLowerCase()
      return nameA.localeCompare(nameB)
    })
    
    if (sortedTokensList.length === 0) {
      message.warning('没有可用的Token')
      return
    }
    
    const tokenIndices = parseTokenRange(executionRange.value)
    const targetTokens = getTargetTokens(tokenIndices)
    
    if (targetTokens.length === 0) {
      message.warning('执行范围内没有有效的Token')
      return
    }
    
    const rangeText = executionRange.value ? `范围${executionRange.value}` : '全部'
    message.info(`开始批量切换阵2（${rangeText}），共${targetTokens.length}个Token...`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '批量切换阵2',
      status: 'info',
      message: `开始批量切换阵2，${rangeText}，共${targetTokens.length}个Token`
    })
    
    let successCount = 0
    let failCount = 0
    const failedTokens = []
    
    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      if (!token || !token.id) continue
      
      try {
        const connectionAcquired = await connectionPool.acquire(token.id)
        
        if (!connectionAcquired) {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} 连接失败`)
          failCount++
          failedTokens.push(token.name || token.id || '未知')
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '批量切换阵2',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 连接失败`
          })
          continue
        }
        
        await waitCommandDelay()
        
        if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} WebSocket未连接`)
          await connectionPool.release(token.id, false)
          failCount++
          failedTokens.push(token.name || token.id || '未知')
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '批量切换阵2',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} WebSocket未连接`
          })
          continue
        }
        
        const tokenIndex = getTokenIndex(token)
        message.info(`正在切换 ${tokenIndex}、${token.name} 到阵2...`)
        
        await tokenStore.sendMessageWithPromise(token.id, 'presetteam_saveteam', { 
          teamId: 2 
        })
        
        message.success(`${tokenIndex}、${token.name} 已切换到阵2`)
        successCount++
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '批量切换阵2',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 已切换到阵2`
        })
        
        await connectionPool.release(token.id, false)
        
      } catch (error) {
        console.error(`${token.name} 切换阵2失败:`, error)
        const tokenIndex = getTokenIndex(token)
        message.error(`${tokenIndex}、${token.name} 切换阵2失败：${error.message}`)
        failCount++
        failedTokens.push(token.name || token.id || '未知')
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '批量切换阵2',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 切换阵2失败：${error.message}`
        })
        try {
          await connectionPool.release(token.id, false)
        } catch (releaseError) {
          console.error('释放连接失败:', releaseError)
        }
      }
      
      if (i < targetTokens.length - 1) {
        await waitCommandDelay()
      }
    }
    
    let summaryMsg = `批量切换阵2完成，成功${successCount}个，失败${failCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    message.success(summaryMsg)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '批量切换阵2',
      status: 'success',
      message: `【批量】${summaryMsg}（${rangeText}）`
    })
  } catch (error) {
    console.error('批量切换阵2失败:', error)
    message.error(`批量切换阵2失败：${error.message || '未知错误'}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '批量切换阵2',
      status: 'error',
      message: `【批量】批量切换阵2失败：${error.message}`
    })
  } finally {
    isRunning.value = false
  }
}

// 导出阵容
const exportTeamFormation = async () => {
  if (!tokenStore.hasTokens) {
    message.warning('没有可用的Token')
    return
  }

  isRunning.value = true
  
  try {
    const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
      const nameA = (a.name || '未命名').toLowerCase()
      const nameB = (b.name || '未命名').toLowerCase()
      return nameA.localeCompare(nameB)
    })
    
    if (sortedTokensList.length === 0) {
      message.warning('没有可用的Token')
      return
    }
    
    const tokenIndices = parseTokenRange(executionRange.value)
    const targetTokens = getTargetTokens(tokenIndices)
    
    if (targetTokens.length === 0) {
      message.warning('执行范围内没有有效的Token')
      return
    }
    
    const rangeText = executionRange.value ? `范围${executionRange.value}` : '全部'
    message.info(`开始导出阵容（${rangeText}），共${targetTokens.length}个Token...`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '导出阵容',
      status: 'info',
      message: `开始导出阵容，${rangeText}，共${targetTokens.length}个Token`
    })
    
    // CSV数据收集
    // 格式：账号, 英雄1(英雄 鱼灵 鱼珠), 英雄2(英雄 鱼灵 鱼珠), 英雄3(英雄 鱼灵 鱼珠), 英雄4(英雄 鱼灵 鱼珠), 英雄5(英雄 鱼灵 鱼珠), 玩具, 灵贝, 鱼珠, 鱼珠技能, 红数
    const csvRows = []
    csvRows.push('账号,英雄1,英雄2,英雄3,英雄4,英雄5,玩具,灵贝,鱼珠,鱼珠技能,红数')
    
    let successCount = 0
    let failCount = 0
    
    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      if (!token || !token.id) continue
      
      try {
        const connectionAcquired = await connectionPool.acquire(token.id)
        
        if (!connectionAcquired) {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} 连接失败`)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '导出阵容',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 连接失败`
          })
          continue
        }
        
        await waitCommandDelay()
        
        if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} WebSocket未连接`)
          await connectionPool.release(token.id, false)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '导出阵容',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} WebSocket未连接`
          })
          continue
        }
        
        const tokenIndex = getTokenIndex(token)
        message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在获取阵容信息...`)
        
        // 步骤1: 使用fight_startlevel获取当前阵容
        const fightResult = await tokenStore.sendMessageWithPromise(token.id, 'fight_startlevel', {}, 10000)
        
        if (!fightResult || !fightResult.battleData || !fightResult.battleData.leftTeam || !fightResult.battleData.leftTeam.team) {
          throw new Error('获取阵容信息失败')
        }
        
        const battleTeam = fightResult.battleData.leftTeam.team
        // team是对象 {0: {id: 120, ...}, 1: {id: 113, ...}, ...}，需要提取英雄ID
        const teamHeroes = Object.values(battleTeam)
        const heroes = teamHeroes.map(h => h.id)
        
        // 获取玩具信息（weaponId）
        const weaponId = fightResult.battleData.leftTeam.weaponId
        const weaponName = weaponId ? (weapon[weaponId] || `玩具${weaponId}`) : ''
        
        if (heroes.length === 0) {
          throw new Error('阵容中没有英雄')
        }
        
        await waitCommandDelay()
        
        // 步骤2: 使用role_getroleinfo获取鱼灵和鱼珠技能
        const roleInfo = await tokenStore.sendMessageWithPromise(token.id, 'role_getroleinfo', {}, 10000)
        
        if (!roleInfo || !roleInfo.role || !roleInfo.role.heroes) {
          throw new Error('获取角色信息失败')
        }
        
        const roleHeroes = roleInfo.role.heroes
        
        // 获取灵贝(1033)和鱼珠(1034)数量
        const items = roleInfo.role.items || {}
        const pearlCount = items['1033']?.quantity || 0
        const fishPearlCount = items['1034']?.quantity || 0
        
        await waitCommandDelay()
        
        // 步骤3: 使用legion_getInfo获取俱乐部成员信息，从中获取红数
        let redQuenchCnt = 0
        try {
          const legionInfo = await tokenStore.sendLegionGetInfo(token.id, {})
          const membersObj = legionInfo?.info?.members || {}
          const members = Object.values(membersObj)
          
          // 通过角色名称查找当前token对应的成员
          const roleName = roleInfo.role.name || ''
          const currentMember = members.find(m => m.name === roleName)
          
          if (currentMember) {
            redQuenchCnt = currentMember.custom?.red_quench_cnt || 0
          }
        } catch (error) {
          console.warn(`${token.name} 获取俱乐部成员信息失败，红数默认为0:`, error)
        }
        
        // 获取鱼珠信息（pearlMap 和 pearlSkillStorage）
        const pearlMap = roleInfo.role.pearlMap || {}
        const pearlSkillStorage = roleInfo.role.pearlSkillStorage || {}
        
        // 统计鱼珠技能数量（pearlMap + pearlSkillStorage）
        const skillCountMap = {}
        
        // 从 pearlMap 统计（每个鱼珠的 skillId）
        for (const pearl of Object.values(pearlMap)) {
          if (pearl.skillId && pearl.skillId !== 0) {
            skillCountMap[pearl.skillId] = (skillCountMap[pearl.skillId] || 0) + 1
          }
        }
        
        // 从 pearlSkillStorage 统计（仓库中的鱼珠技能）
        for (const [skillId, count] of Object.entries(pearlSkillStorage)) {
          if (count > 0) {
            skillCountMap[skillId] = (skillCountMap[skillId] || 0) + count
          }
        }
        
        // 构建鱼珠技能列表（只显示数量大于0的）
        const pearlSkills = []
        for (const [skillId, count] of Object.entries(skillCountMap)) {
          if (count > 0) {
            const skillName = PearlMap[skillId]?.name || `技能${skillId}`
            pearlSkills.push(`${skillName}(${count})`)
          }
        }
        const pearlSkillsStr = pearlSkills.length > 0 ? pearlSkills.join(' ') : '无'
        
        // 构建阵容数据（5个英雄位，每个英雄：英雄 鱼灵 鱼珠 用空格隔开）
        const heroColumns = ['', '', '', '', '']
        
        for (let i = 0; i < Math.min(heroes.length, 5); i++) {
          const heroId = heroes[i]
          const heroInfo = roleHeroes[heroId]
          if (!heroInfo) continue
          
          const heroName = HERO_DICT[heroId]?.name || `英雄${heroId}`
          
          // 获取鱼灵
          let fishName = ''
          if (heroInfo.artifactId) {
            const fishId = parseInt((heroInfo.artifactId + '').substring(0, 4))
            fishName = FishMap[fishId]?.name || ''
          }
          
          // 获取鱼珠技能
          let pearlName = ''
          if (heroInfo.appendSkill && Array.isArray(heroInfo.appendSkill)) {
            for (const skill of heroInfo.appendSkill) {
              if (skill.skillId && PearlMap[skill.skillId]) {
                pearlName = PearlMap[skill.skillId].name
                break
              }
            }
          }
          
          // 用空格隔开：英雄 鱼灵 鱼珠
          const parts = [heroName, fishName, pearlName].filter(p => p)
          heroColumns[i] = parts.join(' ')
        }
        
        // 添加到CSV行：账号,英雄1,英雄2,英雄3,英雄4,英雄5,玩具,灵贝,鱼珠,鱼珠技能,红数
        const csvRow = [
          token.name || token.id,
          ...heroColumns,
          weaponName,
          pearlCount,
          fishPearlCount,
          pearlSkillsStr,
          redQuenchCnt
        ].join(',')
        csvRows.push(csvRow)
        
        await connectionPool.release(token.id, false)
        
        message.success(`[序号${tokenIndex}] ${token.name || token.id} 阵容导出成功`)
        successCount++
        
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '导出阵容',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 阵容导出成功`
        })
      } catch (error) {
        console.error(`${token.name} 导出阵容失败:`, error)
        const tokenIndex = getTokenIndex(token)
        message.error(`${tokenIndex}、${token.name} 导出阵容失败：${error.message}`)
        failCount++
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '导出阵容',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 导出阵容失败：${error.message}`
        })
        try {
          await connectionPool.release(token.id, false)
        } catch (releaseError) {
          console.error('释放连接失败:', releaseError)
        }
      }
      
      if (i < targetTokens.length - 1) {
        await waitCommandDelay()
      }
    }
    
    // 生成CSV文件并下载
    if (csvRows.length > 1) {
      const csvContent = csvRows.join('\n')
      const blob = new Blob(['\ufeff' + csvContent], { type: 'text/csv;charset=utf-8;' })
      const url = URL.createObjectURL(blob)
      const link = document.createElement('a')
      link.href = url
      link.download = `盐场阵容_${new Date().toLocaleDateString()}.csv`
      link.click()
      URL.revokeObjectURL(url)
      
      let summaryMsg = `阵容导出完成，成功${successCount}个，失败${failCount}个，已下载CSV文件`
      message.success(summaryMsg)
      logStore.addLog({
        page: 'fish-helper',
        cardType: '盐场',
        operation: '导出阵容',
        status: 'success',
        message: summaryMsg
      })
    } else {
      message.warning('没有可导出的阵容数据')
    }
  } catch (error) {
    console.error('导出阵容失败:', error)
    message.error(`导出阵容失败：${error.message || '未知错误'}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '导出阵容',
      status: 'error',
      message: `导出阵容失败：${error.message}`
    })
  } finally {
    isRunning.value = false
  }
}

// 切换红多洗练
const handleSwitchToMoreRed = async () => {
  if (!tokenStore.hasTokens) {
    message.warning('没有可用的Token')
    return
  }

  isRunning.value = true
  
  try {
    const tokenIndices = parseTokenRange(executionRange.value)
    const targetTokens = getTargetTokens(tokenIndices)
    
    if (targetTokens.length === 0) {
      message.warning('执行范围内没有有效的Token')
      return
    }
    
    const rangeText = executionRange.value ? `范围${executionRange.value}` : '全部'
    message.info(`开始切换红多洗练（${rangeText}），共${targetTokens.length}个Token...`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '切换红多洗练',
      status: 'info',
      message: `开始切换红多洗练，${rangeText}，共${targetTokens.length}个Token`
    })
    
    let successCount = 0
    let failCount = 0
    
    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      if (!token || !token.id) continue
      
      try {
        const connectionAcquired = await connectionPool.acquire(token.id)
        
        if (!connectionAcquired) {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} 连接失败`)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '切换红多洗练',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 连接失败`
          })
          continue
        }
        
        await waitCommandDelay()
        
        if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} WebSocket未连接`)
          await connectionPool.release(token.id, false)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '切换红多洗练',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} WebSocket未连接`
          })
          continue
        }
        
        const tokenIndex = getTokenIndex(token)
        message.info(`正在处理 ${tokenIndex}、${token.name} 切换红多洗练...`)
        
        // 获取角色信息
        const roleInfo = await tokenStore.sendGetRoleInfo(token.id, {})
        const heroes = roleInfo?.role?.heroes || {}
        
        let switchCount = 0
        
        // 遍历所有武将
        for (const heroIdStr in heroes) {
          const hero = heroes[heroIdStr]
          const heroId = parseInt(heroIdStr)
          const equipment = hero.equipment || {}
          
          // 遍历装备部位 1-4
          for (let part = 1; part <= 4; part++) {
            const equip = equipment[part]
            if (!equip) continue
            
            // 检查 quenchTimes 和 quenchTimes2 是否都大于 10000
            if (equip.quenchTimes <= 10000 || equip.quenchTimes2 <= 10000) {
              continue
            }
            
            const quenches = equip.quenches || {}
            const quenches2 = equip.quenches2 || {}
            const curQuenchId = equip.curQuenchId || 0
            
            // 统计红洗练数量（colorId: 6）
            let redCountQuenches = 0
            let redCountQuenches2 = 0
            
            for (const slotStr in quenches) {
              if (quenches[slotStr].colorId === 6) {
                redCountQuenches++
              }
            }
            
            for (const slotStr in quenches2) {
              if (quenches2[slotStr].colorId === 6) {
                redCountQuenches2++
              }
            }
            
            // 确定哪个是红多，哪个是红少
            let moreRedQuenches = null
            let moreRedQuenchId = -1
            
            if (redCountQuenches > redCountQuenches2) {
              moreRedQuenches = quenches
              moreRedQuenchId = 0
            } else if (redCountQuenches2 > redCountQuenches) {
              moreRedQuenches = quenches2
              moreRedQuenchId = 1
            } else {
              // 红洗练数量相同，跳过
              continue
            }
            
            // 如果当前已经是红多，跳过该部位
            if (curQuenchId === moreRedQuenchId) {
              continue
            }
            
            // 切换到红多
            try {
              await tokenStore.sendEquipmentChangeQuench(token.id, {
                heroId: heroId,
                part: part,
                quenchId: moreRedQuenchId,
                quenches: moreRedQuenches,
                seed: equip.seed || 0,
                skipOrange: false
              })
              switchCount++
              await waitCommandDelay()
            } catch (err) {
              console.error(`切换装备失败 heroId:${heroId} part:${part}:`, err)
            }
          }
        }
        
        await connectionPool.release(token.id, false)
        
        if (switchCount > 0) {
          message.success(`${tokenIndex}、${token.name || token.id} 切换红多洗练成功，共切换${switchCount}个装备`)
          successCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '切换红多洗练',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 切换红多洗练成功，共切换${switchCount}个装备`
          })
        } else {
          message.info(`${tokenIndex}、${token.name || token.id} 无需切换`)
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '切换红多洗练',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 无需切换`
          })
        }
      } catch (error) {
        console.error(`${token.name} 切换红多洗练失败:`, error)
        const tokenIndex = getTokenIndex(token)
        message.error(`${tokenIndex}、${token.name || token.id} 切换红多洗练失败：${error.message}`)
        failCount++
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '切换红多洗练',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 切换红多洗练失败：${error.message}`
        })
        try {
          await connectionPool.release(token.id, false)
        } catch (releaseError) {
          console.error('释放连接失败:', releaseError)
        }
      }
      
      if (i < targetTokens.length - 1) {
        await waitCommandDelay()
      }
    }
    
    message.success(`切换红多洗练完成！成功: ${successCount}，失败: ${failCount}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '切换红多洗练',
      status: 'success',
      message: `切换红多洗练完成（${rangeText}），成功: ${successCount}，失败: ${failCount}`
    })
  } catch (error) {
    console.error('切换红多洗练失败:', error)
    message.error(`切换红多洗练失败：${error.message || '未知错误'}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '切换红多洗练',
      status: 'error',
      message: `切换红多洗练失败：${error.message}`
    })
  } finally {
    isRunning.value = false
  }
}

// 切换红少洗练
const handleSwitchToLessRed = async () => {
  if (!tokenStore.hasTokens) {
    message.warning('没有可用的Token')
    return
  }

  isRunning.value = true
  
  try {
    const tokenIndices = parseTokenRange(executionRange.value)
    const targetTokens = getTargetTokens(tokenIndices)
    
    if (targetTokens.length === 0) {
      message.warning('执行范围内没有有效的Token')
      return
    }
    
    const rangeText = executionRange.value ? `范围${executionRange.value}` : '全部'
    message.info(`开始切换红少洗练（${rangeText}），共${targetTokens.length}个Token...`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '切换红少洗练',
      status: 'info',
      message: `开始切换红少洗练，${rangeText}，共${targetTokens.length}个Token`
    })
    
    let successCount = 0
    let failCount = 0
    
    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      if (!token || !token.id) continue
      
      try {
        const connectionAcquired = await connectionPool.acquire(token.id)
        
        if (!connectionAcquired) {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} 连接失败`)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '切换红少洗练',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} 连接失败`
          })
          continue
        }
        
        await waitCommandDelay()
        
        if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
          const tokenIndex = getTokenIndex(token)
          message.warning(`${tokenIndex}、${token.name} WebSocket未连接`)
          await connectionPool.release(token.id, false)
          failCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '切换红少洗练',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name} WebSocket未连接`
          })
          continue
        }
        
        const tokenIndex = getTokenIndex(token)
        message.info(`正在处理 ${tokenIndex}、${token.name} 切换红少洗练...`)
        
        // 获取角色信息
        const roleInfo = await tokenStore.sendGetRoleInfo(token.id, {})
        const heroes = roleInfo?.role?.heroes || {}
        
        let switchCount = 0
        
        // 遍历所有武将
        for (const heroIdStr in heroes) {
          const hero = heroes[heroIdStr]
          const heroId = parseInt(heroIdStr)
          const equipment = hero.equipment || {}
          
          // 遍历所有装备部位
          for (const partStr in equipment) {
            const equip = equipment[partStr]
            const part = parseInt(partStr)
            
            // 检查 quenchTimes 和 quenchTimes2 是否都大于 10000
            if (equip.quenchTimes <= 10000 || equip.quenchTimes2 <= 10000) {
              continue
            }
            
            const quenches = equip.quenches || {}
            const quenches2 = equip.quenches2 || {}
            const curQuenchId = equip.curQuenchId || 0
            
            // 统计红洗练数量（colorId: 6）
            let redCountQuenches = 0
            let redCountQuenches2 = 0
            
            for (const slotStr in quenches) {
              if (quenches[slotStr].colorId === 6) {
                redCountQuenches++
              }
            }
            
            for (const slotStr in quenches2) {
              if (quenches2[slotStr].colorId === 6) {
                redCountQuenches2++
              }
            }
            
            // 确定哪个是红多，哪个是红少
            let lessRedQuenches = null
            let lessRedQuenchId = -1
            
            if (redCountQuenches < redCountQuenches2) {
              lessRedQuenches = quenches
              lessRedQuenchId = 0
            } else if (redCountQuenches2 < redCountQuenches) {
              lessRedQuenches = quenches2
              lessRedQuenchId = 1
            } else {
              // 红洗练数量相同，跳过
              continue
            }
            
            // 如果当前不是红少，则切换到红少
            if (curQuenchId !== lessRedQuenchId) {
              try {
                await tokenStore.sendEquipmentChangeQuench(token.id, {
                  heroId: heroId,
                  part: part,
                  quenchId: lessRedQuenchId,
                  quenches: lessRedQuenches,
                  seed: equip.seed || 0,
                  skipOrange: false
                })
                switchCount++
                await waitCommandDelay()
              } catch (err) {
                console.error(`切换装备失败 heroId:${heroId} part:${part}:`, err)
              }
            }
          }
        }
        
        await connectionPool.release(token.id, false)
        
        if (switchCount > 0) {
          message.success(`${tokenIndex}、${token.name || token.id} 切换红少洗练成功，共切换${switchCount}个装备`)
          successCount++
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '切换红少洗练',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 切换红少洗练成功，共切换${switchCount}个装备`
          })
        } else {
          message.info(`${tokenIndex}、${token.name || token.id} 无需切换`)
          logStore.addLog({
            page: 'fish-helper',
            cardType: '盐场',
            operation: '切换红少洗练',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 无需切换`
          })
        }
      } catch (error) {
        console.error(`${token.name} 切换红少洗练失败:`, error)
        const tokenIndex = getTokenIndex(token)
        message.error(`${tokenIndex}、${token.name || token.id} 切换红少洗练失败：${error.message}`)
        failCount++
        logStore.addLog({
          page: 'fish-helper',
          cardType: '盐场',
          operation: '切换红少洗练',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]${token.name || token.id} 切换红少洗练失败：${error.message}`
        })
        try {
          await connectionPool.release(token.id, false)
        } catch (releaseError) {
          console.error('释放连接失败:', releaseError)
        }
      }
      
      if (i < targetTokens.length - 1) {
        await waitCommandDelay()
      }
    }
    
    message.success(`切换红少洗练完成！成功: ${successCount}，失败: ${failCount}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '切换红少洗练',
      status: 'success',
      message: `切换红少洗练完成（${rangeText}），成功: ${successCount}，失败: ${failCount}`
    })
  } catch (error) {
    console.error('切换红少洗练失败:', error)
    message.error(`切换红少洗练失败：${error.message || '未知错误'}`)
    logStore.addLog({
      page: 'fish-helper',
      cardType: '盐场',
      operation: '切换红少洗练',
      status: 'error',
      message: `切换红少洗练失败：${error.message}`
    })
  } finally {
    isRunning.value = false
  }
}
</script>

<style scoped>
.salt-field-content {
  width: 100%;
}
</style>
