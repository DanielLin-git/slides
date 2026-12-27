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

---

## 20261112
  

  using PIMikroMove software to control piezo stage.


  <div class="flex flex-col items-center mt-10">
    <img src="/images/piezo_stage_on_optical_table.jpg" class="h-70 object-contain" />
    <p class=" mt-2">set up piezo stage</p>
  </div>

---

## 20261119

function generator output 2Vpp sine wave to excitation coil, receiving coil connect to lock in amplifier output the changing signal.


  <div class="flex flex-col items-center mt-10">
    <img src="/images/lock_in_amplifier.jpg" class="h-70 object-contain" />
    <p class=" mt-2">setup experiment enviroment</p>
  </div>

---

## 20261203

design a installing tooling, it can adjust the tilt of coil.

<div class="grid grid-cols-2 gap-2 mt-10">
  <div class="flex flex-col items-center">
    <img src="/images/experiment_setup_cad.png" class="h-60 object-contain" />
  </div>
  <div class="flex flex-col items-center">
    <img src="/images/experiment_setup.jpg" class="h-60 object-contain" />
  </div>
</div>

---

  <div class="flex flex-col items-center mt-25">
    <img src="/images/experiment_framework.png" class="h-70 object-contain" />
    <p class=" mt-2">framefork</p>
  </div>

---

  <div class="flex flex-col items-center ">
    <img src="/images/coil_sensoring_UI.jpg" class="h-115 object-contain" />
    <p class=" mt-2">coil sensoring UI</p>
  </div>

---


<div class="flex flex-col items-center ">
  <img src="/images/sensoring_data_5micron.jpg" class="h-115 object-contain" />
  <p class=" mt-2"> sensoring data of step size 5µm</p>
</div>

---