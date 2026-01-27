##  RH Filmic Colors - Usage Guide

### RH Filmic Colors is a **color behavior tool**, not a look preset. It is designed to be used **once per shot** in a controlled position in the node tree.

### This page explains 📖 :
### 1. Recommended Node Placement
### 2. How to use the DCTL
### 3. Common Mistakes to Avoid

---

## 1) Recommended Node Placement ✅

* After your Input Transform
* Before any display-referred creative work

### Typical node order

> [ Input Transform / IDT ] > [ Optional Exposure / Balance ] > [ RH Filmic Colors (3) ] > [ Creative / Look / Output ]
---
<img width="637" height="349" alt="image" src="https://github.com/user-attachments/assets/11fe4666-9c81-450f-8798-d78e4806323c" />



### Why this matters
- The tool expects **scene-referred data**, It is designed to respond to **exposure and contrast changes**. Placing it later in the chain will produce unpredictable results

---

## 🎚 Optional : Nodes Before the DCTL

## Exposure / WB Adjustments (Node 2 in attached node tree image)

✅ Recommended adjustments before RH Filmic Colors:
- Offset / Exposure, White balance, Primary lift for gross balance

❌ Avoid:
- Heavy contrast shaping, Aggressive saturation, Look LUTs

The cleaner the input, the more predictable the behavior.

---

## 🎯 Parallel Nodes : Keying and Secondary Adjustments (Node 4 and 5)

If you need to make **keys, qualifiers, or isolated color adjustments**: Use **parallel nodes**

Why parallel?
- Keeps RH Filmic Colors working on a clean base
- Prevents keys from distorting density behavior

---

## 2) Using the Controls (Practical Guidance) 🎛

## 🌐 Global Controls
Use these first.

<img width="684" height="228" alt="image" src="https://github.com/user-attachments/assets/1da8991d-2599-46b2-ab4c-6b2f64fefa4d" />

- **Global Blend 💧**  
  Strength Slider of the DCTL, 
  * At 0 all effects are off and it shows the incoming image
  * At 1 the image is full controlled by the DCTL
  * _Increase or decrease to get a blended image_

- **Global Saturation 🎨 / Hue 🌈**  
  * Adds Saturation/Hue to the whole image (HSV Model)

- **Shape Curve ☁️**  
  * Control the shape of the tone curve (Enable Show Curve to view)

- **Global Exposure ☀️** 
   * Control the overall exposure of the image (Image can clip if raised below certain levels)
---

## 🔴🟢🔵 Vector Controls  (RGB / CMY) 💠🟣🟡

<img width="578" height="42" alt="image" src="https://github.com/user-attachments/assets/55f1f57d-4578-4208-b22c-e8d99b59e7b0" />
<img width="674" height="684" alt="image" src="https://github.com/user-attachments/assets/51fa838c-9205-49c9-8ca2-af17b14a983b" />

These control individual colors using the HSV model,

1. Enable 6-Vector 🎨
2. Adjust Hue, Sat, Density of Individual Hue Vectors




---

## 🎞️ Film Density 
This is a **global density bias**, not exposure, controls how light interacts with the image overall. Use it to add weight without crushing the image too much.

---

## 🔀 Split Toning & Unite Options

- **Show Curve : Enable this first**  
<img width="656" height="42" alt="image" src="https://github.com/user-attachments/assets/d640bf02-4b28-493d-bdc0-f3683501e365" />


  Displays the internal response curve.  

<img width="1674" height="972" alt="image" src="https://github.com/user-attachments/assets/eb8ff98d-36d0-4813-a04a-22c08eee7c9a" />

  Useful for understanding *where* adjustments are acting.

### Enable Split Toning

<img width="676" height="45" alt="image" src="https://github.com/user-attachments/assets/c72b45f1-fc1a-4ba7-adca-c5b764154ddf" />

Allows independent control of:
- Shadows 🟦 
- Mids 🟩 
- Highlights 🟥 

<img width="669" height="340" alt="image" src="https://github.com/user-attachments/assets/c9a14361-03e0-481e-a3e1-101d390ebcbe" />

Recommended for:
- Look Development, Split Toning and Controlled Color Shifts

---

### ⚫⚪ Unite at White / Unite at Black 

These options define **where color vectors converge**.

<img width="686" height="79" alt="image" src="https://github.com/user-attachments/assets/5148ea24-a6ac-44cb-a4ba-8ae5c501737d" />

- **Unite at White** (recommended default)  
  Keeps highlights clean and stable.

- **Unite at Black**  
   Keeps blacks clean.

---

## 👁 Visual Aids

- **Show Zone Masks**  

<img width="1598" height="906" alt="image" src="https://github.com/user-attachments/assets/9142adeb-0c5b-4797-9260-86fc790bee14" />
<img width="1591" height="900" alt="image" src="https://github.com/user-attachments/assets/48984b93-3737-41fe-abdb-efc9cfec1558" />

  To visualize the areas falling before after each pivot region. Blue = Shadows 🟦 , Green = MidTones 🟩 , Red = Highlights 🟥 

---

## 🚫 Common Mistakes to Avoid

- ❌ Placing after LUTs or Output Transform
- ❌ Using as a “look generator”
- ❌ Stacking multiple instances
- ❌ Heavy secondaries before the node
- ❌ Large saturation pushes

If it feels difficult to control, check placement first.

---

## 🧭 Suggested Workflow Summary

1. Set color management / IDT
2. Balance exposure and WB
3. Place **RH Filmic Colors**
4. Adjust global response
5. Refine vectors if needed
6. Do creative work downstream

RH Filmic Colors works best when it is **respected as a single, intentional stage** in the pipeline.

---

## 📌 Final Note

This tool is designed to:
- Respond naturally to grading moves
- Reduce color collapse
- Preserve chromatic separation

It is not meant to replace:
- Full film emulation pipelines
- Display-referred looks
- Manual grading skill

Evaluate it by **how it behaves**, not how extreme it can be pushed.