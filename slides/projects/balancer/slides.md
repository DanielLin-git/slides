---
theme: apple-basic
title: ball balancing robot project - balencer
info: project delevoment report
transition: slide-left
author: Daniel Lin
---

# Specification

<div class="grid grid-cols-2 gap-3 mt-2">

  <div class="mt-1">

  |Linux Distribution|Raspbian lite x64|
  |---|---|
  |Programing Language|Python|
  |Library|OpenCV, Flask|
  |Acturator|mg996r 180 servo motor *3|
  |Development Board|Raspberry pi 4B, PCA9685|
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
layout: two-cols-header
---

# System Architecture

::left::

<div class="h-full flex items-center justify-center pr-4">
  <img
    src="/images/raspi_pca9685.png"
    class="w-full max-h-80 object-contain"
  />
</div>

::right::

<div class="h-full flex items-center justify-center pl-8">
  <pre class="text-xs leading-relaxed"><code>balancer
├── camera.py       # camera initialization
├── controller.py   # Inverse Kinematic, PID controller
├── main.py         # entry point
├── PCA9685.py      # I2C initialization, send PWM signal to servo motor
├── vision.py       # OpenCV visual recognition
└── web_stream.py   # GUI</code></pre>
</div>

---

# Dimension



---

# Mathmetical Model

inverse kinematic

---

# Comtrol Method

PID control