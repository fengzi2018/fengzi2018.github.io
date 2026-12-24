# 四惠互联网医院 AI 产品落地建议 · 作品集

作者：邓@峰（医疗 AI 产品经理 / 6 年+ 医疗 AI 产品落地与 10 年+ 医疗信息化经验）

## 在线访问链接
- **交互式产品 Demo（推荐）**：https://fengzi2018.github.io/sihui-ai/
  - 浏览器直接打开即可运行，无需安装环境；内置 8 组测试场景、双轨风险分级、患者端/医护端/API 三视图、Bad Case 回流模拟。
- **10 页完整方案 PDF**：https://fengzi2018.github.io/sihui-ai/proposal.pdf
- **Dify 工作流 DSL（导入 Dify 即可运行）**：https://fengzi2018.github.io/sihui-ai/workflow.yml

## 文件说明
- `index.html`：单文件可交互演示页面（内置与 Dify Python 节点同源对拍的 JS 规则引擎）。
- `proposal.pdf`：《四惠互联网医院 AI 产品落地建议——聚焦诊后肿瘤/中医康复随访 + 处方安全质控》10 页方案书。
- `workflow.yml`：5 节点标准 Dify 工作流（开始 → Python 规则预检 → LLM 四诊要素抽取 → Python 规则合并 → 结束），导入后选择自有模型并发布即可生成在线 Dify 链接。

> 安全与合规说明：本演示中 AI 只做信息抽取与辅助核查，**不生成处方**；处方须由执业医师本人开具并电子签名、药师审核后调配。
