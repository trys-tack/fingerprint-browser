# 指纹浏览器架构设计文档

## 1. 项目概述

### 1.1 项目目标
开发一款功能完善的指纹浏览器，支持浏览器指纹伪装、多账号管理、代理配置等功能，用于隐私保护和多账号运营场景。

### 1.2 核心特性
- 🎭 完整的浏览器指纹伪装（Canvas、WebGL、Audio、字体等）
- 👥 多配置文件管理（支持导入/导出）
- 🌐 代理支持（HTTP/HTTPS/SOCKS5）
- 🔒 数据隔离（Cookie、LocalStorage、Cache）
- 🖥️ 图形化管理界面
- 🤖 自动化API支持
- 📊 指纹检测工具集成

## 2. 技术架构

### 2.1 技术栈选择
```
前端界面：Electron + React + TypeScript
浏览器内核：Puppeteer + Chrome/Chromium
后端服务：Node.js + Express
数据存储：SQLite（配置）+ File System（用户数据）
```

### 2.2 架构层次

```
┌─────────────────────────────────────────────────────────┐
│                    GUI Layer (Electron)                  │
│           React + TypeScript + Ant Design                │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                  Application Layer                       │
│  - Profile Manager    - Proxy Manager                    │
│  - Fingerprint Engine - Session Controller               │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                   Browser Layer                          │
│        Puppeteer + Chrome DevTools Protocol              │
└─────────────────────────────────────────────────────────┘
                            ↓
┌─────────────────────────────────────────────────────────┐
│                    Storage Layer                         │
│  - SQLite (Configs)  - File System (User Data)           │
└─────────────────────────────────────────────────────────┘
```

## 3. 核心模块设计

### 3.1 指纹引擎 (Fingerprint Engine)

负责生成和注入各种浏览器指纹信息。

#### 3.1.1 指纹类型

**基础指纹**
- User-Agent
- 屏幕分辨率 (Screen Resolution)
- 时区 (Timezone)
- 语言 (Languages)
- 平台 (Platform)
- CPU 核心数 (Hardware Concurrency)
- 设备内存 (Device Memory)

**高级指纹**
- Canvas 指纹
- WebGL 指纹
- Audio Context 指纹
- 字体指纹 (Font Fingerprint)
- WebRTC 指纹
- Battery API
- Media Devices
- Permissions

**硬件指纹**
- GPU Vendor/Renderer
- Touch Support
- Max Touch Points
- Pointer Type

#### 3.1.2 指纹生成策略

```typescript
interface FingerprintProfile {
  // 基础信息
  userAgent: string;
  platform: string;
  language: string;
  timezone: string;
  
  // 屏幕信息
  screen: {
    width: number;
    height: number;
    availWidth: number;
    availHeight: number;
    colorDepth: number;
    pixelDepth: number;
  };
  
  // 硬件信息
  hardware: {
    cpuCores: number;
    deviceMemory: number;
    gpu: {
      vendor: string;
      renderer: string;
    };
  };
  
  // Canvas 指纹
  canvas: {
    noise: number; // 噪声强度 0-1
    seed: string;  // 随机种子
  };
  
  // WebGL 指纹
  webgl: {
    vendor: string;
    renderer: string;
    unmaskedVendor: string;
    unmaskedRenderer: string;
  };
  
  // Audio 指纹
  audio: {
    noise: number;
    seed: string;
  };
  
  // 字体
  fonts: string[];
  
  // WebRTC
  webrtc: {
    enabled: boolean;
    localIP: string;
    publicIP: string;
  };
}
```

### 3.2 配置管理器 (Profile Manager)

管理多个浏览器配置文件。

#### 3.2.1 配置文件结构

```typescript
interface BrowserProfile {
  id: string;
  name: string;
  group: string;
  
  // 指纹配置
  fingerprint: FingerprintProfile;
  
  // 代理配置
  proxy: {
    type: 'none' | 'http' | 'https' | 'socks5';
    host: string;
    port: number;
    username?: string;
    password?: string;
  };
  
  // 启动参数
  launchOptions: {
    headless: boolean;
    windowSize: { width: number; height: number };
    args: string[];
  };
  
  // 用户数据路径
  userDataDir: string;
  
  // 元数据
  metadata: {
    createdAt: Date;
    updatedAt: Date;
    lastUsed: Date;
    tags: string[];
    notes: string;
  };
}
```

#### 3.2.2 功能列表
- ✅ 创建/编辑/删除配置
- ✅ 配置导入/导出
- ✅ 配置分组管理
- ✅ 批量操作
- ✅ 配置模板

### 3.3 浏览器控制器 (Browser Controller)

控制浏览器实例的启动、停止和管理。

```typescript
class BrowserController {
  // 启动浏览器
  async launch(profileId: string): Promise<Browser>;
  
  // 停止浏览器
  async close(profileId: string): Promise<void>;
  
  // 获取浏览器实例
  getBrowser(profileId: string): Browser | null;
  
  // 获取所有运行中的浏览器
  getRunningBrowsers(): Browser[];
  
  // 重启浏览器
  async restart(profileId: string): Promise<void>;
}
```

### 3.4 代理管理器 (Proxy Manager)

```typescript
interface ProxyConfig {
  id: string;
  name: string;
  type: 'http' | 'https' | 'socks5';
  host: string;
  port: number;
  username?: string;
  password?: string;
  
  // 代理检测
  status: 'unknown' | 'active' | 'failed';
  latency?: number;
  country?: string;
  
  metadata: {
    createdAt: Date;
    lastChecked: Date;
  };
}

class ProxyManager {
  // 添加代理
  async addProxy(config: ProxyConfig): Promise<void>;
  
  // 检测代理
  async testProxy(proxyId: string): Promise<boolean>;
  
  // 批量检测
  async testAllProxies(): Promise<void>;
  
  // 获取可用代理
  getAvailableProxies(): ProxyConfig[];
}
```

### 3.5 指纹检测工具 (Fingerprint Detector)

集成常见的指纹检测网站，验证伪装效果。

```typescript
interface DetectionResult {
  site: string;
  score: number;
  details: Record<string, any>;
  timestamp: Date;
}

class FingerprintDetector {
  // 检测指纹
  async detect(profileId: string): Promise<DetectionResult[]>;
  
  // 支持的检测网站
  sites = [
    'https://browserleaks.com/canvas',
    'https://browserleaks.com/webgl',
    'https://pixelscan.net/',
    'https://bot.sannysoft.com/',
    'https://abrahamjuliot.github.io/creepjs/',
  ];
}
```

## 4. 数据存储设计

### 4.1 数据库表结构

#### 4.1.1 profiles 表
```sql
CREATE TABLE profiles (
  id TEXT PRIMARY KEY,
  name TEXT NOT NULL,
  group_name TEXT,
  fingerprint_data TEXT NOT NULL, -- JSON
  proxy_config TEXT, -- JSON
  launch_options TEXT, -- JSON
  user_data_dir TEXT,
  tags TEXT, -- JSON array
  notes TEXT,
  created_at DATETIME,
  updated_at DATETIME,
  last_used DATETIME
);
```

#### 4.1.2 proxies 表
```sql
CREATE TABLE proxies (
  id TEXT PRIMARY KEY,
  name TEXT,
  type TEXT NOT NULL,
  host TEXT NOT NULL,
  port INTEGER NOT NULL,
  username TEXT,
  password TEXT,
  status TEXT,
  latency INTEGER,
  country TEXT,
  created_at DATETIME,
  last_checked DATETIME
);
```

#### 4.1.3 sessions 表
```sql
CREATE TABLE sessions (
  id TEXT PRIMARY KEY,
  profile_id TEXT,
  start_time DATETIME,
  end_time DATETIME,
  duration INTEGER,
  page_visits INTEGER,
  FOREIGN KEY (profile_id) REFERENCES profiles(id)
);
```

### 4.2 文件系统结构

```
fingerprint-browser/
├── data/
│   ├── database.db              # SQLite 数据库
│   ├── profiles/                # 用户数据目录
│   │   ├── {profile-id-1}/
│   │   │   ├── Default/
│   │   │   ├── Cache/
│   │   │   └── Cookies
│   │   └── {profile-id-2}/
│   └── exports/                 # 导出的配置文件
├── logs/                        # 日志文件
└── temp/                        # 临时文件
```

## 5. 指纹注入实现

### 5.1 注入时机
在页面加载之前通过 Puppeteer 的 `page.evaluateOnNewDocument()` 注入脚本。

### 5.2 注入脚本示例

```javascript
// Canvas 指纹伪装
function injectCanvasNoise(noise = 0.1, seed = 'random') {
  const originalToDataURL = HTMLCanvasElement.prototype.toDataURL;
  const originalToBlob = HTMLCanvasElement.prototype.toBlob;
  const originalGetImageData = CanvasRenderingContext2D.prototype.getImageData;
  
  // 基于种子生成伪随机数
  function seededRandom(seed) {
    let x = Math.sin(seed++) * 10000;
    return x - Math.floor(x);
  }
  
  // 添加噪声到 ImageData
  function addNoise(imageData, noise, seed) {
    const data = imageData.data;
    for (let i = 0; i < data.length; i += 4) {
      const r = seededRandom(seed + i);
      if (r < noise) {
        data[i] = data[i] ^ 1; // 翻转最低位
      }
    }
    return imageData;
  }
  
  // 重写方法...
}

// WebGL 指纹伪装
function injectWebGLNoise(vendor, renderer) {
  const getParameter = WebGLRenderingContext.prototype.getParameter;
  WebGLRenderingContext.prototype.getParameter = function(parameter) {
    if (parameter === 37445) return vendor;  // UNMASKED_VENDOR_WEBGL
    if (parameter === 37446) return renderer; // UNMASKED_RENDERER_WEBGL
    return getParameter.call(this, parameter);
  };
}

// User-Agent 伪装（通过 CDP）
// navigator.userAgent 是只读的，需要通过 CDP 协议修改
```

## 6. API 设计

### 6.1 RESTful API

```typescript
// 配置管理
POST   /api/profiles              # 创建配置
GET    /api/profiles              # 获取配置列表
GET    /api/profiles/:id          # 获取配置详情
PUT    /api/profiles/:id          # 更新配置
DELETE /api/profiles/:id          # 删除配置

// 浏览器控制
POST   /api/browser/:id/launch    # 启动浏览器
POST   /api/browser/:id/close     # 关闭浏览器
GET    /api/browser/running        # 获取运行中的浏览器

// 代理管理
POST   /api/proxies               # 添加代理
GET    /api/proxies               # 获取代理列表
POST   /api/proxies/:id/test      # 测试代理

// 指纹检测
POST   /api/detect/:id            # 检测指纹
```

### 6.2 WebSocket API

用于实时通信（浏览器状态、日志等）。

```typescript
// 客户端订阅
ws.send({ type: 'subscribe', profileId: 'xxx' });

// 服务端推送
{
  type: 'browser.status',
  profileId: 'xxx',
  status: 'running',
  data: { ... }
}
```

## 7. 主流指纹浏览器对比

### 7.1 市场调研

| 产品 | 核心功能 | 价格 | 特色 |
|------|---------|------|------|
| **AdsPower** | 多账号管理、RPA、团队协作 | $9-699/月 | 国产、中文友好 |
| **BitBrowser** | 指纹伪装、多开 | ¥200-2000/月 | 性价比高 |
| **Multilogin** | 企业级、API | $99-399/月 | 老牌、功能最全 |
| **GoLogin** | 云端配置、移动端 | $24-149/月 | 支持移动设备 |
| **Kameleo** | 本地运行、隐私 | €59-199/月 | 注重隐私 |

### 7.2 功能对标

**必备功能（P0）**
- ✅ Canvas/WebGL/Audio 指纹伪装
- ✅ 多配置文件管理
- ✅ 代理支持
- ✅ Cookie 导入/导出
- ✅ User-Agent 伪装

**重要功能（P1）**
- ✅ 指纹检测工具集成
- ✅ 配置模板库
- ✅ 批量操作
- ✅ API 支持
- ✅ 团队协作（多用户）

**增值功能（P2）**
- 🔄 RPA 自动化
- 🔄 云同步
- 🔄 移动设备模拟
- 🔄 Cookie 市场
- 🔄 AI 助手

## 8. 开发计划

### Phase 1: 核心功能（2-3周）
- [ ] 项目初始化
- [ ] 指纹引擎实现
- [ ] 配置管理器
- [ ] 浏览器控制器
- [ ] 基础 GUI

### Phase 2: 高级功能（2周）
- [ ] 代理管理
- [ ] 指纹检测集成
- [ ] 导入/导出
- [ ] 配置模板

### Phase 3: 优化与扩展（1-2周）
- [ ] API 开发
- [ ] 性能优化
- [ ] 文档完善
- [ ] 测试覆盖

## 9. 技术难点

### 9.1 指纹一致性
确保所有指纹参数之间的逻辑一致性（如 User-Agent 与平台、屏幕分辨率匹配）。

### 9.2 检测对抗
主流反爬平台（如 Cloudflare、DataDome）不断升级检测手段。

### 9.3 性能优化
多浏览器实例并发运行时的内存和 CPU 管理。

### 9.4 更新维护
Chromium 版本更新可能导致现有伪装失效。

## 10. 安全与合规

⚠️ **重要提示**：
- 本项目仅用于合法用途（隐私保护、自动化测试、多账号管理）
- 禁止用于欺诈、滥用、非法爬取等违法行为
- 使用者需遵守目标网站的服务条款
- 代理使用需符合当地法律法规

---

**文档版本**: v1.0  
**更新日期**: 2026-06-03  
**作者**: Claude Code
