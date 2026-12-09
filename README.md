# aigc-api
🔥🔥🔥【10%以内】降AI率，降AIGC接口，降查重率，降AIGC率，知网，维普，格子达，万方，朱雀。。。。

## 降AIGC率 降查重率 API接口

**降AI率接口｜降AIGC率API｜知网降AI率API｜维普降AI率API｜一站式降查重率降AI率、去AI化 API & OEM 方案**

适配中英文主流检测AI平台/模型 输出

> 官网：[https://www.youjiangai.com/](https://api.youxieai.cn)
> API 文档：[https://api.youxieai.cn/docs.html](https://api.youxieai.cn/docs.html)

## 核心特性

**降AI率接口 · 降AIGC率API · 知网降AI率API · 维普降AI率API**——一站式文本服务：

- ✅ **适配最新平台**：支持最新知网、维普、朱雀、万方、格子达、大雅、paperpass、paperfree、paperYY 等平台 查重率与 AIGC 检测平台规则；
- ✅ **实测效果**：绝大部分稿件 AIGC 率可降至 **0**，正常查重率低于 **10%**、AIGC 率低于 **10%**，99.7%达标；
- ✅ **保留学术性**：改写后不口语化、不散文化，术语、引文、数据原样保留；
- ✅ **三种模式**：支持**降查重率、降AI率、双降**模式，按需切换；
- ✅ **文件格式保留**：支持文本和Word 附件直传，排版格式完整保留；
- ✅ **灵活接入**：标准 RESTful API，支持 **OEM 贴牌**与**私有化部署**。


---

## 效果预览

<img width="1882" height="1854" alt="2d0be8b7cf7868b15504c4a3760051e3" src="https://github.com/user-attachments/assets/1509afdc-c24b-47ba-aaec-8593f1ebd99d" />
<img width="2814" height="1304" alt="image" src="https://github.com/user-attachments/assets/20cdbe6e-01fa-4acc-ba64-5843ffbb271a" />
<img width="1630" height="1532" alt="image" src="https://github.com/user-attachments/assets/56cefe52-d51b-468d-a307-316df1178b7e" />
<img width="1904" height="1184" alt="image" src="https://github.com/user-attachments/assets/383de0d6-ac77-4d89-a496-41857ea6e0f4" />
<img width="2016" height="1258" alt="image" src="https://github.com/user-attachments/assets/e8442f0f-387b-4a1a-ad3f-f2f7b4e5bf98" />
<img width="1898" height="1176" alt="image" src="https://github.com/user-attachments/assets/1cd84ec0-ea67-4f61-8265-875911f5ee19" />
<img width="1502" height="1066" alt="image" src="https://github.com/user-attachments/assets/c4a4d9b0-d934-4be1-8640-731ca77e593f" />


---


### 🔁 降AI率接口

针对上百款国内大模型、海外 AI 写作工具的差异化行文风格做专项适配。无论原文来自哪一款 AI 工具，都能稳定识别模型化套话、同质化句式，在不改原意的前提下完成自然化改写，降低被识别风险，减少语义跑偏。

### ✍️ 降查重率 / 降AI率 / 双降｜多模式灵活切换

通过 `mode` 参数选择处理模式，适配不同业务诉求：

| 模式     | `mode` 取值 | 说明                                   |
| -------- | ----------- | -------------------------------------- |
| 降AI率   | `aigc`      | 侧重弱化 AI 检测特征，保留原有行文结构 |
| 降查重率 | `repeat`    | 侧重降低查重重复率，调整句式与表达     |
| 双降     | `both`      | 降AI率 + 降查重率同时处理              |

同时可通过 `model` 选择轻度 / 中度 / 强力档位。改写全程锁定事实、公式、参考文献、专业术语，保持学术性，不口语化、不散文化。

### 📄 文件格式保留｜Word 直传直出

支持 Word 附件直传，处理后原样输出，标题层级、段落缩进、图表、参考文献排版完整保留，无需二次调整格式即可提交。

### 🧩 标准化降 AIGC 率 API，快速集成落地

标准 `REST + JSON` 接口，`Bearer Key` 鉴权。

- **异步任务模型**：建任务后轮询详情或等 Webhook 回调，终态后下载保存成品；
- **多形态输入**：纯文本或 Word 附件均可提交；
- **长文友好**：支持百万字小说、长论文、长篇报告处理，适配批量业务流水线。

适配后端服务、桌面软件、网页应用、小程序、脚本程序，接入门槛低。

### 🤝 支持 OEM 

面向 B 端合作伙伴提供一站式 OEM 能力：

- 独立独立配额、独立账单与用量统计；
- 支持隐藏我方品牌标识，对外作为合作方自有降AI率接口功能；
- 完善的运营机制，支持分销等特性。

### 📊 可视化用量与账单后台

配套管理后台，实时查看调用量、成功率、失败明细、消耗统计，支持按项目。

---

## 快速接入降AI率接口

1. 访问官网[https://api.youxieai.cn/，登录后在个人中心「API 密钥」卡生成 API Key；
2. 在线文档：[https://api.youxieai.cn/docs.html](https://api.youxieai.cn/docs.html)，在线调试降 AIGC 率 API；
3. 测试稳定后正式上线；OEM、私有化部署需求联系商务评估方案。

> 运行说明：公有云版本需要外网；私有化部署版本支持内网离线运行。

### 接口要点速览

- **Base URL**：`https://api.youxieai.cn`
- **鉴权**：请求头携带 `Authorization: Bearer cb_live_你的密钥` + `Content-Type: application/json`
- **降AI降重** 对应 `task_type = remove_aigc`；**查AI率** 对应 `detect_aigc`（同步返回）

### 一份可运行的示例（纯文本降AI）

```bash
# 0) 环境变量（请勿把 Key 提交到代码仓库）
export CB_BASE="https://api.youxieai.cn"
export CB_KEY="cb_live_你的密钥"

# 1) 估价：不扣费、不建任务
curl -sS -X POST "$CB_BASE/v6/tasks/estimate" \
  -H "Authorization: Bearer $CB_KEY" \
  -H "Content-Type: application/json" \
  -d '{"task_type":"remove_aigc","data":{"mode":"aigc","platform":"zhiwang","content":"这里是论文正文……"}}'

# 2) 创建任务（此刻扣费），返回 data.id
curl -sS -X POST "$CB_BASE/v6/tasks" \
  -H "Authorization: Bearer $CB_KEY" \
  -H "Content-Type: application/json" \
  -d '{"task_type":"remove_aigc","data":{"mode":"aigc","platform":"zhiwang","content":"这里是论文正文……"}}'

# 3) 查询状态（把上一步 data.id 填进来）
export TASK_ID="上一步返回的任务 ID"
curl -sS "$CB_BASE/v6/tasks/$TASK_ID" -H "Authorization: Bearer $CB_KEY"

# 4) status=completed 后拿限时下载地址，直接保存文件（地址无需鉴权头）
export FILE_URL="下载接口或任务详情返回的 data.file_url"
curl -o "result.docx" "$FILE_URL"
```

---

## 官网 & 文档

- 官网： https://api.youxieai.cn/
- API 文档：[https://api.youxieai.cn/docs.html](https://api.youxieai.cn/docs.html)

## 联系我们
<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/5c316800-c09f-4d2c-8419-270208dae1cf" />

