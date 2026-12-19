---
theme: apple-basic
title: Sim–Real Mapping of an Image-Based Robot Arm Controller Using Deep Reinforcement Learning
info: Robotics Research Presentation
transition: slide-left
author: Daniel Lin
---

<!-- 封面 -->
<div class="cover-content">

<h1 class="cover-title">
Sim–Real Mapping of an Image-Based Robot Arm Controller Using Deep Reinforcement Learning
</h1>

<h2 class="cover-subtitle">
虛擬到現實的映射：基於影像與深度強化學習的機器手臂控制器
</h2>

<p class = "publish-journal">
MDPI Applied Sciences
</p>
<p class="cover-author">
機械碩 315611013 林湘廷
</p>

</div>

<style>
.cover-content {
  position: absolute;
  inset: 0;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
  padding: 0 9%;
  text-align: center;
}

.cover-title {
  font-size: 30px;
  line-height: 1.35;
  font-weight: 700;
}

.cover-subtitle {
  margin-top: 14px;
  font-size: 21px;
  line-height: 1.6;
  color: #2563eb;
}

.publish-journal {
  margin-top: 21px;
  font-size: 21px;
  font-weight: 700
}

.cover-author {
  margin-top: 21px;
  font-size: 18px;
}
</style>

---

# 研究問題

## 模擬與現實的差異（Reality Gap）

深度強化學習（DRL）通常先在模擬環境中進行訓練，再將學習到的策略部署至真實系統。以影像為例，現實世界的影像，會因為不同的環境造成陰影、遮擋、畸變等等，因模擬器與現實世界存在差異，可能使原本有效的策略在真實場景中失效。

<div class="grid grid-cols-2 gap-2 mt-3">
  <div class="flex flex-col items-center">
    <img src="/images/sim_to_real_gap_1.gif" class="h-38 object-contain" />
    <p class="text-sm text-gray-500 mt-2">真實環境</p>
  </div>
  <div class="flex flex-col items-center">
    <img src="/images/sim_to_real_gap_2.gif" class="h-38 object-contain" />
    <p class="text-sm text-gray-500 mt-2">模擬環境</p>
  </div>
</div>

<div class="mt-2 rounded-lg bg-blue-50 p-2 text-sm text-blue-900">
  <strong>作者提出的方法：</strong>
  傳統作法是在訓練資料內加入不存在的擾動，使模型不要依賴完美的影像。但作者的作法是將真實影像與訓練好的策略之間加入CNN，找到現實影像的特徵，與模擬環境中與策略相對應狀態的映射，控制機器手臂，縮小因為影像差異的 Reality Gap。
</div>

<style>
.slidev-layout h1 {
  font-size: 34px;
  line-height: 1.3;
}
.slidev-layout h2 {
  font-size: 23px;
  line-height: 1.4;
  color: #2563eb;
}
</style>

---

# 研究方法

<div class="grid grid-cols-2 gap-3 mt-2">

<div>

## 深度強化學習控制架構

- **影像輸入：** 拍攝真實環境影像
- **CNN：** 找到影像特徵
- **DQN：** 根據特徵選擇機械手臂動作
- **Reward：** 根據動作結果提供回饋
- **策略更新：** 更新神經網路，反覆訓練數十萬次，逐漸學習抓取任務

<div class="mt-1">

| 研究目標 | 影像控制四軸機械手臂抓取與放置 |
|---|---|
| 模擬環境 | MuJoCo |
| 抓取物體 | 圓柱體 |
| 物體尺寸 | 高 50 mm、直徑 25 mm |
| 物體質量 | 8 g |

</div>
</div>

<div class="flex flex-col items-center gap-1">

<img src="/images/arm.png" class="h-42 object-contain" />

<p class="text-xs text-gray-500 text-center">
實驗裝置：由五顆 Dynamixel XM540-W150-T 組成的機器手臂
</p>

<img src="/images/MujoCo.jpg" class="h-42 object-contain" />

<p class="text-xs text-gray-500 text-center">
MuJoCo 模擬環境
</p>

</div>

</div>

<style>
.slidev-layout h2 {
  font-size: 23px;
  line-height: 1.4;
  color: #2563eb;
}
</style>

---

# 實驗流程

<div class="flex flex-col items-center mt-4">
  <img src="/images/control_scheme.png"
       class="w-4/5 max-h-100 object-contain" />
  <p class="text-sm text-gray-500 mt-3">實驗流程圖</p>
</div>

---

# 實驗結果

<div class="grid grid-cols-2 gap-5 mt-4">

<div class="rounded-xl border border-gray-200 p-4">
  <div class="text-lg font-bold text-blue-600">01｜直接移植效果不佳</div>
  <p class="text-sm mt-2">
  單純在模擬器訓練 DQN 並直接部署至真實機器人，可能因影像、環境與動態差異而造成抓取失敗。
  </p>
</div>

<div class="rounded-xl border border-gray-200 p-4">
  <div class="text-lg font-bold text-blue-600">02｜Mapping CNN 改善 Reality Gap</div>
  <p class="text-sm mt-2">
  將真實相機影像映射至模擬器中已學習的影像狀態，使 DQN 能更準確地選擇動作。
  </p>
</div>

<div class="rounded-xl border border-gray-200 p-4">
  <div class="text-lg font-bold text-blue-600">03｜降低真實訓練成本</div>
  <p class="text-sm mt-2">
  此方法不需要額外的真實環境 RL 訓練資料，可減少機器人反覆試錯的成本與風險。
  </p>
</div>

<div class="rounded-xl border border-gray-200 p-4">
  <div class="text-lg font-bold text-blue-600">04｜抓取成功率提升</div>
  <div class="flex justify-around items-center mt-3">
    <div class="text-center">
      <div class="text-2xl font-bold text-gray-500">15–57%</div>
      <div class="text-xs text-gray-500">傳統 Sim-to-Real</div>
    </div>
    <div class="text-2xl text-gray-400">→</div>
    <div class="text-center">
      <div class="text-3xl font-bold text-green-600">100%</div>
      <div class="text-xs text-gray-500">Mapping 方法</div>
    </div>
  </div>
  <p class="text-xs text-gray-500 mt-2">
  * 100% 為作者設定之測試條件下的結果。
  </p>
</div>

</div>

---

# 結論

<div class="grid grid-cols-3 gap-5 mt-6">

<div class="rounded-xl bg-blue-50 p-4">
  <div class="text-lg font-bold text-blue-700">縮小 Reality Gap</div>
  <p class="text-sm mt-3">
  透過 CNN 影像映射，降低模擬環境與真實環境的影像差異。
  </p>
</div>

<div class="rounded-xl bg-blue-50 p-4">
  <div class="text-lg font-bold text-blue-700">保留既有策略</div>
  <p class="text-sm mt-3">
  讓在模擬器中訓練的 DQN 策略能更有效地應用於真實機器手臂。
  </p>
</div>

<div class="rounded-xl bg-blue-50 p-4">
  <div class="text-lg font-bold text-blue-700">降低實驗成本</div>
  <p class="text-sm mt-3">
  減少真實機器人訓練與反覆試錯的需求，提升 Sim-to-Real 部署效率。
  </p>
</div>

</div>

<div class="mt-8 text-sm text-gray-500">
參考文獻：<br>
Sim–Real Mapping of an Image-Based Robot Arm Controller Using Deep Reinforcement Learning<br>
Applied Sciences, 2022.
<a href="https://www.mdpi.com/2076-3417/12/20/10277" class="text-blue-600">
https://www.mdpi.com/2076-3417/12/20/10277
</a>
</div>
