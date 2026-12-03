<template>
  <MyCard class="helper" status-class="active">
    <template #icon>
      <n-icon size="24">
        <People />
      </n-icon>
    </template>
    <template #title>
      <h3>俱乐部</h3>
    </template>
    <template #badge>
      <span>{{ hasClub ? '已加入' : '未加入' }}</span>
    </template>
    <template #default>
      <div class="club-management-content">
        <!-- 俱乐部功能显示 - 使用一个CustomizedCard容器容纳主要操作按钮 -->
        <CustomizedCard mode="container">
          <!-- 功法图鉴功能区域 -->
          <CustomizedCard mode="button" name="刷新图鉴信息" :disabled="!selectedTokenId || isRefreshLegacyInfoRunning" :help="'1. 校验当前Token已连接\n2. 执行 legacy_getinfo 取roleLegacy\n3. 按12种legacyId统计图鉴books与仓库legacyStorage数量\n4. 失败提示并记录日志'" @button-click="handleRefreshLegacyInfo" />
          <CustomizedCard mode="button" name="激活功法图鉴" :disabled="!selectedTokenId || isLegacyBookRunning" :help="'1. 校验Token已连接并执行 legacy_getinfo\n2. 遍历12种legacyId，已在图鉴则跳过\n3. 仓库有同legacyId时取其uId执行 legacy_activatebook\n4. 单个失败继续，汇总激活数量'" @button-click="handleLegacyBook" />
          <CustomizedCard mode="button" :name="isExportLegacyDetailsRunning ? '导出中...' : '导出功法详情'" :disabled="isExportLegacyDetailsRunning || !selectedTokenId" :help="'1. 校验Token并确保已连接\n2. 执行 legacy_getgifts typ=1 与 typ=2 取赠送与接收记录\n3. 按roleId与卡牌等级统计数量\n4. 生成CSV下载'" @button-click="handleExportLegacyDetails" />
          <CustomizedCard mode="button-count" :name="isGetFragmentCountRunning ? '获取中...' : '残卷数量'" :count="currentFragmentCount !== null ? `${(currentFragmentCount / 10000).toFixed(2)}万` : '0.00万'" :disabled="isGetFragmentCountRunning || !hasConnectedToken" :help="'1. 取当前已连接的Token\n2. 执行 role_getroleinfo\n3. 读取物品37007功法残卷数量并显示\n4. 失败提示并记录日志'" @button-click="handleGetFragmentCount" />
          
          <!-- 俱乐部基本功能按钮 -->
          <CustomizedCard 
            mode="button" 
            name="获取俱乐部成员信息" 
            :disabled="isRunning || !hasConnectedToken"
            :help="'1. 点击后通知父组件执行批量获取\n2. 由父组件按执行范围连接各Token并获取俱乐部成员信息\n3. 本按钮不直接发送游戏命令'"
            @button-click="batchFetchClubInfo"
          />
          <CustomizedCard 
            mode="button-number-input" 
            name="加入俱乐部" 
            v-model:inputValue="legionId" 
            placeholder="输入俱乐部 ID" 
            @update:inputValue="handleLegionIdInput" 
            :help="'1. 按执行范围筛选Token，每次处理1个\n2. 输入00时仅昵称含蟠桃的Token加入2781636\n3. 否则按昵称匹配锦衣、空山、天气、明月、海上、天涯对应俱乐部\n4. 未匹配则用输入ID，仍无则跳过\n5. 执行 legion_applyjoin 并汇总结果'"
            @button-click="joinLegion" 
            :disabled="!legionId"
          />
        </CustomizedCard>
        
        <!-- 新增容器：执行范围及批量操作 -->
        <CustomizedCard mode="container">
          <CustomizedCard mode="execution-range" name="执行范围" v-model:inputValue="legionTokens" placeholder="留空执行全部，或输入 1-20 或 1,2,3" @update:inputValue="handleLegionTokensInput" />
          <CustomizedCard 
            mode="button" 
            :name="isExportClubInfoRunning ? '导出中...' : '导出俱乐部信息'" 
            :disabled="isExportClubInfoRunning"
            :help="'1. 按执行范围筛选Token，逐个连接最多重试5次\n2. 执行 role_getroleinfo 取昵称、服务器号、roleId、残卷、VIP\n3. 执行 legion_getinfo 取俱乐部名称\n4. 连接或读取失败保留昵称继续\n5. 生成CSV下载'"
            @button-click="handleExportClubInfo"
          />
          <CustomizedCard 
            mode="button-number-input" 
            :name="isLegacyClaimGiftRunning ? '批量赠送中...' : '批量赠送功法'" 
            v-model:inputValue="legacyTargetId" 
            placeholder="输入赠送目标ID" 
            :help="'1. 按执行范围筛选Token\n2. 每个Token先执行 legacy_claimhangup 领挂机奖励\n3. role_getroleinfo 查37007残卷，少于100跳过\n4. 提交密码后按残卷数执行一次 legacy_sendgift\n5. 单次最多9999个，失败记录后继续'"
            @button-click="handleBatchLegacyClaimGift" 
            :disabled="isLegacyClaimGiftRunning"
          />
          <CustomizedCard 
            mode="button" 
            :name="isAcceptGiftRunning ? '批量加入中...' : '批量加入俱乐部'" 
            :disabled="isAcceptGiftRunning"
            :help="'1. 按执行范围筛选Token，每次处理1个\n2. 按昵称匹配俱乐部ID：蟠桃、锦衣、空山、天气、明月、海上、天涯\n3. 输入00时仅蟠桃加入2781636，未匹配则跳过\n4. 执行 legion_applyjoin，已加入或未找到分别提示\n5. 汇总结果'"
            @button-click="joinLegion"
          />
          <CustomizedCard mode="button" :name="isBatchLegacyBookRunning ? '批量功法图鉴中...' : '批量功法图鉴'" :disabled="isBatchLegacyBookRunning" :help="'1. 按执行范围筛选Token\n2. 每个Token执行 legacy_getinfo 统计图鉴与仓库\n3. 遍历12种legacyId，已激活跳过，仓库有则取uId执行 legacy_activatebook\n4. 单个失败继续，汇总激活数量'" @button-click="handleBatchLegacyBook" />
          <CustomizedCard mode="button" :name="isBatchLegacyBeginHangupRunning ? '批量开启功法挂机中...' : '批量开启功法挂机'" :disabled="isBatchLegacyBeginHangupRunning" :help="'1. 按执行范围筛选Token\n2. 每个Token先执行 legacy_getinfo\n3. 再执行 legacy_beginhangup 开启挂机\n4. 单个失败继续并汇总'" @button-click="handleBatchLegacyBeginHangup" />
          <CustomizedCard 
            mode="button-number-input" 
            name="一键送功法" 
            v-model:inputValue="quickSendLegacyTargetId" 
            placeholder="输入接收目标ID" 
            :help="'1. 取第一个已连接Token，次数取送功法次数，默认10\n2. 执行 role_commitpassword 提交密码\n3. 循环执行 legacy_sendgift，itemCnt=9999，targetId为输入ID\n4. 每次间隔3秒，单次失败记录后继续'"
            @update:inputValue="handleQuickSendLegacyTargetIdInput" 
            @button-click="handleQuickSendLegacy" 
            :disabled="!quickSendLegacyTargetId || isQuickSendLegacyRunning"
          />
          <CustomizedCard 
            mode="button-number-input" 
            name="送功法次数" 
            v-model:inputValue="quickSendLegacyCount" 
            placeholder="输入次数" 
            :help="'1. 该按钮不发送游戏命令\n2. 仅设置一键送功法的循环次数\n3. 次数作为一键送功法参数，默认10'"
            @update:inputValue="handleQuickSendLegacyCountInput" 
          />
          <CustomizedCard mode="button" :name="isBatchCollectPrivilegeRunning ? '批量收集特权中...' : '批量收集特权'" :disabled="isBatchCollectPrivilegeRunning" :help="'1. 按执行范围筛选Token\n2. 每个Token执行 legacy_claimchargereward id=2，失败继续\n3. 执行 role_getroleinfo 查37007残卷，少于100跳过\n4. 提交密码 role_commitpassword 后循环 legacy_sendgift 每次9999个\n5. 余数再赠送一次，逐个Token继续'" @button-click="handleBatchCollectPrivilege" />
          <CustomizedCard mode="button" :name="isQuickAcceptGiftRunning ? '一键接受礼物中...' : '一键接受礼物'" :disabled="isQuickAcceptGiftRunning" :help="'1. 取第一个已连接的Token\n2. 执行 legacy_claimgift，targetId为设置的目标ID\n3. 共执行3次，每次间隔10秒\n4. 单次失败记录后继续'" @button-click="handleQuickAcceptGift" />
          <CustomizedCard mode="button" :name="isBatchPetEggRunning ? '批量宠物蛋中...' : '批量宠物蛋'" :disabled="isBatchPetEggRunning" :help="'1. 按执行范围筛选Token\n2. 每个Token执行 legion_storebuygoods，id=205，共4次\n3. 出现物品不存在或购买上限则跳过剩余次数\n4. 连接失败跳过继续'" @button-click="handleBatchPetEgg" />
          <CustomizedCard mode="button" :name="isBatchPetBookRunning ? '批量宠物图鉴中...' : '批量宠物图鉴'" :disabled="isBatchPetBookRunning" :help="'1. 按执行范围筛选Token\n2. role_getroleinfo 取petData.books，找出状态为0的图鉴\n3. 逐个执行 pet_activatebook 激活，再 pet_claimbookreward 领奖\n4. 单个失败继续，已全部激活则跳过'" @button-click="handleBatchPetBook" />
          <CustomizedCard 
            mode="button-number-input" 
            :name="isCampSignupRunning ? '篝火营地报名中...' : '篝火营地报名'" 
            v-model:inputValue="campSignupRange" 
            placeholder="留空执行全部，或输入 1-20 或 1,2,3" 
            :disabled="isCampSignupRunning" 
            :help="'1. 按输入范围筛选Token并保存该范围\n2. 逐个从连接池取连接，失败跳过\n3. 每个Token执行 club_signup 报名\n4. 单个失败记录后继续，汇总成功数'"
            @button-click="handleCampSignup" 
          />
          <CustomizedCard mode="button" :name="isCampFightRunning ? '篝火营地上阵中...' : '篝火营地上阵'" :disabled="isCampFightRunning" :help="'1. 按执行范围筛选Token\n2. 每个Token执行 fight_startlevel 取当前阵容与武器、宠物\n3. 执行 team_setteam，teamType=16，写入battleTeam\n4. 连接或取阵容失败则跳过继续'" @button-click="handleCampFight" />
          <CustomizedCard 
            mode="button" 
            :name="isCampBattleRunning ? '篝火营地战斗中...' : '篝火营地战斗'" 
            :disabled="isCampBattleRunning"
            :help="'1. 仅周二至周四可执行，先关闭其他连接\n2. 每个Token切阵容2，club_getinfo取当日对手与已挑战次数\n3. 已成功3次跳过挑战，否则按昵称规则选对手：\n   - 昵称含Z：阶段1打 nodeId11~20 且 challengeCnt=4，club_attack固定failCnt=5，累计失败5次或队列空切阶段2；阶段2打 nodeId21~30 不限challengeCnt，按challengeCnt降序\n   - 昵称不含Z：单阶段打 nodeId11~30 且 challengeCnt<4，failCnt用defender自带\n4. 次数不足用club_attackmonster补足3次，周四再升级领奖\n5. 领取未领任务奖励 club_taskclaim'"
            @button-click="handleCampBattle"
          />
          <CustomizedCard mode="button" :name="isGetLegionLeaderRunning ? '获取团长中...' : '获取俱乐部团长'" :disabled="isGetLegionLeaderRunning" :help="'1. 按执行范围筛选Token\n2. 每个Token执行 role_getroleinfo 取roleId\n3. 执行 legion_getinfo 取leaderId与俱乐部名\n4. roleId与leaderId相同才判定为团长\n5. 找到则导出CSV'" @button-click="handleGetLegionLeader" />
          <CustomizedCard 
            mode="button-number-input" 
            :name="isSaltroadCheerRunning ? '天宫助威中...' : '天宫助威'" 
            v-model:inputValue="saltroadCheerLegionId" 
            placeholder="输入军团 ID" 
            :disabled="isSaltroadCheerRunning || !saltroadCheerLegionId"
            :help="'1. 按执行范围筛选Token\n2. 每个Token执行 saltroad_outcheer，legionId为输入军团ID\n3. 连接或助威失败计入失败并继续\n4. 汇总成功与失败数'"
            @button-click="handleSaltroadCheer" 
          />
          <CustomizedCard 
            mode="button-number-input" 
            :name="isWarguessCheerRunning ? '月赛助威中...' : '月赛助威'" 
            v-model:inputValue="warguessCheerLegionId" 
            placeholder="输入军团 ID" 
            :disabled="isWarguessCheerRunning || !warguessCheerLegionId"
            :help="'1. 按执行范围筛选Token\n2. 每个Token先执行 warguess_getguesscoinreward\n3. 再执行 warguess_startguess，legionId为输入军团ID，guessCoin=20\n4. 连接或执行失败计入失败并继续\n5. 汇总成功与失败数'"
            @button-click="handleWarguessCheer" 
          />
        </CustomizedCard>
      </div>
      
      <!-- 操作日志 -->
      <OperationLogCard 
        page="shidian" 
        card-type="俱乐部管理"
        :filter-operations="['批量赠送功法', '导出功法详情', '导出俱乐部信息', '刷新图鉴信息', '激活功法图鉴', '批量功法图鉴', '加入俱乐部', '批量招募周', '批量开启功法挂机', '批量收集特权', '一键接受礼物', '批量宠物蛋', '批量宠物图鉴', '一键送功法', '一键领取', '批量功法挂机', '批量收集功法', '接受礼物', '批量接受礼物', '图鉴', '批量图鉴', '获取残卷数量', '篝火营地报名', '篝火营地上阵', '篝火营地战斗', '获取俱乐部团长', '功法挂机', '天宫助威', '月赛助威']"
      />
    </template>
  </MyCard>
</template>

<script setup>
import { defineProps, defineEmits, ref, computed, onBeforeUnmount, inject, watch } from 'vue'
import { useTokenStore } from '@/stores/tokenStore'
import { useMessage } from 'naive-ui'
import { logOperation } from '@/utils/operationLogger'
import ConnectionPoolManager from '@/utils/connectionPoolManager.js'
import MyCard from '@/components/Common/MyCard.vue'
import CustomizedCard from '@/diy/CustomizedCard.vue'
import OperationLogCard from '@/diy/ShiDian/OperationLogCard.vue'
import { People } from '@vicons/ionicons5'

const tokenStore = useTokenStore()
const message = useMessage()

// 注入执行间隔
const commandDelay = inject('commandDelay', ref(800))

// 辅助函数：等待执行间隔
const waitCommandDelay = () => new Promise(resolve => setTimeout(resolve, commandDelay.value))

// 辅助函数：带"操作过快"重试的命令执行
const executeWithRetry = async (commandFn, commandName, tokenIndex, tokenName, maxRetries = 3) => {
  for (let retry = 0; retry < maxRetries; retry++) {
    try {
      return await commandFn()
    } catch (e) {
      const errMsg = e.message || String(e)
      if (errMsg.includes('操作过快') && retry < maxRetries - 1) {
        const retryDelay = 120000 // 2分钟
        logOperation('shidian', '篝火营地战斗', {
          cardType: '俱乐部管理',
          tokenId: '',
          tokenName: tokenName,
          status: 'warning',
          message: `【序号${tokenIndex}】[${tokenName}]${commandName}操作过快，${retryDelay / 1000}秒后重试 (${retry + 1}/${maxRetries})`
        })
        await new Promise(resolve => setTimeout(resolve, retryDelay))
      } else {
        throw e
      }
    }
  }
}

const legionTokens = ref(localStorage.getItem('clubLegionTokens') || '')
// 监听执行范围变化，持久化保存
watch(legionTokens, (newValue) => {
  localStorage.setItem('clubLegionTokens', newValue)
})
const exportClubInfoTokens = ref('')
const legionId = ref('')
const legacyTargetId = ref(localStorage.getItem('legacyTargetId') || '111582820') // 默认赠送目标

const legacyPassword = ref('946215') // 默认密码
const quickSendLegacyTargetId = ref(localStorage.getItem('quickSendLegacyTargetId') || '') // 一键送功法目标ID
const quickSendLegacyCount = ref('10') // 一键送功法次数
const saltroadCheerLegionId = ref(localStorage.getItem('saltroadCheerLegionId') || '') // 盐场助威军团ID
const warguessCheerLegionId = ref(localStorage.getItem('warguessCheerLegionId') || '') // 月赛助威军团ID
const autoAcceptGiftTokenIndex = ref('13') // 一键领取的 Token 序号，默认 13

// 监听赠送目标ID变化，持久化保存
watch(legacyTargetId, (newValue) => {
  localStorage.setItem('legacyTargetId', newValue)
})
// 监听盐场助威军团ID变化，持久化保存
watch(saltroadCheerLegionId, (newValue) => {
  localStorage.setItem('saltroadCheerLegionId', newValue)
})
// 监听月赛助威军团ID变化，持久化保存
watch(warguessCheerLegionId, (newValue) => {
  localStorage.setItem('warguessCheerLegionId', newValue)
})

// 对手战力缓存：从 localStorage 读取
const getDefenderPowerCache = () => {
  try {
    const cache = localStorage.getItem('defenderPowerCache')
    return cache ? JSON.parse(cache) : []
  } catch (e) {
    return []
  }
}

// 保存对手战力缓存到 localStorage
const saveDefenderPowerCache = (cache) => {
  try {
    // 按 legionId 和 power 排序
    cache.sort((a, b) => {
      if (a.legionId !== b.legionId) {
        return a.legionId.localeCompare(b.legionId)
      }
      return b.power - a.power
    })
    localStorage.setItem('defenderPowerCache', JSON.stringify(cache))
  } catch (e) {
    console.error('保存缓存失败:', e)
  }
}

// 清除对手战力缓存
const clearDefenderPowerCache = () => {
  localStorage.removeItem('defenderPowerCache')
  message.success('已清除对手战力缓存')
  logOperation('shidian', '篝火营地战斗', {
    cardType: '俱乐部管理',
    status: 'success',
    message: '已清除对手战力缓存'
  })
}

// 篝火营地战斗只在周2/周3/周4可执行
const isCampBattleDay = computed(() => {
  const dayOfWeek = new Date().getDay()
  return dayOfWeek >= 2 && dayOfWeek <= 4
})

const handleBatchCollectPrivilege = async () => {
  try {
    isBatchCollectPrivilegeRunning.value = true
    message.info('开始批量收集特权...')
    logOperation('shidian', '批量收集特权', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始批量收集特权...'
    })

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '批量收集特权', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }
    
    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`找到${targetTokens.length}个Token（${rangeText}）`)
    logOperation('shidian', '批量收集特权', {
      cardType: '俱乐部管理',
      status: 'info',
      message: `找到${targetTokens.length}个Token（${rangeText}）`
    })

    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          const tokenIndex = getTokenIndex(token)

          try {
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在收集特权...`)
            await tokenStore.sendLegacyClaimChargeReward(token.id, { id: 2 })
            logOperation('shidian', '批量收集特权', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `【序号${tokenIndex}】[${token.name || token.id}]收集特权成功`
            })
          } catch (error) {
            console.error(`[序号${tokenIndex}] ${token.name || token.id} 收集特权失败:`, error)
            logOperation('shidian', '批量收集特权', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]收集特权失败，继续执行赠送流程`
            })
          }
          await waitCommandDelay()

          let legacyFragmentCount = 0
          try {
            const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
            legacyFragmentCount = roleInfo?.role?.items?.[37007]?.quantity || 0
            console.info(`[序号${tokenIndex}] ${token.name || token.id} 当前功法残卷数量: ${legacyFragmentCount}`)
          } catch (error) {
            console.error(`[序号${tokenIndex}] ${token.name || token.id} 获取角色信息失败:`, error)
          }

          if (legacyFragmentCount < 100) {
            console.info(`[序号${tokenIndex}] ${token.name || token.id} 功法残卷数量(${legacyFragmentCount})小于100，跳过赠送`)
            logOperation('shidian', '批量收集特权', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]功法残卷数量(${legacyFragmentCount})小于100，跳过赠送`
            })
            return { collected: true, sentGift: false, fragmentCount: legacyFragmentCount }
          }

          if (legacyFragmentCount > 0) {
            try {
              await tokenStore.sendRoleCommitPassword(token.id, {
                password: legacyPassword.value ? parseInt(legacyPassword.value) : 946215
              })
              console.info(`[序号${tokenIndex}] ${token.name || token.id} 提交密码成功`)
              await waitCommandDelay()
            } catch (error) {
              console.error(`[序号${tokenIndex}] ${token.name || token.id} 提交密码失败:`, error)
            }
            
            let totalSent = 0
            let currentFragmentCount = legacyFragmentCount
            
            // 第一次赠送前等待2秒
            await new Promise(resolve => setTimeout(resolve, 2000))
            
            while (currentFragmentCount >= 9999 && isBatchCollectPrivilegeRunning.value) {
              try {
                const giftRes = await tokenStore.sendLegacySendGift(token.id, {
                  itemCnt: 9999,
                  targetId: legacyTargetId.value ? parseInt(legacyTargetId.value) : 111582820,
                  legacyUIds: []
                })
                
                if (giftRes && giftRes.code !== undefined && giftRes.code !== 0) {
                  const errorMsg = giftRes.msg || giftRes.message || `错误码: ${giftRes.code}`
                  console.error(`[序号${tokenIndex}] ${token.name || token.id} 赠送功法残卷失败: ${errorMsg}`)
                  logOperation('shidian', '批量收集特权', {
                    cardType: '俱乐部管理',
                    tokenId: token.id,
                    tokenName: token.name,
                    status: 'error',
                    message: `【序号${tokenIndex}】[${token.name || token.id}]赠送功法残卷失败: ${errorMsg}`
                  })
                  break
                } else {
                  totalSent += 9999
                  console.info(`[序号${tokenIndex}] ${token.name || token.id} 赠送功法残卷完成，已赠送 9999 个，累计 ${totalSent} 个`)
                  // 每次赠送后等待2秒
                  await new Promise(resolve => setTimeout(resolve, 2000))
                  
                  try {
                    const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
                    currentFragmentCount = roleInfo?.role?.items?.[37007]?.quantity || 0
                    console.info(`[序号${tokenIndex}] ${token.name || token.id} 剩余功法残卷数量: ${currentFragmentCount}`)
                  } catch (error) {
                    console.error(`[序号${tokenIndex}] ${token.name || token.id} 获取角色信息失败:`, error)
                    break
                  }
                }
              } catch (error) {
                console.error(`[序号${tokenIndex}] ${token.name || token.id} 执行legacy_sendgift失败:`, error)
                logOperation('shidian', '批量收集特权', {
                  cardType: '俱乐部管理',
                  tokenId: token.id,
                  tokenName: token.name,
                  status: 'error',
                  message: `【序号${tokenIndex}】[${token.name || token.id}]执行legacy_sendgift失败: ${error.message || error}`
                })
                break
              }
            }
            
            if (currentFragmentCount > 0 && currentFragmentCount < 9999 && isBatchCollectPrivilegeRunning.value) {
              try {
                const giftRes = await tokenStore.sendLegacySendGift(token.id, {
                  itemCnt: currentFragmentCount,
                  targetId: legacyTargetId.value ? parseInt(legacyTargetId.value) : 111582820,
                  legacyUIds: []
                })
                
                if (giftRes && giftRes.code !== undefined && giftRes.code !== 0) {
                  const errorMsg = giftRes.msg || giftRes.message || `错误码: ${giftRes.code}`
                  console.error(`[序号${tokenIndex}] ${token.name || token.id} 赠送功法残卷失败: ${errorMsg}`)
                  logOperation('shidian', '批量收集特权', {
                    cardType: '俱乐部管理',
                    tokenId: token.id,
                    tokenName: token.name,
                    status: 'error',
                    message: `【序号${tokenIndex}】[${token.name || token.id}]赠送功法残卷失败: ${errorMsg}`
                  })
                } else {
                  totalSent += currentFragmentCount
                  console.info(`[序号${tokenIndex}] ${token.name || token.id} 赠送功法残卷完成，赠送余数 ${currentFragmentCount} 个，累计 ${totalSent} 个`)
                }
              } catch (error) {
                console.error(`[序号${tokenIndex}] ${token.name || token.id} 执行legacy_sendgift失败:`, error)
                logOperation('shidian', '批量收集特权', {
                  cardType: '俱乐部管理',
                  tokenId: token.id,
                  tokenName: token.name,
                  status: 'error',
                  message: `【序号${tokenIndex}】[${token.name || token.id}]执行legacy_sendgift失败: ${error.message || error}`
                })
              }
            }
            
            if (totalSent > 0) {
              logOperation('shidian', '批量收集特权', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]赠送功法残卷完成，共赠送 ${totalSent} 个`
              })
              return { collected: true, sentGift: true, fragmentCount: legacyFragmentCount, sendCount: totalSent }
            } else {
              return { collected: true, sentGift: false, fragmentCount: legacyFragmentCount }
            }
          } else {
            console.info(`[序号${tokenIndex}] ${token.name || token.id} 功法残卷数量为0，跳过`)
            logOperation('shidian', '批量收集特权', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]功法残卷数量为0，跳过`
            })
            return { collected: true, sentGift: false, fragmentCount: 0 }
          }
        } catch (error) {
          console.error(`[序号${getTokenIndex(token)}] ${token.name || token.id} 处理失败:`, error)
          logOperation('shidian', '批量收集特权', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${getTokenIndex(token)}】[${token.name || token.id}]处理失败: ${error.message || error}`
          })
          return { collected: false, sentGift: false, error: error.message || error }
        }
      },
      {
        batchSize: 20,
        delayBetween: 300,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`[${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`[${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )

    const successCount = results.filter(r => r.sentGift).length
    const skipCount = results.filter(r => !r.sentGift && r.fragmentCount < 100).length
    const errorCount = results.filter(r => r.error).length
    const failedTokens = results.filter(r => r.error).map(r => r.token?.name || r.token?.id || '未知')
    
    let summaryMsg = `批量收集特权完成，共处理${targetTokens.length}个Token，赠送成功${successCount}个，跳过${skipCount}个，失败${errorCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }
    
    message.success(summaryMsg)
    logOperation('shidian', '批量收集特权', {
      cardType: '俱乐部管理',
      status: 'success',
      message: `【批量】${summaryMsg}`
    })
  } catch (error) {
    console.error('批量收集特权失败:', error)
    message.error(`批量收集特权失败：${error.message || error}`)
    logOperation('shidian', '批量收集特权', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `【批量】批量收集特权失败：${error.message || error}`
    })
  } finally {
    isBatchCollectPrivilegeRunning.value = false
  }
}

// 批量宠物蛋
const handleBatchPetEgg = async () => {
  try {
    isBatchPetEggRunning.value = true
    message.info('开始批量宠物蛋...')
    logOperation('shidian', '批量宠物蛋', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始批量宠物蛋...'
    })

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '批量宠物蛋', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }

    for (const token of targetTokens) {
      if (!isBatchPetEggRunning.value) break

      const tokenIndex = getTokenIndex(token)
      message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在购买宠物蛋...`)
      logOperation('shidian', '批量宠物蛋', {
        cardType: '俱乐部管理',
        tokenId: token.id,
        tokenName: token.name,
        status: 'info',
        message: `开始购买宠物蛋`
      })

      // 获取连接
      const connectionAcquired = await connectionPool.acquire(token.id)
      if (!connectionAcquired) {
        message.warning(`[序号${tokenIndex}] ${token.name || token.id} 连接失败`)
        logOperation('shidian', '批量宠物蛋', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'warning',
          message: '连接失败，跳过'
        })
        failCount++
        continue
      }

      if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
        message.warning(`[序号${tokenIndex}] ${token.name || token.id} WebSocket未连接`)
        await connectionPool.release(token.id, false)
        logOperation('shidian', '批量宠物蛋', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'warning',
          message: 'WebSocket未连接，跳过'
        })
        failCount++
        continue
      }

      try {
        // 执行4次购买
        for (let i = 0; i < 4; i++) {
          try {
            await tokenStore.sendLegionStoreBuyGoods(token.id, { id: 205 })
            message.success(`[序号${tokenIndex}] ${token.name || token.id} 第 ${i + 1}/4 次购买宠物蛋成功`)
            logOperation('shidian', '批量宠物蛋', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `第 ${i + 1}/4 次购买成功`
            })
          } catch (buyError) {
            const errorMsg = buyError?.message || buyError || ''
            console.warn(`[序号${tokenIndex}] ${token.name || token.id} 第 ${i + 1}/4 次购买失败:`, buyError)
            logOperation('shidian', '批量宠物蛋', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `第 ${i + 1}/4 次购买失败: ${errorMsg}`
            })
            // 如果是"物品不存在"或"购买数量超出上限"错误，跳过其余次数
            if (errorMsg.includes('物品不存在') || errorMsg.includes('2300370') || errorMsg.includes('俱乐部商品购买数量超出上限')) {
              message.warning(`[序号${tokenIndex}] ${token.name || token.id} ${errorMsg}，跳过其余次数`)
              logOperation('shidian', '批量宠物蛋', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'warning',
                message: `${errorMsg}，跳过其余次数`
              })
              break
            }
          }
          await waitCommandDelay()
        }

        message.success(`[序号${tokenIndex}] ${token.name || token.id} 宠物蛋完成`)
        logOperation('shidian', '批量宠物蛋', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]宠物蛋完成`
        })
        connectionPool.release(token.id, true)
      } catch (error) {
        message.error(`[序号${tokenIndex}] ${token.name || token.id} 宠物蛋失败: ${error.message || error}`)
        logOperation('shidian', '批量宠物蛋', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `宠物蛋失败: ${error.message || error}`
        })
        connectionPool.release(token.id, false)
      }
    }

    message.success('批量宠物蛋完成')
    logOperation('shidian', '批量宠物蛋', {
      cardType: '俱乐部管理',
      status: 'success',
      message: '批量宠物蛋完成'
    })
  } catch (error) {
    message.error(`批量宠物蛋失败: ${error.message || error}`)
    logOperation('shidian', '批量宠物蛋', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `【批量】批量宠物蛋失败: ${error.message || error}`
    })
  } finally {
    isBatchPetEggRunning.value = false
  }
}

// 批量宠物图鉴
const handleBatchPetBook = async () => {
  try {
    isBatchPetBookRunning.value = true
    message.info('开始批量宠物图鉴...')
    logOperation('shidian', '批量宠物图鉴', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始批量宠物图鉴...'
    })

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '批量宠物图鉴', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }

    for (const token of targetTokens) {
      if (!isBatchPetBookRunning.value) break

      const tokenIndex = getTokenIndex(token)
      message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在获取宠物信息...`)

      // 获取连接
      const connectionAcquired = await connectionPool.acquire(token.id)
      if (!connectionAcquired) {
        message.warning(`[序号${tokenIndex}] ${token.name || token.id} 连接失败`)
        failCount++
        continue
      }

      if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
        message.warning(`[序号${tokenIndex}] ${token.name || token.id} WebSocket未连接`)
        await connectionPool.release(token.id, false)
        failCount++
        continue
      }

      try {
        // 获取角色信息
        const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
        const petData = roleInfo?.role?.petData

        if (!petData || !petData.books) {
          message.warning(`[序号${tokenIndex}] ${token.name || token.id} 未找到宠物图鉴数据`)
          await connectionPool.release(token.id, false)
          continue
        }

        // 找出所有未激活的图鉴（books值为0的）
        const unactivatedBooks = Object.entries(petData.books)
          .filter(([petId, status]) => status === 0)
          .map(([petId]) => parseInt(petId))

        if (unactivatedBooks.length === 0) {
          message.success(`[序号${tokenIndex}] ${token.name || token.id} 所有宠物图鉴已激活`)
          await connectionPool.release(token.id, true)
          continue
        }

        message.info(`[序号${tokenIndex}] ${token.name || token.id} 发现 ${unactivatedBooks.length} 个未激活图鉴: ${unactivatedBooks.join(', ')}`)

        // 依次执行激活和领取奖励
        for (const petId of unactivatedBooks) {
          if (!isBatchPetBookRunning.value) break

          try {
            // 激活图鉴
            await tokenStore.sendPetActivateBook(token.id, { petId })
            message.success(`[序号${tokenIndex}] ${token.name || token.id} 激活宠物图鉴 petId=${petId} 成功`)
            logOperation('shidian', '批量宠物图鉴', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `激活宠物图鉴 petId=${petId} 成功`
            })
          } catch (activateError) {
            console.warn(`[序号${tokenIndex}] ${token.name || token.id} 激活宠物图鉴 petId=${petId} 失败:`, activateError)
            logOperation('shidian', '批量宠物图鉴', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `激活宠物图鉴 petId=${petId} 失败: ${activateError.message || activateError}`
            })
          }

          await waitCommandDelay()

          try {
            // 领取奖励
            await tokenStore.sendPetClaimBookReward(token.id, { petId })
            message.success(`[序号${tokenIndex}] ${token.name || token.id} 领取宠物图鉴奖励 petId=${petId} 成功`)
            logOperation('shidian', '批量宠物图鉴', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `领取宠物图鉴奖励 petId=${petId} 成功`
            })
          } catch (claimError) {
            console.warn(`[序号${tokenIndex}] ${token.name || token.id} 领取宠物图鉴奖励 petId=${petId} 失败:`, claimError)
            logOperation('shidian', '批量宠物图鉴', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `领取宠物图鉴奖励 petId=${petId} 失败: ${claimError.message || claimError}`
            })
          }

          await waitCommandDelay()
        }

        message.success(`[序号${tokenIndex}] ${token.name || token.id} 宠物图鉴完成`)
        logOperation('shidian', '批量宠物图鉴', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]宠物图鉴完成`
        })
        connectionPool.release(token.id, true)
      } catch (error) {
        message.error(`[序号${tokenIndex}] ${token.name || token.id} 宠物图鉴失败: ${error.message || error}`)
        logOperation('shidian', '批量宠物图鉴', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `宠物图鉴失败: ${error.message || error}`
        })
        connectionPool.release(token.id, false)
      }
    }

    message.success('批量宠物图鉴完成')
    logOperation('shidian', '批量宠物图鉴', {
      cardType: '俱乐部管理',
      status: 'success',
      message: '批量宠物图鉴完成'
    })
  } catch (error) {
    message.error(`批量宠物图鉴失败: ${error.message || error}`)
    logOperation('shidian', '批量宠物图鉴', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `【批量】批量宠物图鉴失败: ${error.message || error}`
    })
  } finally {
    isBatchPetBookRunning.value = false
  }
}

// 篝火营地报名
const handleCampSignup = async () => {
  try {
    isCampSignupRunning.value = true
    message.info('开始篝火营地报名...')
    logOperation('shidian', '篝火营地报名', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始篝火营地报名...'
    })

    // 持久化保存输入范围
    localStorage.setItem('campSignupRange', campSignupRange.value)

    const tokenIndices = connectionPool.parseTokenRange(campSignupRange.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${campSignupRange.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '篝火营地报名', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }

    const rangeText = tokenIndices === null ? '全部' : `范围${campSignupRange.value}`
    message.info(`找到${targetTokens.length}个Token（${rangeText}）`)
    
    const successTokens = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = sortedTokens.value.findIndex(t => t.id === token.id) + 1
      
      try {
        const connected = await connectionPool.acquire(token.id)
        if (!connected) {
          logOperation('shidian', '篝火营地报名', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]连接失败，跳过`
          })
          continue
        }

        await tokenStore.sendMessageWithPromise(token.id, 'club_signup', {})
        successTokens.push(tokenIndex)
        
        logOperation('shidian', '篝火营地报名', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]篝火营地报名成功`
        })

        await connectionPool.release(token.id, true)
      } catch (error) {
        console.error(`[序号${tokenIndex}] ${token.name || token.id} 篝火营地报名失败:`, error)
        logOperation('shidian', '篝火营地报名', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]篝火营地报名失败: ${error.message || error}`
        })
        try {
          await connectionPool.release(token.id, true)
        } catch (e) {}
      }
      
      await waitCommandDelay()
    }

    // 汇总记录成功的token序号
    if (successTokens.length > 0) {
      logOperation('shidian', '篝火营地报名', {
        cardType: '俱乐部管理',
        status: 'success',
        message: `篝火营地报名完成，成功Token序号: ${successTokens.join(',')}（共${successTokens.length}个）`
      })
    }

    message.success(`篝火营地报名完成，成功${successTokens.length}/${targetTokens.length}个`)
  } catch (error) {
    console.error('篝火营地报名失败:', error)
    logOperation('shidian', '篝火营地报名', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `篝火营地报名失败: ${error.message || error}`
    })
  } finally {
    isCampSignupRunning.value = false
  }
}

// 篝火营地上阵
const handleCampFight = async () => {
  try {
    isCampFightRunning.value = true
    message.info('开始篝火营地上阵...')
    logOperation('shidian', '篝火营地上阵', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始篝火营地上阵...'
    })

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '篝火营地上阵', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }

    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`找到${targetTokens.length}个Token（${rangeText}）`)
    
    const successTokens = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = sortedTokens.value.findIndex(t => t.id === token.id) + 1
      
      try {
        const connected = await connectionPool.acquire(token.id)
        if (!connected) {
          logOperation('shidian', '篝火营地上阵', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]连接失败，跳过`
          })
          continue
        }

        // 1. 执行fight_startlevel获取战斗数据
        const fightResult = await tokenStore.sendMessageWithPromise(token.id, 'fight_startlevel', {})
        const battleData = fightResult?.battleData?.leftTeam
        
        if (!battleData) {
          throw new Error('未获取到战斗数据')
        }

        // 2. 从battleData提取参数
        const team = battleData.team || {}
        const weaponId = battleData.weaponId
        const petUId = battleData.petUId

        // 3. 构建battleTeam参数 格式: {0: heroId, 1: heroId, ...}
        const battleTeam = {}
        for (let pos = 0; pos <= 4; pos++) {
          if (team[pos]) {
            battleTeam[pos] = team[pos].id
          }
        }

        // 4. 执行team_setteam
        await tokenStore.sendTeamSetTeam(token.id, {
          teamType: 16,
          battleTeam: battleTeam,
          lordWeaponId: weaponId,
          petUId: petUId,
          cCMonsterId: 0
        })

        successTokens.push(tokenIndex)
        
        logOperation('shidian', '篝火营地上阵', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]篝火营地上阵成功，队伍: ${JSON.stringify(battleTeam)}`
        })

        await connectionPool.release(token.id, true)
      } catch (error) {
        console.error(`[序号${tokenIndex}] ${token.name || token.id} 篝火营地上阵失败:`, error)
        logOperation('shidian', '篝火营地上阵', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]篝火营地上阵失败: ${error.message || error}`
        })
        try {
          await connectionPool.release(token.id, true)
        } catch (e) {}
      }
      
      await waitCommandDelay()
    }

    // 汇总记录成功的token序号
    if (successTokens.length > 0) {
      logOperation('shidian', '篝火营地上阵', {
        cardType: '俱乐部管理',
        status: 'success',
        message: `篝火营地上阵完成，成功Token序号: ${successTokens.join(',')}（共${successTokens.length}个）`
      })
    }

    message.success(`篝火营地上阵完成，成功${successTokens.length}/${targetTokens.length}个`)
  } catch (error) {
    console.error('篝火营地上阵失败:', error)
    logOperation('shidian', '篝火营地上阵', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `篝火营地上阵失败: ${error.message || error}`
    })
  } finally {
    isCampFightRunning.value = false
  }
}

// 篝火营地战斗
const handleCampBattle = async () => {
  // 检查是否是周2/周3/周4
  if (!isCampBattleDay.value) {
    message.warning('篝火营地战斗只在周2/周3/周4可执行')
    logOperation('shidian', '篝火营地战斗', {
      cardType: '俱乐部管理',
      status: 'warning',
      message: '篝火营地战斗只在周2/周3/周4可执行'
    })
    return
  }
  
  try {
    isCampBattleRunning.value = true
    message.info(`开始篝火营地战斗（战力）...`)
    logOperation('shidian', '篝火营地战斗', {
      cardType: '俱乐部管理',
      status: 'info',
      message: `开始篝火营地战斗（战力）...`
    })

    // 关闭所有其他连接，确保每次只连接一个token
    logOperation('shidian', '篝火营地战斗', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '关闭所有其他连接，确保每次只连接一个token...'
    })
    // 只关闭已存在的WebSocket连接
    for (const token of sortedTokens.value) {
      if (tokenStore.getWebSocketStatus(token.id) === 'connected') {
        tokenStore.closeWebSocketConnection(token.id)
      }
    }
    await new Promise(resolve => setTimeout(resolve, 500))

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    
    if (targetTokens.length === 0) {
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '篝火营地战斗', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }

    message.info(`找到${targetTokens.length}个Token（${rangeText}）`)
    
    const successTokens = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = sortedTokens.value.findIndex(t => t.id === token.id) + 1
      
      logOperation('shidian', '篝火营地战斗', {
        cardType: '俱乐部管理',
        tokenId: token.id,
        tokenName: token.name,
        status: 'info',
        message: `【序号${tokenIndex}】[${token.name || token.id}]正在处理 (${i + 1}/${targetTokens.length})`
      })
      
      try {
        const connected = await connectionPool.acquire(token.id)
        if (!connected) {
          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]连接失败，跳过`
          })
          continue
        }

        // 步骤1：presetteam_saveteam切换阵容2（出错也继续）
        try {
          await executeWithRetry(
            () => tokenStore.sendMessageWithPromise(token.id, 'presetteam_saveteam', { teamId: 2 }),
            'presetteam_saveteam',
            tokenIndex,
            token.name || token.id
          )
          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]步骤1：已切换到阵容2`
          })
        } catch (e) {
          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]步骤1：切换阵容2失败，继续执行`
          })
        }

        // 步骤2：club_getinfo获取篝火营地信息
        const clubInfo = await executeWithRetry(
          () => tokenStore.sendMessageWithPromise(token.id, 'club_getinfo', {}),
          'club_getinfo',
          tokenIndex,
          token.name || token.id
        )
        const oppoMap = clubInfo?.club?.oppoMap
        if (!oppoMap) throw new Error('未获取到篝火营地对手信息')

        const dayOfWeek = new Date().getDay()
        const dayToOppo = { 2: '2', 3: '3', 4: '4' }
        const oppoKey = dayToOppo[dayOfWeek]
        if (!oppoKey) throw new Error(`今天星期${dayOfWeek}，篝火营地战力模式只在周2、周3、周4开放`)
        const oppoData = oppoMap[oppoKey]
        if (!oppoData) throw new Error(`未找到星期${dayOfWeek}对应的对手(oppoKey=${oppoKey})`)

        // 当天日期键（YYMMDD）
        const todayDate = new Date()
        const todayKey = `${String(todayDate.getFullYear() % 100).padStart(2, '0')}${String(todayDate.getMonth() + 1).padStart(2, '0')}${String(todayDate.getDate()).padStart(2, '0')}`

        // 获取 siege 信息
        const siegeData = clubInfo?.siege || {}
        const attackMap = siegeData.attackMap || {}
        // siege.attackMap 以当天日期（YYMMDD）为键
        const todayAttackData = attackMap[todayKey] || {}
        const aSuccessCnt = todayAttackData.aSuccessCnt || 0
        const attackCnt = todayAttackData.attackCnt || 0
        
        const taskProgress = siegeData.taskProgress || {}
        const taskClaimedMap = siegeData.taskClaimedMap || {}

        // 判断是否跳过步骤7
        // taskProgress[4] 对应 taskClaimedMap[1]，taskProgress[5-13] 对应 taskClaimedMap[5-13]
        let skipStep7 = true
        let hasUnclaimedTask = false // 是否有已完成但未领取的任务
        let hasCompletedTask = false // 是否有已完成的任务
        const taskMapping = { 4: 1, 5: 5, 6: 6, 7: 7, 8: 8, 9: 9, 10: 10, 11: 11, 12: 12, 13: 13 }
        for (const [taskKey, claimedKey] of Object.entries(taskMapping)) {
          const taskValue = taskProgress[taskKey] || 0
          const claimedValue = taskClaimedMap[claimedKey]
          // 任务已完成（值不为0）
          if (taskValue !== 0) {
            hasCompletedTask = true
            // 奖励未领取（taskClaimedMap中无对应值）
            if (!claimedValue) {
              hasUnclaimedTask = true
              skipStep7 = false
              break
            }
          }
        }

        // 确定skipStep7的原因描述
        let skipStep7Reason = ''
        if (!hasCompletedTask) {
          skipStep7Reason = '所有任务都未完成，跳过步骤7'
        } else if (skipStep7) {
          skipStep7Reason = '所有已完成任务的奖励都已领取，跳过步骤7'
        } else {
          skipStep7Reason = '有已完成但未领取的任务，执行步骤7'
        }
        
        logOperation('shidian', '篝火营地战斗', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'info',
          message: `【序号${tokenIndex}】[${token.name || token.id}]步骤2：对手俱乐部: ${oppoData.name}，星期${dayOfWeek}→oppoKey=${oppoKey}，成功挑战${aSuccessCnt}次，taskProgress=${JSON.stringify(taskProgress)}，taskClaimedMap=${JSON.stringify(taskClaimedMap)}，${skipStep7Reason}`
        })

        // 判断是否跳过步骤3-5（成功挑战次数大于等于3）
        const skipBattle = aSuccessCnt >= 3
        if (skipBattle) {
          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]今日已成功挑战${aSuccessCnt}次，跳过步骤3-5`
          })
        }

        let battleTeam = null
        let weaponId = null
        let petUId = null
        
        // 步骤3-5：只在未跳过时执行
        if (!skipBattle) {
          // 步骤3：构建挑战队列（按 Token 昵称区分两套规则）
          //   Z Token（昵称含 z）：
          //     阶段1：nodeId 11~20 且 challengeCnt === 4，club_attack 固定传 failCnt=5
          //             累计失败 ≥ 5 次或队列空了 → 进入阶段2
          //     阶段2：nodeId 21~30（不限 challengeCnt），按 challengeCnt 降序
          //   非 Z Token：nodeId 11~30 且 challengeCnt < 4，单阶段，club_attack 用 defender.failCnt
          const buildDefenderList = (defenders) => {
            const list = []
            for (const [nodeId, def] of Object.entries(defenders || {})) {
              list.push({
                nodeId: parseInt(nodeId),
                roleId: def.roleId,
                challengeCnt: def.challengeCnt,
                failCnt: def.failCnt,
                name: def.name,
                mirror: def.mirror,
              })
            }
            return list
          }
          const pick = (d) => ({
            nodeId: d.nodeId,
            roleId: d.roleId,
            challengeCnt: d.challengeCnt,
            failCnt: d.failCnt,
            name: d.name,
            mirror: d.mirror,
          })
          const isZToken = (token.name || token.id || '').toLowerCase().includes('z')
          const buildStage1Queue = (list) =>
            list
              .filter((d) => d.nodeId >= 11 && d.nodeId <= 20 && d.challengeCnt === 4)
              .sort((a, b) => a.failCnt - b.failCnt)
              .map(pick)
          const buildStage2Queue = (list) =>
            list
              .filter((d) => d.nodeId >= 21 && d.nodeId <= 30)
              .sort((a, b) => b.challengeCnt - a.challengeCnt)
              .map(pick)
          const buildNonZQueue = (list) =>
            list
              .filter((d) => d.nodeId >= 11 && d.nodeId <= 30 && d.challengeCnt < 4)
              .sort((a, b) => a.failCnt - b.failCnt)
              .map(pick)

          let stage1Queue = []
          let stage2Queue = []
          let nonZQueue = []
          const allDefenders = buildDefenderList(oppoData.defenders)
          if (isZToken) {
            stage1Queue = buildStage1Queue(allDefenders)
            stage2Queue = buildStage2Queue(allDefenders)
          } else {
            nonZQueue = buildNonZQueue(allDefenders)
          }

          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]步骤3：isZToken=${isZToken}, ${
              isZToken
                ? `阶段1=${stage1Queue.length}个, 阶段2=${stage2Queue.length}个`
                : `队列=${nonZQueue.length}个`
            }`,
          })

          // 步骤4：fight_startlevel获取当前阵容
          const fightResult = await executeWithRetry(
            () => tokenStore.sendMessageWithPromise(token.id, 'fight_startlevel', {}),
            'fight_startlevel',
            tokenIndex,
            token.name || token.id
          )
          const battleData = fightResult?.battleData?.leftTeam
          if (!battleData) throw new Error('未获取到战斗数据')

          const team = battleData.team || {}
          weaponId = battleData.weaponId
          petUId = battleData.petUId
          battleTeam = {}
          for (let pos = 0; pos <= 4; pos++) {
            if (team[pos]) battleTeam[pos] = team[pos].id
          }
          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]步骤4：获取当前阵容完成`,
          })

          // 步骤5：循环挑战
          const maxChallenges = Math.max(0, 10 - attackCnt)
          let stopChallenge = false
          // Z Token：阶段1累计失败 ≥ 5 次就切阶段2
          const MAX_Z_FAIL_TO_SWITCH = 5

          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：今日已挑战${attackCnt}次，成功${aSuccessCnt}次，本轮最多挑战${maxChallenges}次`,
          })

          // 循环挑战
          // queues: [{ queue, failCntParam, isStage1ForZ }]
          // failCntParam: 数字则固定传这个值；null/undefined 则用 target.failCnt
          const runChallengeLoop = async (queues, startCount, zFailCountRef) => {
            let count = startCount
            for (const { queue, failCntParam, isStage1ForZ } of queues) {
              while (count < maxChallenges && queue.length > 0 && !stopChallenge) {
                // Z Token 阶段1累计失败已达上限 → 切阶段2
                if (isStage1ForZ && zFailCountRef.value >= MAX_Z_FAIL_TO_SWITCH) {
                  logOperation('shidian', '篝火营地战斗', {
                    cardType: '俱乐部管理',
                    tokenId: token.id,
                    tokenName: token.name,
                    status: 'info',
                    message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：阶段1累计失败${zFailCountRef.value}次，达到上限${MAX_Z_FAIL_TO_SWITCH}，切换阶段2`,
                  })
                  break
                }
                const target = queue[0]
                try {
                  const failCntValue =
                    typeof failCntParam === 'number' ? failCntParam : target.failCnt
                  const attackResult = await executeWithRetry(
                    () => tokenStore.sendMessageWithPromise(token.id, 'club_attack', {
                      nodeId: target.nodeId,
                      targetId: target.roleId,
                      targetIsMirror: target.mirror,
                      challengeCnt: target.challengeCnt,
                      failCnt: failCntValue,
                      useItem: false,
                      teamSetParams: {
                        lordWeaponId: weaponId,
                        petUId: petUId,
                        battleTeam: battleTeam,
                      },
                    }),
                    'club_attack',
                    tokenIndex,
                    token.name || token.id
                  )
                  count++
                  const resultStr = JSON.stringify(attackResult || {})
                  if (resultStr.includes('今日成功挑战次数已用完')) {
                    logOperation('shidian', '篝火营地战斗', {
                      cardType: '俱乐部管理',
                      tokenId: token.id,
                      tokenName: token.name,
                      status: 'warning',
                      message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：收到提示"今日成功挑战次数已用完"，停止挑战`,
                    })
                    stopChallenge = true
                    break
                  }
                  if (resultStr.includes('今日挑战次数已用完')) {
                    logOperation('shidian', '篝火营地战斗', {
                      cardType: '俱乐部管理',
                      tokenId: token.id,
                      tokenName: token.name,
                      status: 'warning',
                      message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：收到提示"今日挑战次数已用完"，结束循环，进入空投流程`,
                    })
                    break
                  }
                  if (resultStr.includes('failCnt')) {
                    zFailCountRef.value++
                    logOperation('shidian', '篝火营地战斗', {
                      cardType: '俱乐部管理',
                      tokenId: token.id,
                      tokenName: token.name,
                      status: 'warning',
                      message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：挑战${target.name}(roleId=${target.roleId})失败${isStage1ForZ ? `，累计失败${zFailCountRef.value}/${MAX_Z_FAIL_TO_SWITCH}` : ''} (挑战${count}/${maxChallenges})`,
                    })
                  } else {
                    logOperation('shidian', '篝火营地战斗', {
                      cardType: '俱乐部管理',
                      tokenId: token.id,
                      tokenName: token.name,
                      status: 'success',
                      message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：挑战${target.name}(roleId=${target.roleId})成功 (挑战${count}/${maxChallenges})`,
                    })
                  }
                  queue.shift()
                } catch (e) {
                  const errorMsg = e.message || String(e)
                  if (errorMsg.includes('13000090') || errorMsg.includes('今日成功挑战次数已用完')) {
                    logOperation('shidian', '篝火营地战斗', {
                      cardType: '俱乐部管理',
                      tokenId: token.id,
                      tokenName: token.name,
                      status: 'warning',
                      message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：收到提示"今日成功挑战次数已用完"，停止挑战`,
                    })
                    stopChallenge = true
                    break
                  }
                  if (errorMsg.includes('今日挑战次数已用完')) {
                    logOperation('shidian', '篝火营地战斗', {
                      cardType: '俱乐部管理',
                      tokenId: token.id,
                      tokenName: token.name,
                      status: 'warning',
                      message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：收到提示"今日挑战次数已用完"，结束循环，进入空投流程`,
                    })
                    break
                  }
                  zFailCountRef.value++
                  logOperation('shidian', '篝火营地战斗', {
                    cardType: '俱乐部管理',
                    tokenId: token.id,
                    tokenName: token.name,
                    status: 'error',
                    message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：挑战${target.name}异常: ${errorMsg}${isStage1ForZ ? `，累计失败${zFailCountRef.value}/${MAX_Z_FAIL_TO_SWITCH}` : ''}，继续挑战下一个`,
                  })
                  queue.shift()
                  continue
                }
                await waitCommandDelay()
                // 阶段2 按 challengeCnt 降序优先，重排用 failCnt 升序维持稳定（用户给的第一阶段规则）
                if (isStage1ForZ) queue.sort((a, b) => a.failCnt - b.failCnt)
                else queue.sort((a, b) => b.challengeCnt - a.challengeCnt)
              }
            }
            return count
          }

          // 首轮循环挑战
          const zFailCountRef = { value: 0 }
          let challengeCount = 0
          if (isZToken) {
            // Z Token：阶段1 → 阶段2
            const queues = []
            // 阶段1若为空，直接跳阶段2
            if (stage1Queue.length > 0) {
              queues.push({ queue: stage1Queue, failCntParam: 5, isStage1ForZ: true })
            } else {
              logOperation('shidian', '篝火营地战斗', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'info',
                message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：阶段1无匹配对手，直接进入阶段2`,
              })
            }
            if (stage2Queue.length > 0) {
              queues.push({ queue: stage2Queue, failCntParam: null, isStage1ForZ: false })
            }
            if (queues.length > 0) {
              challengeCount = await runChallengeLoop(queues, 0, zFailCountRef)
            }
          } else {
            // 非 Z Token：单阶段
            if (nonZQueue.length > 0) {
              challengeCount = await runChallengeLoop(
                [{ queue: nonZQueue, failCntParam: null, isStage1ForZ: false }],
                0,
                zFailCountRef
              )
            }
          }

          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：循环挑战完成，共执行${challengeCount}次`,
          })

          // 刷新重拉对手（最多 2 次）
          let refreshRound = 0
          const maxRefreshRounds = 2
          while (!stopChallenge && challengeCount < maxChallenges && refreshRound < maxRefreshRounds) {
            // Z Token 阶段1累计失败已到上限 → 不再刷新
            if (isZToken && zFailCountRef.value >= MAX_Z_FAIL_TO_SWITCH && stage2Queue.length === 0) break

            refreshRound++
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：队列已打完，剩余${maxChallenges - challengeCount}次，重新拉取对手（第${refreshRound}次）`,
            })
            const refreshClubInfo = await executeWithRetry(
              () => tokenStore.sendMessageWithPromise(token.id, 'club_getinfo', {}),
              'club_getinfo',
              tokenIndex,
              token.name || token.id
            )
            const refreshDefenders = refreshClubInfo?.club?.oppoMap?.[oppoKey]?.defenders || {}
            const refreshList = buildDefenderList(refreshDefenders)

            const refreshQueues = []
            if (isZToken) {
              const q1 = buildStage1Queue(refreshList)
              const q2 = buildStage2Queue(refreshList)
              if (q1.length > 0) refreshQueues.push({ queue: q1, failCntParam: 5, isStage1ForZ: true })
              if (q2.length > 0) refreshQueues.push({ queue: q2, failCntParam: null, isStage1ForZ: false })
            } else {
              const q = buildNonZQueue(refreshList)
              if (q.length > 0) refreshQueues.push({ queue: q, failCntParam: null, isStage1ForZ: false })
            }
            if (refreshQueues.length === 0) {
              logOperation('shidian', '篝火营地战斗', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'warning',
                message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：未获取到可挑战的对手，停止挑战`,
              })
              break
            }

            const beforeCount = challengeCount
            challengeCount = await runChallengeLoop(refreshQueues, challengeCount, zFailCountRef)
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：第${refreshRound}次刷新后新增挑战${challengeCount - beforeCount}次`,
            })
            if (challengeCount === beforeCount) break
          }

          // 如果遇到"今日成功挑战次数已用完"，直接结束步骤5
          if (stopChallenge) {
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：今日成功挑战次数已用完，结束步骤5`
            })
          }
          // 循环结束后（打满当日10次或收到"今日挑战次数已用完"），执行club_getinfo + club_attackmonster
          else {
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：执行club_getinfo获取今日成功挑战次数`
            })
            
            const newClubInfo = await executeWithRetry(
              () => tokenStore.sendMessageWithPromise(token.id, 'club_getinfo', {}),
              'club_getinfo',
              tokenIndex,
              token.name || token.id
            )
            const newSiegeData = newClubInfo?.siege || {}
            const newAttackData = (newSiegeData.attackMap || {})[todayKey] || {}
            const aSuccessCntNow = newAttackData.aSuccessCnt || 0
            
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：aSuccessCnt=${aSuccessCntNow}，需要执行${3 - aSuccessCntNow}次club_attackmonster`
            })
            
            // 执行 3-aSuccessCntNow 次 club_attackmonster（带重试机制）
            const remainingChallenges = 3 - aSuccessCntNow
            if (remainingChallenges > 0) {
              for (let i = 0; i < remainingChallenges; i++) {
                const maxRetries = 3
                let success = false
                for (let retry = 0; retry < maxRetries && !success; retry++) {
                  try {
                    await tokenStore.sendMessageWithPromise(token.id, 'club_attackmonster', {
                      useItem: false,
                      teamSetParams: {
                        lordWeaponId: weaponId,
                        petUId: petUId,
                        battleTeam: battleTeam
                      }
                    })
                    logOperation('shidian', '篝火营地战斗', {
                      cardType: '俱乐部管理',
                      tokenId: token.id,
                      tokenName: token.name,
                      status: 'success',
                      message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：club_attackmonster成功 (${i + 1}/${remainingChallenges})`
                    })
                    success = true
                  } catch (e) {
                    const errMsg = e.message || String(e)
                    if (errMsg.includes('操作过快') && retry < maxRetries - 1) {
                      const retryDelay = 120000 // 2分钟
                      logOperation('shidian', '篝火营地战斗', {
                        cardType: '俱乐部管理',
                        tokenId: token.id,
                        tokenName: token.name,
                        status: 'warning',
                        message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：club_attackmonster操作过快，${retryDelay / 1000}秒后重试 (${retry + 1}/${maxRetries})`
                      })
                      await new Promise(resolve => setTimeout(resolve, retryDelay))
                    } else {
                      logOperation('shidian', '篝火营地战斗', {
                        cardType: '俱乐部管理',
                        tokenId: token.id,
                        tokenName: token.name,
                        status: 'warning',
                        message: `【序号${tokenIndex}】[${token.name || token.id}]步骤5：club_attackmonster失败: ${errMsg}`
                      })
                    }
                  }
                }
                await waitCommandDelay()
              }
            }
          }
        } else {
          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]跳过步骤3-5`
          })
        }

        // 周4额外操作：升级、领取奖励、抽奖
        if (dayOfWeek === 4) {
          // 执行club_upgradelevel，出错也继续
          try {
            await executeWithRetry(
              () => tokenStore.sendMessageWithPromise(token.id, 'club_upgradelevel', {}),
              'club_upgradelevel',
              tokenIndex,
              token.name || token.id
            )
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]周4：执行club_upgradelevel成功`
            })
          } catch (e) {
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]周4：执行club_upgradelevel失败，继续执行`
            })
          }
          await waitCommandDelay()

          // 执行club_claimlevelreward 1次，出错也继续
          try {
            await executeWithRetry(
              () => tokenStore.sendMessageWithPromise(token.id, 'club_claimlevelreward', {}),
              'club_claimlevelreward',
              tokenIndex,
              token.name || token.id
            )
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]周4：执行club_claimlevelreward成功`
            })
          } catch (e) {
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]周4：执行club_claimlevelreward失败，继续执行`
            })
          }
          await waitCommandDelay()

          // 执行club_draw 3次，出错跳过剩余
          for (let drawCount = 1; drawCount <= 3; drawCount++) {
            try {
              await executeWithRetry(
                () => tokenStore.sendMessageWithPromise(token.id, 'club_draw', {}),
                'club_draw',
                tokenIndex,
                token.name || token.id
              )
              logOperation('shidian', '篝火营地战斗', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'info',
                message: `【序号${tokenIndex}】[${token.name || token.id}]周4：执行club_draw第${drawCount}/3次成功`
              })
            } catch (e) {
              logOperation('shidian', '篝火营地战斗', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'warning',
                message: `【序号${tokenIndex}】[${token.name || token.id}]周4：执行club_draw第${drawCount}次失败，跳过剩余次数`
              })
              break
            }
            await waitCommandDelay()
          }
        }

        // 步骤7：执行club_getinfo获取完成任务和领取奖励情况，根据情况领取未领取任务奖励
        if (skipStep7) {
          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]步骤7：跳过步骤7`
          })
        } else {
          logOperation('shidian', '篝火营地战斗', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]步骤7：执行club_getinfo获取任务完成情况`
          })
          
          const finalClubInfo = await executeWithRetry(
            () => tokenStore.sendMessageWithPromise(token.id, 'club_getinfo', {}),
            'club_getinfo',
            tokenIndex,
            token.name || token.id
          )
        const finalSiegeData = finalClubInfo?.siege || {}
        const finalTaskProgress = finalSiegeData.taskProgress || {}
        const finalTaskClaimedMap = finalSiegeData.taskClaimedMap || {}
        
        logOperation('shidian', '篝火营地战斗', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'info',
          message: `【序号${tokenIndex}】[${token.name || token.id}]步骤7：taskProgress=${JSON.stringify(finalTaskProgress)}，taskClaimedMap=${JSON.stringify(finalTaskClaimedMap)}`
        })
        
        // 构建需要领取的confId列表
        // taskProgress中4对应confId 1，5-13一一对应confId 5-13
        // taskClaimedMap中1对应任务4，5-13一一对应
        const confIdsToClaim = []
        
        // 检查任务4（对应confId 1）
        if (finalTaskProgress[4] !== undefined && finalTaskProgress[4] !== 0) {
          // 任务4已完成，检查是否已领取（对应taskClaimedMap中的1）
          if (!finalTaskClaimedMap[1]) {
            confIdsToClaim.push(1)
          }
        }
        
        // 检查任务5-13（对应confId 5-13）
        for (let taskKey = 5; taskKey <= 13; taskKey++) {
          if (finalTaskProgress[taskKey] !== undefined && finalTaskProgress[taskKey] !== 0) {
            // 任务已完成，检查是否已领取（taskClaimedMap中key与taskKey一一对应）
            if (!finalTaskClaimedMap[taskKey]) {
              confIdsToClaim.push(taskKey)
            }
          }
        }
        
        logOperation('shidian', '篝火营地战斗', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'info',
          message: `【序号${tokenIndex}】[${token.name || token.id}]步骤7：需要领取的confId: [${confIdsToClaim.join(',')}]`
        })
        
        // 依次领取未领取的任务奖励
        for (const confId of confIdsToClaim) {
          try {
            await executeWithRetry(
              () => tokenStore.sendMessageWithPromise(token.id, 'club_taskclaim', { confId }),
              'club_taskclaim',
              tokenIndex,
              token.name || token.id
            )
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `【序号${tokenIndex}】[${token.name || token.id}]步骤7：领取confId=${confId}成功`
            })
          } catch (e) {
            logOperation('shidian', '篝火营地战斗', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]步骤7：领取confId=${confId}失败: ${e.message || e}`
            })
          }
          await waitCommandDelay()
        }
        }

        successTokens.push(tokenIndex)
        
        logOperation('shidian', '篝火营地战斗', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]篝火营地战斗成功（战力），队伍: ${JSON.stringify(battleTeam)}`
        })

        await connectionPool.release(token.id, true)
      } catch (error) {
        console.error(`[序号${tokenIndex}] ${token.name || token.id} 篝火营地战斗失败:`, error)
        logOperation('shidian', '篝火营地战斗', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]篝火营地战斗失败: ${error.message || error}`
        })
        try {
          await connectionPool.release(token.id, true)
        } catch (e) {}
      }
      
      await waitCommandDelay()
    }

    // 汇总记录成功的token序号
    if (successTokens.length > 0) {
      logOperation('shidian', '篝火营地战斗', {
        cardType: '俱乐部管理',
        status: 'success',
        message: `篝火营地战斗完成，成功Token序号: ${successTokens.join(',')}（共${successTokens.length}个）`
      })
    }

    message.success(`篝火营地战斗完成，成功${successTokens.length}/${targetTokens.length}个`)
  } catch (error) {
    console.error('篝火营地战斗失败:', error)
    logOperation('shidian', '篝火营地战斗', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `篝火营地战斗失败: ${error.message || error}`
    })
  } finally {
    isCampBattleRunning.value = false
    // 缓存持久保存，不再清空
  }
}

// 获取俱乐部团长
const handleGetLegionLeader = async () => {
  try {
    isGetLegionLeaderRunning.value = true
    message.info('开始获取俱乐部团长...')
    logOperation('shidian', '获取俱乐部团长', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始获取俱乐部团长...'
    })

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '获取俱乐部团长', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }

    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`找到${targetTokens.length}个Token（${rangeText}）`)

    const leaders = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = sortedTokens.value.findIndex(t => t.id === token.id) + 1

      try {
        const connected = await connectionPool.acquire(token.id)
        if (!connected) {
          logOperation('shidian', '获取俱乐部团长', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]连接失败，跳过`
          })
          continue
        }

        // 执行 role_getroleinfo 获取 roleId
        const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
        const roleId = roleInfo?.role?.roleId

        if (!roleId) {
          throw new Error('未获取到roleId')
        }

        // 执行 legion_getinfo 获取 leaderId 和俱乐部名称
        const legionInfo = await tokenStore.sendLegionGetInfo(token.id)
        const leaderId = legionInfo?.info?.leaderId
        const legionName = legionInfo?.info?.name || ''

        if (!leaderId) {
          throw new Error('未获取到leaderId')
        }

        // 判断是否是团长
        if (roleId === leaderId) {
          leaders.push({
            roleId: roleId,
            tokenIndex: tokenIndex,
            name: token.name || token.id,
            legionName: legionName
          })

          logOperation('shidian', '获取俱乐部团长', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]是团长，俱乐部: ${legionName}，roleId: ${roleId}`
          })
        } else {
          logOperation('shidian', '获取俱乐部团长', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]不是团长，跳过`
          })
        }

        await connectionPool.release(token.id, true)
      } catch (error) {
        console.error(`[序号${tokenIndex}] ${token.name || token.id} 获取团长失败:`, error)
        logOperation('shidian', '获取俱乐部团长', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]获取团长失败: ${error.message || error}`
        })
        try {
          await connectionPool.release(token.id, true)
        } catch (e) {}
      }

      await waitCommandDelay()
    }

    // 导出 CSV
    if (leaders.length > 0) {
      const csvContent = [
        '序号,Token名称,俱乐部名称,RoleId',
        ...leaders.map(l => `${l.tokenIndex},${l.name},${l.legionName},${l.roleId}`)
      ].join('\n')

      const blob = new Blob(['\uFEFF' + csvContent], { type: 'text/csv;charset=utf-8;' })
      const link = document.createElement('a')
      const url = URL.createObjectURL(blob)
      link.setAttribute('href', url)
      link.setAttribute('download', `俱乐部团长_${new Date().getTime()}.csv`)
      link.style.visibility = 'hidden'
      document.body.appendChild(link)
      link.click()
      document.body.removeChild(link)

      logOperation('shidian', '获取俱乐部团长', {
        cardType: '俱乐部管理',
        status: 'success',
        message: `获取俱乐部团长完成，找到${leaders.length}个团长，已导出CSV`
      })

      message.success(`获取俱乐部团长完成，找到${leaders.length}个团长，已导出CSV`)
    } else {
      logOperation('shidian', '获取俱乐部团长', {
        cardType: '俱乐部管理',
        status: 'info',
        message: '获取俱乐部团长完成，没有找到团长'
      })

      message.info('获取俱乐部团长完成，没有找到团长')
    }
  } catch (error) {
    console.error('获取俱乐部团长失败:', error)
    logOperation('shidian', '获取俱乐部团长', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `获取俱乐部团长失败: ${error.message || error}`
    })
  } finally {
    isGetLegionLeaderRunning.value = false
  }
}

// 天宫助威
const handleSaltroadCheer = async () => {
  if (!saltroadCheerLegionId.value) {
    message.warning('请输入军团 ID')
    return
  }

  try {
    isSaltroadCheerRunning.value = true
    message.info('开始天宫助威...')
    logOperation('shidian', '天宫助威', {
      cardType: '俱乐部管理',
      status: 'info',
      message: `开始天宫助威，军团ID: ${saltroadCheerLegionId.value}`
    })

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '天宫助威', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }

    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`找到${targetTokens.length}个Token（${rangeText}）`)

    let successCount = 0
    let failCount = 0
    const failedTokens = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = sortedTokens.value.findIndex(t => t.id === token.id) + 1

      try {
        const connected = await connectionPool.acquire(token.id)
        if (!connected) {
          logOperation('shidian', '天宫助威', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]连接失败，跳过`
          })
          failCount++
          failedTokens.push(token.name || token.id)
          continue
        }

        try {
          message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在助威...`)
          await tokenStore.sendSaltroadOutcheer(token.id, { legionId: parseInt(saltroadCheerLegionId.value) })
          logOperation('shidian', '天宫助威', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]助威成功`
          })
          successCount++
        } catch (error) {
          console.error(`[序号${tokenIndex}] ${token.name || token.id} 助威失败:`, error)
          logOperation('shidian', '天宫助威', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]助威失败: ${error.message || error}`
          })
          failCount++
          failedTokens.push(token.name || token.id)
        }

        await connectionPool.release(token.id, true)
      } catch (error) {
        console.error(`[序号${tokenIndex}] ${token.name || token.id} 助威失败:`, error)
        logOperation('shidian', '天宫助威', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]助威失败: ${error.message || error}`
        })
        failCount++
        failedTokens.push(token.name || token.id)
        try {
          await connectionPool.release(token.id, true)
        } catch (e) {}
      }

      await waitCommandDelay()
    }

    const failInfo = failedTokens.length > 0 ? `，失败token：${failedTokens.join('、')}` : ''
    logOperation('shidian', '天宫助威', {
      cardType: '俱乐部管理',
      status: failCount > 0 ? 'warning' : 'success',
      message: `天宫助威完成，成功${successCount}个，失败${failCount}个${failInfo}`
    })

    message.success(`天宫助威完成，成功${successCount}个，失败${failCount}个`)
  } catch (error) {
    console.error('天宫助威失败:', error)
    logOperation('shidian', '天宫助威', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `天宫助威失败: ${error.message || error}`
    })
  } finally {
    isSaltroadCheerRunning.value = false
  }
}

// 月赛助威
const handleWarguessCheer = async () => {
  if (!warguessCheerLegionId.value) {
    message.warning('请输入军团 ID')
    return
  }

  const legionIdNum = parseInt(warguessCheerLegionId.value)
  if (isNaN(legionIdNum)) {
    message.warning('军团 ID 必须是数字')
    return
  }

  try {
    isWarguessCheerRunning.value = true
    message.info('开始月赛助威...')
    logOperation('shidian', '月赛助威', {
      cardType: '俱乐部管理',
      status: 'info',
      message: `开始月赛助威，军团ID: ${legionIdNum}，guessCoin: 20`
    })

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '月赛助威', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }

    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`找到${targetTokens.length}个Token（${rangeText}）`)

    let successCount = 0
    let failCount = 0
    const failedTokens = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = sortedTokens.value.findIndex(t => t.id === token.id) + 1

      try {
        const connected = await connectionPool.acquire(token.id)
        if (!connected) {
          logOperation('shidian', '月赛助威', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]连接失败，跳过`
          })
          failCount++
          failedTokens.push(token.name || token.id)
          continue
        }

        try {
          // 1. 领取竞猜币
          try {
            message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在领取竞猜币...`)
            await tokenStore.sendWarGuessGetGuessCoinReward(token.id, {})
            await waitCommandDelay()
          } catch (error) {
            console.error(`[序号${tokenIndex}] ${token.name || token.id} 领取竞猜币失败:`, error)
            logOperation('shidian', '月赛助威', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `【序号${tokenIndex}】[${token.name || token.id}]领取竞猜币失败: ${error.message || error}`
            })
          }

          // 2. 助威
          message.info(`[序号${tokenIndex}] ${token.name || token.id} 正在助威...`)
          await tokenStore.sendWarGuessStartGuess(token.id, { legionId: legionIdNum, guessCoin: 20 })
          logOperation('shidian', '月赛助威', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]助威成功（legionId: ${legionIdNum}，guessCoin: 20）`
          })
          successCount++
        } catch (error) {
          console.error(`[序号${tokenIndex}] ${token.name || token.id} 助威失败:`, error)
          logOperation('shidian', '月赛助威', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'warning',
            message: `【序号${tokenIndex}】[${token.name || token.id}]助威失败: ${error.message || error}`
          })
          failCount++
          failedTokens.push(token.name || token.id)
        }

        await connectionPool.release(token.id, true)
      } catch (error) {
        console.error(`[序号${tokenIndex}] ${token.name || token.id} 助威失败:`, error)
        logOperation('shidian', '月赛助威', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `【序号${tokenIndex}】[${token.name || token.id}]助威失败: ${error.message || error}`
        })
        failCount++
        failedTokens.push(token.name || token.id)
        try {
          await connectionPool.release(token.id, true)
        } catch (e) {}
      }

      await waitCommandDelay()
    }

    const failInfo = failedTokens.length > 0 ? `，失败token：${failedTokens.join('、')}` : ''
    logOperation('shidian', '月赛助威', {
      cardType: '俱乐部管理',
      status: failCount > 0 ? 'warning' : 'success',
      message: `月赛助威完成，成功${successCount}个，失败${failCount}个${failInfo}`
    })

    message.success(`月赛助威完成，成功${successCount}个，失败${failCount}个`)
  } catch (error) {
    console.error('月赛助威失败:', error)
    logOperation('shidian', '月赛助威', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `月赛助威失败: ${error.message || error}`
    })
  } finally {
    isWarguessCheerRunning.value = false
  }
}

// 一键领取的 Token 序号，默认 13
const isLegacyHangupRunning = ref(false)
const isLegacyCollectRunning = ref(false)
const isLegacyClaimGiftRunning = ref(false)
const isAcceptGiftRunning = ref(false)
const isAutoAcceptGiftRunning = ref(false)
const isBatchAcceptGiftRunning = ref(false)
const isBatchLegacyHangupRunning = ref(false)
const isBatchLegacyBeginHangupRunning = ref(false)
const isExportLegacyDetailsRunning = ref(false)
const isExportClubInfoRunning = ref(false)
const isLegacyBookRunning = ref(false)
const isBatchLegacyBookRunning = ref(false)
const isRefreshLegacyInfoRunning = ref(false)
const isBatchRecruitWeekRunning = ref(false)
const isQuickSendLegacyRunning = ref(false)
const isQuickAcceptGiftRunning = ref(false)
const isGetFragmentCountRunning = ref(false)
const currentFragmentCount = ref(null)
const isBatchCollectPrivilegeRunning = ref(false)
const isBatchPetEggRunning = ref(false)
const isBatchPetBookRunning = ref(false)
const isCampSignupRunning = ref(false)
const isCampFightRunning = ref(false)
const isCampBattleRunning = ref(false)
const campSignupRange = ref(localStorage.getItem('campSignupRange') || '')
const isGetLegionLeaderRunning = ref(false)
const isSaltroadCheerRunning = ref(false)
const isWarguessCheerRunning = ref(false)
const legacyBookInfo = ref({
  books: {},
  storage: {}
})

// 一键接受礼物
const handleQuickAcceptGift = async () => {
  const connectedToken = tokenStore.gameTokens.find(t => tokenStore.getWebSocketStatus(t.id) === 'connected')
  
  if (!connectedToken) {
    message.warning('没有已连接的 Token')
    return
  }

  try {
    isQuickAcceptGiftRunning.value = true
    message.info(`开始一键接受礼物，Token: ${connectedToken.name || connectedToken.id}...`)
    logOperation('shidian', '一键接受礼物', {
      cardType: '俱乐部管理',
      tokenId: connectedToken.id,
      tokenName: connectedToken.name,
      status: 'info',
      message: `开始一键接受礼物`
    })

    for (let i = 0; i < 3; i++) {
      if (!isQuickAcceptGiftRunning.value) break

      try {
        await tokenStore.sendLegacyClaimGift(connectedToken.id, { targetId: legacyTargetId.value ? parseInt(legacyTargetId.value) : 111582820 })
        message.success(`[${connectedToken.name || connectedToken.id}] 第 ${i + 1}/3 次接受礼物成功`)
        logOperation('shidian', '一键接受礼物', {
          cardType: '俱乐部管理',
          tokenId: connectedToken.id,
          tokenName: connectedToken.name,
          status: 'success',
          message: `第 ${i + 1} 次接受礼物成功`
        })
      } catch (error) {
        console.error(`[${connectedToken.name || connectedToken.id}] 第 ${i + 1} 次接受礼物失败:`, error)
        message.error(`[${connectedToken.name || connectedToken.id}] 第 ${i + 1} 次接受礼物失败：${error.message || error}`)
        logOperation('shidian', '一键接受礼物', {
          cardType: '俱乐部管理',
          tokenId: connectedToken.id,
          tokenName: connectedToken.name,
          status: 'error',
          message: `第 ${i + 1} 次接受礼物失败：${error.message || error}`
        })
      }

      if (i < 2) {
        await new Promise(resolve => setTimeout(resolve, 10000))
      }
    }

    message.success('一键接受礼物完成，共执行 3 次')
    logOperation('shidian', '一键接受礼物', {
      cardType: '俱乐部管理',
      tokenId: connectedToken.id,
      tokenName: connectedToken.name,
      status: 'success',
      message: `【${connectedToken.name || connectedToken.id}】一键接受礼物完成，共执行 3 次`
    })
  } catch (error) {
    console.error('一键接受礼物失败:', error)
    message.error(`一键接受礼物失败：${error.message || error}`)
    logOperation('shidian', '一键接受礼物', {
      cardType: '俱乐部管理',
      tokenId: null,
      tokenName: null,
      status: 'error',
      message: `一键接受礼物失败：${error.message || error}`
    })
  } finally {
    isQuickAcceptGiftRunning.value = false
  }
}

// 获取残卷数量
const handleGetFragmentCount = async () => {
  const connectedToken = tokenStore.gameTokens.find(t => tokenStore.getWebSocketStatus(t.id) === 'connected')
  
  if (!connectedToken) {
    message.warning('没有已连接的 Token')
    return
  }

  try {
    isGetFragmentCountRunning.value = true
    message.info(`正在获取 ${connectedToken.name || connectedToken.id} 的功法残卷数量...`)
    
    const roleInfo = await tokenStore.sendGetRoleInfo(connectedToken.id)
    currentFragmentCount.value = roleInfo?.role?.items?.[37007]?.quantity || 0
    
    message.success(`${connectedToken.name || connectedToken.id} 功法残卷数量: ${currentFragmentCount.value}`)
    logOperation('shidian', '获取残卷数量', {
      cardType: '俱乐部管理',
      tokenId: connectedToken.id,
      tokenName: connectedToken.name,
      status: 'success',
      message: `功法残卷数量: ${currentFragmentCount.value}`
    })
  } catch (error) {
    console.error('获取残卷数量失败:', error)
    message.error(`获取残卷数量失败：${error.message || error}`)
    logOperation('shidian', '获取残卷数量', {
      cardType: '俱乐部管理',
      tokenId: null,
      tokenName: null,
      status: 'error',
      message: `获取残卷数量失败：${error.message || error}`
    })
  } finally {
    isGetFragmentCountRunning.value = false
  }
}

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

// 按token昵称排序的token列表（与页面显示顺序一致）
const sortedTokens = computed(() => {
  return [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })
})

// 是否有已连接的Token
const hasConnectedToken = computed(() => {
  return tokenStore.gameTokens.some(t => tokenStore.getWebSocketStatus(t.id) === 'connected')
})

// 初始化连接池管理器
const connectionPool = new ConnectionPoolManager(tokenStore, {
  maxConnections: 5,
  connectionTimeout: 3000,
  idleTimeout: 60000,
  queueTimeout: 120000,
  reconnectDelay: 1000,
  maxRetries: 3
})

// 组件卸载前清理连接池
onBeforeUnmount(async () => {
  try {
    await connectionPool.destroy()
    console.log('[ClubManagementCard] 连接池已清理')
  } catch (error) {
    console.error('[ClubManagementCard] 清理连接池失败:', error)
  }
})

const props = defineProps({
  selectedTokenId: {
    type: String,
    default: null
  },
  isRunning: {
    type: Boolean,
    default: false
  },
  hasClub: {
    type: Boolean,
    default: false
  },
  clubName: {
    type: String,
    default: '未加入'
  },
  memberCount: {
    type: Number,
    default: 0
  },
  clubPower: {
    type: [String, Number],
    default: 0
  },
  isSignedIn: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits([
  'refresh-club-info',
  'sign-in-club',
  'view-club-details',
  'batch-fetch-club-info',
  'handle-legion-tokens-input',
  'handle-legion-id-input',
  'join-legion'
])


const refreshClubInfo = () => {
  emit('refresh-club-info')
}

const signInClub = () => {
  emit('sign-in-club')
}

const viewClubDetails = () => {
  emit('view-club-details')
}

const batchFetchClubInfo = () => {
  emit('batch-fetch-club-info')
}

// 处理俱乐部执行范围输入
const handleLegionTokensInput = (value) => {
  legionTokens.value = value
  localStorage.setItem('clubLegionTokens', value)
  emit('handle-legion-tokens-input', value)
}

// 处理俱乐部ID输入
const handleLegionIdInput = (value) => {
  legionId.value = value
  emit('handle-legion-id-input', value)
}

// 处理赠送目标ID输入
const handleLegacyTargetIdInput = (value) => {
  legacyTargetId.value = value
}

// 处理密码输入
const handleLegacyPasswordInput = (value) => {
  legacyPassword.value = value
}

// 处理一键领取 Token 序号输入
const handleAutoAcceptGiftTokenIndexInput = (value) => {
  autoAcceptGiftTokenIndex.value = value
}

// 处理一键送功法目标ID输入
const handleQuickSendLegacyTargetIdInput = (value) => {
  quickSendLegacyTargetId.value = value
  localStorage.setItem('quickSendLegacyTargetId', value)
}

// 处理送功法次数输入
const handleQuickSendLegacyCountInput = (value) => {
  quickSendLegacyCount.value = value
}

// 一键送功法
const handleQuickSendLegacy = async () => {
  if (!quickSendLegacyTargetId.value) {
    message.warning('请输入接收目标ID')
    return
  }

  const connectedToken = tokenStore.gameTokens.find(t => tokenStore.getWebSocketStatus(t.id) === 'connected')
  
  if (!connectedToken) {
    message.warning('没有已连接的 Token')
    return
  }

  const sendCount = parseInt(quickSendLegacyCount.value) || 10

  try {
    isQuickSendLegacyRunning.value = true
    message.info(`开始一键送功法，目标: ${quickSendLegacyTargetId.value}，次数: ${sendCount}...`)

    logOperation('shidian', '一键送功法', {
      cardType: '俱乐部管理',
      tokenId: connectedToken.id,
      tokenName: connectedToken.name,
      status: 'info',
      message: `开始一键送功法，目标: ${quickSendLegacyTargetId.value}，次数: ${sendCount}`
    })

    try {
      await tokenStore.sendRoleCommitPassword(connectedToken.id, {
        password: legacyPassword.value ? parseInt(legacyPassword.value) : 946215
      })
      console.info(`[${connectedToken.name || connectedToken.id}] 提交密码成功`)
      await waitCommandDelay()
    } catch (error) {
      console.error(`[${connectedToken.name || connectedToken.id}] 提交密码失败:`, error)
    }

    for (let i = 0; i < sendCount; i++) {
      if (!isQuickSendLegacyRunning.value) break

      try {
        await tokenStore.sendLegacySendGift(connectedToken.id, {
          itemCnt: 9999,
          targetId: parseInt(quickSendLegacyTargetId.value),
          legacyUIds: []
        })

        message.success(`[${connectedToken.name || connectedToken.id}] 第 ${i + 1}/${sendCount} 次送功法成功`)
        logOperation('shidian', '一键送功法', {
          cardType: '俱乐部管理',
          tokenId: connectedToken.id,
          tokenName: connectedToken.name,
          status: 'success',
          message: `第 ${i + 1} 次送功法成功`
        })
      } catch (error) {
        console.error(`[${connectedToken.name || connectedToken.id}] 第 ${i + 1} 次送功法失败:`, error)
        message.error(`[${connectedToken.name || connectedToken.id}] 第 ${i + 1} 次送功法失败：${error.message || error}`)
        logOperation('shidian', '一键送功法', {
          cardType: '俱乐部管理',
          tokenId: connectedToken.id,
          tokenName: connectedToken.name,
          status: 'error',
          message: `第 ${i + 1} 次送功法失败：${error.message || error}`
        })
      }

      if (i < sendCount - 1) {
        await new Promise(resolve => setTimeout(resolve, 3000))
      }
    }

    message.success(`一键送功法完成，共执行 ${sendCount} 次`)
    logOperation('shidian', '一键送功法', {
      cardType: '俱乐部管理',
      tokenId: connectedToken.id,
      tokenName: connectedToken.name,
      status: 'success',
      message: `一键送功法完成，共执行 ${sendCount} 次`
    })
  } catch (error) {
    console.error('一键送功法失败:', error)
    message.error(`一键送功法失败：${error.message || error}`)
    logOperation('shidian', '一键送功法', {
      cardType: '俱乐部管理',
      tokenId: null,
      tokenName: null,
      status: 'error',
      message: `一键送功法失败：${error.message || error}`
    })
  } finally {
    isQuickSendLegacyRunning.value = false
  }
}

// 一键领取
const handleAutoAcceptGift = async () => {
  const tokenIndex = autoAcceptGiftTokenIndex.value ? parseInt(autoAcceptGiftTokenIndex.value) : 13
  
  try {
    isAutoAcceptGiftRunning.value = true
    message.info(`开始一键领取（序号${tokenIndex}）...`)
    
    const token = sortedTokens.value[tokenIndex - 1]
    
    if (!token) {
      message.warning(`序号${tokenIndex}的 Token 不存在`)
      return
    }
    
    message.info(`[${tokenIndex}] ${token.name || token.id} 正在连接...`)
    
    // 连接 token
    let retryCount = 0
    const maxRetries = 5
    let status = tokenStore.getWebSocketStatus(token.id)
    
    while (status !== 'connected' && retryCount < maxRetries) {
      tokenStore.selectToken(token.id, true)
      await waitCommandDelay()
      status = tokenStore.getWebSocketStatus(token.id)
      retryCount++
      
      if (status !== 'connected' && retryCount < maxRetries) {
        message.info(`[${tokenIndex}] 连接尝试 ${retryCount}/${maxRetries}...`)
      }
    }
    
    if (status !== 'connected') {
      message.warning(`[${tokenIndex}] ${token.name || token.id} 连接失败`)
      return
    }
    
    message.success(`[${tokenIndex}] ${token.name || token.id} 连接成功`)
    
    // 模拟点击接受礼物按钮（调用 legacy_acceptgift），执行 5 次，每次间隔 8 秒
    message.info(`[${tokenIndex}] ${token.name || token.id} 开始执行接受礼物，共 5 次，每次间隔 8 秒...`)
    
    let successCount = 0
    let failCount = 0
    
    for (let i = 0; i < 5; i++) {
      try {
        message.info(`[${tokenIndex}] ${token.name || token.id} - 第${i + 1}/5 次接受礼物...`)
        
        await tokenStore.sendLegacyAcceptGift(token.id, {})
        
        successCount++
        message.success(`[${tokenIndex}] ${token.name || token.id} - 第${i + 1}次接受礼物成功`)
        logOperation('shidian', '一键领取', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `第${i + 1}次接受礼物成功`
        })
      } catch (error) {
        failCount++
        console.error(`[${tokenIndex}] ${token.name || token.id} - 第${i + 1}次接受礼物失败:`, error)
        message.error(`[${tokenIndex}] ${token.name || token.id} - 第${i + 1}次接受礼物失败：${error.message || error}`)
        logOperation('shidian', '一键领取', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'error',
          message: `第${i + 1}次接受礼物失败：${error.message || error}`
        })
      }
      
      // 每次执行间隔 8 秒（最后一次不需要等待）
      if (i < 4) {
        message.info(`[${tokenIndex}] ${token.name || token.id} - 等待 8 秒后执行下一次...`)
        await new Promise(resolve => setTimeout(resolve, 8000))
      }
    }
    
    message.success(`[${tokenIndex}] ${token.name || token.id} - 一键领取完成，成功${successCount}次，失败${failCount}次`)
    logOperation('shidian', '一键领取', {
      cardType: '俱乐部管理',
      tokenId: token.id,
      tokenName: token.name,
      status: 'success',
      message: `一键领取完成，成功${successCount}次，失败${failCount}次`
    })
    
  } catch (error) {
    console.error('一键领取失败:', error)
    message.error(`一键领取失败：${error.message || error}`)
    logOperation('shidian', '一键领取', {
      cardType: '俱乐部管理',
      tokenId: null,
      tokenName: null,
      status: 'error',
      message: `一键领取失败：${error.message || error}`
    })
  } finally {
    isAutoAcceptGiftRunning.value = false
  }
}

// 批量加入俱乐部（使用连接池，支持执行范围）
const joinLegion = async () => {
  try {
    isAcceptGiftRunning.value = true
    
    // 解析执行范围
    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    
    // 获取目标 Token 列表（根据执行范围过滤）
    const targetTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)
    
    if (targetTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到 Token`)
      isAcceptGiftRunning.value = false
      return
    }
    
    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`开始批量加入俱乐部（${rangeText}），共${targetTokens.length}个 Token...`)
    console.log(`[批量加入俱乐部] 执行范围：${legionTokens.value || '全部'}，目标 Token 数量：${targetTokens.length}`)
    console.log(`[批量加入俱乐部] 目标 Token:`, targetTokens.map(t => `${t.id}(${t.name || ''})`))
    
    // 使用连接池的批量操作功能
    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          console.log(`[批量加入俱乐部] [${getTokenIndex(token)}/${targetTokens.length}] 开始处理 ${token.name || token.id}`)
          
          // 根据昵称关键字确定俱乐部ID
          const tokenName = token.name || ''
          let clubId = null
          let clubSource = ''
          
          // 输入框参数为"00"时，查找昵称包含"蟠桃"的token
          if (legionId.value === '00') {
            if (tokenName.includes('蟠桃')) {
              clubId = 2781636
              clubSource = '蟠桃(00)'
            }
            // 不包含"蟠桃"则跳过
          } else if (tokenName.includes('锦衣')) {
            clubId = 2781636
            clubSource = '锦衣'
          } else if (tokenName.includes('空山')) {
            clubId = 6482066
            clubSource = '空山'
          } else if (tokenName.includes('天气')) {
            clubId = 7413993
            clubSource = '天气'
          } else if (tokenName.includes('明月')) {
            clubId = 7414003
            clubSource = '明月'
          } else if (tokenName.includes('海上')) {
            clubId = 7868741
            clubSource = '海上'
          } else if (tokenName.includes('天涯')) {
            clubId = 7414003
            clubSource = '天涯'
          } else if (legionId.value) {
            clubId = parseInt(legionId.value)
            clubSource = '输入框'
          }
          
          // 没有匹配到任何俱乐部ID，跳过
          if (!clubId) {
            const skipMsg = `${token.name || token.id} 昵称未匹配关键字且输入框无参数，跳过`
            console.warn(`[批量加入俱乐部] ${skipMsg}`)
            message.warning(skipMsg)
            
            const tokenIndex = getTokenIndex(token)
            logOperation('shidian', '加入俱乐部', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `【序号${tokenIndex}】[${token.name || token.id}]${skipMsg.replace(`${token.name || token.id} `, '')}`
            })
            
            return { success: false, status: 'skip', message: skipMsg }
          }
          
          console.log(`[批量加入俱乐部] ${token.name || token.id} 使用俱乐部ID ${clubId}（来源：${clubSource}）`)
          
          // 使用 sendMessageWithPromise 获取响应
          const response = await tokenStore.sendMessageWithPromise(
            token.id, 
            'legion_applyjoin', 
            { legionId: clubId },
            5000
          )
          
          let successMsg = ''
          let resultStatus = 'success'
          
          // 检查响应结果
          if (response && response.code !== undefined) {
            if (response.code === 0) {
              successMsg = `${token.name || token.id} 成功申请加入俱乐部 ${clubId}（来源：${clubSource}）`
              message.success(successMsg)
            } else if (response.msg && response.msg.includes('已经加入')) {
              successMsg = `${token.name || token.id} 已经加入俱乐部 ${clubId}`
              message.info(successMsg)
              resultStatus = 'info'
            } else if (response.msg && response.msg.includes('未找到俱乐部')) {
              successMsg = `${token.name || token.id} 加入失败：未找到俱乐部 ${clubId}`
              message.error(successMsg)
              resultStatus = 'error'
            } else {
              successMsg = `${token.name || token.id} 加入俱乐部失败：${response.msg || '未知错误'}`
              message.error(successMsg)
              resultStatus = 'error'
            }
          } else {
            successMsg = `${token.name || token.id} 已申请加入俱乐部 ${clubId}（来源：${clubSource}）`
            message.success(successMsg)
          }
          
          // 记录操作日志
          const tokenIndex = getTokenIndex(token)
          logOperation('shidian', '加入俱乐部', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: resultStatus,
            message: `【序号${tokenIndex}】[${token.name || token.id}]${successMsg.replace(`${token.name || token.id} `, '')}`
          })
          
          return { 
            success: resultStatus !== 'error', 
            status: resultStatus,
            message: successMsg
          }
        } catch (error) {
          const errorMsg = `${token.name || token.id}: 加入失败 - ${error.message || '未知错误'}`
          console.error(`[批量加入俱乐部] [${getTokenIndex(token)}]`, errorMsg)
          message.error(errorMsg)
          
          // 记录操作日志
          const tokenIndex = getTokenIndex(token)
          logOperation('shidian', '加入俱乐部', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `【序号${tokenIndex}】[${token.name || token.id}]加入俱乐部失败：${error.message || '未知错误'}`
          })
          
          return { success: false, error: error.message }
        }
      },
      {
        batchSize: 1,
        delayBetween: 1000,
        keepConnections: false,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            console.log(`[批量加入俱乐部] 正在处理第 ${progress.batchIndex} 批（共 ${progress.totalBatches} 批）`)
          } else if (progress.type === 'token-start') {
            console.log(`[批量加入俱乐部] [${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            console.log(`[批量加入俱乐部] [${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              console.warn(`[批量加入俱乐部] [${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              console.error(`[批量加入俱乐部] [${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )
    
    // 汇总统计结果
    const successCount = results.filter(r => r.success).length
    const errorCount = results.filter(r => !r.success).length
    const failedTokens = results.filter(r => !r.success).map(r => r.token?.name || r.token?.id || '未知')

    let summaryMsg = `批量加入俱乐部完成，成功${successCount}个，失败${errorCount}个`
    if (failedTokens.length > 0) {
      summaryMsg += `，失败token：${failedTokens.join('、')}`
    }

    message.success(summaryMsg)
    console.log(`[批量加入俱乐部] 完成 - 成功：${successCount}, 失败：${errorCount}`)
  } catch (error) {
    console.error('[批量加入俱乐部] 失败:', error)
    message.error('批量加入俱乐部失败：' + (error.message || '未知错误'))
  } finally {
    isAcceptGiftRunning.value = false
  }
}

// 解析Token范围（如果为空则返回null，表示执行全部）
// 支持两种输入方式：
// 1. 逗号分隔：1,2,3 -> [1, 2, 3]
// 2. 范围：1-3 -> [1, 2, 3]
// 3. 混合使用：1,3-5 -> [1, 3, 4, 5] 或 1-3,5 -> [1, 2, 3, 5]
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

// 获取目标Token列表（根据执行范围或全部）
const getTargetTokens = (tokenIndices) => {
  const tokens = sortedTokens.value // 使用排序后的token列表（与页面显示顺序一致）
  if (tokens.length === 0) {
    return []
  }
  
  // 如果tokenIndices为null，返回所有token（已按sortedTokens顺序排序）
  if (tokenIndices === null) {
    return tokens // sortedTokens已经是按名称排序的
  }
  
  // 否则根据索引范围返回指定token（按sortedTokens中的序号排序）
  return tokenIndices
    .map(index => {
      const arrayIndex = index - 1
      const token = tokens[arrayIndex]
      return token ? { token, index } : null
    })
    .filter(item => item !== null)
    .sort((a, b) => a.index - b.index)
    .map(item => item.token)
}

// 功法挂机（单个）
const handleLegacyHangup = async () => {
  if (!props.selectedTokenId) {
    message.warning('请先选择Token')
    return
  }
  
  const token = tokenStore.gameTokens.find(t => t.id === props.selectedTokenId)
  if (!token) {
    message.error('Token不存在')
    return
  }
  
  try {
    isLegacyHangupRunning.value = true
    
    // 检查连接状态
    let status = tokenStore.getWebSocketStatus(token.id)
    
    // 如果未连接，尝试连接（最多5次）
    if (status !== 'connected') {
      message.info('Token未连接，正在尝试连接...')
      
      let retryCount = 0
      const maxRetries = 5
      
      while (status !== 'connected' && retryCount < maxRetries) {
        // 模拟点击token昵称（选择并连接token）
        tokenStore.selectToken(token.id, true)
        
        // 等待执行间隔
        await waitCommandDelay()
        
        // 检查连接状态
        status = tokenStore.getWebSocketStatus(token.id)
        retryCount++
        
        if (status !== 'connected') {
          message.info(`连接尝试 ${retryCount}/${maxRetries}...`)
        }
      }
      
      // 如果仍未连接，提示错误
      if (status !== 'connected') {
        message.error('连接失败，请手动连接Token后再试')
        return
      }
      
      message.success('Token连接成功')
    }
    
    // 执行领取挂机命令
    message.info('正在领取功法挂机奖励...')
    
    try {
      // 执行命令前等待执行间隔
      await waitCommandDelay()
      const res = await tokenStore.sendMessageWithPromise(
        token.id,
        'legacy_claimhangup',
        {},
        5000
      )
      
      // 检查响应结果
      console.log('功法挂机响应:', res)
      
      // 检查是否有错误码
      if (res && res.code !== undefined && res.code !== 0) {
        const errorMsg = res.msg || res.message || `错误码: ${res.code}`
        console.error('功法挂机失败 - 错误码:', res.code, '错误信息:', errorMsg)
        message.error(`功法挂机失败: ${errorMsg} (错误码: ${res.code})`)
        return
      }
      
      // 检查响应数据
      if (!res) {
        console.error('功法挂机失败 - 响应为空')
        message.error('功法挂机失败: 服务器未返回响应')
        return
      }
      
      // 检查是否成功领取
      if (res.reward && res.reward.length > 0) {
        const rewardInfo = res.reward.map(r => {
          // 如果奖励是功法残卷（itemId: 37007），显示为"功法残卷"
          const itemName = (r.itemId === 37007 || r.id === 37007) ? '功法残卷' : (r.name || '未知')
          return `${itemName} x${r.value || r.count || 0}`
        }).join(', ')
        console.log('功法挂机成功 - 奖励:', rewardInfo)
        message.success(`功法挂机奖励领取成功: ${rewardInfo}`)
        const tokenIndex = getTokenIndex(token)
      logOperation('shidian', '功法挂机', {
        cardType: '俱乐部管理',
        tokenId: token.id,
        tokenName: token.name,
        status: 'success',
        message: `【序号${tokenIndex}】[${token.name || token.id}]功法挂机奖励领取成功: ${rewardInfo}`
      })
      } else if (res.role && res.role.items) {
        // 检查是否有物品更新
        const item37007 = res.role.items[37007]
        if (item37007) {
          console.log('功法挂机成功 - 功法残卷数量:', item37007.quantity)
          message.success(`功法挂机奖励领取成功，功法残卷: ${item37007.quantity}`)
          const tokenIndex = getTokenIndex(token)
          logOperation('shidian', '功法挂机', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]功法挂机奖励领取成功，功法残卷: ${item37007.quantity}`
          })
        } else {
          console.log('功法挂机成功 - 但无奖励信息')
          message.success('功法挂机奖励领取成功')
          const tokenIndex = getTokenIndex(token)
          logOperation('shidian', '功法挂机', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${tokenIndex}】[${token.name || token.id}]功法挂机奖励领取成功`
          })
        }
      } else {
        console.log('功法挂机成功 - 但响应格式异常:', res)
        message.success('功法挂机奖励领取成功')
        const tokenIndex = getTokenIndex(token)
        logOperation('shidian', '功法挂机', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]功法挂机奖励领取成功`
        })
      }
      
      // 刷新角色信息
      await tokenStore.sendGameMessage(token.id, 'role_getroleinfo', {})
    } catch (error) {
      console.error('功法挂机失败 - 异常详情:', {
        error,
        message: error.message,
        stack: error.stack,
        response: error.response || error.data
      })
      
      // 检查错误类型
      let errorMessage = '未知错误'
      
      if (error.message) {
        errorMessage = error.message
      } else if (error.code) {
        errorMessage = `错误码: ${error.code}`
        if (error.msg) {
          errorMessage += ` - ${error.msg}`
        }
      } else if (error.response) {
        errorMessage = `响应错误: ${JSON.stringify(error.response)}`
      } else if (typeof error === 'string') {
        errorMessage = error
      }
      
      // 常见错误提示
      if (errorMessage.includes('timeout') || errorMessage.includes('超时')) {
        errorMessage = '请求超时，请检查网络连接'
      } else if (errorMessage.includes('未连接') || errorMessage.includes('disconnected')) {
        errorMessage = 'WebSocket未连接，请先连接Token'
      } else if (errorMessage.includes('已领取') || errorMessage.includes('already')) {
        errorMessage = '今日已领取功法挂机奖励'
      } else if (errorMessage.includes('没有') || errorMessage.includes('不足')) {
        errorMessage = '没有可领取的功法挂机奖励'
      }
      
      message.error(`功法挂机失败: ${errorMessage}`)
      const tokenIndex = getTokenIndex(token)
      logOperation('shidian', '功法挂机', {
        cardType: '俱乐部管理',
        tokenId: token.id,
        tokenName: token.name,
        status: 'error',
        message: `【序号${tokenIndex}】[${token.name || token.id}]功法挂机失败: ${errorMessage}`
      })
    } finally {
      isLegacyHangupRunning.value = false
    }
  } catch (error) {
    console.error('功法挂机失败 - 外层异常:', error)
    message.error('功法挂机失败: ' + (error.message || '未知错误'))
    const tokenIndex = token ? getTokenIndex(token) : '?'
    logOperation('shidian', '功法挂机', {
      cardType: '俱乐部管理',
      tokenId: token?.id,
      tokenName: token?.name,
      status: 'error',
      message: `【序号${tokenIndex}】[${token?.name || '未知'}]功法挂机失败: ${error.message || '未知错误'}`
    })
    isLegacyHangupRunning.value = false
  }
}

// 批量功法挂机
const handleBatchLegacyHangup = async () => {
  const tokens = sortedTokens.value
  if (tokens.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  // 解析执行范围
  const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
  // 获取目标Token列表（根据执行范围过滤）
  const targetTokens = connectionPool.getTargetTokens(tokens, tokenIndices)
  
  if (targetTokens.length === 0) {
    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.warning(`执行范围${rangeText}内没有找到Token`)
    return
  }
  
  const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
  message.info(`开始批量功法挂机（${rangeText}），共${targetTokens.length}个Token，按序号顺序执行...`)
  
  try {
    isLegacyHangupRunning.value = true
    
    // 使用连接池的批量操作功能
    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          const res = await tokenStore.sendMessageWithPromise(
            token.id,
            'legacy_claimhangup',
            {},
            5000
          )
          
          console.log(`[${getTokenIndex(token)}] 功法挂机响应:`, res)
          
          if (res && res.code !== undefined && res.code !== 0) {
            const errorMsg = res.msg || res.message || `错误码: ${res.code}`
            console.error(`[${getTokenIndex(token)}] 功法挂机失败 - 错误码:`, res.code, '错误信息:', errorMsg)
            message.error(`[${getTokenIndex(token)}] ${token.name || token.id}: ${errorMsg} (错误码: ${res.code})`)
            logOperation('shidian', '批量功法挂机', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'error',
              message: `${errorMsg} (错误码: ${res.code})`
            })
            return { success: false, error: errorMsg }
          }
          
          if (!res) {
            console.error(`[${getTokenIndex(token)}] 功法挂机失败 - 响应为空`)
            message.error(`[${getTokenIndex(token)}] ${token.name || token.id}: 服务器未返回响应`)
            logOperation('shidian', '批量功法挂机', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'error',
              message: `服务器未返回响应`
            })
            return { success: false, error: '服务器未返回响应' }
          }
          
          let successMsg = `[${getTokenIndex(token)}] ${token.name || token.id} 功法挂机奖励领取成功`
          if (res.reward && res.reward.length > 0) {
            const rewardInfo = res.reward.map(r => {
              const itemName = (r.itemId === 37007 || r.id === 37007) ? '功法残卷' : (r.name || '未知')
              return `${itemName} x${r.value || r.count || 0}`
            }).join(', ')
            successMsg += `: ${rewardInfo}`
          } else if (res.role && res.role.items && res.role.items[37007]) {
            const item37007 = res.role.items[37007]
            successMsg += `，功法残卷: ${item37007.quantity}`
          }
          
          await tokenStore.sendGameMessage(token.id, 'role_getroleinfo', {})
          
          message.success(successMsg)
          logOperation('shidian', '批量功法挂机', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: successMsg.replace(`[${getTokenIndex(token)}] `, '')
          })
          
          return { success: true, result: res }
        } catch (error) {
          console.error(`[${getTokenIndex(token)}] 功法挂机失败 - 异常详情:`, {
            token: token.name || token.id,
            error,
            message: error.message,
            stack: error.stack,
            response: error.response || error.data
          })
          
          let errorMessage = '未知错误'
          
          if (error.message) {
            errorMessage = error.message
          } else if (error.code) {
            errorMessage = `错误码: ${error.code}`
            if (error.msg) {
              errorMessage += ` - ${error.msg}`
            }
          } else if (error.response) {
            errorMessage = `响应错误: ${JSON.stringify(error.response)}`
          } else if (typeof error === 'string') {
            errorMessage = error
          }
          
          if (errorMessage.includes('timeout') || errorMessage.includes('超时')) {
            errorMessage = '请求超时，请检查网络连接'
          } else if (errorMessage.includes('未连接') || errorMessage.includes('disconnected')) {
            errorMessage = 'WebSocket未连接'
          } else if (errorMessage.includes('已领取') || errorMessage.includes('already')) {
            errorMessage = '今日已领取功法挂机奖励'
          } else if (errorMessage.includes('没有') || errorMessage.includes('不足')) {
            errorMessage = '没有可领取的功法挂机奖励'
          }
          
          message.error(`[${getTokenIndex(token)}] ${token.name || token.id}: ${errorMessage}`)
          logOperation('shidian', '批量功法挂机', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `${errorMessage}`
          })
          
          return { success: false, error: errorMessage }
        }
      },
      {
        batchSize: 20,
        delayBetween: 500,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`[${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`[${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )
    
    message.success('批量功法挂机完成')
    logOperation('shidian', '批量功法挂机', {
      cardType: '俱乐部管理',
      status: 'success',
      message: '批量功法挂机完成'
    })
  } catch (error) {
    console.error('批量功法挂机失败:', error)
    message.error('批量功法挂机失败')
  } finally {
    isLegacyHangupRunning.value = false
  }
}

// 收集功法（单个）
const handleLegacyCollect = async () => {
  if (!props.selectedTokenId) {
    message.warning('请先选择Token')
    return
  }
  
  const token = tokenStore.gameTokens.find(t => t.id === props.selectedTokenId)
  if (!token) {
    message.error('Token不存在')
    return
  }
  
  try {
    isLegacyCollectRunning.value = true
    
    // 检查连接状态
    let status = tokenStore.getWebSocketStatus(token.id)
    
    // 如果未连接，尝试连接（最多5次）
    if (status !== 'connected') {
      message.info('Token未连接，正在尝试连接...')
      
      let retryCount = 0
      const maxRetries = 5
      
      while (status !== 'connected' && retryCount < maxRetries) {
        tokenStore.selectToken(token.id, true)
        await waitCommandDelay()
        status = tokenStore.getWebSocketStatus(token.id)
        retryCount++
        
        if (status !== 'connected' && retryCount < maxRetries) {
          message.info(`连接尝试 ${retryCount}/${maxRetries}...`)
        }
      }
      
      if (status !== 'connected') {
        message.error('连接失败，请手动连接Token后再试')
        return
      }
      
      message.success('Token连接成功')
    }
    
    // 1. 使用 role_getroleinfo 获取 items:37007 数量
    message.info('正在获取功法残卷数量...')
    await waitCommandDelay()
    const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
    const legacyFragmentCount = roleInfo?.role?.items?.[37007]?.quantity || 0
    
    if (legacyFragmentCount === 0) {
      message.warning('功法残卷数量为0，无法收集')
      return
    }
    
    console.log(`功法残卷数量: ${legacyFragmentCount}`)
    message.success(`获取到功法残卷数量: ${legacyFragmentCount}`)
    
    // 2. 使用 role_commitpassword 命令
    message.info('正在提交密码...')
    try {
      await waitCommandDelay()
      await tokenStore.sendRoleCommitPassword(token.id, {
        password: legacyPassword.value ? parseInt(legacyPassword.value) : 946215
      })
      message.success('密码提交成功')
      
      // 提交密码后需要等待一段时间使其生效
      await waitCommandDelay()
    } catch (error) {
      console.error('提交密码失败:', error)
      message.warning('提交密码失败，但继续执行')
    }
    
    // 3. 使用 legacy_sendgift 命令，itemCnt 设为获取的 items:37007 数量
    message.info(`正在赠送功法残卷，数量: ${legacyFragmentCount}...`)
    try {
      await waitCommandDelay()
      const giftRes = await tokenStore.sendLegacySendGift(token.id, {
        itemCnt: legacyFragmentCount,
        targetId: legacyTargetId.value ? parseInt(legacyTargetId.value) : 111582820
      })
      
      console.log('赠送功法残卷响应:', giftRes)
      
      if (giftRes && giftRes.code !== undefined && giftRes.code !== 0) {
        const errorMsg = giftRes.msg || giftRes.message || `错误码: ${giftRes.code}`
        message.error(`收集功法失败: ${errorMsg} (错误码: ${giftRes.code})`)
        return
      }
      
      message.success(`收集功法成功，已赠送 ${legacyFragmentCount} 个功法残卷`)
    } catch (error) {
      console.error('赠送功法残卷失败:', error)
      let errorMessage = error.message || '未知错误'
      
      if (errorMessage.includes('timeout') || errorMessage.includes('超时')) {
        errorMessage = '请求超时，请检查网络连接'
      } else if (errorMessage.includes('未连接') || errorMessage.includes('disconnected')) {
        errorMessage = 'WebSocket未连接，请先连接Token'
      }
      
      message.error(`收集功法失败: ${errorMessage}`)
    }
  } catch (error) {
    console.error('收集功法失败:', error)
    message.error('收集功法失败: ' + (error.message || '未知错误'))
  } finally {
    isLegacyCollectRunning.value = false
  }
}

// 批量收集功法
const handleBatchLegacyCollect = async () => {
  // 查找标签为"功法"的token（通过remark字段判断）
  // 支持格式：包含"功法"的remark，如"殿0 功法"、"功法"等
  const allLegacyTokens = sortedTokens.value.filter(t => {
    if (!t.remark) return false
    const remark = t.remark.trim()
    // 检查是否包含"功法"
    return remark.includes('功法')
  })
  
  // 调试信息：显示所有token的remark
  console.log('所有Token的remark:', sortedTokens.value.map(t => ({
    id: t.id,
    name: t.name,
    remark: t.remark || '(无)'
  })))
  console.log('找到的功法Token:', allLegacyTokens.map(t => ({
    id: t.id,
    name: t.name,
    remark: t.remark
  })))
  
  if (allLegacyTokens.length === 0) {
    const allRemarks = sortedTokens.value.map(t => t.remark || '(无)').join(', ')
    message.warning(`没有找到标签为"功法"的Token。当前所有Token的标签: ${allRemarks}`)
    return
  }
  
  try {
    isLegacyCollectRunning.value = true
    message.info(`开始批量收集功法，找到${allLegacyTokens.length}个标签为"功法"的Token...`)
    
    // 使用连接池的批量操作功能
    const results = await connectionPool.batchOperate(
      allLegacyTokens,
      async (token, globalIndex) => {
        try {
          message.info(`[${getTokenIndex(token)}] ${token.name || token.id} 正在获取功法残卷数量...`)
          const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
          const legacyFragmentCount = roleInfo?.role?.items?.[37007]?.quantity || 0
          
          if (legacyFragmentCount === 0) {
            message.warning(`[${getTokenIndex(token)}] ${token.name || token.id}: 功法残卷数量为0，跳过`)
            logOperation('shidian', '批量收集功法', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'info',
              message: `功法残卷数量为0，跳过`
            })
            return { collected: false, fragmentCount: 0 }
          }
          
          console.log(`[${getTokenIndex(token)}] ${token.name || token.id} 功法残卷数量: ${legacyFragmentCount}`)
          
          try {
            await tokenStore.sendRoleCommitPassword(token.id, {})
          } catch (error) {
            console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 提交密码失败:`, error)
          }
          
          try {
            message.info(`[${getTokenIndex(token)}] ${token.name || token.id} 正在赠送功法残卷，数量: ${legacyFragmentCount}...`)
            const giftRes = await tokenStore.sendLegacySendGift(token.id, {
              itemCnt: legacyFragmentCount
            })
            
            if (giftRes && giftRes.code !== undefined && giftRes.code !== 0) {
              const errorMsg = giftRes.msg || giftRes.message || `错误码: ${giftRes.code}`
              message.error(`[${getTokenIndex(token)}] ${token.name || token.id}: ${errorMsg}`)
              logOperation('shidian', '批量收集功法', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `收集功法失败: ${errorMsg}`
              })
              return { collected: false, error: errorMsg }
            }
            
            message.success(`[${getTokenIndex(token)}] ${token.name || token.id}: 收集功法成功，已赠送 ${legacyFragmentCount} 个功法残卷`)
            logOperation('shidian', '批量收集功法', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'success',
              message: `收集功法成功，已赠送 ${legacyFragmentCount} 个功法残卷`
            })
            return { collected: true, fragmentCount: legacyFragmentCount }
          } catch (error) {
            console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 赠送功法残卷失败:`, error)
            message.error(`[${getTokenIndex(token)}] ${token.name || token.id}: 赠送失败 - ${error.message || '未知错误'}`)
            logOperation('shidian', '批量收集功法', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'error',
              message: `赠送功法失败: ${error.message || '未知错误'}`
            })
            return { collected: false, error: error.message || '未知错误' }
          }
        } catch (error) {
          console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 收集功法失败:`, error)
          message.error(`[${getTokenIndex(token)}] ${token.name || token.id}: 收集功法失败`)
          logOperation('shidian', '批量收集功法', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `收集功法失败: ${error.message || '未知错误'}`
          })
          return { collected: false, error: error.message || '未知错误' }
        }
      },
      {
        batchSize: 20,
        delayBetween: 500,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`[${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`[${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )
    
    message.success('批量收集功法完成')
  } catch (error) {
    console.error('批量收集功法失败:', error)
    message.error('批量收集功法失败')
  } finally {
    isLegacyCollectRunning.value = false
  }
}

// 批量赠送功法
const handleBatchLegacyClaimGift = async () => {
  try {
    isLegacyClaimGiftRunning.value = true
    message.info('开始批量赠送功法...')
    logOperation('shidian', '批量赠送功法', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始批量赠送功法...'
    })

    // 解析执行范围
    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    
    // 获取目标Token列表（根据执行范围过滤）
    const legacyTokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (legacyTokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '批量赠送功法', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }
    
    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`找到${legacyTokens.length}个Token（${rangeText}）`)
    logOperation('shidian', '批量赠送功法', {
      cardType: '俱乐部管理',
      status: 'info',
      message: `找到${legacyTokens.length}个Token（${rangeText}）`
    })

    // 使用连接池的批量操作功能
    const results = await connectionPool.batchOperate(
      legacyTokens,
      async (token, globalIndex) => {
        const tokenIndex = getTokenIndex(token)
        
        // 执行领取功法操作
        await tokenStore.sendLegacyClaimHangup(token.id, {})
        logOperation('shidian', '批量赠送功法', {
          cardType: '俱乐部管理',
          tokenId: token.id,
          tokenName: token.name,
          status: 'success',
          message: `【序号${tokenIndex}】[${token.name || token.id}]收集功法成功`
        })
        await waitCommandDelay()

        let legacyFragmentCount = 0
        try {
          const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
          legacyFragmentCount = roleInfo?.role?.items?.[37007]?.quantity || 0
          console.info(`[${getTokenIndex(token)}] ${token.name || token.id} 当前功法残卷数量: ${legacyFragmentCount}`)
        } catch (error) {
          console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 获取角色信息失败:`, error)
        }

        if (legacyFragmentCount < 100) {
          console.info(`[${getTokenIndex(token)}] ${token.name || token.id} 功法残卷数量(${legacyFragmentCount})小于100，跳过收集功法按钮`)
          logOperation('shidian', '批量赠送功法', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]功法残卷数量(${legacyFragmentCount})小于100，跳过收集功法按钮`
          })
          return { collected: true, sentGift: false, fragmentCount: legacyFragmentCount }
        }

        if (legacyFragmentCount > 0) {
          const sendCount = legacyFragmentCount > 9999 ? 9999 : legacyFragmentCount
          
          try {
            await tokenStore.sendRoleCommitPassword(token.id, {
              password: legacyPassword.value ? parseInt(legacyPassword.value) : 946215
            })
            console.info(`[${getTokenIndex(token)}] ${token.name || token.id} 提交密码成功`)
            
            // 提交密码后需要等待一段时间使其生效
            await waitCommandDelay()
          } catch (error) {
            console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 提交密码失败:`, error)
            console.info(`[${getTokenIndex(token)}] ${token.name || token.id} 提交密码失败，但继续执行`)
          }
          
          try {
            const giftRes = await tokenStore.sendLegacySendGift(token.id, {
              itemCnt: sendCount,
              targetId: legacyTargetId.value ? parseInt(legacyTargetId.value) : 111582820,
              legacyUIds: []
            })
            
            if (giftRes && giftRes.code !== undefined && giftRes.code !== 0) {
              const errorMsg = giftRes.msg || giftRes.message || `错误码: ${giftRes.code}`
              console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 赠送功法残卷失败: ${errorMsg}`)
              logOperation('shidian', '批量赠送功法', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'error',
                message: `【序号${tokenIndex}】[${token.name || token.id}]赠送功法残卷失败: ${errorMsg}`
              })
              return { collected: true, sentGift: false, fragmentCount: legacyFragmentCount, error: errorMsg }
            } else {
              console.info(`[${getTokenIndex(token)}] ${token.name || token.id} 模拟点击收集功法按钮完成，已赠送 ${sendCount} 个功法残卷`)
              logOperation('shidian', '批量赠送功法', {
                cardType: '俱乐部管理',
                tokenId: token.id,
                tokenName: token.name,
                status: 'success',
                message: `【序号${tokenIndex}】[${token.name || token.id}]模拟点击收集功法按钮完成，已赠送 ${sendCount} 个功法残卷`
              })
              return { collected: true, sentGift: true, fragmentCount: legacyFragmentCount, sendCount: sendCount }
            }
          } catch (error) {
            console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 执行legacy_sendgift失败:`, error)
            logOperation('shidian', '批量赠送功法', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'error',
              message: `【序号${tokenIndex}】[${token.name || token.id}]执行legacy_sendgift失败: ${error.message || error}`
            })
            return { collected: true, sentGift: false, fragmentCount: legacyFragmentCount, error: error.message || error }
          }
        } else {
          console.info(`[${getTokenIndex(token)}] ${token.name || token.id} 功法残卷数量为0，跳过`)
          logOperation('shidian', '批量赠送功法', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'info',
            message: `【序号${tokenIndex}】[${token.name || token.id}]功法残卷数量为0，跳过`
          })
          return { collected: true, sentGift: false, fragmentCount: 0 }
        }
      },
      {
        batchSize: 20,
        delayBetween: 300,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`[${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`[${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )

    message.success('批量赠送功法已完成')
    logOperation('shidian', '批量赠送功法', {
      cardType: '俱乐部管理',
      status: 'success',
      message: '批量赠送功法已完成'
    })
  } catch (error) {
    console.error('批量赠送功法失败:', error)
    message.error(`批量赠送功法失败: ${error.message || error}`)
    logOperation('shidian', '批量赠送功法', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `【批量】批量赠送功法失败: ${error.message || error}`
    })
  } finally {
    isLegacyClaimGiftRunning.value = false
  }
}

// 接受礼物（执行legacy_claimgift）
const handleAcceptGift = async () => {
  if (!props.selectedTokenId) {
    message.warning('请先选择Token')
    return
  }

  const token = tokenStore.gameTokens.find(t => t.id === props.selectedTokenId)
  if (!token) {
    message.error('Token不存在')
    return
  }

  try {
    isAcceptGiftRunning.value = true
    message.info('正在接受礼物...')

    // 检查WebSocket连接状态
    const connectionStatus = tokenStore.getWebSocketStatus(token.id)
    if (connectionStatus !== 'connected') {
      message.info('正在连接游戏...')
      tokenStore.selectToken(token.id, true)

      let count = 0
      while (tokenStore.getWebSocketStatus(token.id) !== 'connected' && count < 10) {
        await waitCommandDelay()
        count++
      }

      if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
        message.error('WebSocket连接失败，请稍后重试')
        return
      }
      message.success('游戏连接成功')
    }

    // 执行legacy_claimgift
    await waitCommandDelay()
    await tokenStore.sendLegacyClaimGift(token.id, {})
    message.success('接受礼物成功')
    logOperation('shidian', '接受礼物', {
      cardType: '俱乐部管理',
      tokenId: token.id,
      tokenName: token.name,
      status: 'success',
      message: `【序号${tokenIndex}】[${token.name || token.id}]接受礼物成功`
    })
  } catch (error) {
    console.error('接受礼物失败:', error)
    message.error(`接受礼物失败: ${error.message || error}`)
    logOperation('shidian', '接受礼物', {
      cardType: '俱乐部管理',
      tokenId: token.id,
      tokenName: token.name,
      status: 'error',
      message: `接受礼物失败: ${error.message || error}`
    })
  } finally {
    isAcceptGiftRunning.value = false
  }
}

// 批量接受礼物
const handleBatchAcceptGift = async () => {
  const tokens = sortedTokens.value
  if (tokens.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  // 解析执行范围
  const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
  // 获取目标Token列表（根据执行范围过滤）
  const targetTokens = connectionPool.getTargetTokens(tokens, tokenIndices)
  
  if (targetTokens.length === 0) {
    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.warning(`执行范围${rangeText}内没有找到Token`)
    return
  }
  
  const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
  message.info(`开始批量接受礼物（${rangeText}），共${targetTokens.length}个Token...`)
  
  try {
    isBatchAcceptGiftRunning.value = true
    
    // 使用连接池的批量操作功能
    const results = await connectionPool.batchOperate(
      targetTokens,
      async (token, globalIndex) => {
        try {
          await tokenStore.sendLegacyClaimGift(token.id, {})
          message.success(`[${getTokenIndex(token)}] ${token.name || token.id} 接受礼物成功`)
          logOperation('shidian', '批量接受礼物', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `接受礼物成功`
          })
          return { success: true }
        } catch (error) {
          console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 接受礼物失败:`, error)
          message.error(`[${getTokenIndex(token)}] ${token.name || token.id} 接受礼物失败: ${error.message || error}`)
          logOperation('shidian', '批量接受礼物', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `接受礼物失败: ${error.message || error}`
          })
          return { success: false, error: error.message || error }
        }
      },
      {
        batchSize: 20,
        delayBetween: 500,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`[${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`[${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )
    
    message.success('批量接受礼物完成')
    logOperation('shidian', '批量接受礼物', {
      cardType: '俱乐部管理',
      status: 'success',
      message: '批量接受礼物完成'
    })
  } catch (error) {
    console.error('批量接受礼物失败:', error)
    message.error('批量接受礼物失败')
    logOperation('shidian', '批量接受礼物', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `【批量】批量接受礼物失败: ${error.message || error}`
    })
  } finally {
    isBatchAcceptGiftRunning.value = false
  }
}

// 导出功法详情
const handleExportLegacyDetails = async () => {
  if (!props.selectedTokenId) {
    message.warning('请先选择Token')
    return
  }

  const token = tokenStore.gameTokens.find(t => t.id === props.selectedTokenId)
  if (!token) {
    message.error('Token不存在')
    return
  }

  try {
    isExportLegacyDetailsRunning.value = true
    message.info('正在导出功法详情...')

    // 检查WebSocket连接状态
    const connectionStatus = tokenStore.getWebSocketStatus(token.id)
    if (connectionStatus !== 'connected') {
      message.info('正在连接游戏...')
      tokenStore.selectToken(token.id, true)

      let count = 0
      while (tokenStore.getWebSocketStatus(token.id) !== 'connected' && count < 10) {
        await waitCommandDelay()
        count++
      }

      if (tokenStore.getWebSocketStatus(token.id) !== 'connected') {
        message.error('WebSocket连接失败，请稍后重试')
        return
      }
      message.success('游戏连接成功')
    }

    // 获取赠送数据（typ=1）
    const sendData = await tokenStore.sendLegacyGetGifts(token.id, { typ: 1 })
    console.log('赠送数据:', sendData)

    // 获取接受数据（typ=2）
    const receiveData = await tokenStore.sendLegacyGetGifts(token.id, { typ: 2 })
    console.log('接受数据:', receiveData)

    // 统计函数：根据legacyId判断卡片类型
    const getCardType = (legacyId) => {
      if (legacyId === 501) return '金卡'
      if ([401, 402, 403].includes(legacyId)) return '红卡'
      if ([301, 302].includes(legacyId)) return '橙卡'
      if ([201, 202].includes(legacyId)) return '蓝卡'
      if ([101, 102].includes(legacyId)) return '紫卡'
      if ([1, 2].includes(legacyId)) return '绿卡'
      return '未知'
    }

    // 统计结果，按roleId分组，分开统计赠送和接收
    const sendStats = {}   // 赠送数据统计
    const receiveStats = {} // 接收数据统计

    // 处理赠送数据（typ=1）
    // 赠送数据中的targetInfo是接收方的信息，legacyList是赠送的卡片，itemCnt是赠送的功法残卷数量
    // 注意：同一roleId的多次赠送会累加计算（功法残卷累加，卡片数量累加）
    if (sendData && sendData.gifts && Array.isArray(sendData.gifts)) {
      sendData.gifts.forEach(gift => {
        const targetInfo = gift.targetInfo
        const roleId = targetInfo?.roleId || '未知'
        const name = targetInfo?.name || '未知'
        const itemCnt = gift.itemCnt || 0 // 功法残卷数量
        
        // 如果该roleId第一次出现，初始化统计对象
        if (!sendStats[roleId]) {
          sendStats[roleId] = {
            name,
            roleId,
            金卡: 0,
            红卡: 0,
            橙卡: 0,
            蓝卡: 0,
            紫卡: 0,
            绿卡: 0,
            功法残卷: 0
          }
        }

        // 累加功法残卷数量（同一roleId多次赠送会累加）
        sendStats[roleId].功法残卷 += itemCnt

        // 统计卡片数量（同一roleId多次赠送会累加）
        if (gift.legacyList && Array.isArray(gift.legacyList)) {
          gift.legacyList.forEach(legacy => {
            let legacyId = null
            if (legacy.legacyId) {
              legacyId = legacy.legacyId
            } else {
              const numericKeys = Object.keys(legacy).filter(k => {
                const num = parseInt(k)
                return !isNaN(num) && num > 0 && num < 1000
              })
              if (numericKeys.length > 0) {
                legacyId = parseInt(numericKeys[0])
              }
            }
            
            if (legacyId) {
              const cardType = getCardType(legacyId)
              if (cardType !== '未知' && sendStats[roleId][cardType] !== undefined) {
                // 累加卡片数量（同一roleId多次赠送会累加）
                sendStats[roleId][cardType]++
              }
            }
          })
        }
      })
    }

    // 处理接受数据（typ=2）
    // 注意：接收数据中的targetInfo是发送方的信息，itemCnt是接收到的功法残卷数量
    // 注意：同一roleId的多次接收会累加计算（功法残卷累加，卡片数量累加）
    if (receiveData && receiveData.gifts && Array.isArray(receiveData.gifts)) {
      receiveData.gifts.forEach(gift => {
        const targetInfo = gift.targetInfo
        const roleId = targetInfo?.roleId || '未知'
        const name = targetInfo?.name || '未知'
        const itemCnt = gift.itemCnt || 0 // 功法残卷数量
        
        // 如果该roleId第一次出现，初始化统计对象
        if (!receiveStats[roleId]) {
          receiveStats[roleId] = {
            name,
            roleId,
            金卡: 0,
            红卡: 0,
            橙卡: 0,
            蓝卡: 0,
            紫卡: 0,
            绿卡: 0,
            功法残卷: 0
          }
        }

        // 累加功法残卷数量（同一roleId多次接收会累加）
        receiveStats[roleId].功法残卷 += itemCnt

        // 如果legacyList存在，也统计卡片（虽然接收数据中legacyList通常为null）
        // 同一roleId多次接收会累加卡片数量
        if (gift.legacyList && Array.isArray(gift.legacyList)) {
          gift.legacyList.forEach(legacy => {
            let legacyId = null
            if (legacy.legacyId) {
              legacyId = legacy.legacyId
            } else {
              const numericKeys = Object.keys(legacy).filter(k => {
                const num = parseInt(k)
                return !isNaN(num) && num > 0 && num < 1000
              })
              if (numericKeys.length > 0) {
                legacyId = parseInt(numericKeys[0])
              }
            }
            
            if (legacyId) {
              const cardType = getCardType(legacyId)
              if (cardType !== '未知' && receiveStats[roleId][cardType] !== undefined) {
                // 累加卡片数量（同一roleId多次接收会累加）
                receiveStats[roleId][cardType]++
              }
            }
          })
        }
      })
    }

    // 生成导出内容
    const lines = []
    
    // 赠送数据部分
    lines.push('========== 赠送数据 ==========')
    lines.push('昵称,roleId,金卡数量,红卡数量,橙卡数量,蓝卡数量,紫卡数量,绿卡数量,功法残卷数量')
    Object.values(sendStats).forEach(stat => {
      lines.push(
        `${stat.name},${stat.roleId},${stat.金卡},${stat.红卡},${stat.橙卡},${stat.蓝卡},${stat.紫卡},${stat.绿卡},${stat.功法残卷}`
      )
    })
    
    // 空行分隔
    lines.push('')
    
    // 接收数据部分
    lines.push('========== 接收数据 ==========')
    lines.push('昵称,roleId,金卡数量,红卡数量,橙卡数量,蓝卡数量,紫卡数量,绿卡数量,功法残卷数量')
    Object.values(receiveStats).forEach(stat => {
      lines.push(
        `${stat.name},${stat.roleId},${stat.金卡},${stat.红卡},${stat.橙卡},${stat.蓝卡},${stat.紫卡},${stat.绿卡},${stat.功法残卷}`
      )
    })

    // 导出文件
    const content = lines.join('\n')
    const blob = new Blob(['\ufeff' + content], { type: 'text/csv;charset=utf-8;' })
    const link = document.createElement('a')
    const url = URL.createObjectURL(blob)
    link.setAttribute('href', url)
    link.setAttribute('download', `功法详情_${new Date().toISOString().slice(0, 10)}.csv`)
    link.style.visibility = 'hidden'
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)

    message.success('功法详情已导出成功')
  } catch (error) {
    console.error('导出功法详情失败:', error)
    message.error(`导出功法详情失败: ${error.message || error}`)
  } finally {
    isExportLegacyDetailsRunning.value = false
  }
}

// 处理导出俱乐部信息执行范围输入
const handleExportClubInfoTokensInput = (value) => {
  exportClubInfoTokens.value = value
}

// 导出俱乐部信息
const handleExportClubInfo = async () => {
  try {
    isExportClubInfoRunning.value = true
    message.info('开始导出俱乐部信息...')

    const tokenIndices = parseTokenRange(legionTokens.value)
    const targetTokens = getTargetTokens(tokenIndices)
    
    if (targetTokens.length === 0) {
      message.warning('执行范围内没有有效的Token')
      return
    }

    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`找到 ${targetTokens.length} 个Token（${rangeText}），开始处理...`)

    const clubInfoList = []

    for (let i = 0; i < targetTokens.length; i++) {
      const token = targetTokens[i]
      const tokenIndex = i + 1

      try {
        message.info(`[${tokenIndex}/${targetTokens.length}] ${token.name || token.id} 正在连接...`)

        let retryCount = 0
        const maxRetries = 5
        let status = tokenStore.getWebSocketStatus(token.id)

        while (status !== 'connected' && retryCount < maxRetries) {
          tokenStore.selectToken(token.id, true)
          await waitCommandDelay()
          status = tokenStore.getWebSocketStatus(token.id)
          retryCount++

          if (status !== 'connected' && retryCount < maxRetries) {
            message.info(`[${tokenIndex}] 连接尝试 ${retryCount}/${maxRetries}...`)
          }
        }

        if (status !== 'connected') {
          message.warning(`[${tokenIndex}] ${token.name || token.id} 连接失败，保留昵称`)
          clubInfoList.push({
            tokenName: token.name || token.id,
            nickname: token.name || token.id,
            clubName: '',
            serverId: '',
            roleId: '',
            combined: '',
            legacyFragmentCount: '',
            vipLevel: ''
          })
          continue
        }

        message.success(`[${tokenIndex}] ${token.name || token.id} 连接成功`)

        let nickname = token.name || token.id
        let clubName = ''
        let serverId = ''
        let roleId = ''
        let combined = ''
        let legacyFragmentCount = ''
        let vipLevel = ''

        try {
          const roleInfo = await tokenStore.sendGetRoleInfo(token.id, {})
          nickname = roleInfo?.role?.name || token.name || token.id
          serverId = roleInfo?.role?.realServerId || 0
          roleId = roleInfo?.role?.roleId || 0
          legacyFragmentCount = roleInfo?.role?.items?.[37007]?.quantity || 0
          vipLevel = roleInfo?.role?.vip || 0
          const A = serverId - 27
          combined = String(A) + '+' + String(roleId)
        } catch (error) {
          console.warn(`[${tokenIndex}] ${token.name || token.id} 获取角色信息失败:`, error)
        }

        try {
          const legionInfoRes = await tokenStore.sendLegionGetInfo(token.id, {})
          await waitCommandDelay()
          const legionInfo = legionInfoRes?.legion || legionInfoRes
          clubName = legionInfo?.info?.name || ''
        } catch (error) {
          console.warn(`[${tokenIndex}] ${token.name || token.id} 获取俱乐部信息失败:`, error)
        }

        clubInfoList.push({
          tokenName: token.name || token.id,
          nickname,
          clubName,
          serverId,
          roleId,
          combined,
          legacyFragmentCount,
          vipLevel
        })

        message.success(`[${tokenIndex}] ${nickname} 导出完成`)

        await waitCommandDelay()
      } catch (error) {
        console.error(`[${tokenIndex}] ${token.name || token.id} 处理失败:`, error)
      }
    }

    const lines = []
    lines.push('Token名称,昵称,俱乐部名称,服务器号,角色号,综合,残卷数量,VIP等级')
    
    clubInfoList.forEach(info => {
      lines.push(`${info.tokenName},${info.nickname},${info.clubName},${info.serverId},${info.roleId},${info.combined},${info.legacyFragmentCount},${info.vipLevel}`)
    })

    const content = lines.join('\n')
    const blob = new Blob(['\ufeff' + content], { type: 'text/csv;charset=utf-8;' })
    const link = document.createElement('a')
    const url = URL.createObjectURL(blob)
    link.setAttribute('href', url)
    link.setAttribute('download', `俱乐部信息_${new Date().toISOString().slice(0, 10)}.csv`)
    link.style.visibility = 'hidden'
    document.body.appendChild(link)
    link.click()
    document.body.removeChild(link)

    message.success(`俱乐部信息已导出成功，共 ${clubInfoList.length} 条记录`)
    
    logOperation('shidian', '导出俱乐部信息', {
      cardType: '俱乐部管理',
      tokenId: null,
      tokenName: null,
      status: 'success',
      message: `导出俱乐部信息成功，共 ${clubInfoList.length} 条记录（${rangeText}）`
    })
  } catch (error) {
    console.error('导出俱乐部信息失败:', error)
    message.error(`导出俱乐部信息失败: ${error.message || error}`)
    
    logOperation('shidian', '导出俱乐部信息', {
      cardType: '俱乐部管理',
      tokenId: null,
      tokenName: null,
      status: 'error',
      message: `导出俱乐部信息失败: ${error.message || error}`
    })
  } finally {
    isExportClubInfoRunning.value = false
  }
}

// 图鉴升星和领取奖励（单个）
const handleBookUpgrade = async () => {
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
  
  try {
    isBookUpgradeRunning.value = true
    message.info('正在执行图鉴升星和领取奖励...')
    
    // 英雄ID列表（101-120, 201-228, 301-314）
    const heroIds = [
      ...Array.from({ length: 20 }, (_, i) => 101 + i),
      ...Array.from({ length: 28 }, (_, i) => 201 + i),
      ...Array.from({ length: 14 }, (_, i) => 301 + i)
    ]
    
    // 1. 图鉴升星：对每个英雄执行10次
    for (const heroId of heroIds) {
      for (let i = 1; i <= 10; i++) {
        try {
          const res = await tokenStore.sendMessageWithPromise(
            token.id,
            'book_upgrade',
            { heroId },
            8000
          )
          const ok = res && (res.code === 0 || res.success === true || res.result === 0)
          if (!ok) break
        } catch (err) {
          break
        }
        await waitCommandDelay()
      }
    }
    
    // 2. 领取图鉴奖励：执行10次
    for (let i = 1; i <= 10; i++) {
      try {
        const res = await tokenStore.sendMessageWithPromise(
          token.id,
          'book_claimpointreward',
          {},
          8000
        )
        const ok = res && (res.code === 0 || res.success === true || res.result === 0)
        if (!ok) break
      } catch (err) {
        break
      }
      await waitCommandDelay()
    }
    
    message.success('图鉴升星和领取奖励完成')
    logOperation('shidian', '图鉴', {
      cardType: '俱乐部管理',
      tokenId: token.id,
      tokenName: token.name,
      status: 'success',
      message: `【${token.name || token.id}】图鉴升星和领取奖励完成`
    })
  } catch (error) {
    console.error('图鉴升星失败:', error)
    message.error(`图鉴升星失败: ${error.message || '未知错误'}`)
    const token = tokenStore.gameTokens.find(t => t.id === props.selectedTokenId)
    logOperation('shidian', '图鉴', {
      cardType: '俱乐部管理',
      tokenId: props.selectedTokenId,
      tokenName: token?.name,
      status: 'error',
      message: `图鉴升星失败: ${error.message || '未知错误'}`
    })
  } finally {
    isBookUpgradeRunning.value = false
  }
}

// 批量图鉴升星和领取奖励
const handleBatchBookUpgrade = async () => {
  const tokens = sortedTokens.value
  if (tokens.length === 0) {
    message.warning('没有可用的Token')
    return
  }
  
  try {
    isBatchBookUpgradeRunning.value = true
    message.info(`开始批量图鉴，共 ${tokens.length} 个Token`)
    
    // 使用连接池的批量操作功能
    const results = await connectionPool.batchOperate(
      tokens,
      async (token, globalIndex) => {
        try {
          const heroIds = [
            ...Array.from({ length: 20 }, (_, i) => 101 + i),
            ...Array.from({ length: 28 }, (_, i) => 201 + i),
            ...Array.from({ length: 14 }, (_, i) => 301 + i)
          ]
          
          for (const heroId of heroIds) {
            for (let j = 1; j <= 10; j++) {
              try {
                const res = await tokenStore.sendMessageWithPromise(
                  token.id,
                  'book_upgrade',
                  { heroId },
                  8000
                )
                const ok = res && (res.code === 0 || res.success === true || res.result === 0)
                if (!ok) break
              } catch (err) {
                break
              }
              await waitCommandDelay()
            }
          }
          
          for (let j = 1; j <= 10; j++) {
            try {
              const res = await tokenStore.sendMessageWithPromise(
                token.id,
                'book_claimpointreward',
                {},
                8000
              )
              const ok = res && (res.code === 0 || res.success === true || res.result === 0)
              if (!ok) break
            } catch (err) {
              break
            }
            await waitCommandDelay()
          }
          
          message.success(`[${getTokenIndex(token)}] ${token.name || token.id} 图鉴完成`)
          logOperation('shidian', '批量图鉴', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `【序号${getTokenIndex(token)}】[${token.name || token.id}]图鉴升星和领取奖励完成`
          })
          return { success: true }
        } catch (error) {
          console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 图鉴失败:`, error)
          message.error(`[${getTokenIndex(token)}] ${token.name || token.id} 图鉴失败: ${error.message || '未知错误'}`)
          logOperation('shidian', '批量图鉴', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `图鉴失败: ${error.message || '未知错误'}`
          })
          return { success: false, error: error.message || '未知错误' }
        }
      },
      {
        batchSize: 20,
        delayBetween: 300,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`[${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`[${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )
    
    message.success('批量图鉴完成')
  } catch (error) {
    console.error('批量图鉴失败:', error)
    message.error(`批量图鉴失败: ${error.message || '未知错误'}`)
  } finally {
    isBatchBookUpgradeRunning.value = false
  }
}

// 刷新图鉴信息
const handleRefreshLegacyInfo = async () => {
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
  
  try {
    isRefreshLegacyInfoRunning.value = true
    message.info('正在刷新图鉴信息...')
    
    await waitCommandDelay()
    const legacyInfo = await tokenStore.sendLegacyGetInfo(token.id, {})
    
    if (!legacyInfo) {
      message.warning('获取功法信息失败')
      return
    }
    
    const roleLegacy = legacyInfo.roleLegacy || {}
    const books = roleLegacy.books || {}
    const legacyStorage = roleLegacy.legacyStorage || {}
    
    const booksCount = {}
    const storageCount = {}
    
    const allLegacyIds = [1, 2, 101, 102, 201, 202, 301, 302, 401, 402, 403, 501]
    
    for (const legacyId of allLegacyIds) {
      const legacyIdStr = String(legacyId)
      booksCount[legacyIdStr] = 0
      storageCount[legacyIdStr] = 0
    }
    
    for (const key of Object.keys(books)) {
      const legacyId = books[key].legacyId
      const legacyIdStr = String(legacyId)
      if (booksCount[legacyIdStr] !== undefined) {
        booksCount[legacyIdStr]++
      }
    }
    
    for (const key of Object.keys(legacyStorage)) {
      const legacyId = legacyStorage[key].legacyId
      const legacyIdStr = String(legacyId)
      if (storageCount[legacyIdStr] !== undefined) {
        storageCount[legacyIdStr]++
      }
    }
    
    legacyBookInfo.value = {
      books: booksCount,
      storage: storageCount
    }
    
    message.success('图鉴信息刷新成功')
    logOperation('shidian', '刷新图鉴信息', {
      cardType: '俱乐部管理',
      tokenId: token.id,
      tokenName: token.name,
      status: 'success',
      message: '图鉴信息刷新成功'
    })
  } catch (error) {
    console.error('刷新图鉴信息失败:', error)
    message.error(`刷新图鉴信息失败: ${error.message || '未知错误'}`)
    logOperation('shidian', '刷新图鉴信息', {
      cardType: '俱乐部管理',
      tokenId: props.selectedTokenId,
      tokenName: token?.name,
      status: 'error',
      message: `刷新图鉴信息失败: ${error.message || '未知错误'}`
    })
  } finally {
    isRefreshLegacyInfoRunning.value = false
  }
}

// 功法图鉴激活
const handleLegacyBook = async () => {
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
  
  try {
    isLegacyBookRunning.value = true
    message.info('正在执行功法图鉴激活...')
    
    // 获取功法信息
    const legacyInfo = await tokenStore.sendLegacyGetInfo(token.id, {})
    
    if (!legacyInfo) {
      message.warning('获取功法信息失败')
      return
    }
    
    const roleLegacy = legacyInfo.roleLegacy || {}
    const legacyStorage = roleLegacy.legacyStorage || {}
    const books = roleLegacy.books || {}
    
    console.log('获取到的功法信息:', {
      books,
      legacyStorage
    })
    
    // 所有可能的legacyId列表
    const allLegacyIds = [1, 2, 101, 102, 201, 202, 301, 302, 401, 402, 403, 501]
    
    let activatedCount = 0
    
    // 遍历所有legacyId
    for (const legacyId of allLegacyIds) {
      // 检查books中是否已有该legacyId
      const bookKeys = Object.keys(books)
      let hasInBooks = false
      for (const key of bookKeys) {
        if (books[key].legacyId === legacyId) {
          hasInBooks = true
          break
        }
      }
      
      console.log(`检查legacyId ${legacyId}: hasInBooks = ${hasInBooks}`)
      
      // 如果books中已有，跳过
      if (hasInBooks) {
        continue
      }
      
      // 检查legacyStorage中是否有该legacyId
      const storageKeys = Object.keys(legacyStorage)
      let foundUId = null
      for (const key of storageKeys) {
        if (legacyStorage[key].legacyId === legacyId) {
          foundUId = legacyStorage[key].uId
          break
        }
      }
      
      console.log(`检查legacyId ${legacyId}: foundUId = ${foundUId}`)
      
      // 如果legacyStorage中有，执行激活
      if (foundUId) {
        try {
          console.log(`执行激活: legacyId = ${legacyId}, uId = ${foundUId}`)
          const res = await tokenStore.sendLegacyActivate(token.id, {
            uId: foundUId
          })
          
          console.log(`激活响应: legacyId = ${legacyId}, res =`, res)
          
          if (res && (res.code === 0 || res.success === true || res.role || res.roleLegacy)) {
            activatedCount++
            message.success(`激活图鉴 ${legacyId} 成功`)
          } else {
            message.warning(`激活图鉴 ${legacyId} 失败: ${res?.message || '未知错误'}`)
          }
        } catch (err) {
          console.error(`激活图鉴 ${legacyId} 失败:`, err)
          message.error(`激活图鉴 ${legacyId} 失败: ${err.message || '未知错误'}`)
        }
        
        // 添加延迟避免请求过快
        await waitCommandDelay()
      }
    }
    
    message.success(`功法图鉴激活完成，共激活 ${activatedCount} 个图鉴`)
    logOperation('shidian', '激活功法图鉴', {
      cardType: '俱乐部管理',
      tokenId: token.id,
      tokenName: token.name,
      status: 'success',
      message: `功法图鉴激活完成，共激活 ${activatedCount} 个图鉴`
    })
  } catch (error) {
    console.error('功法图鉴激活失败:', error)
    message.error(`功法图鉴激活失败: ${error.message || '未知错误'}`)
    const token = tokenStore.gameTokens.find(t => t.id === props.selectedTokenId)
    logOperation('shidian', '激活功法图鉴', {
      cardType: '俱乐部管理',
      tokenId: props.selectedTokenId,
      tokenName: token?.name,
      status: 'error',
      message: `功法图鉴激活失败: ${error.message || '未知错误'}`
    })
  } finally {
    isLegacyBookRunning.value = false
  }
}

// 批量功法图鉴激活
const handleBatchLegacyBook = async () => {
  try {
    isBatchLegacyBookRunning.value = true
    message.info('开始批量功法图鉴...')
    logOperation('shidian', '批量功法图鉴', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始批量功法图鉴...'
    })

    // 解析执行范围
    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    
    // 获取目标Token列表（根据执行范围过滤）
    const tokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (tokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '批量功法图鉴', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }
    
    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`开始批量功法图鉴，共 ${tokens.length} 个Token（${rangeText}）`)
    logOperation('shidian', '批量功法图鉴', {
      cardType: '俱乐部管理',
      status: 'info',
      message: `开始批量功法图鉴，共 ${tokens.length} 个Token（${rangeText}）`
    })
    
    // 使用连接池的批量操作功能
    const results = await connectionPool.batchOperate(
      tokens,
      async (token, globalIndex) => {
        try {
          message.info(`[${getTokenIndex(token)}/${tokens.length}] ${token.name || token.id} 正在刷新图鉴信息...`)
          
          const legacyInfo = await tokenStore.sendLegacyGetInfo(token.id, {})
          
          if (!legacyInfo) {
            message.warning(`[${getTokenIndex(token)}] ${token.name || token.id} 获取功法信息失败，跳过`)
            logOperation('shidian', '批量功法图鉴', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `获取功法信息失败，跳过`
            })
            return { success: false, error: '获取功法信息失败' }
          }
          
          const roleLegacy = legacyInfo.roleLegacy || {}
          const books = roleLegacy.books || {}
          const legacyStorage = roleLegacy.legacyStorage || {}
          
          const booksCount = {}
          const storageCount = {}
          
          const allLegacyIds = [1, 2, 101, 102, 201, 202, 301, 302, 401, 402, 403, 501]
          
          for (const legacyId of allLegacyIds) {
            const legacyIdStr = String(legacyId)
            booksCount[legacyIdStr] = 0
            storageCount[legacyIdStr] = 0
          }
          
          for (const key of Object.keys(books)) {
            const legacyId = books[key].legacyId
            const legacyIdStr = String(legacyId)
            if (booksCount[legacyIdStr] !== undefined) {
              booksCount[legacyIdStr]++
            }
          }
          
          for (const key of Object.keys(legacyStorage)) {
            const legacyId = legacyStorage[key].legacyId
            const legacyIdStr = String(legacyId)
            if (storageCount[legacyIdStr] !== undefined) {
              storageCount[legacyIdStr]++
            }
          }
          
          legacyBookInfo.value = {
            books: booksCount,
            storage: storageCount
          }
          
          message.success(`[${getTokenIndex(token)}] ${token.name || token.id} 图鉴信息刷新成功`)
          
          message.info(`[${getTokenIndex(token)}] ${token.name || token.id} 正在激活功法图鉴...`)
          
          let activatedCount = 0
          
          for (const legacyId of allLegacyIds) {
            const legacyIdStr = String(legacyId)
            
            const bookKeys = Object.keys(books)
            let hasInBooks = false
            for (const key of bookKeys) {
              if (books[key].legacyId === legacyId) {
                hasInBooks = true
                break
              }
            }
            
            if (hasInBooks) {
              continue
            }
            
            const storageKeys = Object.keys(legacyStorage)
            let foundUId = null
            for (const key of storageKeys) {
              if (legacyStorage[key].legacyId === legacyId) {
                foundUId = legacyStorage[key].uId
                break
              }
            }
            
            if (foundUId) {
              try {
                const res = await tokenStore.sendLegacyActivate(token.id, {
                  legacyId: legacyId,
                  uId: foundUId
                })
                
                if (res && (res.code === 0 || res.success === true)) {
                  activatedCount++
                }
              } catch (err) {
                console.error(`[${getTokenIndex(token)}] 激活图鉴 ${legacyId} 失败:`, err)
              }
              
              await waitCommandDelay()
            }
          }
          
          message.success(`[${getTokenIndex(token)}] ${token.name || token.id} 功法图鉴完成，激活 ${activatedCount} 个`)
          logOperation('shidian', '批量功法图鉴', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `功法图鉴激活完成，共激活 ${activatedCount} 个图鉴`
          })
          return { success: true, activatedCount }
        } catch (error) {
          console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 功法图鉴失败:`, error)
          message.error(`[${getTokenIndex(token)}] ${token.name || token.id} 功法图鉴失败: ${error.message || '未知错误'}`)
          logOperation('shidian', '批量功法图鉴', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `功法图鉴失败: ${error.message || '未知错误'}`
          })
          return { success: false, error: error.message || '未知错误' }
        }
      },
      {
        batchSize: 20,
        delayBetween: 500,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`[${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`[${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )
    
    message.success('批量功法图鉴完成')
  } catch (error) {
    console.error('批量功法图鉴失败:', error)
    message.error(`批量功法图鉴失败: ${error.message || '未知错误'}`)
  } finally {
    isBatchLegacyBookRunning.value = false
  }
}

// 批量招募周
const handleBatchRecruitWeek = async () => {
  try {
    isBatchRecruitWeekRunning.value = true
    message.info('开始批量招募周...')
    logOperation('shidian', '批量招募周', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始批量招募周...'
    })

    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    const tokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (tokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到Token`)
      logOperation('shidian', '批量招募周', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到Token`
      })
      return
    }
    
    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`开始批量招募周，共 ${tokens.length} 个Token（${rangeText}）`)
    logOperation('shidian', '批量招募周', {
      cardType: '俱乐部管理',
      status: 'info',
      message: `开始批量招募周，共 ${tokens.length} 个Token（${rangeText}）`
    })

    const results = await connectionPool.batchOperate(
      tokens,
      async (token, globalIndex) => {
        try {
          message.info(`[${getTokenIndex(token)}/${tokens.length}] ${token.name || token.id} 正在获取招募令数量...`)
          
          const roleInfo = await tokenStore.sendGetRoleInfo(token.id)
          const recruitCount = roleInfo?.role?.items?.[1001]?.quantity || roleInfo?.role?.items?.[1001]?.num || 0
          
          if (recruitCount < 10) {
            message.warning(`[${getTokenIndex(token)}] ${token.name || token.id} 招募令数量不足（${recruitCount}），跳过`)
            logOperation('shidian', '批量招募周', {
              cardType: '俱乐部管理',
              tokenId: token.id,
              tokenName: token.name,
              status: 'warning',
              message: `招募令数量不足（${recruitCount}），跳过`
            })
            return { success: false, recruitCount, rounds: 0 }
          }
          
          message.info(`[${getTokenIndex(token)}] ${token.name || token.id} 当前招募令数量: ${recruitCount}`)
          
          let currentRecruitCount = recruitCount
          let totalRounds = 0
          let totalRecruits = 0
          let mailClaimCount = 0
          
          while (currentRecruitCount >= 10) {
            const recruitNumber = Math.min(10, currentRecruitCount)
            
            try {
              await tokenStore.sendGameMessage(token.id, 'hero_recruit', {
                recruitNumber: recruitNumber,
                recruitType: 3,
                byClub: false
              })
              
              currentRecruitCount -= recruitNumber
              totalRecruits += recruitNumber
              
              message.success(`[${getTokenIndex(token)}] ${token.name || token.id} 使用${recruitNumber}个招募令进行招募`)
              
              await waitCommandDelay()
              
              if (totalRecruits > 0 && totalRecruits % 100 === 0) {
                try {
                  await tokenStore.sendGameMessage(token.id, 'mail_claimallattachment', {})
                  mailClaimCount++
                  message.success(`[${getTokenIndex(token)}] ${token.name || token.id} 领取邮件附件成功`)
                  
                  await waitCommandDelay()
                } catch (mailError) {
                  console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 领取邮件失败:`, mailError)
                }
              }
              
              if (totalRecruits > 0 && totalRecruits % 400 === 0) {
                totalRounds++
                currentRecruitCount += 40
                message.info(`[${getTokenIndex(token)}] ${token.name || token.id} 完成第${totalRounds}轮招募周，获得40招募令奖励`)
              }
            } catch (recruitError) {
              console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 招募失败:`, recruitError)
              message.error(`[${getTokenIndex(token)}] ${token.name || token.id} 招募失败: ${recruitError.message || '未知错误'}`)
              break
            }
          }
          
          const successMsg = `${token.name || token.id} 招募周完成，共招募${totalRecruits}个，完成${totalRounds}轮，领取邮件${mailClaimCount}次，剩余招募令${currentRecruitCount}个`
          message.success(successMsg)
          logOperation('shidian', '批量招募周', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `招募周完成，共招募${totalRecruits}个，完成${totalRounds}轮，领取邮件${mailClaimCount}次，剩余招募令${currentRecruitCount}个`
          })
          
          return { 
            success: true, 
            recruitCount, 
            rounds: totalRounds, 
            totalRecruits, 
            mailClaimCount,
            remainingRecruit: currentRecruitCount
          }
        } catch (error) {
          console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 招募周失败:`, error)
          message.error(`[${getTokenIndex(token)}] ${token.name || token.id} 招募周失败: ${error.message || '未知错误'}`)
          logOperation('shidian', '批量招募周', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `招募周失败: ${error.message || '未知错误'}`
          })
          return { success: false, error: error.message || '未知错误' }
        }
      },
      {
        batchSize: 20,
        delayBetween: 500,
        onProgress: (progress) => {
          const token = targetTokens.find(t => t.id === progress.tokenId)
          const tokenIndex = token ? getTokenIndex(token) : progress.globalIndex
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`[${tokenIndex}/${progress.totalTokens}] ${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`[${tokenIndex}] ${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`[${tokenIndex}] ${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )
    
    const totalTokens = results.length
    const successCount = results.filter(r => r.success).length
    const totalRounds = results.reduce((sum, r) => sum + (r.rounds || 0), 0)
    const totalRecruits = results.reduce((sum, r) => sum + (r.totalRecruits || 0), 0)
    const totalMailClaims = results.reduce((sum, r) => sum + (r.mailClaimCount || 0), 0)
    
    let summaryMessage = `批量招募周完成，共处理${totalTokens}个Token`
    if (successCount > 0) {
      summaryMessage += `，成功${successCount}个`
    }
    if (totalRounds > 0) {
      summaryMessage += `，共完成${totalRounds}轮`
    }
    if (totalRecruits > 0) {
      summaryMessage += `，共招募${totalRecruits}个`
    }
    if (totalMailClaims > 0) {
      summaryMessage += `，领取邮件${totalMailClaims}次`
    }
    
    message.success(summaryMessage)
    logOperation('shidian', '批量招募周', {
      cardType: '俱乐部管理',
      status: 'success',
      message: summaryMessage
    })
  } catch (error) {
    console.error('批量招募周失败:', error)
    message.error(`批量招募周失败: ${error.message || '未知错误'}`)
    logOperation('shidian', '批量招募周', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `【批量】批量招募周失败: ${error.message || '未知错误'}`
    })
  } finally {
    isBatchRecruitWeekRunning.value = false
  }
}

// 批量开启功法挂机
const handleBatchLegacyBeginHangup = async () => {
  try {
    isBatchLegacyBeginHangupRunning.value = true
    message.info('开始批量开启功法挂机...')
    logOperation('shidian', '批量开启功法挂机', {
      cardType: '俱乐部管理',
      status: 'info',
      message: '开始批量开启功法挂机...'
    })

    // 解析执行范围
    const tokenIndices = connectionPool.parseTokenRange(legionTokens.value)
    
    // 获取目标 Token 列表（根据执行范围过滤）
    const tokens = connectionPool.getTargetTokens(sortedTokens.value, tokenIndices)

    if (tokens.length === 0) {
      const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
      message.warning(`执行范围${rangeText}内没有找到 Token`)
      logOperation('shidian', '批量开启功法挂机', {
        cardType: '俱乐部管理',
        status: 'warning',
        message: `执行范围${rangeText}内没有找到 Token`
      })
      return
    }
    
    const rangeText = tokenIndices === null ? '全部' : `范围${legionTokens.value}`
    message.info(`开始批量开启功法挂机，共 ${tokens.length} 个 Token（${rangeText}）`)
    logOperation('shidian', '批量开启功法挂机', {
      cardType: '俱乐部管理',
      status: 'info',
      message: `开始批量开启功法挂机，共 ${tokens.length} 个 Token（${rangeText}）`
    })
    
    // 使用连接池的批量操作功能
    const results = await connectionPool.batchOperate(
      tokens,
      async (token, globalIndex) => {
        try {
          message.info(`[${getTokenIndex(token)}/${tokens.length}] ${token.name || token.id} 正在开启功法挂机...`)
          
          // 等待执行间隔后执行
          await waitCommandDelay()
          
          // 先发送 legacy_getinfo 获取功法信息
          console.log(`[${getTokenIndex(token)}] ${token.name || token.id} 正在获取功法信息...`);
          await tokenStore.sendLegacyGetInfo(token.id, {});
          await waitCommandDelay();
          
          // 发送 legacy_beginhangup 开始挂机
          await tokenStore.sendLegacyBeginHangup(token.id, {})
          
          message.success(`[${getTokenIndex(token)}] ${token.name || token.id} 开启功法挂机成功`)
          logOperation('shidian', '批量开启功法挂机', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'success',
            message: `开启功法挂机成功`
          })
          
          return { success: true }
        } catch (error) {
          console.error(`[${getTokenIndex(token)}] ${token.name || token.id} 开启功法挂机失败:`, error)
          message.error(`[${getTokenIndex(token)}] ${token.name || token.id} 开启功法挂机失败：${error.message || error}`)
          logOperation('shidian', '批量开启功法挂机', {
            cardType: '俱乐部管理',
            tokenId: token.id,
            tokenName: token.name,
            status: 'error',
            message: `开启功法挂机失败：${error.message || error}`
          })
          return { success: false, error: error.message || error }
        }
      },
      {
        batchSize: 20,
        delayBetween: 300,
        onProgress: (progress) => {
          if (progress.type === 'batch-start') {
            message.info(`正在处理第 ${progress.batchIndex} 组（${progress.batchSize}个 Token）...`)
          } else if (progress.type === 'token-start') {
            message.info(`${progress.tokenName} 正在获取连接...`)
          } else if (progress.type === 'token-success') {
            message.success(`${progress.tokenName} 连接成功`)
          } else if (progress.type === 'token-error') {
            if (progress.status === 'warning') {
              message.warning(`${progress.tokenName} ${progress.message}`)
            } else {
              message.error(`${progress.tokenName} ${progress.message}`)
            }
          }
        }
      }
    )
    
    // 统计结果
    const successCount = results.filter(r => r.success).length
    const failCount = results.filter(r => !r.success).length
    const failedTokens = results.filter(r => !r.success).map(r => r.token.name)
    
    if (failCount > 0) {
      const failedTokensStr = failedTokens.join('、')
      message.success(`批量开启功法挂机完成：成功${successCount}个，失败${failCount}个。失败的 Token：${failedTokensStr}`)
      logOperation('shidian', '批量开启功法挂机', {
        cardType: '俱乐部管理',
        status: 'success',
        message: `【批量】批量开启功法挂机完成：成功${successCount}个，失败${failCount}个。失败的 Token：${failedTokensStr}`
      })
    } else {
      message.success(`批量开启功法挂机完成：成功${successCount}个，失败${failCount}个`)
      logOperation('shidian', '批量开启功法挂机', {
        cardType: '俱乐部管理',
        status: 'success',
        message: `【批量】批量开启功法挂机完成：成功${successCount}个，失败${failCount}个`
      })
    }
  } catch (error) {
    console.error('批量开启功法挂机失败:', error)
    message.error(`批量开启功法挂机失败：${error.message || error}`)
    logOperation('shidian', '批量开启功法挂机', {
      cardType: '俱乐部管理',
      status: 'error',
      message: `【批量】批量开启功法挂机失败：${error.message || error}`
    })
  } finally {
    isBatchLegacyBeginHangupRunning.value = false
  }
}
</script>

<style scoped>
.club-management-content {
  width: 100%;
}

.legacy-book-table-container {
  margin-bottom: 16px;
  width: 100%;
  overflow-x: auto;
}

.legacy-book-table {
  width: 100%;
  border-collapse: collapse;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  overflow: hidden;
}

.legacy-book-table th,
.legacy-book-table td {
  border: 1px solid #e0e0e0;
  padding: 8px;
  text-align: center;
  min-width: 60px;
}

.legacy-book-table th {
  background-color: #f5f5f5;
  font-weight: bold;
}

.legacy-book-table td {
  background-color: white;
}
</style>
