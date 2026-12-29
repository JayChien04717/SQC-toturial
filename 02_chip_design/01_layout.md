# M1 | Layout（晶片版圖設計）

## 學習資源

1. [Single Transmon – Grounded (Xmon)](https://qiskit-community.github.io/qiskit-metal/circuit-examples/A.Qubits/01-Transmon_cross.html)：`TransmonCross` 元件用法。
2. [1.1 Quick start](https://qiskit-community.github.io/qiskit-metal/tut/1-Overview/1.1-Quick-start.html)：designs、components、pins 與 GUI。
3. [2.12 Simple Meander](https://qiskit-community.github.io/qiskit-metal/tut/2-From-components-to-chip/2.12-Simple-Meander.html)：CPW routing 與 resonator 幾何。
4. [Metal tutorial index](https://qiskit-community.github.io/qiskit-metal/tut/)：charge-line、launchpad 與 readout-line 範例。
5. [3.3 Render to Ansys](https://qiskit-community.github.io/qiskit-metal/tut/3-Renderers/3.3-Render-your-design-to-Ansys.html)：將幾何轉出到 EM solver。

## 練習內容

使用 `TransmonCross` 建立一套單量子位元系統。**M2–M4 會沿用這同一份 layout。**

1. 建立十字形 transmon，辨識出 island、Josephson junction 與周圍的 ground plane。
2. 加上一條與 transmon 電容耦合（capacitively coupled）的 readout resonator。
3. 加上一條獨立的 charge-drive line，耦合到 transmon。
4. 加上一條 CPW waveguide / feedline，以 hanger（notch）組態耦合到 readout resonator，並留出輸入／輸出介面（input/output launchpads）。
5. 檢查元件連接、coupling gaps、ground continuity 與 routing；標註後續電磁模擬需要的 ports 與 terminations。

## 交付與自檢清單（Deliverables）

- 一份完整 layout 截圖（標出 island、JJ、resonator、charge line、feedline 與 coupling gap 尺寸）。
- 一份簡短參數表：紀錄目前設定的跨臂長寬、間隙（gap）、resonator 長度、coupler 長度與 feedline 阻抗設計。
- 回答：哪幾個 port 在後續 `Q3D` / `HFSS` 模擬中需要設為 open / short / 50 Ω termination？

## 常見踩坑

- **Routing 重疊或 pin 方向反了**：`RouteMeander` 找不到路徑時，先檢查 pin position 與 normal vector。
- **Island 沒跟 ground 隔開或 gap 太小**：在渲染到 EM solver 前，一定要放大檢查 Josephson junction 區域與各處 pocket / gap 寬度。
- **忘了留 chip border 與 launchpad**：太靠近晶片邊緣會造成邊界效應失真。
