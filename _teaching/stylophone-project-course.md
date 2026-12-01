---
layout: none
title: Arduino 17 鍵觸控筆電子琴專案課
published: true
teaching_order: 1
teaching_key: stylophone-project-course
type: PROJECT COURSE
category: EMBEDDED SYSTEMS
year: 2026
description: 以自製 17 鍵觸控筆電子琴為核心，透過三堂專案課串聯機構、電子組裝與 Arduino 程式，讓學員理解並完成可演奏的實體裝置。
roles:
  - Course Design
  - Instructor
  - Teaching Materials
image: /img/portfolio/stylophone/stylophone.webp
image_alt: Arduino 17 鍵觸控筆電子琴完成品
tools:
  - Arduino Nano
  - C/C++
  - PCB Assembly
  - KiCad
  - Onshape
learning_objectives:
  - 理解接地觸控筆、17 個琴鍵、音域按鍵與蜂鳴器之間的輸入輸出關係。
  - 將外殼、PCB、Arduino Nano 與電子零件整合成可操作的電子琴。
  - 讀懂 Arduino 程式中的全域資料、setup()、loop()、琴鍵掃描與音高查表。
  - 使用 tone()、noTone()、輸入穩定判定與音域切換完成演奏功能。
technical_content:
  - title: 專案系統架構
    content: 以 17 鍵半音階、接地觸控筆、三段音域與蜂鳴器輸出組成完整互動系統，先讓學員看見各子系統如何共同形成可演奏裝置。
  - title: 機構與電子整合
    content: 課程聚焦外殼、PCB、Arduino Nano、琴鍵接點、音域按鍵及蜂鳴器的整合關係；帳號註冊、基礎建模與一般銲接步驟不在本案例重複展開。
  - title: Arduino 程式架構
    content: 從記憶區、初始化區與主程式區切入，逐步說明腳位陣列、頻率表、琴鍵掃描、音域狀態，以及 tone() 與 noTone() 的輸出流程。
  - title: 三堂專案流程
    content: 第一堂建立外殼與製作規格，第二堂完成 PCB 與零件整合，第三堂進入 Arduino 程式、功能測試及整機驗證。
selected_content:
  - src: /img/portfolio/stylophone/stylophone.webp
    alt: Arduino 17 鍵觸控筆電子琴完成品與整體配置
  - src: /img/portfolio/stylophone/stylophone-front.webp
    alt: 電子琴正面 17 鍵琴鍵、音域按鍵與外殼配置
  - src: /img/portfolio/stylophone/stylophone-pcb.png
    alt: 電子琴 PCB、Arduino Nano、蜂鳴器與琴鍵接點配置
outcomes:
  - 將既有工程專案轉化為 140 頁、三堂課的專案式教材，建立從設計到程式測試的完整教學主線。
  - 以可演奏電子琴作為最低成果，讓機構、電子與程式不再是彼此分離的單元。
  - 在各階段安排可檢查的製作里程碑，讓學員能逐步定位組裝、接線與程式問題。
  - 保留 Arduino 核心內容，讓學員理解琴鍵掃描、音高產生與音域控制，而不只照著步驟完成作品。
reflection:
  - 帳號註冊、基礎建模及一般銲接操作可由共用教材承接，專案案例應集中呈現電子琴特有的整合與判斷。
  - Arduino 程式是裝置行為的核心，公開案例保留程式架構與控制邏輯，但不公開逐頁答案式教材。
  - 後續可補充學員作品照片、完成率與常見除錯紀錄，讓課程成果更具體可量測。
privacy_notice: 完整 140 頁簡報包含逐步操作、課堂提示與內部授課素材，因此不在公開網站提供下載；如有教學合作、評審或課程交流需求，可另行提供。
---

這門課不是將建模、銲接與程式分別講完，而是以一台能實際演奏的電子琴作為共同目標。教材將專案拆成三堂課，依序完成機構與製作規格、PCB 與零件整合，以及 Arduino 程式與整機測試，讓學員能理解每一步如何影響最後的聲音輸出。
