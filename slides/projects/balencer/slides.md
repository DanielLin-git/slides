---
theme: apple-basic
title: ball balancing robot project - balencer
info: project delevoment report
transition: slide-left
author: Daniel Lin
---

# Features

<div class="grid grid-cols-2 gap-3 mt-2">

  <div class="mt-1">

  |Linux Distribution|Raspbian lite x64|
  |---|---|
  |Programing Language|Python|
  |Library|OpenCV, Flask|
  |Acturator|mg996r 180 servo motor *3|
  |Development Board|Raspberry pi 4B, ESP32, PCA9685|
  |Sensor|RGB Camera|
  |Control Method| PID control|

  </div>

  <div class="flex flex-col items-center gap-1">
    <img src="/images/balance.gif" class="h-92 object-contain" />
    <p class="mt-2 text-center">
    balance mode
    </p>
  </div>
</div>


---

# V1 System Architecture

<div class="h-full flex flex-col justify-center translate-y-30">
  <div class="grid grid-cols-2 w-5/5 items-center">
    <div class="flex flex-col items-center justify-center">
      <img
        src="/images/raspi_esp32_tx_rx.png"
        class="h-36 object-contain"
      />
    </div>
    <div class="mt-2">
      Raspberry Pi as Master, ESP32 as Slave,
      communication via Serial (Tx/Rx) protocol.
    </div>

  </div>
</div>