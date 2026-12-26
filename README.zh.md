# class-starter · 起步项目（中文版）

[English → README.md](README.md)

运行项目，确认恭喜页面正常显示，再告诉编程助手你想做什么。

## 运行项目

在这个项目文件夹打开终端，运行：

```bash
npm run dev
```

使用应用时保持终端打开。打开 **http://localhost:3000**；如果终端显示另一个网址，就用它。

按 `Ctrl + C` 停止。要重新启动，在同一个项目文件夹再次运行 `npm run dev`。

## 跑起来后，开始你的项目

看到「Congrats!」页面就表示起步项目运行成功（起步页面是英文的，这是正常的）。

![跑起来的样子](docs/success.png)

告诉助手你希望用中文沟通，并制作中文的界面、报告和标签，除非你另有要求。

告诉编程助手你想做什么。开始写代码前，助手会先读 `AGENTS.md`，再一次一个地问你其中的 4 个项目问题，已经回答的会跳过。答案会写进 `AGENTS.md`。

## 技术栈

起步项目使用 **Next.js 16（App Router）+ TypeScript**、**Tailwind + shadcn/ui**、适合手机和电脑的布局，以及用于图表的 **recharts**。项目使用的技术栈请遵循 `AGENTS.md`：**Next.js**、**Tailwind 和 shadcn/ui**、用于数据库和登录的 **Supabase**、用于 AI 功能的 **OpenRouter**，以及用于上线的 **Vercel**。

## 部署

按照 `AGENTS.md`，**只用 Vercel CLI** 部署，例如 `vercel deploy --prod`。

Vercel 免费的 Hobby 方案，用来上课和尝试自己的想法很合适。等你的生意开始依赖这套系统时，再改用 Pro。

## 常见问题

| 问题 | 解决方法 |
|---|---|
| 页面打不开 | 确认 `npm run dev` 仍在运行，并使用终端显示的网址。 |
| 想停止或重新启动 | 按 `Ctrl + C` 停止；在同一个项目文件夹运行 `npm run dev` 重新启动。 |
| 出现错误或仍然卡住 | 把错误信息交给编程助手或帮助你的人。 |

## 继续这个项目

后续课程或修改继续用同一个项目文件夹和对话。阅读现有的 `AGENTS.md`，了解项目记录和基本规则。
