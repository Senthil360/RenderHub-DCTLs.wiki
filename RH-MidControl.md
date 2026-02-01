# RH MidControl
### ⚖️ Dynamic Contrast & Exposure Engine

**RH MidControl** is a precision exposure and contrast tool designed to give you granular control over your image's tonal response. Unlike standard lift/gamma/gain, it works by pivoting around a user-definable **Mid Point**, allowing you to stretch or compress shadows and highlights independently with varied curve behaviors.

---

## 📖 Table of Contents
- [1. Core Concept](#1-core-concept-)
- [2. Global Controls](#2-global-controls-)
- [3. Levels & Curve Types](#3-levels--curve-types-)
- [4. Vector Controls (RGB)](#4-vector-controls-rgb-)
- [5. Visual Aids](#5-visual-aids-)

---

## 1. Core Concept 💡
The heart of this tool is the **Mid Point**. Standard contrast expands from a fixed grey point (often 0.18 or 0.5). RH MidControl allows you to dynamicly set where that pivot distinction lies.

<img width="781" height="39" alt="image" src="https://github.com/user-attachments/assets/d9aac501-6a9f-47c2-ac89-ea9babf1557d" />

_Image Showing the Highlighted IRE on the viewer_

![1](https://github.com/user-attachments/assets/ccc7b48d-5b7f-4b8c-a766-21fa421fea77)


- **Shadows Curve** operates on everything *below* the Mid Point.
- **Highlights Curve** operates on everything *above* the Mid Point.

This decoupling allows for asymmetric contrast adjustments (e.g., crushing shadows while leaving highlights linear, or boosting highlights while lifting shadows).

---

## 2. Global Controls 🌐
Primary adjustments for defining the tonal range.

### Mid Point ⚖️
<img width="781" height="39" alt="Screenshot 2026-02-02 032608" src="https://github.com/user-attachments/assets/04ec846e-d12f-4d8f-92bd-19294a08d056" />

Sets the pivot limit (in IRE 0-100) between Shadows and Highlights.
- **Default:** 50.0 (Middle Grey)
- Moving this slider changes which parts of the image are affected by the Low/High Exposure controls.

### Shadows Curve 📉 | Highlights Curve 📈
<img width="772" height="88" alt="image" src="https://github.com/user-attachments/assets/f6e8954b-3dab-407e-a78f-f4a9e4348ace" />

Controls the exposure/density of the respective regions.
- **Range:** +/- 200.0
- **Negative Values:** Darken/Compress the region.
- **Positive Values:** Brighten/Lift the region.

---

## 3. Levels & Curve Types 🎛️

### Levels Controls
<img width="778" height="84" alt="image" src="https://github.com/user-attachments/assets/56e1682b-eb74-4983-a673-49e3846009e4" />

- **Black Point ◾**: Sets the absolute black level floor.
- **White Point ◽**: Sets the absolute white level ceiling.
Use these to expand or contract the global dynamic range after curve adjustments.

### Curve Types
<img width="779" height="90" alt="image" src="https://github.com/user-attachments/assets/d5e57bf1-78cd-4912-979a-6de27c9e6e93" />

You can select different mathematical curves for how the Shadow and Highlight adjustments are applied.

| Curve Type | Description | Feel |
| :--- | :--- | :--- |
| **Hermite** | Quadratic Ease-Out | **Gentle**. Smooth, natural rolloff. Good for subtle adjustments. |
| **Sine** | Sine Ease-Out | **Strong**. Harmonic lift. More aggressive than Hermite but still organic. |
| **Quadratic** | Cubic Ease-Out | **Intense**. Very sharp falloff. Good for heavy styling or creative effects. |

---

## 4. Vector Controls (RGB) 🔴🟢🔵
<img width="779" height="231" alt="image" src="https://github.com/user-attachments/assets/a2d0010b-30d7-4a5d-9f42-fc26c22e966d" />

Independently adjust the strength of the curve effect on specific color channels.
- **Controls:** Red, Green, Blue (Separated for Low/Shadows and High/Highlights).
- **Range:** -1.0 to 1.0.
  - `0.0`: Default (follows Luma).
  - `1.0`: Increases the effect on this channel.
  - `-1.0`: Decreases the effect on this channel.

**Usage Tip:** Push the **Blue Shadows** up to create cool, dense shadows, or reduce **Red Highlights** to keep skin tones natural while boosting global highlights.

---

## 5. Visual Aids 👁️

### Show Mid Selection 🎯
<img width="772" height="36" alt="image" src="https://github.com/user-attachments/assets/6eeced16-6e27-4137-9b33-bda7bc7a4572" />

Highlights the pixels that fall exactly at your selected **Mid Point** (with a small tolerance).
- **Green Pixels**: Represent the exact pivot area.
- Use this to precisely target a specific zone (e.g., placing the pivot exactly on skin tone brightness).
![1](https://github.com/user-attachments/assets/43dd19df-b1b0-47de-a2a8-8df70c674792)


### Show Curves 📊
![2](https://github.com/user-attachments/assets/0f9a94fc-3703-4b8b-acc5-1d6a5b9045ae)

Overlays a graph showing the Input vs Output transfer function.
- **White Line**: Luma Response.
- **Red/Green/Blue Lines**: Individual Channel Responses.
- Use this to potential clipping or to understand the shape of the selected Curve Type (Hermite vs Sine vs Quadratic).
