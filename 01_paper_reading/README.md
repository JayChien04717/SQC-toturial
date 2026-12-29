# 01 | Paper Reading（文獻閱讀）

## 建議閱讀順序

先從 *A Quantum Engineer's Guide to Superconducting Qubits* 的指定章節建立基本概念；兩本實驗博士論文中，建議先讀 **Long Nguyen**，再讀 **Leon Ding**。如果你已經熟悉 qubit control 與 readout 基礎，可以直接從 Long 開始。

> **打不開 PDF？** [LongNguyen_thesis_final.pdf](LongNguyen_thesis_final.pdf) 使用 `Git LFS` 追蹤。若本地檔案大小異常（只有一百多 bytes），請在 repo 根目錄執行 `git lfs install && git lfs pull`。

### 1. A Quantum Engineer's Guide to Superconducting Qubits

用這篇 review 回答關於 superconducting qubit 的三個核心問題。[閱讀 Engineer's Guide (PDF)](1904.06560v5.pdf)

- **什麼是 qubit？** 讀 `§II.A`，了解 Josephson nonlinearity 如何造成不等間距的能階，使我們能獨立操控最低兩個狀態；略讀 `§II.B.2`，比較 transmon 與 fluxonium 電路的差異。
- **我們要量什麼？** 辨識用於 selective control 的 transition frequency 與 anharmonicity、用於 pulse calibration 的 drive strength，以及限制實驗的 relaxation 與 coherence times。讀 `§III.B` 與 `Fig. 5`，釐清 energy relaxation $T_1$ 、Ramsey decay 與 echo decay 的差別。
- **我們怎麼量？** 讀 `§IV.D` 的 microwave control 與 `§§V.A–B` 的 dispersive readout。跟著 `Fig. 13` 看 pulse envelope 如何驅動 qubit，再看 `Figs. 19` 與 `22` 了解 resonator 響應如何對應到量測到的 I/Q 訊號。

### 2. Long Bao Nguyen, *Toward the Fluxonium Quantum Processor*

先從 `§6.5.2` 與 `Figs. 6.27–6.30` 開始。每個例子都把 pulse sequence 和量測資料配在一起看：注意哪個 pulse 製備狀態、掃描哪個變數、fitting 萃取出什麼物理量。例如在 `Fig. 6.27` 中，Rabi scan 改變 qubit pulse width 並量測 readout phase；接下來三張圖則分別展現 Ramsey fringes、 $T_1$ relaxation 與 echo 如何提供不同資訊。[閱讀 Long 的論文 (PDF)](LongNguyen_thesis_final.pdf)

接著用 `Fig. 6.25` 對照 two-tone spectrum（之後 `Q2` 模擬練習會用到），並看 `§5.3` 了解 microwave control 與 readout 硬體架構。想銜接 two-qubit gate，可略讀 `§6.4.5` 與 `Fig. 6.20`（microwave-activated CZ 實驗中的 driven transitions）。

### 3. Leon Ding, *Novel Gates with Superconducting Fluxonium Qubits*

讀 Chapter 5（MIT 透過 tunable transmon coupler 耦合兩個 fluxonium 的實驗）。先看 `Fig. 5-1` 了解電路與 gate 原理，再讀 `§5.1.2` 與 `Fig. 5-3`，觀察設計如何抑制 static ZZ，以及量測結果如何和模擬比較（之後 `Q3` 練習會對應這裡）。[閱讀 Ding 的論文 (PDF)](<ding-leonding-phd-physics-2023-thesis (1).pdf>)

接著讀 `§5.3.2` 與 `Figs. 5-7–5-9`，追蹤從 spectroscopy 到 driven oscillations 與 CZ calibration 的流程。`Fig. 5-9` 展示如何分開校正 leakage、conditional phase 與 single-qubit phases；最後讀 `§5.3.3` 與 `Fig. 5-10` 看 interleaved randomized benchmarking（IRB）結果。

## 建議閱讀與報告方式

1. 每個主題複製一份 [paper_template.md](paper_template.md)，填入研究問題、主要結論與支持證據。
2. 每次討論聚焦在**一個核心模型**或**一到兩張關鍵圖表**，避免流水帳式導讀。
3. 若想進一步重現某張圖，可使用選用的 [Figure reproduction notes](figure_reproduction_template.md)，清楚區分作者原始資料、digitized data 與自己獨立模擬的結果。
4. 試著講清楚這條推理鏈：`假設（assumptions）→ 方程式（equations）→ 圖表（figures）→ 可驗證的預測（testable predictions）`，再連結到對應的 `Metal` 或 `QuTiP` 練習。

## 討論自檢（Deliverables）

報告完應能回答：
- 每個關鍵數字的來源是什麼（電磁模擬、非線性量子模型、實驗量測，還是作者假設）？
- 論文用了哪些近似？這些近似在什麼情況下會失效？
- 如果某張圖無法重現，**缺了哪些參數或資料**？（切勿自行編造數字硬湊。）
