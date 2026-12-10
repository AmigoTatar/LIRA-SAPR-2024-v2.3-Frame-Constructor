[🇷🇺 Русская версия ниже](#-karcas-mk2--параметрический-3d-генератор-металлических-каркасов-для-лира-сапр-2024)

**Karcas MK2** is a standalone, zero-dependency web application for parametric generation of 3D steel frame Finite Element (FE) models. It exports clean, ready-to-calculate `.txt` geometry files directly compatible with **LIRA-SAPR 2024** (bypassing slow COM API/WSH bottlenecks).

![3D Preview Screenshot](docs/preview.png)
*(Tip: Replace this link with a real screenshot of your 3D canvas preview)*

---

## 🎯 Engineering Problem & Solution

Modeling multi-tier industrial steel frames, pipe racks, and roof trusses manually in FEA software is repetitive and prone to node-duplication errors. **Karcas MK2** automates the workflow:

* **Speed:** Reduces initial FE model assembly time from several hours to under 2 minutes.
* **Zero Installation:** Runs locally in any modern browser (`index.html`) with no backend, Node.js, or external libraries required.
* **Encoding & Cross-Section Safety:** Automatically normalizes Cyrillic/Latin lookalike characters (e.g., `х` vs `X`) in steel profile names and validates against a built-in database of **59 rolled steel sections** (I-beams, channels, angles, RHS/SHS tubes) so LIRA-SAPR never throws missing-profile errors on import.

---

## ✨ Key Features

* **Parametric Geometry Builder:** Configure multi-span, multi-tier industrial frames with customizable bay spacing, column heights, roof slopes, and Pratt/Warren/Howe truss topologies.
* **Interactive 3D Viewport (Custom HTML5 Canvas Engine):** Real-time 3D wireframe preview with orbit rotation, zoom, pan, node/element inspection, and a synchronized XYZ axis gizmo.
* **Topology & Collision Protection:** Built-in node deduplication (0.1 mm tolerance) and rod-overlap prevention to guarantee clean stiffness matrices.
* **Dynamic Cross-Section Parser:** Import custom `.txt` steel tables directly from LIRA-SAPR (`Windows-1251` / `UTF-8` auto-detection) with persistent storage in `localStorage`.
* **Load & Boundary Condition Presets:** Automatically assigns base supports (pinned/fixed) and structural element types.

---

## 🚀 Quick Start

1. Download or clone this repository:
   ```bash
   git clone https://github.com
   ```
2. Open `index.html` in any modern web browser (Chrome, Edge, Firefox).
3. Configure frame dimensions, truss type, and steel cross-sections in the UI.
4. Click **Export `.txt`** and import the generated file into **LIRA-SAPR 2024** (*File → Import → Text file*).

---

## 🛠 Tech Stack

* **Core:** Vanilla JavaScript (ES6+), HTML5, CSS3
* **Graphics:** Custom 3D projection & rendering engine on HTML5 Canvas
* **Data & Storage:** `localStorage` API, custom `Windows-1251` / `UTF-8` text parser

---
---

# 🇷🇺 Karcas MK2 — Параметрический 3D-генератор металлических каркасов для ЛИРА-САПР 2024

Автономное браузерное приложение для быстрой генерации расчётных схем многоярусных стальных каркасов и стропильных ферм с экспортом в текстовый формат `.txt` для прямого импорта в **ЛИРА-САПР 2024** (в обход медленного COM API).

## Основные возможности

* **Работа без установки:** Открывается локально в любом браузере (`index.html`), не требует интернета, сервера или установки библиотек.
* **Встроенный 3D-предпросмотр:** Собственный движок отрисовки на HTML5 Canvas с вращением, масштабированием и гизмо осей XYZ для визуального контроля геометрии до экспорта.
* **Защита от ошибок импорта:**
  * База на **59 типовых сортаментов** (двутавры, швеллеры, уголки, профильные трубы).
  * Автоматическая нормализация кириллицы и латиницы в названиях профилей (исправляет частую ошибку `х` / `X`).
  * Фильтрация дублирующихся узлов и накладывающихся стержней.
* **Парсер пользовательских сортаментов:** Загрузка профилей из `.txt` файлов ЛИРА-САПР с автоматическим распознаванием кодировок (`Windows-1251` / `UTF-8`) и сохранением в `localStorage`.
