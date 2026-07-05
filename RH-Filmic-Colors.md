# RH Filmic Colors 
### 🎨 Color Behavior Engine for DaVinci Resolve

> [!NOTE] 
> **RH Filmic Colors is a color behavior tool, not a look preset.** 
> It is designed to be used **once per shot** in a controlled position in the node tree to manage density, saturation, and tonal response.

<img width="1000" src="https://github.com/user-attachments/assets/c7a1e045-d237-401b-9934-69f80888ebc6" />

---
<img width="1000" alt="Screenshot 2026-06-27 013628(1)" src="https://github.com/user-attachments/assets/03424737-c94b-4f84-940b-6af5977dac0d" />



## 📖 Table of Contents
- [1. Recommended Node Placement](#1-recommended-node-placement-)
- [2. Using the Controls](#2-using-the-controls-)
  - [Global Controls](#-global-controls)
  - [Vector Controls (6-Way)](#-vector-controls--rgb--cmy-)
  - [Film Density](#-film-density)
  - [Split Toning & Unite Options](#-split-toning--unite-options)
- [3. Visual Aids](#3-visual-aids-)
- [4. Common Mistakes](#4-common-mistakes-to-avoid-)
- [5. Workflow Summary](#5-suggested-workflow-summary-)

---

## 1. Recommended Node Placement ✅

This tool expects **scene-referred / log data**. It must be placed correctly to function.

```mermaid
graph LR
    A[Input Transform] --> B[Exposure / WB]
    B --> C(RH Filmic Colors)
    C --> D[Creative Grade]
    D --> E[Output / Display]
    style C fill:#2d4f3b,stroke:#fff,stroke-width:2px
```

### 📍 Correct Order
1.  **Input Transform / IDT** (Log Space)
2.  **Primary Balance** (Exposure, Temp, Tint)
3.  **🔴 RH Filmic Colors**
4.  **Creative Look / Secondaries**
5.  **Output Transform / ODT**
<img width="637" height="349" alt="image" src="https://github.com/user-attachments/assets/11fe4666-9c81-450f-8798-d78e4806323c" />



### ⚠️ Pre-DCTL Guidelines
```diff
+ ✅ DO: Offset, Exposure, White Balance, Primary Lift/Gamma/Gain
- ❌ AVOID: Heavy Contrast Shaping, Aggressive Saturation, Look LUTs
```
*Why? The cleaner the input, the more predictable the density behavior.*

---

### 🧩 Parallel Nodes: Keys & Secondaries
If you need isolated adjustments (Keys, Qualifiers): **Use Parallel Nodes.**

```diff
! TIP: Parallel nodes isolate the DCTL from secondary keys, preventing density distortion.
```

---

## 2. Using the Controls 🎛️

### 🌐 Global Controls
*Primary adjustments for the entire image state.*

<img width="684" height="228" alt="image" src="https://github.com/user-attachments/assets/1da8991d-2599-46b2-ab4c-6b2f64fefa4d" />

| Control | Function |
| :--- | :--- |
| **Global Blend** 💧 | Master opacity. `0.0` = Passthrough, `1.0` = Full Effect. |
| **Global Sat / Hue** 🎨 | Applies clean HSV-based saturation and hue shifts to the whole image. |
| **Shape Curve** ☁️ | Controls the response curve shape. (Enable *Show Curve* to visualize). |
| **Global Exposure** ☀️ | Adjusts overall exposure density. **Note:** Image may clip if pushed too hard. |

---

### 🔴🟢🔵 Vector Controls (RGB / CMY) 💠🟣🟡

*Deep, independent control over specific color vectors using the 6-Vector Engine.*

<img width="578" height="42" alt="image" src="https://github.com/user-attachments/assets/55f1f57d-4578-4208-b22c-e8d99b59e7b0" />
<img width="674" height="684" alt="image" src="https://github.com/user-attachments/assets/51fa838c-9205-49c9-8ca2-af17b14a983b" />

1.  **Enable 6-Vector** to activate.
2.  Adjust **Hue**, **Saturation**, and **Density** for each of the 6 primary vectors.

> **Density** in this tool is **Saturation Weighted**. It deepens rich colors without affecting neutral skin tones.

---

### 🎞️ Film Density
```diff
# Global Density Bias
```
Controls how light interacts with the image overall. Use this to add "weight" or "thickness" to the image without crushing black levels.

---

### 🔀 Split Toning & Unite Options
#### Show Curve (Analysis)
<img width="656" height="42" alt="image" src="https://github.com/user-attachments/assets/d640bf02-4b28-493d-bdc0-f3683501e365" />


  Displays the internal response curve.  

<img width="1674" height="972" alt="image" src="https://github.com/user-attachments/assets/eb8ff98d-36d0-4813-a04a-22c08eee7c9a" />

  Useful for understanding *where* adjustments are acting.

#### Split Toning

<img width="676" height="45" alt="image" src="https://github.com/user-attachments/assets/c72b45f1-fc1a-4ba7-adca-c5b764154ddf" />

Allows independent control of **Shadows** 🟦, **Mids** 🟩, and **Highlights** 🟥.

<img width="669" height="340" alt="image" src="https://github.com/user-attachments/assets/c9a14361-03e0-481e-a3e1-101d390ebcbe" />

Recommended for:
- Look Development, Split Toning and Controlled Color Shifts

---

#### ⚫⚪ Unite at White / Black
Defines where color vectors converge at the dynamic range extremes.

| Option | Effect |
| :--- | :--- |
| **Unite at White** ⚪ | **Recommended.** Highlights fade to neutral white. Keeps speculars clean. |
| **Unite at Black** ⚫ | Shadows fade to neutral black. Prevents lifted/tinted blacks. |

<img width="686" height="79" alt="image" src="https://github.com/user-attachments/assets/5148ea24-a6ac-44cb-a4ba-8ae5c501737d" />


---

## 3. Visual Aids 👁️

**Show Zone Masks** helps visualize where your Split Toning allows adjustments.

| Zone | Color Representation |
| :--- | :--- |
| **Shadows** | 🟦 Blue |
| **Midtones** | 🟩 Green |
| **Highlights**| 🟥 Red |
<img width="1598" height="906" alt="image" src="https://github.com/user-attachments/assets/9142adeb-0c5b-4797-9260-86fc790bee14" />
<img width="1591" height="900" alt="image" src="https://github.com/user-attachments/assets/48984b93-3737-41fe-abdb-efc9cfec1558" />

  To visualize the areas falling before after each pivot region. Blue = Shadows 🟦 , Green = MidTones 🟩 , Red = Highlights 🟥 

---

## 4. Common Mistakes to Avoid 🚫

```diff
- ❌ Placing after a Look LUT or Output Transform.
- ❌ Using it as a "Look Generator" (it is a behavior engine).
- ❌ Stacking multiple instances (One per shot is sufficient).
- ❌ Doing heavy secondary keys BEFORE this node.
```

---

## 5. Suggested Workflow Summary 🧭

1.  Set Color Management / IDT.
2.  Balance Exposure / WB.
3.  **Add RH Filmic Colors Node.**
4.  Adjust Global Response / Density.
5.  Refine Vectors (if needed).
6.  Perform creative grading downstream.

> **Final Note:** Evaluate this tool by **how it behaves** during grading, not just by how extreme the sliders can be pushed. It is a utility for chromatic preservation.