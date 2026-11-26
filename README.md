# 📡 小红书指数反向雷达 · xiaohongshu-reverse-radar

> 大众（尤其美女）开始扎堆关注什么资产，什么资产就离崩不远了。
>
> **English abstract:** *A "reverse radar" for market tops: when the crowd — especially people who never cared about an asset before — starts piling in, that asset is getting crowded. This is the 2026 version of the 1929 "shoeshine boy indicator," with Xiaohongshu and Douyin as real-time sensors of how far an idea has spread. The formula, weights, and thresholds are fully public. It measures crowdedness, not the crash itself. Sample data only — no real private information. This repo open-sources the build diary, the method, and the lessons — not a one-click deploy.*

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Made with Muse](https://img.shields.io/badge/Made%20with-Muse-7C5CFF)](https://muse.ai)

---

## 🔴 Live Demo —— 先打开看看

👉 **[小红书指数反向雷达 · 公开演示版](https://muse.ai/s/xiao-hong-shu-zhi-shu-fan-xiang-lei-da-jxy7fxhxfmdxtxbn/1qCNimJYgM08b3M_G1XIWBimpbxoJU7khuzrcMbLyMo)**

演示版全部用示例数据，没有任何真实隐私。演示版里还有一个互动工具：粘贴已脱敏文本 → 本地粗估分数 + 五维滑杆。

---

## 这是什么

一句话：**这是 1929 年"擦鞋童指标"的 2026 年版本。**

信息扩散链是这样的：**专业圈 → 半专业圈 → 大众 → 最末端（学生、美女博主、宝妈）→ 顶部**。小红书和抖音就是"扩散到哪一环"的实时传感器：小红书偏女性、消费、生活方式，抖音偏全民、下沉、短视频，两边合起来，基本能看到一件事扩散到了哪个人群。

每天去小红书和抖音搜罗一次，把"关注"变成可打分的风险指数，帮你避坑避雷。

## 打分公式（公开的）

权重：关注热度 30%、贪婪情绪 25%、人群末端度 25%、扩散速度 10%、杠杆信号 10%。

阈值：0–29 冷静、30–59 关注、60–79 高危、80+ 顶部警报。60 分以上自动立账，80 分以上才进聊天提醒。

## 两种关注必须分开

这是设计方案里最重要的一节，混在一起会得出反的结论：

- **贪婪型关注**（"能不能买""跌到多少通知我""补三金""加仓"）→ 顶部信号，人正在往里冲；
- **恐慌型关注**（"天塌了""被套了""割肉"）→ 可能是底部信号，人正在往外跑；
- 两者同时出现 = 混沌期，指数要打折，不能直接报高危。

## 四个板块

分资产、行业、人群、区域四个板块：

- **资产**：黄金、白银、A 股、美股、基金 / ETF 定投、比特币、AI / 半导体等；
- **行业**：跟着资产走；
- **人群**：美女、大学生、家庭宝妈、刚就业、白领、精英、其他；
- **区域**：南北一线 / 二线 / 三四线代表城市 + 小县城，南北对比。

## 读评论区、看 IP 属地

搜罗着重读评论区与 IP 属地（省 / 市一级），做南北与县城归属；新增发现有趣现象、搞笑锐评、人群画像与规律总结；人群补齐美女、大学生、白领及其他群体。

区域规则：有真实 IP 显示的行标 IP 属地徽标；没有 IP 证据的地区改按大数据预测分析，并明确标成预测、写清依据，不许把预测写成已证实的 IP 事实。

最后一条是吃过亏之后立的：空间里出现过一行假的上海 IP。核实之后，规则改成——**无 IP 证据的地区按大数据预测、标"预测 · 非实证"，依据为空或冒充 IP 显示的不落库。**

## 立账对账：每个高危都有到期日

每次高危（60 分以上）都自动立账，给对账日，到期实查实报。错了就认、权重就调。

演示版里的一期示例分数（合成示例数据，仅作演示）：比特币 86 分、 白银 69 分、A 股 63 分、美股 57 分、黄金 48 分、基金 / ETF 定投 42 分。

## 一个诚实的声明

这个仓库**不是能一键部署的代码**。小红书指数反向雷达跑在 Muse 的托管环境里，数据和刷新动作都在那边，我手里没有一份可以直接 `npm run dev` 的源码。

所以这里开源的是真正能复用的东西：**构建日记、方法论、打分公式、踩过的坑**。你拿着这些，用任何 AI 编程工具都能照着搭一个自己的版本。

演示版全部用示例数据：分数是合成数据，没有任何真实隐私。

## 诚实边界（必须写进方法论页）

- 它测的是"拥挤度"，不是"崩盘本身"。拥挤 ≠ 明天就崩，只是崩盘的概率变高了。
- 它是概率信号，不是预言。必须靠对账验证，错了就认、权重就调。
- 只呈事实与评分，不给买卖建议，不下"必崩 / 必涨"的结论；查不到的写"暂无数据"，绝不编造。

## 目录

```
.
├── README.md                  # 你正在读的这篇
├── REPO-META.md               # 仓库描述、标签、社交预览图文案
├── LICENSE                    # MIT
├── CONTRIBUTING.md            # 怎么参与
└── docs/
    ├── 01-build-diary.md      # 构建日记：从公式到 v2 改版
    ├── 02-methodology.md      # 方法论：怎么做一个自己的反向雷达
    └── 03-faq.md              # FAQ
```

## FAQ（先答三条）

**能直接用吗？** 不能一键部署。没有可部署的源码，仓库里是文档、方法论和模板。想照着搭，看 [方法论](docs/02-methodology.md)。

**要花钱吗？** 我这边是 0 元，免费版，没有订阅。你复现的话，成本取决于你自己的工具和用量。

**我的数据安全吗？** 演示版只用示例数据。自己搭的话，数据存在你自己手里，不经过第三方。雷达只呈事实与评分，不给买卖建议。

更多问题见 [FAQ](docs/03-faq.md)。

## 事实口径

- 本仓库的事实截至 **2026-11-27**，之后的变化以仓库更新为准。
- 查不到的写"未知 / 待补充"，不编数字、不编日期。
- 不含任何真实隐私：没有手机号、地址、账单金额、家人健康细节、身份证号、学号、合同号、真实人名。
- 演示版分数是合成示例数据。

## License

MIT，见 [LICENSE](LICENSE)。

---

⭐ **如果你也想知道一件事火到哪一环了——点个 star，顺便去雷达上看看，现在最挤的是什么。**
