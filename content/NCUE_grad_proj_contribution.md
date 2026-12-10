---
title: NCUE 畢業專題個人貢獻
description: AI 語音副駕的個人負責範圍、團隊分工與代表提交。
tags:
  - projects
  - portfolio
created: 2026-11-14
modified: 2026-11-14
---

# AI 語音副駕：個人貢獻與團隊成果

本專題是團隊合作成果。以下為 **Oscar Cheng（NCUEoscar）** 的實際範圍，依本人確認分工、Git 紀錄與模組整理（2026-11-14），不把整個 repo 或所有測試歸為一人完成。

## Oscar 的工作

| 範圍                  | 個人貢獻                                                                  | 模組與代表提交                                                                                                                                                                                                                                                                                                                                                                                         |
| --------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 語音流程              | 整合 STT、聊天及 TTS；停止、取消、晚到回應、警示優先與收音隔離            | `backend/voice_service.py`、`frontend/voice.js`；[517cebb](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/517cebb)、[ca31478](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/ca31478)                                                                                                                                                                                        |
| 延遲分析與模型比較    | 分階段計時、六組聊天配置與 STT 比較工具、採用紀錄                         | `backend/voice_logging.py`、`scripts/compare_chat_models.py`、`scripts/compare_stt_models.py`；[9af1ba2](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/9af1ba2)、[74665fa](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/74665fa)、[2224311](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/2224311)                                                          |
| 提早文字與串流        | 同輪工作管理、MP3 漸進傳送、完整音訊備援、iPhone Safari 相容性            | `backend/voice_jobs.py`、`backend/tts_service.py`、`frontend/voice.js`；[af2da86](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/af2da86)、[456c903](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/456c903)、[9aab237](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/9aab237)、[9c69f7b](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/9c69f7b) |
| UI 改版               | 在組員基底上製作對話主畫面、可拖曳駕駛狀態面板、桌面監看與預覽            | `frontend/mobile-ui.js`、`mobile.css`、`desktop.js`、`desktop.css`；[515a3f8](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/515a3f8)、[75f4839](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/75f4839)、[9321f10](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/9321f10)                                                                                     |
| CV 事件與手機輸入整合 | 手機影像來源、事件快照、規則協調及警示生命週期；不是從零訓練 CV 模型      | `backend/cv_event_rules.py`、`backend/reminder_coordinator.py`；[b95a6ae](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/b95a6ae)、[766c99c](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/766c99c)、[48185f1](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/48185f1)                                                                                         |
| 笑話／警示庫整合      | 導入既有笑話、近期去重與笑點脈絡；隨機開場及正文 MP3 流程；整合組員警示庫 | `backend/joke_service.py`、`backend/joke_audio_service.py`、音檔工具；[ec752f9](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/ec752f9)、[29a1c86](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/29a1c86)                                                                                                                                                                   |
| 跨分支整合與修正      | 解衝突、修正天氣多項指標與朗讀摘要、混合地點請求、GPS 模型歷史及測速工具  | `backend/agent.py`、`backend/assistant_reply.py`、相關測試；[ac29574](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/ac29574)、[f4857e2](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/f4857e2)、[fb203dc](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/fb203dc)、[6462cba](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/6462cba)             |
| 測試與文件            | 維護 OpenSpec、PR、模型評估、手機驗收及操作文件，依實機回報修正           | [Evaluation](https://github.com/NCUEoscar/NCUE-Graduation-Project/blob/main/docs/EVALUATION.md)、[TESTING](https://github.com/NCUEoscar/NCUE-Graduation-Project/blob/main/docs/TESTING.md)、[串流說明](https://github.com/NCUEoscar/NCUE-Graduation-Project/blob/main/docs/VOICE_REPLY_STREAMING.md)                                                                                                   |

使用 Codex 協助實作、測試及 review，再進行分支整合與手機驗收。模型比較由工具執行，手機聽感與操作結果由本人回報。數據範圍見 [Evaluation](https://github.com/NCUEoscar/NCUE-Graduation-Project/blob/main/docs/EVALUATION.md)，不宣稱獨立完成全部模組或真實道路驗證。

## 團隊原始成果與沿用基礎

| 成果                  | 原始貢獻與分工界線                                                                                                                                                                                                                                                                                                                                                  |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CV 辨識整合           | `hayne0713 / Hayne0713` 等團隊提交 YOLO／MediaPipe 整合與可靠性調整（[5a2d827](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/5a2d827)、[43514c4](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/43514c4)、[56a4e27](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/56a4e27)）；Oscar 後續整合手機來源、事件／語音及部分修正 |
| UI 基底與笑話資料     | `uu-ohyeah` 的裝置介面分工（[ae1d829](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/ae1d829)）及既有笑話資料（[e7b7133](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/e7b7133)）；Oscar 改版介面、整合預製音訊                                                                                                                          |
| 警示庫與三級文案      | `aloea4` 提交預製警示庫及分級（[b3b6d5c](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/b3b6d5c)、[68dcd90](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/68dcd90)）；Oscar 整合播放並修正 benchmark                                                                                                                                     |
| 氣象署 API            | `moning1119` 提交天氣與日期／對話功能（[fd190dd](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/fd190dd)、[f798920](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/f798920)）；Oscar 整合並修正多項指標、單日朗讀等行為                                                                                                                   |
| Google Places／Routes | `S1254047` 提交地點、ETA、路況及定位（[44bbbee](https://github.com/NCUEoscar/NCUE-Graduation-Project/commit/44bbbee)）；Oscar 修正混合請求、模型歷史遮蔽與回覆組合                                                                                                                                                                                                  |

以上不是完整作者名單，也不以 commit 數量當工作比例。

## 履歷精簡描述

> Integrated driver-monitoring events with voice conversations and a mobile/desktop interface in a team capstone. Implemented streamed MP3 replies with iPhone Safari support, prerecorded joke-audio integration, and prioritized warning playback with microphone isolation. Evaluated six LLM configurations across 72 requests and contributed regression fixes for weather and location workflows.

系統展示連至 [README](https://github.com/NCUEoscar/NCUE-Graduation-Project)，個人負責範圍連至本頁，兩者分開呈現。
