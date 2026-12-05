---
title: "API 响应模拟器"
date: 2026-11-28
layout: post
categories:
  - 开发
tags:
  - Chrome
  - API
  - 前端
  - 测试
excerpt: "一个 Chrome 扩展，源码在 GitHub 上，能在浏览器里返回模拟的 API 响应，让你无需真实服务器就能开发、测试或演示。"
lang: zh-Hans
source_url: /2026/11/28/api-mock-interceptor/
permalink: /zh-hans/2026/11/28/api-mock-interceptor/
---

我做了 API Response Simulator，用来在浏览器里拦截 HTTP 请求（`fetch` 和 `XMLHttpRequest`），并返回伪造的响应——真实服务器根本不会被调用。我把它分享出来，好让其他人能在开发、测试或演示时模拟 API。

## 下载与安装

构建好的扩展就是 [`main` 上的 `dist` 文件夹](https://github.com/SlobodanBogdanovic/APIResponseSimulator/tree/main/dist)。你不需要 Node.js 或 npm。

1. 下载仓库：[APIResponseSimulator-main.zip](https://github.com/SlobodanBogdanovic/APIResponseSimulator/archive/refs/heads/main.zip)
2. 解压，并打开里面的 `dist` 文件夹（`APIResponseSimulator-main/dist`）
3. 打开 Chrome，进入 `chrome://extensions`
4. 启用 **Developer mode**（右上角的开关）
5. 点击 **Load unpacked**
6. 选择那个 **`dist`** 文件夹

直接打开此文件夹：https://github.com/SlobodanBogdanovic/APIResponseSimulator/tree/main/dist

之后再次下载时，在 `chrome://extensions` 的扩展卡片上点击**刷新图标**，以便 Chrome 用上更新后的 `dist`。

## 它做什么

- 拦截与你的规则相匹配的 `fetch` 和 `XMLHttpRequest` 请求
- 返回你配置的状态码和响应体
- 在任何页面上都能用，包括 `localhost`
- 规则可以立刻开关——不需要刷新页面
- 被拦截的请求没有网络流量（它们不会离开浏览器）

只有页面 JavaScript 发出的 `fetch` 和 `XMLHttpRequest` 调用会被拦截。来自其他扩展、浏览器自身、原生应用，或页面内 service worker 的请求不会被拦截。规则通过 `chrome.storage.local` 保存在这个浏览器配置文件里。扩展启用时，它们对每一个标签页都生效。

## 快速开始

### 1. 固定扩展

加载之后，点击 Chrome 工具栏里的拼图图标，把 **API Response Simulator** 固定住。

### 2. 打开设置

点击扩展图标，然后点击 **Open settings**。

![没有规则的选项页](https://github.com/user-attachments/assets/c2eb3de5-6dce-4870-a0e9-795e6250c0a0)

### 3. 添加一条规则

点击 **Add rule**，并填写表单：

| 字段 | 示例 | 说明 |
|---|---|---|
| Name | `List users` | 给自己看的标签 |
| URL pattern | `localhost:3000/api/v1/users` | 主机和端口是示例。模式语法见下文。 |
| Method | `GET` | 或用 `ANY` 匹配所有方法 |
| Status code | `200` | 任意 HTTP 状态码，100–599 |
| Response body | `[{"id": 1, "name": "Ada"}]` | 任意文本或 JSON 字符串 |
| Response headers | `x-debug: true` | `Content-Type: application/json` 始终会被包含 |
| Delay ms | `0` | 需要的话，加上人为延迟 |

点击 **Save rule**。

![已开启 List users 规则的选项页](https://github.com/user-attachments/assets/6105bc4f-0148-4c58-bed3-f88c1c59c8fd)

### 4. 刷新你的应用标签页

进入你的应用页面并刷新。匹配的请求现在会被拦截。

工具栏弹出窗口使用同样的开关。顶部的开关为每一条规则打开或关闭拦截。每条规则有自己的开关。

![扩展和规则都已开启的弹出窗口](https://github.com/user-attachments/assets/81e5ffd1-c121-4532-a893-64f445730a25)

调用 `fetch('https://jsonplaceholder.typicode.com/users')` 的页面收到的是规则中的响应体，而不是真实的 API：

![显示模拟用户 JSON 的页面](https://github.com/user-attachments/assets/13a04dea-44ef-49c1-9bce-2a3bc32db24a)

## URL 模式语法

模式会同时匹配完整 URL 和去掉协议的 URL，因此你可以省略 `http://`。

| 模式 | 匹配 |
|---|---|
| `localhost:8080/api/v1/users` | 精确的 URL，任意协议 |
| `localhost:8080/api/*` | `/api/` 下的任意路径 |
| `localhost:8080/api/v*/users` | `/api/v1/users`、`/api/v2/users`，以此类推 |
| `*/api/users` | 任意主机，路径为 `/api/users` |
| `localhost:8080/*` | 发往 localhost:8080 的全部请求 |

- `*` 匹配任意字符序列（包括 `/`）
- `?` 匹配任意单个字符
- 匹配不区分大小写
- 模式中的协议（`http://` / `https://`）可以省略

## 管理规则

**启用或停用一条规则**。在设置里拨动规则卡片上的开关，或使用弹出窗口中每条规则自己的开关。

**启用或停用全部拦截**。点击扩展图标，然后使用顶部的开关。当它关闭时，不论规则如何，所有请求都会直接通过。

**编辑一条规则**。在规则卡片上点击 **Edit**。所有字段都可以改。点击 **Save rule**。

**删除一条规则**。在规则卡片上点击 **Delete**，然后点击 **Confirm**。不使用浏览器对话框。

**导入和导出**。 **Export** 会把当前规则下载为 `api-response-simulator-rules-YYYY-MM-DD.json`。 **Import** 会从 JSON 文件追加规则。已有规则不会被修改或移除。
