# Typeless 产品技术分析与语音平台实现方案

## 1. 产品概述

Typeless 是一款 **AI 语音输入助手**，其目标是：

> 通过语音直接生成结构化、高质量文本，并可在任何应用中使用。

与传统语音输入工具不同，它不仅是 **Speech‑to‑Text**，而是一个：

**系统级语音写作代理（Voice Writing Agent）**

核心能力：

-   实时语音识别
-   自动去除口头禅
-   自动整理语句
-   根据应用场景调整语气
-   跨应用输入
-   多语言支持
-   语音编辑文本
-   AI文本理解与总结

Typeless 的核心价值：

> 让用户"说话即可写作"。

------------------------------------------------------------------------

# 2. Typeless 解决的问题

传统语音输入工具的问题：

  问题           说明
  -------------- ----------------------------------
  口语化严重     语音转写后文本质量低
  需要手动编辑   用户需要大量修改
  缺少上下文     不同应用语气不同
  无法跨应用     很多语音工具只能在特定输入框使用

Typeless 的解决方案：

  能力                效果
  ------------------- --------------------
  语音识别 + AI编辑   输出可直接发送
  上下文理解          根据应用调整语气
  系统级输入          可在任何应用中使用
  实时转写            低延迟体验

------------------------------------------------------------------------

# 3. Typeless 核心技术架构（推测）

Audio Input ↓ Streaming Speech Recognition ↓ Transcript Processor ↓ LLM
Rewrite Engine ↓ Context Adapter ↓ Text Injection Layer

------------------------------------------------------------------------

# 4. 核心技术模块

## 4.1 系统级输入接管

Typeless 可以在 Slack、Gmail、Notion、Google Docs 等任何应用中使用。

实现方式：

macOS

-   Accessibility API
-   AXUIElement
-   Global Hotkey Listener
-   Text Injection

主要功能：

-   检测当前输入框
-   获取光标位置
-   插入文本
-   模拟粘贴

------------------------------------------------------------------------

## 4.2 实时语音识别（ASR）

典型架构：

Microphone\
↓\
Audio streaming\
↓\
WebSocket\
↓\
Streaming ASR\
↓\
Partial transcript\
↓\
Final transcript

可能使用技术：

  技术                说明
  ------------------- ----------------
  Whisper             高质量语音识别
  Deepgram            低延迟流式识别
  Google Speech API   成熟语音服务
  AssemblyAI          实时ASR

关键要求：

-   低延迟
-   实时返回
-   支持多语言

------------------------------------------------------------------------

## 4.3 LLM 文本后处理

语音文本重写示例：

原始语音：

嗯我觉得这个事情我们可以先做一个简单版本\
然后之后再继续优化

输出文本：

建议先实现一个基础版本，然后逐步优化。

LLM 处理内容：

  功能       说明
  ---------- ------------------
  去口头禅   删除 um / uh
  去重复     修正改口
  语句重写   提高可读性
  格式化     自动生成列表
  语气调整   不同应用不同风格

------------------------------------------------------------------------

## 4.4 上下文感知

Typeless 根据当前应用调整文本。

  应用      语气
  --------- --------
  Slack     简短
  Email     正式
  Notion    结构化
  Twitter   简洁

实现方式：

Detect active app\
Build context prompt\
Send to LLM

------------------------------------------------------------------------

## 4.5 文本注入层

文本插入技术：

-   Clipboard injection
-   Accessibility insertion
-   Keyboard simulation

------------------------------------------------------------------------

# 5. 系统架构

Client (Desktop App)

-   Microphone capture
-   Global hotkey
-   Accessibility API

↓

Realtime Gateway

-   Streaming ASR
-   Transcript aggregation

↓

AI Processing

-   Rewrite LLM
-   Context builder
-   Prompt router

↓

Final Text

↓

Insert into current app

------------------------------------------------------------------------

# 6. MVP 实现范围

建议从 **macOS-first MVP** 开始：

-   Global hotkey
-   Realtime speech recognition
-   LLM text cleanup
-   Insert text to current input
-   Personal dictionary

------------------------------------------------------------------------

# 7. 推荐技术栈

## Desktop

推荐：

Swift（macOS） 或 Tauri

原因：

-   系统级权限控制
-   Accessibility API
-   音频采集

------------------------------------------------------------------------

## Backend

推荐：

Go

优势：

-   高并发
-   WebSocket支持好
-   低延迟

------------------------------------------------------------------------

## AI能力

Speech Recognition

Streaming ASR API

LLM

-   Rewrite Engine
-   Prompt Router
-   Context Builder

------------------------------------------------------------------------

## 数据存储

本地

SQLite

云端

-   User profile
-   Dictionary
-   Subscription

------------------------------------------------------------------------

# 8. API 平台能力设计

如果不仅是 App，还要提供 API。

## Speech API

POST /speech/transcribe

返回：

-   text
-   language
-   confidence

------------------------------------------------------------------------

## Rewrite API

POST /speech/rewrite

参数：

-   style
-   context
-   tone

------------------------------------------------------------------------

## Streaming API

WebSocket /speech/stream

支持：

-   实时转写

------------------------------------------------------------------------

# 9. 平台架构

Speech Platform

-   Speech API
-   Rewrite API
-   Streaming API

SDK

-   Web SDK
-   iOS SDK
-   Android SDK
-   Desktop SDK

------------------------------------------------------------------------

# 10. 产品护城河

真正困难的部分：

-   系统级输入能力
-   低延迟体验
-   文本质量
-   用户信任

------------------------------------------------------------------------

# 11. 产品命名建议

目标：

不仅是 App\
还是语音 AI 平台

推荐名字：

### Voxa

Voice + AI

未来产品结构：

-   Voxa API
-   Voxa SDK
-   Voxa Cloud

------------------------------------------------------------------------

### SpeakFlow

Voice → Text → AI

------------------------------------------------------------------------

### Oratio

拉丁语：演讲

------------------------------------------------------------------------

### Dicta AI

Dictation + AI

------------------------------------------------------------------------

### Sonexa

Sound + Nexus

------------------------------------------------------------------------

# 推荐最终名称

**Voxa**

------------------------------------------------------------------------

# 12. 产品定位

Voxa = AI-native voice interface platform

定位：

AI时代的语音输入基础设施。
