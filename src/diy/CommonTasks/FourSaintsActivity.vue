<template>
  <MyCard class="helper" status-class="active">
    <template #icon>
      <n-icon size="24">
        <Flame />
      </n-icon>
    </template>
    <template #title>
      <h3>四圣活动</h3>
    </template>
    <template #badge>
      <span>{{ runningOperation ? `${runningOperation}中` : '就绪' }}</span>
    </template>
    <template #default>
      <div class="four-saints-content">
        <CustomizedCard mode="container">
          <CustomizedCard
            mode="execution-range"
            name="活动id"
            v-model:inputValue="activityDate"
            placeholder="如2609181，默认前一个周五+1"
          />
          <CustomizedCard
            mode="execution-range"
            name="执行范围"
            v-model:inputValue="executionRange"
            placeholder="留空执行全部，或输入 1-20 或 1,2,3"
          />
          <CustomizedCard
            mode="name-input"
            name="兑换道具ID"
            v-model:inputValue="exchangeItemId"
            placeholder="兑换道具ID"
          />
          <CustomizedCard
            mode="execution-range"
            name="累抽起始ID"
            v-model:inputValue="lotteryStartId"
            placeholder="如70，留空默认1"
          />
        </CustomizedCard>

        <CustomizedCard mode="container">
          <CustomizedCard
            mode="button"
            name="一键四圣"
            :help="'1. 按昵称排序遍历执行范围Token\n2. 签到奖励→一次十抽→领累计抽奖奖励\n3. 再本日任务→领通行证→领抽奖任务奖励\n4. 单步失败仅记录并继续下一步或下一个Token'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleOneKeyFourSaints"
          />
          <CustomizedCard
            mode="button"
            name="领取签到奖励"
            :help="'1. 遍历执行范围内的Token\n2. 发送 activity_claimsignreward，activityId=活动日期+5，patchDay=0\n3. 单个Token失败记录后继续下一个'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleClaimSignReward"
          />
          <CustomizedCard
            mode="button"
            name="领取免费"
            :help="'1. 遍历执行范围内的Token\n2. 发送 activity_commonbuygoods，goodsId=活动日期+41\n3. 失败记录后继续下一个Token'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleClaimFreeGoods"
          />
          <CustomizedCard
            mode="button"
            name="领取通行证"
            :help="'1. 遍历执行范围内的Token\n2. 发送 activity_warorderrewardclaim，actId=输入的活动id\n3. 失败记录后继续下一个Token'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleClaimWarOrder"
          />
          <CustomizedCard
            mode="button"
            name="本期任务"
            :help="'1. activity_warorderget 读取 complete 与 taskClaimed\n2. 取 complete 中未领取的 missionId\n3. 逐个 activity_warordertaskclaim；未完成或已领取跳过并继续下一个'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleClaimPeriodTasks"
          />
          <CustomizedCard
            mode="button"
            name="本日任务"
            :help="'1. activity_warorderget 读取 taskClaimed\n2. 筛选值为 false 的 missionId\n3. 逐个 activity_warordertaskclaim\n4. 未完成或已领取均跳过，继续下一个'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleClaimDailyTasks"
          />
          <CustomizedCard
            mode="button"
            name="四圣抽奖"
            :help="'1. 先 activity_lottery times=10，最多3次，失败转单抽\n2. 单抽 times=1 最多10次\n3. 单抽失败则 activity_claimlotterycumulative 从已领最大id+1连续领至失败\n4. 领取成功回到单抽，否则停止该Token'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleLottery"
          />
          <CustomizedCard
            mode="button-with-input"
            name="一键兑换"
            :help="'1. 解析输入X,Y，Y只能是2或3\n2. role_getroleinfo 读取道具X数量Z\n3. activity_exchange，activityId=日期+3，goodsId=日期+30+Y\n4. Y=2每份耗5个，Y=3耗3个，quantity=Z/消耗取整；不足跳过'"
            v-model:inputValue="cookieExchangeParam"
            placeholder="如5284,2"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleExchangeCookie"
          />
          <CustomizedCard
            mode="button"
            name="激活照片"
            :help="'1. 5290道具不足10个跳过，可执行次数=数量/10\n2. activity_get 取 photoActivityInfo 的 pieceId\n3. 按11-14…71-74顺序执行 activity_photo，每次10个\n4. 成功即 activity_claimphotoreward，失败下次补领'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleActivatePhoto"
          />
          <CustomizedCard
            mode="button"
            name="批量兑换道具"
            :help="'1. role_getroleinfo 读取输入道具ID的数量\n2. activity_get 统计已兑换数量\n3. 按16→17→12→13→14顺序 activity_exchange，换满限额或数量不足则跳过\n4. 兑换失败记录后继续下一规则'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleBatchExchangeItems"
          />
          <CustomizedCard
            mode="button"
            name="批量更换四圣道具"
            :help="'1. 依次 activity_exchange，quantity固定1\n2. 日期+6/+609 最多2次\n3. 日期+3/+302 最多9次\n4. 日期+3/+303 执行1次；任一失败即跳到下一命令'"
            :disabled="isRunning || !tokenStore.hasTokens"
            @button-click="handleBatchChangeItems"
          />
        </CustomizedCard>
      </div>

      <!-- 操作日志 -->
      <OperationLogCard
        page="fish-helper"
        card-type="四圣活动"
        :filter-operations="['一键四圣', '领取签到奖励', '领取免费', '领取通行证', '本期任务', '本日任务', '四圣抽奖', '一键兑换', '激活照片', '批量兑换道具', '批量更换四圣道具']"
      />
    </template>
  </MyCard>
</template>

<script setup>
import { ref, computed, watch } from 'vue'
import { useTokenStore } from '@/stores/tokenStore'
import { useOperationLogStore } from '@/stores/operationLogStore'
import { useMessage } from 'naive-ui'
import MyCard from '@/components/Common/MyCard.vue'
import CustomizedCard from '@/diy/CustomizedCard.vue'
import OperationLogCard from '@/diy/OneClickGoldFish/OperationLogCard.vue'
import { Flame } from '@vicons/ionicons5'
import ConnectionPoolManager from '@/utils/connectionPoolManager'

const tokenStore = useTokenStore()
const logStore = useOperationLogStore()
const message = useMessage()

const CARD_TYPE = '四圣活动'

// 初始化连接池管理器
const connectionPool = new ConnectionPoolManager(tokenStore, {
  maxConnections: 20,
  connectionTimeout: 3000,
  maxRetries: 2
})

const isRunning = ref(false)
const runningOperation = ref('')

// 格式化为 YYMMDD
const formatDate = (date) => {
  const yy = String(date.getFullYear() % 100).padStart(2, '0')
  const mm = String(date.getMonth() + 1).padStart(2, '0')
  const dd = String(date.getDate()).padStart(2, '0')
  return `${yy}${mm}${dd}`
}

// 解析 YYMMDD 日期
const parseActivityDate = (value) => {
  const str = String(value || '').trim()
  if (!/^\d{6,7}$/.test(str)) return null
  const year = 2000 + parseInt(str.slice(0, 2), 10)
  const month = parseInt(str.slice(2, 4), 10)
  const day = parseInt(str.slice(4, 6), 10)
  const date = new Date(year, month - 1, day)
  if (date.getFullYear() !== year || date.getMonth() !== month - 1 || date.getDate() !== day) return null
  return date
}

// 默认活动日期：最近一个周五
const getDefaultActivityDate = () => {
  const today = new Date()
  const diff = (today.getDay() - 5 + 7) % 7
  return formatDate(new Date(today.getFullYear(), today.getMonth(), today.getDate() - diff))
}

const activityDate = ref(localStorage.getItem('four_saints_activity_date') || getDefaultActivityDate())
const executionRange = ref(localStorage.getItem('four_saints_execution_range') || '')
// 一键兑换参数：X,Y（X为道具ID，Y为兑换档位2或3）
const cookieExchangeParam = ref(localStorage.getItem('four_saints_cookie_exchange') || '')
// 批量兑换道具的道具ID
const exchangeItemId = ref(localStorage.getItem('four_saints_exchange_item_id') || '')
// 累抽起始ID：cumulativeClaimedMap 为空时，从该 id 开始领取累计抽奖奖励
const lotteryStartId = ref(localStorage.getItem('four_saints_lottery_start_id') || '')

watch(activityDate, (val) => {
  localStorage.setItem('four_saints_activity_date', val)
})
watch(executionRange, (val) => {
  localStorage.setItem('four_saints_execution_range', val)
})
watch(cookieExchangeParam, (val) => {
  localStorage.setItem('four_saints_cookie_exchange', val)
})
watch(exchangeItemId, (val) => {
  localStorage.setItem('four_saints_exchange_item_id', val)
})
watch(lotteryStartId, (val) => {
  localStorage.setItem('four_saints_lottery_start_id', val)
})

// 活动参数：活动id即actId，其他参数基于活动id计算
// actId = 活动id（直接使用输入值），activityId = 活动日期 + "5"，goodsId = 活动日期 + "41"，
// lotteryMissionId = 活动日期 + "105"（抽奖任务奖励）
// exchangeActivityId = 活动日期 + "3"，兑换 goodsId = 活动日期 + "3" + "0" + Y
const activityParams = computed(() => {
  const base = parseActivityDate(activityDate.value)
  if (!base) return null
  const baseStr = formatDate(base)
  // actId 直接使用输入的活动id值
  const actId = Number(activityDate.value)
  return {
    actId: actId,
    baseStr: baseStr,
    activityId: Number(`${baseStr}5`),
    goodsId: Number(`${baseStr}41`),
    lotteryMissionId: Number(`${baseStr}105`),
    exchangeActivityId: Number(`${baseStr}3`),
    exchangeGoodsPrefix: `${baseStr}30`
  }
})

const delay = (ms = 500) => new Promise((resolve) => setTimeout(resolve, ms))

// 写入操作日志
const addLog = (operation, status, logMessage, token = null) => {
  logStore.addLog({
    page: 'fish-helper',
    cardType: CARD_TYPE,
    operation,
    tokenId: token?.id,
    tokenName: token?.name,
    status,
    message: logMessage
  })
}

// 批量执行：遍历执行范围内的 Token
const runBatchTask = async (operation, taskFn) => {
  const params = activityParams.value
  if (!params) {
    message.warning('活动日期格式不正确，请输入6-7位日期，如260918')
    return
  }

  const sortedTokensList = [...tokenStore.gameTokens].sort((a, b) => {
    const nameA = (a.name || '未命名').toLowerCase()
    const nameB = (b.name || '未命名').toLowerCase()
    return nameA.localeCompare(nameB)
  })

  if (sortedTokensList.length === 0) {
    message.warning('没有可用的Token')
    return
  }

  const tokenIndices = connectionPool.parseTokenRange(executionRange.value)
  const targetTokens = connectionPool.getTargetTokens(sortedTokensList, tokenIndices)

  if (targetTokens.length === 0) {
    message.warning('执行范围内没有有效的Token')
    return
  }

  const rangeText = executionRange.value ? `范围${executionRange.value}` : '全部'
  isRunning.value = true
  runningOperation.value = operation
  message.info(`开始${operation}（${rangeText}），共${targetTokens.length}个Token...`)
  addLog(operation, 'info', `开始${operation}，${rangeText}，共${targetTokens.length}个Token`)

  try {
    await connectionPool.batchOperate(targetTokens, async (token) => {
      const tokenIndex = sortedTokensList.findIndex((t) => t.id === token.id) + 1
      try {
        await taskFn(token, tokenIndex, params)
      } catch (error) {
        addLog(operation, 'error', `【序号${tokenIndex}】[${token.name || token.id}]${operation}失败: ${error.message || error}`, token)
      }
    })
    message.success(`${operation}完成`)
  } catch (error) {
    message.error(`${operation}执行出错: ${error.message || error}`)
    addLog(operation, 'error', `${operation}执行出错: ${error.message || error}`)
  } finally {
    isRunning.value = false
    runningOperation.value = ''
  }
}

// 获取四圣通行证信息
const fetchWarOrderInfo = async (tokenId, actId) => {
  const resp = await tokenStore.sendActivityWarOrderGet(tokenId, { actId })
  return resp?.activity?.warOrderActivityInfo?.[actId]
}

// 领取任务奖励（missionIds 依次领取；未完成或出错都继续下一个，不中断）
const claimTaskRewards = async (operation, token, tokenIndex, actId, missionIds) => {
  if (missionIds.length === 0) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${token.name || token.id}]没有可领取的任务`, token)
    return
  }
  for (const missionId of missionIds) {
    try {
      await tokenStore.sendActivityWarOrderTaskClaim(token.id, { actId, missionId: Number(missionId) })
      addLog(operation, 'success', `【序号${tokenIndex}】[${token.name || token.id}]领取任务奖励成功 missionId=${missionId}`, token)
    } catch (error) {
      const errorText = String(error?.message || error)
      // 任务未完成/已领取属于正常情况，跳过继续下一个，不中断
      if (errorText.includes('任务未完成') || errorText.includes('任务未达成完成条件') || errorText.includes('已经领取过这个任务')) {
        addLog(operation, 'info', `【序号${tokenIndex}】[${token.name || token.id}]任务未完成，跳过 missionId=${missionId}，继续下一个`, token)
      } else {
        addLog(operation, 'warning', `【序号${tokenIndex}】[${token.name || token.id}]领取任务奖励失败 missionId=${missionId}: ${errorText}，继续下一个`, token)
      }
    }
    await delay()
  }
}

// 步骤：领取签到奖励
const stepClaimSignReward = async (operation, token, tokenIndex, params) => {
  // patchDay 固定为 0
  await tokenStore.sendActivityClaimSignReward(token.id, {
    activityId: params.activityId,
    patchDay: 0
  })
  addLog(operation, 'success', `【序号${tokenIndex}】[${token.name || token.id}]领取签到奖励成功 (activityId=${params.activityId}, patchDay=0)`, token)
}

// 步骤：领取累计抽奖奖励
// 先执行 activity_getlotteryinfo：
// - cumulativeClaimedMap 中没有任何 true（视为空）→ 从“累抽起始ID”开始领取
// - 否则从最后一个值为 true 的 id + 1 开始领取（如 69 为 true，则从 70 开始）
// 之后连续领取，直到领取失败为止，返回本次成功领取的个数
const claimCumulativeRewards = async (operation, token, tokenIndex) => {
  const tokenName = token.name || token.id
  const startId = Number(lotteryStartId.value) || 1
  let nextId = startId

  try {
    const lotteryInfoResp = await tokenStore.sendActivityGetLotteryInfo(token.id)
    const cumulativeClaimedMap = lotteryInfoResp?.lotteryInfo?.cumulativeClaimedMap || {}
    const claimedIds = Object.keys(cumulativeClaimedMap)
      .filter((id) => cumulativeClaimedMap[id] === true)
      .map((id) => Number(id))
      .filter((id) => Number.isFinite(id))

    if (claimedIds.length > 0) {
      nextId = Math.max(...claimedIds) + 1
    }
    addLog(operation, 'info', `【序号${tokenIndex}】[${tokenName}]累计抽奖奖励起始id=${nextId}（累抽起始ID=${startId}）`, token)
  } catch (error) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]获取抽奖信息失败: ${error.message || error}，使用起始id=${nextId}`, token)
  }

  let claimedCount = 0
  while (true) {
    try {
      await tokenStore.sendActivityClaimLotteryCumulative(token.id, { id: nextId })
      claimedCount++
      addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]领取累计抽奖奖励成功（id=${nextId}，本次第${claimedCount}个）`, token)
      nextId++
      await delay()
    } catch (error) {
      addLog(operation, 'info', `【序号${tokenIndex}】[${tokenName}]领取累计抽奖奖励失败（id=${nextId}）: ${error.message || error}，停止领取`, token)
      break
    }
  }
  return claimedCount
}

// 步骤：四圣抽奖
// 流程：十抽（times=10，最多3次，失败即转单抽）→ 单抽（times=1，最多10次）→
// 单抽失败则领取累计抽奖奖励（从已领取最大id+1或累抽起始ID开始，直到领取失败）→
// 领取成功则回到单抽；单抽次数用尽且领取失败时停止该Token
const stepLottery = async (operation, token, tokenIndex) => {
  const tokenName = token.name || token.id

  // 1. 十抽最多3次，某次失败则转单抽
  let tenCnt = 0
  while (tenCnt < 3) {
    try {
      await tokenStore.sendActivityLottery(token.id, { times: 10 })
      tenCnt++
      addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]十抽成功（第${tenCnt}/3次）`, token)
      await delay()
    } catch (error) {
      addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]十抽第${tenCnt + 1}/3次失败: ${error.message || error}，转单抽`, token)
      break
    }
  }
  await delay()

  // 2. 单抽与领取累计抽奖奖励交替执行
  // 单抽成功 → 继续单抽；单抽失败或次数用尽 → 领取累计奖励，成功领取过则回到单抽
  let singleCnt = 0

  while (true) {
    if (singleCnt < 10) {
      try {
        await tokenStore.sendActivityLottery(token.id, { times: 1 })
        singleCnt++
        addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]单抽成功（第${singleCnt}/10次）`, token)
        await delay()
        continue
      } catch (error) {
        addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]单抽第${singleCnt + 1}/10次失败: ${error.message || error}，尝试领取累计抽奖奖励`, token)
      }
    }

    const claimedCount = await claimCumulativeRewards(operation, token, tokenIndex)
    if (claimedCount > 0 && singleCnt < 10) {
      continue
    }

    addLog(
      operation,
      'error',
      `【序号${tokenIndex}】[${tokenName}]单抽${singleCnt >= 10 ? '次数已用尽' : '失败'}且领取累计抽奖奖励未成功，停止该Token抽奖`,
      token
    )
    break
  }
}

// 步骤：本日任务（taskClaimed 中为 false 的 missionId）
const stepClaimDailyTasks = async (operation, token, tokenIndex, params) => {
  const info = await fetchWarOrderInfo(token.id, params.actId)
  const taskClaimed = info?.taskClaimed || {}
  const missionIds = Object.keys(taskClaimed).filter((missionId) => taskClaimed[missionId] === false)
  await claimTaskRewards(operation, token, tokenIndex, params.actId, missionIds)
}

// 步骤：本期任务（complete 中的所有 missionId，跳过 taskClaimed 中已为 true 的）
const stepClaimPeriodTasks = async (operation, token, tokenIndex, params) => {
  const info = await fetchWarOrderInfo(token.id, params.actId)
  const complete = info?.complete || {}
  const taskClaimed = info?.taskClaimed || {}
  const missionIds = Object.keys(complete).filter((missionId) => taskClaimed[missionId] !== true)
  await claimTaskRewards(operation, token, tokenIndex, params.actId, missionIds)
}

// 步骤：领取通行证
const stepClaimWarOrder = async (operation, token, tokenIndex, params) => {
  await tokenStore.sendActivityWarOrderRewardClaim(token.id, { actId: params.actId })
  addLog(operation, 'success', `【序号${tokenIndex}】[${token.name || token.id}]领取通行证奖励成功 (actId=${params.actId})`, token)
}

// 步骤：领取抽奖任务奖励（missionId = 活动日期 + "105"）
const stepClaimLotteryTask = async (operation, token, tokenIndex, params) => {
  await tokenStore.sendActivityWarOrderTaskClaim(token.id, {
    actId: params.actId,
    missionId: params.lotteryMissionId
  })
  addLog(operation, 'success', `【序号${tokenIndex}】[${token.name || token.id}]领取抽奖任务奖励成功 (actId=${params.actId}, missionId=${params.lotteryMissionId})`, token)
}

// 领取签到奖励
const handleClaimSignReward = () => runBatchTask('领取签到奖励', (token, tokenIndex, params) => stepClaimSignReward('领取签到奖励', token, tokenIndex, params))

// 领取免费
const handleClaimFreeGoods = () => runBatchTask('领取免费', async (token, tokenIndex, params) => {
  await tokenStore.sendActivityCommonBuyGoods(token.id, { goodsId: params.goodsId })
  addLog('领取免费', 'success', `【序号${tokenIndex}】[${token.name || token.id}]领取免费成功 (goodsId=${params.goodsId})`, token)
})

// 领取通行证
const handleClaimWarOrder = () => runBatchTask('领取通行证', (token, tokenIndex, params) => stepClaimWarOrder('领取通行证', token, tokenIndex, params))

// 本期任务
const handleClaimPeriodTasks = () => runBatchTask('本期任务', (token, tokenIndex, params) => stepClaimPeriodTasks('本期任务', token, tokenIndex, params))

// 本日任务
const handleClaimDailyTasks = () => runBatchTask('本日任务', (token, tokenIndex, params) => stepClaimDailyTasks('本日任务', token, tokenIndex, params))

// 四圣抽奖
const handleLottery = () => runBatchTask('四圣抽奖', (token, tokenIndex) => stepLottery('四圣抽奖', token, tokenIndex))

// 一键兑换
// 输入 X,Y（如 5284,2）：X 为道具ID，通过 role_getroleinfo 读取该道具数量 Z
// activityId = 活动日期 + "3"，goodsId = 活动日期 + "3" + "0" + Y
// Y=2 时每份消耗5个，quantity = Z/5 取整；Y=3 时每份消耗3个，quantity = Z/3 取整
const handleExchangeCookie = () => {
  const parts = String(cookieExchangeParam.value || '').split(/[,，]/).map((item) => item.trim())
  if (parts.length !== 2 || !/^\d+$/.test(parts[0]) || !/^\d+$/.test(parts[1])) {
    message.warning('请输入 X,Y 格式的参数，如 5284,2')
    return
  }
  const itemId = Number(parts[0])
  const exchangeType = Number(parts[1])
  if (exchangeType !== 2 && exchangeType !== 3) {
    message.warning('Y 只能是 2 或 3')
    return
  }
  const unitCost = exchangeType === 2 ? 5 : 3

  runBatchTask('一键兑换', async (token, tokenIndex, params) => {
    const operation = '一键兑换'
    const tokenName = token.name || token.id

    const roleInfo = await tokenStore.sendMessageWithPromise(token.id, 'role_getroleinfo', {}, 10000)
    const items = roleInfo?.role?.items || {}
    const item = items[itemId] || items[String(itemId)]
    const z = item?.quantity || 0

    const quantity = Math.floor(z / unitCost)
    if (quantity <= 0) {
      addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]道具${itemId}数量${z}，不足${unitCost}个，跳过兑换`, token)
      return
    }

    const activityId = params.exchangeActivityId
    const goodsId = Number(`${params.exchangeGoodsPrefix}${exchangeType}`)
    await tokenStore.sendActivityExchange(token.id, { activityId, goodsId, quantity })
    addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]兑换成功 (activityId=${activityId}, goodsId=${goodsId}, quantity=${quantity})`, token)
    await delay()
  })
}

// 一键四圣：依次执行 领取签到奖励 → 四圣抽奖（一次十抽）→ 领取累计抽奖奖励 → 本日任务 → 领取通行证 → 领取抽奖任务奖励
const handleOneKeyFourSaints = () => runBatchTask('一键四圣', async (token, tokenIndex, params) => {
  const operation = '一键四圣'

  try {
    await stepClaimSignReward(operation, token, tokenIndex, params)
  } catch (error) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${token.name || token.id}]领取签到奖励失败: ${error.message || error}，继续下一步`, token)
  }
  await delay()

  try {
    await tokenStore.sendActivityLottery(token.id, { times: 10 })
    addLog(operation, 'success', `【序号${tokenIndex}】[${token.name || token.id}]十抽成功（times=10）`, token)
  } catch (error) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${token.name || token.id}]十抽失败: ${error.message || error}，继续下一步`, token)
  }
  await delay()

  try {
    await claimCumulativeRewards(operation, token, tokenIndex)
  } catch (error) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${token.name || token.id}]领取累计抽奖奖励失败: ${error.message || error}，继续下一步`, token)
  }
  await delay()

  try {
    await stepClaimDailyTasks(operation, token, tokenIndex, params)
  } catch (error) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${token.name || token.id}]本日任务失败: ${error.message || error}，继续下一步`, token)
  }
  await delay()

  try {
    await stepClaimWarOrder(operation, token, tokenIndex, params)
  } catch (error) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${token.name || token.id}]领取通行证失败: ${error.message || error}，继续下一步`, token)
  }
  await delay()

  try {
    await stepClaimLotteryTask(operation, token, tokenIndex, params)
  } catch (error) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${token.name || token.id}]领取抽奖任务奖励失败: ${error.message || error}`, token)
  }
})

// 激活照片
const handleActivatePhoto = () => runBatchTask('激活照片', async (token, tokenIndex, params) => {
  const operation = '激活照片'
  const tokenName = token.name || token.id

  // 1. 获取5290道具数量
  const roleInfo = await tokenStore.sendMessageWithPromise(token.id, 'role_getroleinfo', {}, 10000)
  const items = roleInfo?.role?.items || {}
  const item5290 = items['5290'] || items[5290]
  const count5290 = item5290?.quantity || 0

  if (count5290 < 10) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]5290道具数量${count5290}，不足10个，跳过`, token)
    return
  }

  const executeTimes = Math.floor(count5290 / 10)
  addLog(operation, 'info', `【序号${tokenIndex}】[${tokenName}]5290道具数量${count5290}，可执行${executeTimes}次`, token)

  // 2. 获取活动信息，查找photoActivityInfo
  const activityInfo = await tokenStore.sendMessageWithPromise(token.id, 'activity_get', {}, 10000)

  // 响应结构：{activity: {photoActivityInfo: {activityId: {num: 已用数量, pieceId: 当前pieceId}}}}
  const photoActivityInfo = activityInfo?.activity?.photoActivityInfo || {}

  // 获取activityId和photoActivityInfo详情
  const activityIdStr = Object.keys(photoActivityInfo)[0]
  if (!activityIdStr) {
    addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]没有找到photoActivityInfo`, token)
    return
  }

  const activityId = Number(activityIdStr)
  const photoActivityDetail = photoActivityInfo[activityIdStr] || {}
  const startPieceId = photoActivityDetail.pieceId || 11
  const usedNum = photoActivityDetail.num || 0

  addLog(operation, 'info', `【序号${tokenIndex}】[${tokenName}]activityId=${activityId}, 起始pieceId=${startPieceId}, 已用数量num=${usedNum}`, token)

  // 3. 构建pieceId列表（28个：11-14, 21-24, 31-34, 41-44, 51-54, 61-64, 71-74）
  const pieceIdList = []
  for (let row = 1; row <= 7; row++) {
    for (let col = 1; col <= 4; col++) {
      pieceIdList.push(row * 10 + col)
    }
  }

  // 4. 找到起始pieceId的索引
  let startIndex = pieceIdList.indexOf(startPieceId)
  if (startIndex === -1) {
    startIndex = 0
  }

  // 5. 执行activity_photo和activity_claimphotoreward命令
  let executedTimes = 0
  let lastFailedPieceId = null

  for (let i = 0; i < executeTimes && executedTimes < executeTimes; i++) {
    const pieceIdIndex = (startIndex + i) % pieceIdList.length
    const pieceId = pieceIdList[pieceIdIndex]

    // 如果上一次activity_photo失败，先执行上一次的activity_claimphotoreward
    if (lastFailedPieceId !== null) {
      try {
        await tokenStore.sendActivityClaimphotoreward(token.id, { activityId: activityId, pieceId: lastFailedPieceId })
        addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]补领照片奖励成功 (pieceId=${lastFailedPieceId})`, token)
        lastFailedPieceId = null
      } catch (error) {
        addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]补领照片奖励失败 (pieceId=${lastFailedPieceId}): ${error.message || error}`, token)
      }
      await delay()
    }

    // 计算本次需要使用的数量：第一次执行时补齐10个，后续每次10个
    const numToUse = (i === 0 && usedNum > 0) ? (10 - usedNum) : 10

    // 执行activity_photo
    try {
      await tokenStore.sendActivityPhoto(token.id, { activityId: activityId, num: numToUse, pieceId: pieceId })
      addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]激活照片成功 (pieceId=${pieceId}, num=${numToUse})`, token)
      await delay()

      // 执行activity_claimphotoreward
      try {
        await tokenStore.sendActivityClaimphotoreward(token.id, { activityId: activityId, pieceId: pieceId })
        addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]领取照片奖励成功 (pieceId=${pieceId})`, token)
        executedTimes++
      } catch (error) {
        addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]领取照片奖励失败 (pieceId=${pieceId}): ${error.message || error}，下次补领`, token)
        lastFailedPieceId = pieceId
      }
    } catch (error) {
      addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]激活照片失败 (pieceId=${pieceId}): ${error.message || error}，下次补领`, token)
      lastFailedPieceId = pieceId
    }

    await delay()
  }

  // 最后一次如果还有未领取的奖励，尝试补领
  if (lastFailedPieceId !== null) {
    try {
      await tokenStore.sendActivityClaimphotoreward(token.id, { activityId: activityId, pieceId: lastFailedPieceId })
      addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]补领照片奖励成功 (pieceId=${lastFailedPieceId})`, token)
    } catch (error) {
      addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]补领照片奖励失败 (pieceId=${lastFailedPieceId}): ${error.message || error}`, token)
    }
  }

  addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]激活照片完成，共执行${executedTimes}次`, token)
})

// 批量兑换道具
// 兑换规则：
// - 道具16：25个换1个，限制10个，goodsId = baseStr + "216"
// - 道具17：25个换1个，限制5个，goodsId = baseStr + "217"
// - 道具12：10个换1个，限制20个，goodsId = baseStr + "212"
// - 道具13：10个换1个，限制10个，goodsId = baseStr + "213"
// - 道具14：10个换1个，限制50个，goodsId = baseStr + "214"
// 兑换顺序：16 → 17 → 12 → 13 → 14，前一种换满再换下一种
const handleBatchExchangeItems = () => {
  const itemId = Number(exchangeItemId.value)
  if (!itemId || isNaN(itemId)) {
    message.warning('请输入兑换道具ID')
    return
  }

  runBatchTask('批量兑换道具', async (token, tokenIndex, params) => {
    const operation = '批量兑换道具'
    const tokenName = token.name || token.id
    const baseStr = params.baseStr

    // 1. 获取兑换道具数量
    const roleInfo = await tokenStore.sendMessageWithPromise(token.id, 'role_getroleinfo', {}, 10000)
    const items = roleInfo?.role?.items || {}
    const item = items[itemId] || items[String(itemId)]
    let remainCount = item?.quantity || 0

    addLog(operation, 'info', `【序号${tokenIndex}】[${tokenName}]兑换道具${itemId}数量${remainCount}`, token)

    if (remainCount <= 0) {
      addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]兑换道具数量不足，跳过`, token)
      return
    }

    await delay()

    // 2. 获取已兑换数量
    const activityInfo = await tokenStore.sendMessageWithPromise(token.id, 'activity_get', {}, 10000)
    const commonActivityInfo = activityInfo?.activity?.commonActivityInfo || {}

    // 查找包含目标goodsId记录的activityId
    const exchangedRecord = {}
    for (const [actId, actInfo] of Object.entries(commonActivityInfo)) {
      const record = actInfo?.record || {}
      for (const [goodsId, count] of Object.entries(record)) {
        exchangedRecord[goodsId] = (exchangedRecord[goodsId] || 0) + count
      }
    }

    addLog(operation, 'info', `【序号${tokenIndex}】[${tokenName}]已兑换记录: ${JSON.stringify(exchangedRecord)}`, token)

    await delay()

    // 3. 定义兑换规则（顺序：16 → 17 → 12 → 13 → 14）
    const exchangeRules = [
      { suffix: '216', cost: 25, limit: 10, name: '道具16' },
      { suffix: '217', cost: 25, limit: 5, name: '道具17' },
      { suffix: '212', cost: 10, limit: 20, name: '道具12' },
      { suffix: '213', cost: 10, limit: 10, name: '道具13' },
      { suffix: '214', cost: 10, limit: 50, name: '道具14' }
    ]

    // 4. 按顺序兑换
    const activityId = Number(baseStr + '11')
    let totalExchanged = 0

    for (const rule of exchangeRules) {
      if (remainCount < rule.cost) {
        addLog(operation, 'info', `【序号${tokenIndex}】[${tokenName}]剩余${remainCount}个，不足${rule.cost}个，跳过${rule.name}`, token)
        continue
      }

      const goodsId = Number(baseStr + rule.suffix)
      const alreadyExchanged = exchangedRecord[String(goodsId)] || 0
      const canExchangeCount = rule.limit - alreadyExchanged

      if (canExchangeCount <= 0) {
        addLog(operation, 'info', `【序号${tokenIndex}】[${tokenName}]${rule.name}已换满${rule.limit}个，跳过`, token)
        continue
      }

      // 计算本次可兑换数量
      const maxByResource = Math.floor(remainCount / rule.cost)
      const exchangeCount = Math.min(maxByResource, canExchangeCount)

      if (exchangeCount <= 0) {
        continue
      }

      try {
        await tokenStore.sendActivityExchange(token.id, { activityId, goodsId, quantity: exchangeCount })
        remainCount -= exchangeCount * rule.cost
        totalExchanged += exchangeCount
        addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]兑换${rule.name}成功 (goodsId=${goodsId}, 数量=${exchangeCount}, 剩余=${remainCount})`, token)
        await delay()
      } catch (error) {
        addLog(operation, 'warning', `【序号${tokenIndex}】[${tokenName}]兑换${rule.name}失败 (goodsId=${goodsId}): ${error.message || error}`, token)
      }
    }

    addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]批量兑换道具完成，共兑换${totalExchanged}次，剩余道具${remainCount}个`, token)
  })
}

// 批量更换四圣道具
// 依次执行 activity_exchange（quantity 固定 1），某条命令出错则跳到下一条：
// - activityId = 活动日期前6位 + "6"，goodsId = 活动日期前6位 + "609"，最多2次
// - activityId = 活动日期前6位 + "3"，goodsId = 活动日期前6位 + "302"，最多9次
// - activityId = 活动日期前6位 + "3"，goodsId = 活动日期前6位 + "303"，执行1次
const handleBatchChangeItems = () => {
  runBatchTask('批量更换四圣道具', async (token, tokenIndex, params) => {
    const operation = '批量更换四圣道具'
    const tokenName = token.name || token.id
    const baseStr = params.baseStr

    const commands = [
      { activityId: Number(`${baseStr}6`), goodsId: Number(`${baseStr}609`), maxTimes: 2 },
      { activityId: Number(`${baseStr}3`), goodsId: Number(`${baseStr}302`), maxTimes: 9 },
      { activityId: Number(`${baseStr}3`), goodsId: Number(`${baseStr}303`), maxTimes: 1 }
    ]

    for (const command of commands) {
      let successCount = 0
      while (successCount < command.maxTimes) {
        try {
          await tokenStore.sendActivityExchange(token.id, {
            activityId: command.activityId,
            goodsId: command.goodsId,
            quantity: 1
          })
          successCount++
          addLog(
            operation,
            'success',
            `【序号${tokenIndex}】[${tokenName}]更换成功 (activityId=${command.activityId}, goodsId=${command.goodsId}, 第${successCount}/${command.maxTimes}次)`,
            token
          )
          await delay()
        } catch (error) {
          addLog(
            operation,
            'warning',
            `【序号${tokenIndex}】[${tokenName}]更换失败 (activityId=${command.activityId}, goodsId=${command.goodsId}): ${error.message || error}，执行下一个命令`,
            token
          )
          break
        }
      }
    }

    addLog(operation, 'success', `【序号${tokenIndex}】[${tokenName}]批量更换四圣道具完成`, token)
  })
}
</script>
