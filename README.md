# AI 研究月报合订本

展示 OpenAI 与 Anthropic 每月发布的技术报告和研究内容。每张卡片包含日期、类型、中英文标题和简要介绍，点击可跳转到官网原文。

## 预览

直接用浏览器打开 `index.html`，无需安装依赖或构建。

## 功能

- 按实验室（OpenAI / Anthropic）筛选，类型统计随所选实验室联动
- 按类型、关键词筛选
- 点击发布日历按日期筛选
- 右上角月份选择器；新增其他月份的报告后自动出现对应选项
- 响应式布局，适配桌面与移动端

## 更新报告

在 `index.html` 的 `reports` 数组追加条目：

```js
{
  lab: "openai",            // openai 或 anthropic
  date: "2026-12-23",       // YYYY-MM-DD
  type: "应用案例",          // 技术报告 / 研究论文 / 科学发现 / 数据与调查 / 应用案例
  title: "中文标题",
  en: "English title",
  desc: "简要介绍",
  url: "https://..."
}
```

月份选项、发布日历、类型统计和数量统计会根据数据自动更新。

## 数据来源

- [OpenAI 研究出版索引](https://openai.com/zh-Hans-CN/research/index/publication/)
- [Anthropic Research](https://www.anthropic.com/research)

当前收录 2026 年 12 月内容，统计截至 2026-12-31。
