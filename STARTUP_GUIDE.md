# Windows 启动指南

## 问题修复

### 1. MACRO 未定义错误修复

#### 1.1 修改 `bin/claude-haha` 脚本

修改 `bin/claude-haha` 脚本，添加 `--preload ./preload.ts` 参数：

```bash
# bin/claude-haha 文件中修改这两处：

# Force recovery CLI (simple readline REPL, no Ink TUI)
if [[ "${CLAUDE_CODE_FORCE_RECOVERY_CLI:-0}" == "1" ]]; then
  exec bun $ENV_FILE_FLAG --preload ./preload.ts ./src/localRecoveryCli.ts "$@"
fi

# Default: full CLI with Ink TUI
exec bun $ENV_FILE_FLAG --preload ./preload.ts ./src/entrypoints/cli.tsx "$@"
```

#### 1.2 修改 `src/server/services/conversationService.ts`

在 Windows 上，服务器启动 CLI 子进程时也需要添加 `--preload` 参数。在 `resolveCliArgs` 方法中添加：

```typescript
if (process.platform === 'win32') {
  const preloadPath = path.resolve(import.meta.dir, '../../../preload.ts')
  return [
    process.execPath,
    '--preload',
    preloadPath,
    path.resolve(import.meta.dir, '../../entrypoints/cli.tsx'),
    ...baseArgs,
  ]
}
```

---

## 启动命令

### 终端1：后端

```bash
cd D:/cc-haha
SERVER_PORT=3456 bun run src/server/index.ts
```

### 终端2：前端

```bash
cd D:/cc-haha/desktop
bun run dev
```

### 访问地址

```
http://localhost:1420
```

---

## MiniMax 2.7 配置（已配置完成）

### 方式一：API 添加（已执行）

```powershell
# 1. 创建 Provider
Invoke-RestMethod -Uri "http://127.0.0.1:3456/api/providers" -Method POST -ContentType "application/json" -Body '{
  "presetId": "minimax",
  "name": "MiniMax",
  "apiKey": "你的API_KEY",
  "baseUrl": "https://api.minimaxi.com/anthropic",
  "apiFormat": "anthropic",
  "models": {
    "main": "MiniMax-M2.7",
    "haiku": "MiniMax-M2.7",
    "sonnet": "MiniMax-M2.7",
    "opus": "MiniMax-M2.7"
  }
}'

# 2. 激活 Provider（假设返回的 ID 是 xxx）
Invoke-RestMethod -Uri "http://127.0.0.1:3456/api/providers/xxx/activate" -Method POST
```

### 方式二：网页 UI 添加

1. 打开 http://localhost:1420
2. 点击 Settings（设置 ⚙️）
3. 找到 API Providers
4. 点击 Add Provider
5. 选择 MiniMax
6. 填入 API Key 并保存

---

## 端口被占用解决方法

```powershell
# 查看占用端口的进程
netstat -ano | findstr :3456

# 杀掉进程（假设 PID 是 74436）
taskkill /F /PID 74436
```

---

## 增大输出 Tokens 限制（适配 MiniMax 200K context）

默认 Claude Code 输出上限是 64K，需要修改代码来匹配 MiniMax 的 204,800 context window。

### 修改 `src/utils/context.ts`

找到以下常量并修改值：

```typescript
// Maximum output tokens for compact operations
export const COMPACT_MAX_OUTPUT_TOKENS = 20_000

// Default max output tokens
const MAX_OUTPUT_TOKENS_DEFAULT = 32_000
const MAX_OUTPUT_TOKENS_UPPER_LIMIT = 200_000  // 改这里：64_000 -> 200_000

// Capped default for slot-reservation optimization...
export const CAPPED_DEFAULT_MAX_TOKENS = 8_000
export const ESCALATED_MAX_TOKENS = 200_000  // 改这里：64_000 -> 200_000
```

修改后重启后端使生效。

---

## Windows 无法切换到其他驱动器问题修复

### 后端修改 `src/server/api/filesystem.ts`

1. 允许访问所有 Windows 驱动器（在 `isAllowedFilesystemPath` 函数中添加）：

```typescript
// Windows: allow accessing all drives (e.g., D:\, E:\, etc.)
if (process.platform === 'win32') {
  const driveLetter = resolvedPath.charAt(0).toUpperCase()
  if (driveLetter >= 'A' && driveLetter <= 'Z' && resolvedPath.charAt(1) === ':') {
    return true
  }
}
```

2. 添加 `/api/filesystem/drives` 接口返回可用驱动器列表：

```typescript
if (pathname === '/api/filesystem/drives') {
  return handleGetDrives()
}

async function handleGetDrives(): Promise<Response> {
  const drives: { name: string; path: string; isDirectory: boolean }[] = []
  if (process.platform === 'win32') {
    for (let i = 65; i <= 90; i++) {
      const letter = String.fromCharCode(i)
      const drivePath = `${letter}:\\`
      try {
        fs.accessSync(drivePath, fs.constants.R_OK)
        drives.push({ name: `${letter}:`, path: drivePath, isDirectory: true })
      } catch { /* drive not accessible */ }
    }
  } else {
    drives.push({ name: '/', path: '/', isDirectory: true })
  }
  return json({ drives })
}
```

3. 修复 Windows 默认路径（当 path 为空时）：

```typescript
if (rawPath) {
  targetPath = rawPath
} else if (process.env.HOME) {
  targetPath = process.env.HOME
} else if (process.platform === 'win32') {
  targetPath = process.cwd().substring(0, 2) + '\\'
} else {
  targetPath = '/'
}
```

### 前端修改 `desktop/src/api/filesystem.ts`

添加 `getDrives` API 方法：

```typescript
getDrives() {
  return api.get<DrivesResult>('/api/filesystem/drives')
}
```

### 前端修改 `desktop/src/components/shared/DirectoryPicker.tsx`

1. 添加 `isWindows` 函数（兼容浏览器和 Node.js）：

```typescript
function isWindows(): boolean {
  if (typeof process !== 'undefined' && process.platform === 'win32') {
    return true
  }
  if (typeof navigator !== 'undefined') {
    return navigator.platform.toLowerCase().includes('win')
  }
  return false
}
```

2. 添加 `showDrives` 和 `drives` 状态，以及加载驱动器列表的 `loadDrives` 函数：

```typescript
const [drives, setDrives] = useState<DirEntry[]>([])
const [showDrives, setShowDrives] = useState(false)

const loadDrives = async () => {
  setLoading(true)
  try {
    const result = await filesystemApi.getDrives()
    if (result.drives && result.drives.length > 0) {
      setDrives(result.drives)
      setShowDrives(true)
    } else {
      setDrives([])
      setShowDrives(false)
    }
  } catch {
    setDrives([])
    setShowDrives(false)
  }
  setLoading(false)
}
```

3. 修改 `handleBrowseMode` 在 Windows 上先显示驱动器列表：

```typescript
const handleBrowseMode = () => {
  setMode('browse')
  if (isWindows()) {
    setShowDrives(true)
    loadDrives()
    setBrowsePath('')
    setBrowseEntries([])
  } else {
    setShowDrives(false)
    loadBrowseDir('/')
  }
}
```

4. 修改目录浏览 UI，在 Windows 上显示驱动器列表和"Back to Drives"按钮。