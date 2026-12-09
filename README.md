# AI 占卜 - ChatGPT Tarot Divination

基于 ChatGPT 的 AI 算命、占卜应用，支持多种占卜方式，提供流式输出体验和历史记录管理。

![demo](assets/demo.png)

## 功能列表

- [x] **塔罗牌占卜** - 通过塔罗牌探索内心，洞察未来可能性
- [x] **生辰八字** - 根据出生时间分析命理运势
- [x] **姓名五格** - 通过姓名笔画分析性格和命运
- [x] **周公解梦** - 解析梦境含义，探索潜意识
- [x] **起名取名** - 根据生辰八字和五行推荐吉祥名字
- [x] **梅花易数** - 传统易学占卜方法
- [x] **姻缘占卜** - 分析感情运势和姻缘走向 [@alongLFB](https://github.com/alongLFB)

**特色功能**：
- 🌊 流式输出 - AI 占卜结果以打字机效果实时呈现
- 📚 历史记录 - 每种占卜类型自动保存最近 10 条记录
- 📱 响应式设计 - 完美适配手机、平板、电脑
- 🌙 暗色模式 - 支持明暗主题切换

---

## 四种部署方式

### 方式一：Vercel 一键部署（推荐）⭐

最简单快捷的部署方式，无需服务器，完全免费。

1. 点击下方按钮开始部署：

   [![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fdreamhunter2333%2Fchatgpt-tarot-divination&env=api_key,api_base&project-name=ai-divination&repository-name=ai-divination&demo-title=AI%20Divination&demo-description=AI%20Divination&demo-url=https%3A%2F%2Fdivination.app.awsl.uk)

2. 在部署时配置环境变量：
   - `api_key`：必填，你的 OpenAI API Key
   - `api_base`：可选，API 地址（默认为 OpenAI 官方地址）
   - 其他可选参数：`model`、`github_client_id`、`github_client_secret` 等

3. 部署完成后，Vercel 会自动分配一个访问域名

4. 也可以绑定自己的域名

### 方式二：下载桌面客户端（macOS / Windows / Linux）

1. [点击下载安装包](https://github.com/dreamhunter2333/chatgpt-tarot-divination/releases/latest)
2. 安装并运行程序
3. 在设置中配置：
   - API BASE URL（OpenAI API 地址）
   - API KEY（你的 API 密钥）
4. 返回主页即可开始使用

### 方式三：Docker 部署

创建 `docker-compose.yml` 文件：

```yaml
services:
  chatgpt-tarot-divination:
    image: ghcr.io/dreamhunter2333/chatgpt-tarot-divination:latest
    container_name: chatgpt-tarot-divination
    restart: always
    ports:
      - 8000:8000
    environment:
      - api_key=sk-xxx                    # 必填：OpenAI API Key
      # - api_base=https://api.openai.com/v1  # 可选：API 地址
      # - model=gpt-3.5-turbo              # 可选：模型名称
      # - rate_limit=[60,3600]             # 可选：速率限制，[次数,秒]
      # - user_rate_limit=[600,3600]       # 可选：登录用户速率限制，[次数,秒]
      - github_client_id=xxx               # 可选：GitHub OAuth
      - github_client_secret=xxx           # 可选：GitHub OAuth
      - jwt_secret=secret                  # 可选：JWT 密钥
      - ad_client=ca-pub-xxx               # 可选：广告客户端
      - ad_slot=123                        # 可选：广告位
```

启动服务：

```bash
docker-compose up -d
```

访问 `http://localhost:8000` 即可使用。

### 方式四：本地运行并接入 Nekocloud

**前置要求**：
- Node.js 22+
- Python 3.11+
- pnpm

先在 Nekocloud 控制台创建新 API 密钥，并从模型广场确认该密钥可用的文本模型 ID。该服务按量计费。

在项目根目录复制配置模板并编辑 `.env`。把密钥和模型 ID 填入本机 `.env`，不要提交该文件：

```powershell
Copy-Item .env.example .env
notepad .env
```

开发时需要两个终端。第一个终端安装并启动后端：

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python -m pip install -r requirements.txt --index-url https://pypi.org/simple
.\.venv\Scripts\python main.py
```

第二个终端启动前端：

```powershell
Set-Location frontend
pnpm install
pnpm dev
```

在终端显示的 Vite 地址打开页面，通常是 `http://localhost:5173`。Vite 会把 `/api` 请求转发给运行在 `http://127.0.0.1:8000` 的后端。停止服务时在各终端按 `Ctrl+C`。

若希望只运行一个服务并通过 `http://localhost:8000` 使用，先构建前端并复制到后端静态目录：

```powershell
Set-Location frontend
pnpm install
pnpm build
Set-Location ..
Copy-Item frontend\dist dist -Recurse -Force
.\.venv\Scripts\python main.py
```

浏览器访问 `http://localhost:8000`。默认配置使用 `gpt-6.2-sol` 和 Responses API。请确认 API 密钥对应的分组已开通该模型。

---

## License

MIT License
