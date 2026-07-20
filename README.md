# Professional Rewrite ✍️

一个 Claude Skill，帮你把**粗糙、随手写的英文工作消息**改成**清晰、精准、专业**的版本 —— 同时保留人情味，读起来还是「人写的」，而不是冷冰冰的官腔。

适合 Slack、Teams、邮件等场景。你贴一条草稿，它给你一版可以直接粘贴发送的英文。

---

## 它能做什么

- **更专业** —— 干净的语法、得体的措辞，去掉不该发给同事的吐槽和口水话（但不会变得僵硬死板）。
- **更精准** —— 把「soon」「some stuff」这类模糊说法变成具体的要求、时间和负责人；砍掉削弱语气的废话。
- **有温度** —— 保留自然的语气和恰到好处的礼貌，避开 "circle back"、"per my last email" 这类烂大街的官腔。

缺具体信息时，它会用**方括号占位符**（比如 `[by EOD Thursday]`、`[name]`）让你自己填，绝不瞎编事实。姓名、数字、日期一律原样保留。

---

## 效果示例

**例 1 —— 太生硬 → 更温和，但意思不变**

> **原文：** This isn't what I asked for. Please redo it.
>
> **改写：** Thanks for putting this together. It's not quite lining up with what I had in mind, though — could we adjust [X]? Happy to hop on a quick call to walk through the details if that's easier.

**例 2 —— 啰嗦邮件 → 清爽有条理**

> **原文：** Hi, so I was thinking about the report we talked about and I feel like maybe we should probably push the deadline because there's a lot going on...
>
> **改写：**
> **Subject: Proposal to shift the report deadline**
>
> Hi [name],
>
> Given the current workload, I don't think we'll be able to deliver the report at the quality we want by the original date. I'd like to propose moving the deadline to [new date].
>
> Would that work on your end? Happy to discuss if you'd prefer.
>
> Thanks,
> [Your name]

---

## 如何安装

1. 下载本仓库里的 [`professional-rewrite.skill`](./professional-rewrite.skill) 文件。
2. 在你的 Claude 里，把这个 `.skill` 文件保存到你的账户（点击文件卡片上的 **Save skill** 按钮即可安装）。
3. 装好后，在任意对话里输入 `/` 选择 `professional-rewrite`，然后贴上你的草稿即可。

> 也可以不用斜杠命令 —— 直接贴一条草稿并说 "polish this" / "make this professional" / "how should I phrase this"，它也会自动触发。

---

## 小提示

- 输出永远是**英文**，专为工作场景设计。
- 如果觉得语气对你的职场偏随意或偏正式，可以告诉 Claude 调整，风格用几次就会更贴合你。

---

*Made with Claude 🤖*
