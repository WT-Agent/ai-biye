<div align="center">

# 网腾无限AI - 毕业鉴定与毕业感言致谢专家

**专为毕业生提供高校规范毕业生登记表自我鉴定、毕业论文致谢词、毕业典礼致谢发言及同学录寄语的AI智能生成与五维共识评估专家**

Vue 3 · TypeScript · Vite · Vanilla CSS · 开源协议 MIT

[![GitHub stars](https://img.shields.io/github/stars/WT-Agent/ai-biye?style=social)](https://github.com/WT-Agent/ai-biye)
[![GitHub license](https://img.shields.io/github/license/WT-Agent/ai-biye)](https://github.com/WT-Agent/ai-biye/blob/main/LICENSE)

[在线演示](#在线演示) · [快速启动](#快速启动) · [核心模块](#核心功能模块) · [参与贡献](#参与贡献) · [支持一下](#支持一下)

</div>

## 关于我们

团队成员均来自 C9 等顶尖学府，在字节、腾讯、阿里的工程师组成，全职创业研发开源 AI 应用产品，让所有人感受 AI 的魅力。

本项目是网腾无限 AI 微应用的核心成员之一，专为毕业生提供高质感、高规范度的毕业鉴定与致谢感言生成服务。内置了毛玻璃深色主题样式系统、移动端与 PC 端自适应响应式框架、API 中转代理配置与流量裂变逻辑。

**我们不搞概念，不卖课，只写能跑起来的代码。**

欢迎 Star、Fork、提 Issue，一起让这个项目变得更好用。

## 核心功能模块

系统包含以下 4 大标准功能模块：

1. **求学时光概括与思想政治提升**：总结数年校园求学时光中的政治素养提升、理想信念确立与校训精神践行。
2. **学业科研成果与社会实践总结**：归纳专业课程成绩、科研论文成果、社团志愿服务及实习岗位履历要点。
3. **感恩致谢与师谊同窗情怀**：深情致谢传道授业的导师恩师、并肩作战的同窗好友及默默支持的家人父母。
4. **不足反思与未来人生展望**：客观反思个人成长中的不足，并阐述踏入社会或继续深造的抱负与蓝图。

## AI 五维共识评估指标

生成的毕业文本由 AI 引擎自动进行以下 5 大维度量化打分（1-5 分）：

1. **真实基调与情感定位 (authenticityTone)**：评估文本是否贴合所选基调风范与真实情感氛围。
2. **履历总结完整度 (summaryCompleteness)**：衡量求学、科研、实践与成效的归纳覆盖率。
3. **思想政治与素养提升 (ideologicalGrowth)**：评价思想政治觉悟与校训精神内涵的融入深度。
4. **文采修辞与抒情美感 (rhetoricElegance)**：评估文字表达的生动性、感染力与抒情文采。
5. **档案排版与格式规范 (formatSpecification)**：检查结构段落划分、落款规范度与归档标准契合度。

## 核心特性

- **极简自适应交互**：提供毛玻璃质感的深色玻璃拟态自适应 Web 界面，高度适配移动端 H5 微信浏览器与 PC 体验。
- **一键零成本部署**：纯静态前端结构，支持零成本部署于 Vercel、GitHub Pages 或 CDN/OSS 静态托管服务。
- **安全开发代理**：本地开发支持使用个人 API 密钥发起代理请求，密钥由 Vite 服务器中转，无需担心前端泄露。
- **裂变解锁与留存**：内置微信朋友圈扫码分享拦截与额度重置机制，提升流量转化与留存。

## 快速启动

### 1. 克隆项目
```bash
git clone https://github.com/WT-Agent/ai-biye.git
cd ai-biye
```

### 2. 安装依赖
项目强制使用 pnpm 作为包管理器：
```bash
pnpm install
```

### 3. 配置本地开发环境变量
复制并修改环境变量配置文件：
```bash
cp .env.example .env
```
根据微应用的功能类型，在 `.env` 中配置您的开发者密钥：
- `DEEPSEEK_API_KEY`: 您的 DeepSeek 开发者 API 密钥（用于文本生成任务）
- `DASHSCOPE_API_KEY`: 您的通义千问/通义万相开发者 API 密钥（用于多模态与生图任务）

### 4. 启动本地开发服务
```bash
pnpm dev
```
启动成功后在浏览器访问控制台输出的地址即可。

### 5. 生产构建打包
```bash
pnpm build
```
打包后生成的 `dist` 目录即为纯静态网页资源，可直接上传部署。

## 脚手架集成说明

本模板由私有总控仓库 `ai.wuxian.xyz` 中的 `@wuxian/cli` 脚手架统一管理，支持以下批量运维操作：

### 初始化或更新单个子项目

```bash
node bin/cli.js ai-biye
```

脚手架将自动：
1. 读取子仓库的 `README.md` 首行作为 Prompt 主题。
2. 注入 Vue 3 静态页面结构及标准配置文件。
3. 保留原有的 `.git` 配置与 `README.md`，不覆盖个性化内容。

### 批量同步所有子项目

```bash
node bin/cli.js all
```

将模板的最新变更（如 SSO 逻辑、额度控制）一键同步至全部子项目。

### Agent 配置维护接口

```bash
# 读取子项目配置
node bin/cli.js get ai-biye

# 写入/更新配置（支持热更新 prompt、model、title、temperature 等）
node bin/cli.js set ai-biye prompt "你是一位大学学工处档案评审导师..."
node bin/cli.js set ai-biye model deepseek-chat
```

## 联系方式

- GitHub Issues: [提交反馈](https://github.com/WT-Agent/ai-biye/issues)
- 邮箱: us@wuxian.xyz

## 打赏支持

如果本项目对您有帮助，欢迎请作者喝杯咖啡。您的支持是持续维护与更新的动力。

<div align="center">

**微信支付** | **支付宝**
:---:|:---:
<img src="https://ai.wuxian.xyz/assets/tenpay.png" width="200" alt="微信支付"> | <img src="https://ai.wuxian.xyz/assets/alipay.png" width="200" alt="支付宝">

</div>

## 版权与许可

本项目基于 MIT License 开源协议。

Copyright (c) 2026. All rights reserved.
