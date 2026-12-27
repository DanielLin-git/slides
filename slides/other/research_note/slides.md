---
theme: apple-basic
title: 研究筆記
info: 記錄研究做的事情
transition: slide-left
author: Daniel Lin
---

## 20260910

Using two control boards to do  main slave control.

each control board has four DC motor port

## 20260924

Four control board communication vis RS485 hub.

## 20260931

Finding whether there is a potential of making a multi coreless motor system to challenge QDD,

after doing some calculation, the answer is no, 

add more coreless motor only increase a little bit torque density, increse the system complexity. 

---

## 20261008

do the planar coil excitation experiment to sensor the displacement change. the coil have to parts, one is excitation side, the other is receiving side. exerting step signal to extication coil and receiving coil sensoring the magnetic change due to displacement variation.

As the change of relative displacement, the amplitude of ch2 signal will be various. 

<div class="grid grid-cols-2 gap-2 mt-3">
  <div class="flex flex-col items-center">
    <img src="/images/fpc_coil.jpg" class="h-60 object-contain" />
    <p class=" mt-2">fpc planar coil</p>
  </div>
  <div class="flex flex-col items-center">
    <img src="/images/fpc_coil_signal.jpg" class="h-60 object-contain" />
    <p class=" mt-2"> ch1: input step signal, ch2:the signal of receiving coil</p>
  </div>
</div>

---

## 20261105

Got a nano piezo stage, design a tooling to install the planar coil on top of it.

<div class= "flex flex-col items-center mt-10">
    <img src="/images/nano_piezo_stage.jpg" class="h-70 object-contain" />
    <p class=" mt-2"> PI P-733.3CD XYZ Piezo Nanopositioner</p>
</div>
