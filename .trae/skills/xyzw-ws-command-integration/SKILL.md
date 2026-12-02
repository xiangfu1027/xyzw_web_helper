---
name: xyzw-ws-command-integration
description: Wire a game WebSocket command end-to-end in this repo. Use when asked to register a command in xyzwWebSocket, add its response mapping, or add a tokenStore caller. Do not use for UI-only changes.
---

# 新增 WebSocket 游戏命令全链路接入

把一条游戏 WS 命令从「构建函数」接到「业务组件可调用」，共 4 层。任何一层缺失都会导致 `Unknown cmd` 或 Promise 永不 resolve。

## 第 1 层：构建函数 `src/utils/gameCommands.js`

在命令对象里添加方法（按现有分组追加，保持相邻命令风格一致）：

```js
  /**
   * 命令说明（写清业务含义）
   */
  warguess_startguess(ack = 0, seq = 0, params = {}) {
    return {
      ack,
      body: this.g_utils.bon.encode({
        legionId: params.legionId,
        guessCoin: params.guessCoin
      }),
      cmd: "warguess_startguess",
      seq,
      time: Date.now()
    }
  }
```

- 只传透传参数时用 `body: this.g_utils.bon.encode({ ...params })`；字段固定时逐个列出并取 `params.xxx`。
- 键名必须是合法标识符，写 `guessCoin: params.guessCoin`。历史上出现过 `guessCoin":params.guessCoin` 这种多引号错误，会让**整个模块** SyntaxError 并拖垮全部命令。
- 改完必须校验：

```bash
node --check "src/utils/gameCommands.js"
```

## 第 2 层：CommandRegistry 注册 `src/utils/xyzwWebSocket.js`

在 `registerDefaultCommands(reg)`（`export function registerDefaultCommands`，约 L150 起）的 `.register(...)` 链中，加到语义相近的分组：

```js
    .register("warguess_startguess")
    .register("warguess_getguesscoinreward")
```

- 需要默认参数时写 `.register("cmd", { key: value })`。
- 不注册会在发送时抛 `Unknown cmd`。

## 第 3 层：响应映射 `src/utils/xyzwWebSocket.js`

在 `XyzwWebSocketClient` 内的 `const responseToCommandMap = { ... }`（约 L1268）中加 1:1 映射，规则是「响应命令 → 请求命令」，即去掉 `resp` 后缀：

```js
      warguess_startguessresp: "warguess_startguess",
      warguess_getguesscoinrewardresp: "warguess_getguesscoinreward",
```

- 必须放在「同步响应映射（优先级低）」区块之前。
- 漏掉映射时 `sendMessageWithPromise` 收不到响应，只能等超时。

## 第 4 层：tokenStore 封装 `src/stores/tokenStore.ts`

在同类 `sendXxx` 函数附近添加，命名用 `send` + 帕斯卡命令名：

```ts
  // 发送盐场竞猜（参数与 gameCommands.js 一致：{ legionId, guessCoin }）
  const sendWarGuessStartGuess = (tokenId: string, params = {}) => {
    return sendMessageWithPromise(tokenId, "warguess_startguess", params);
  };
```

然后把函数名加进 store 的返回对象（`return { ... }` 中与 `sendActivityClaimWeekActReward` 等相邻处），否则组件侧拿不到。

## 第 5 层（按需）：业务组件调用

```js
await tokenStore.sendWarGuessStartGuess(token.id, { legionId, guessCoin })
```

批量按执行范围执行时，复用 `CommonTasksCard.vue` 里的 `resolveRangeTokens()` 与 `ensureTokenConnected()`，不要再写一套。

## 完成检查清单

1. `node --check "src/utils/gameCommands.js"` 通过。
2. 命令字符串在三处完全一致：构建函数 `cmd`、`.register(...)`、`responseToCommandMap` 的键（去 `resp`）。
3. `tokenStore` 中函数已加入返回对象。
4. 页面 `npm run lint` 若因项目 ESLint 配置报 `import/order` 规则缺失而失败，属既有问题，不要据此判断改动有错；改用 `node --check` 与人工核对。
